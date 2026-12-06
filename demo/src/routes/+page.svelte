<script lang="ts">
  import { invoke } from "@tauri-apps/api/core";
  import { getCurrentWindow } from "@tauri-apps/api/window";
  import { Button } from "$lib/components/ui/button/index.js";
  import { Input } from "$lib/components/ui/input/index.js";
  import { Label } from "$lib/components/ui/label/index.js";
  import { Separator } from "$lib/components/ui/separator/index.js";
  import {
    Menubar,
    MenubarContent,
    MenubarItem,
    MenubarMenu,
    MenubarSeparator,
    MenubarShortcut,
    MenubarTrigger,
  } from "$lib/components/ui/menubar/index.js";

  let name = $state("World");
  let greeting = $state("");
  let status = $state("Ready");

  async function greet() {
    status = "Invoking Rust command…";
    try {
      greeting = await invoke<string>("greet", { name });
      status = `invoke("greet", { name }) → answered by Rust`;
    } catch (err) {
      greeting = "";
      status = `greet failed: ${err}`;
    }
  }

  function onMenu(action: string) {
    status = `Menu → ${action}`;
  }

  async function quit() {
    await getCurrentWindow().close();
  }
</script>

<Menubar class="w-full rounded-none border-x-0 border-t-0 px-2">
  <MenubarMenu>
    <MenubarTrigger>File</MenubarTrigger>
    <MenubarContent>
      <MenubarItem onclick={() => onMenu("New")}>
        New
        <MenubarShortcut>Ctrl+N</MenubarShortcut>
      </MenubarItem>
      <MenubarItem onclick={() => onMenu("Open…")}>
        Open…
        <MenubarShortcut>Ctrl+O</MenubarShortcut>
      </MenubarItem>
      <MenubarItem onclick={() => onMenu("Save")}>
        Save
        <MenubarShortcut>Ctrl+S</MenubarShortcut>
      </MenubarItem>
      <MenubarSeparator />
      <MenubarItem onclick={quit}>
        Quit
        <MenubarShortcut>Ctrl+Q</MenubarShortcut>
      </MenubarItem>
    </MenubarContent>
  </MenubarMenu>
  <MenubarMenu>
    <MenubarTrigger>Help</MenubarTrigger>
    <MenubarContent>
      <MenubarItem onclick={() => onMenu("About")}>About</MenubarItem>
    </MenubarContent>
  </MenubarMenu>
</Menubar>

<main class="mx-auto max-w-xl space-y-6 p-6">
  <header class="space-y-1">
    <h1 class="text-2xl font-semibold tracking-tight">Tauri + Svelte demo</h1>
    <p class="text-sm text-muted-foreground">
      Frontend: Svelte 5 + Tailwind CSS 4 + shadcn-svelte · Backend: Rust (Tauri 2)
    </p>
  </header>

  <Separator />

  <form
    class="space-y-4"
    onsubmit={(e) => {
      e.preventDefault();
      greet();
    }}
  >
    <div class="space-y-2">
      <Label for="name">Your name</Label>
      <Input id="name" bind:value={name} placeholder="Type a name…" />
    </div>
    <Button type="submit">Greet from Rust</Button>
  </form>

  {#if greeting}
    <div class="space-y-1 rounded-lg border bg-muted/40 p-4 text-sm">
      <p class="font-medium">{greeting}</p>
      <p class="text-muted-foreground">{status}</p>
    </div>
  {:else}
    <p class="text-sm text-muted-foreground">{status}</p>
  {/if}
</main>