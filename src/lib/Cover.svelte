<script lang="ts">
  import { resolve } from '$app/paths';
  import { page } from '$app/state';
  import OpeningContact from './components/ui/OpeningContact.svelte';

  let menu: HTMLDialogElement;
  let contact: HTMLDialogElement;

  function toggleMenu() {
    if (menu.open) menu.close();
    else if (!document.querySelector('dialog[open]')) menu.showModal();
  }

  function handleKeys(event: KeyboardEvent) {
    if ((event.metaKey || event.ctrlKey) && event.key.toLowerCase() === 'k') {
      event.preventDefault();
      toggleMenu();
    }
  }
</script>

<svelte:window onkeydown={handleKeys} />

<div class="cover" id="home">
  <header class="site-header">
    <a class="name" href={resolve('/')}>Lenard Lasala</a>
    {#if page.route.id === '/playground'}
      <span class="current">Playground</span>
    {/if}
    <button class="trigger" type="button" aria-haspopup="dialog" aria-keyshortcuts="Meta+K Control+K" onclick={toggleMenu}>
      Menu <kbd>⌘ K</kbd>
    </button>
  </header>

  <dialog class="menu" bind:this={menu} aria-label="Menu" data-lenis-prevent>
    <button class="scrim" aria-label="Close menu" onclick={() => menu.close()}></button>
    <nav aria-label="Primary">
      <div class="menu-title">Menu <button type="button" aria-label="Close menu" aria-keyshortcuts="Escape" onclick={() => menu.close()}>Esc</button></div>
      <a href={resolve('/')} onclick={() => menu.close()}>Selected work</a>
      <a href={resolve('/information')} onclick={() => menu.close()}>About me</a>
      <a href={resolve('/playground')} onclick={() => menu.close()}>Playground</a>
      <button onclick={() => { menu.close(); contact.showModal(); }}>Contact</button>
    </nav>
  </dialog>

  <dialog class="contact-dialog" aria-labelledby="opening-contact-title" bind:this={contact} data-lenis-prevent>
    <button class="escape" type="button" aria-label="Close contact" aria-keyshortcuts="Escape" onclick={() => contact.close()}>
      <kbd>esc</kbd>
    </button>
    <button class="scrim" type="button" tabindex="-1" aria-hidden="true" onclick={() => contact.close()}></button>
    <div class="contact-panel">
      <OpeningContact />
    </div>
  </dialog>
</div>

<style>
  .cover { --portfolio-gutter: 20px; --contact-ink: #fff; height: var(--header-height); }
  .site-header {
    position: fixed;
    inset: 0 0 auto;
    z-index: 10;
    height: var(--header-height);
    display: flex;
    align-items: center;
    padding-inline: var(--edge);
    background: var(--page-bg);
    view-transition-name: portfolio-header;
  }
  .name, .current, .menu-title {
    font: 450 var(--type-home-meta)/1.2 var(--font-mono);
    text-transform: uppercase;
  }
  .name { display: flex; align-items: center; gap: 8px; color: inherit; text-decoration: none; }
  .name::before { content: ''; width: 10px; height: 10px; background: currentColor; }
  .current { position: absolute; left: var(--rail); }
  .trigger {
    margin-left: auto;
    display: flex;
    align-items: center;
    gap: 6px;
    padding: 6px 8px 6px 12px;
    background: var(--ink);
    color: var(--page-bg);
    border: none;
    border-radius: 6px;
    font: 500 var(--type-home-meta)/1.3 var(--font-intro);
    cursor: pointer;
  }
  kbd { font: 11px var(--font-mono); background: #8885; padding: 1px 4px; border-radius: 3px; }
  .menu { border: none; padding: 0; background: transparent; width: min(420px, 90vw); }
  .menu::backdrop { background: #1116; backdrop-filter: blur(7px); }
  nav { position: relative; background: var(--page-bg); color: var(--ink); padding: 12px; border-radius: 12px; }
  nav a, nav button, .menu-title {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 10px 12px;
    text-decoration: none;
    color: inherit;
    background: transparent;
    border: none;
    border-radius: 6px;
  }
  nav a, nav button { cursor: pointer; font: 500 17px/1.4 var(--font-intro); }
  nav > button { width: 100%; }
  nav a:hover, nav button:hover { background: var(--surface); }
  .menu-title { padding: 0 0 8px 12px; color: var(--muted); }
  .menu-title button { font-size: 13px; }
  @media (max-width: 760px) {
    .current, .trigger kbd { display: none; }
    .trigger { padding: 8px 14px; }
  }

  .contact-dialog {
    --overlay-travel: translateY(34px) scale(.989);
    --overlay-ease: cubic-bezier(.55, .05, .22, 1);
    --overlay-close: 360ms;
    position: fixed;
    inset: 0;
    box-sizing: border-box;
    width: 100%;
    max-width: none;
    height: 100dvh;
    max-height: none;
    grid-template: minmax(0, 1fr) / minmax(0, 1fr);
    place-items: center;
    padding: 76px var(--portfolio-gutter);
    margin: 0;
    border: 0;
    background: transparent;
    color: var(--contact-ink);
    overflow: hidden;
    overscroll-behavior: contain;
    color-scheme: dark;
    transition: display var(--overlay-close) allow-discrete, overlay var(--overlay-close) allow-discrete;
  }

  .contact-dialog[open] { display: grid; }

  .contact-dialog::backdrop {
    background: rgb(6 5 8 / 96%);
    backdrop-filter: blur(10px);
    opacity: 0;
    transition:
      opacity var(--overlay-close) ease,
      display var(--overlay-close) allow-discrete,
      overlay var(--overlay-close) allow-discrete;
  }

  .contact-dialog[open]::backdrop { opacity: 1; transition-duration: 420ms; }
  .contact-dialog:not([open]), .contact-dialog:not([open])::backdrop { pointer-events: none; }
  .scrim { position: fixed; inset: 0; border: 0; background: transparent; }

  .escape {
    position: fixed;
    top: max(var(--portfolio-gutter), env(safe-area-inset-top));
    right: max(var(--portfolio-gutter), env(safe-area-inset-right));
    z-index: 1;
    display: grid;
    place-items: end start;
    width: 54px;
    height: 54px;
    padding: 0 7px 6px;
    border: 4px solid #363636;
    border-radius: 12px;
    background: #050505;
    color: #b9b9b9;
    cursor: pointer;
    opacity: 0;
    transform: translateY(-5px);
    transition: opacity 220ms ease, transform 300ms var(--overlay-ease), background-color 180ms ease, color 180ms ease;
  }

  .escape:hover { background: #161616; color: var(--contact-ink); }
  .escape:focus-visible { outline: 2px solid #f3ff47; outline-offset: 3px; }
  .escape kbd { font: 500 var(--type-small)/var(--line-ui) var(--font-body); }
  .contact-dialog[open] .escape { opacity: 1; transform: none; }

  .contact-panel {
    position: relative;
    box-sizing: border-box;
    width: min(100%, 520px);
    height: 440px;
    max-height: 100%;
    overflow: auto;
    overscroll-behavior: contain;
    scroll-padding-block: 12px;
    scrollbar-width: none;
    opacity: 0;
    transform: var(--overlay-travel);
    transition: transform var(--overlay-close) var(--overlay-ease), opacity 260ms ease;
  }

  .contact-dialog[open] .contact-panel {
    opacity: 1;
    transform: none;
    transition-duration: 640ms, 380ms;
  }

  @starting-style {
    .contact-dialog[open]::backdrop { opacity: 0; }
    .contact-dialog[open] .contact-panel { opacity: 0; transform: var(--overlay-travel); }
    .contact-dialog[open] .escape { opacity: 0; transform: translateY(-5px); }
  }

  @media (max-width: 760px), (max-height: 500px) and (max-width: 1000px) {
    .contact-dialog { padding: calc(80px + env(safe-area-inset-top)) 16px calc(24px + env(safe-area-inset-bottom)); }
    .contact-panel { height: auto; min-height: 0; }
  }

  @media (prefers-reduced-motion: reduce) {
    .contact-dialog, .contact-dialog::backdrop, .contact-panel, .escape { transition: none; }
  }
</style>
