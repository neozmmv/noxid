<script lang="ts">
  import { getCurrentWindow } from "@tauri-apps/api/window";
  import CircleArrowUp from "@lucide/svelte/icons/circle-arrow-up";
  import { api } from "./api";
  import { tooltip } from "./tooltip";
  import { newerRelease } from "./update";
  import Copy from "@lucide/svelte/icons/copy";
  import Minus from "@lucide/svelte/icons/minus";
  import Square from "@lucide/svelte/icons/square";
  import X from "@lucide/svelte/icons/x";
  import { onMount } from "svelte";

  // The window's own bar, drawn by the app so it sits in the night palette
  // rather than the system's. The empty stretch drags the window, and a
  // double-click on it maximizes, as a native bar would.
  //
  // On macOS the system's own traffic lights sit over the bar's left end
  // instead (see tauri.macos.conf.json), so the bar draws neither its own
  // buttons nor the wordmark there: the bar is left to drag by.
  const win = getCurrentWindow();
  const mac = navigator.userAgent.includes("Mac");
  let maximized = $state(false);
  // A newer release's tag, once one is found.
  let update = $state<string | null>(null);
  // Checked at start and then now and again, for a window left open for days.
  const RECHECK = 6 * 60 * 60 * 1000;

  onMount(() => {
    const sync = () => win.isMaximized().then((m) => (maximized = m));
    sync();
    const unlisten = win.onResized(sync);
    const check = () => newerRelease().then((tag) => (update = tag));
    check();
    const timer = setInterval(check, RECHECK);
    return () => {
      clearInterval(timer);
      void unlisten.then((f) => f());
    };
  });
</script>

<header class="titlebar" data-tauri-drag-region>
  {#if !mac}
    <span class="mark" data-tauri-drag-region>
      <span class="ring" aria-hidden="true" data-tauri-drag-region></span>
      Noxid
    </span>
  {/if}

  <div class="controls">
    {#if update}
      <button
        class="update"
        use:tooltip={`Noxid ${update} is out`}
        onclick={() => update && api.openRelease(update)}
      >
        <CircleArrowUp size={14} aria-hidden="true" />
        Update
      </button>
    {/if}
    {#if !mac}
      <button aria-label="Minimize" onclick={() => win.minimize()}>
        <Minus size={16} strokeWidth={1.5} aria-hidden="true" />
      </button>
      <button aria-label={maximized ? "Restore" : "Maximize"} onclick={() => win.toggleMaximize()}>
        {#if maximized}
          <Copy size={13} strokeWidth={1.5} aria-hidden="true" />
        {:else}
          <Square size={13} strokeWidth={1.5} aria-hidden="true" />
        {/if}
      </button>
      <button class="close" aria-label="Close" onclick={() => win.close()}>
        <X size={17} strokeWidth={1.5} aria-hidden="true" />
      </button>
    {/if}
  </div>
</header>

<style>
  .titlebar {
    display: flex;
    align-items: stretch;
    justify-content: space-between;
    height: 34px;
    background: var(--ink);
    user-select: none;
    -webkit-user-select: none;
  }

  .mark {
    font-family: var(--font-brand);
    display: flex;
    align-items: center;
    gap: 0.45rem;
    padding: 0 0.9rem;
    color: var(--mist);
    font-size: var(--step--1);
    font-weight: 600;
    letter-spacing: 0.01em;
  }

  /* The app icon's ring, in the brand gold rather than the accent: it is
     the mark, so it stays the same whatever colour is chosen. */
  .ring {
    width: 12px;
    height: 12px;
    border: 2.5px solid var(--gold);
    border-radius: 50%;
  }

  /* Kept to the right end even with no wordmark before it, as on macOS. */
  .controls {
    display: flex;
    margin-left: auto;
  }

  .controls button {
    display: grid;
    place-items: center;
    width: 46px;
    border: 0;
    background: transparent;
    color: var(--mist);
  }

  .controls button:hover {
    background: var(--dusk-raised);
    color: var(--moon);
  }

  .controls .close:hover {
    background: var(--signal);
    color: #fff;
  }

  /* Lit in the accent: the one thing up here asking for you. */
  .controls .update {
    display: flex;
    gap: 0.35rem;
    align-self: center;
    width: auto;
    height: 24px;
    margin-right: 0.4rem;
    padding: 0 0.65rem;
    border-radius: 7px;
    background: var(--lamp-tint);
    color: var(--lamp);
    font-size: var(--step--1);
    font-weight: 600;
  }

  .controls .update:hover {
    background: var(--lamp);
    color: var(--ink);
  }

  .controls button:focus-visible {
    outline-offset: -2px;
  }
</style>
