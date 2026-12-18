<script>
  import { tick } from 'svelte';
  import OpeningContact from './components/ui/OpeningContact.svelte';
  import ProfileOpening from './components/ui/ProfileOpening.svelte';
  import PlaygroundButton from './components/ui/PlaygroundButton.svelte';

  /** @type {{progress?: number, onscene?: (hash: string) => void}} */
  let { progress = 0, onscene } = $props();

  /** @param {MouseEvent} event */
  function followScene(event) {
    if (!onscene || event.ctrlKey || event.metaKey || event.shiftKey || event.altKey) return;
    if (!(event.currentTarget instanceof HTMLAnchorElement)) return;
    event.preventDefault();
    event.stopPropagation();
    onscene(event.currentTarget.hash);
  }


  const destinations = [
    { label: 'Intro', href: '#home' },
    { label: 'Work', href: '#work' },
    { label: 'Get in touch', href: '#closing' }
  ];

  let activeResult = $state(0);
  let contactView = $state(false);

  /** @type {HTMLElement} */
  let cover;
  /** @type {HTMLDialogElement} */
  let menu;
  /** @type {HTMLButtonElement} */
  let closeKey;
  /** @type {HTMLElement | undefined} */
  let searchResults = $state();

  async function openNavigation() {
    if (menu.open) return;
    contactView = false;
    activeResult = 0;
    await tick();
    if (!menu.open) menu.showModal();
    searchResults?.querySelector('a')?.focus({ preventScroll: true });
  }

  async function openContact() {
    contactView = true;
    await tick();
    if (!menu.open) menu.showModal();
    closeKey.focus({ preventScroll: true });
  }

  /** @param {KeyboardEvent} event */
  function handleShortcut(event) {
    if (event.repeat || !event.ctrlKey || event.altKey || event.metaKey || event.shiftKey ||
      (event.key.toLowerCase() !== 'c' && event.code !== 'KeyC')) return;
    if (document.querySelector('dialog[open]')) return;
    if (window.getSelection()?.toString() ||
      (event.target instanceof Element && event.target.closest('input, textarea, select, [contenteditable]'))) return;

    event.preventDefault();
    openNavigation();
  }

  /** @param {MouseEvent} event */
  function followDestination(event) {
    if (event.currentTarget instanceof HTMLAnchorElement && event.currentTarget.hash === '#closing') {
      event.preventDefault();
      openContact();
    } else {
      menu.close();
      if (event.currentTarget instanceof HTMLAnchorElement && event.currentTarget.hash === '#home') followScene(event);
    }
  }

  /** @param {KeyboardEvent} event */
  function moveNavigationSelection(event) {
    if (event.key !== 'ArrowDown' && event.key !== 'ArrowUp') return;
    event.preventDefault();
    const direction = event.key === 'ArrowDown' ? 1 : -1;
    activeResult = (activeResult + direction + destinations.length) % destinations.length;
    searchResults?.querySelectorAll('a')[activeResult]?.focus({ preventScroll: true });
  }
</script>

<svelte:window onkeydowncapture={handleShortcut} />

<section class="cover" aria-labelledby="intro-title" bind:this={cover}
  style:--opening-progress={progress}>
  <header class="cover-header">
    <div class="controls" role="group" aria-label="Opening controls">
      <PlaygroundButton />
      <button class="control-tooltip" type="button" aria-label="Open navigation" aria-haspopup="dialog" aria-keyshortcuts="Control+C" onclick={openNavigation} onkeydown={(event) => {
        if (event.key === ' ') event.preventDefault();
      }}>
        <kbd>ctrl C</kbd>
        <span class="control-label" aria-hidden="true">Navigation</span>
      </button>
      <button class="control-tooltip" type="button" aria-label="Get in touch" aria-haspopup="dialog" onclick={openContact}>
        <svg viewBox="0 0 24 24" aria-hidden="true"><path d="M2.5 5.5h19v13h-19zM2.5 6l9.5 7 9.5-7" /></svg>
        <span class="control-label" aria-hidden="true">Contact</span>
      </button>
    </div>
  </header>

  <ProfileOpening {progress} />

  <dialog class="navigation" class:contact-view={contactView}
    aria-label={contactView ? undefined : 'Portfolio navigation'}
    aria-labelledby={contactView ? 'opening-contact-title' : undefined}
    bind:this={menu}>
    <button class="escape" type="button" aria-label={contactView ? 'Close contact form' : 'Close navigation'} aria-keyshortcuts="Escape" bind:this={closeKey} onclick={() => menu.close()}>
      <kbd>esc</kbd>
    </button>
    <button class="scrim" type="button" tabindex="-1" aria-hidden="true" onclick={() => menu.close()}></button>
    {#if contactView}
      <div class="overlay-panel contact-panel">
        <OpeningContact />
      </div>
    {:else}
      <div class="overlay-panel search-panel">
        <nav class="search-results" aria-label="Sections" bind:this={searchResults}>
          {#each destinations as destination, index (destination.href)}
            <a class:current={index === activeResult} href={destination.href} aria-haspopup={destination.href === '#closing' ? 'dialog' : undefined} onclick={followDestination} onkeydown={moveNavigationSelection} onpointerenter={() => activeResult = index} onfocus={() => activeResult = index}>
              <span>{destination.label}</span>
              <svg viewBox="0 0 24 24" aria-hidden="true"><circle cx="12" cy="12" r="10"/><path d="M7 12h10m-4-4 4 4-4 4" /></svg>
            </a>
          {/each}
        </nav>
      </div>
    {/if}
  </dialog>
</section>

<style>
  .cover {
    --cover-gutter: 16px;
    --control-size: 46px;
    --cover-ink: #f7f5f2;
    --cover-muted: #b9b9b9;
    --cover-accent: #f3ff47;
    position: relative;
    display: grid;
    place-items: center;
    min-height: 100vh;
    min-height: 100svh;
    padding: 102px var(--cover-gutter);
    box-sizing: border-box;
    background: transparent;
    color: var(--cover-ink);
    font-family: var(--font-body);
  }

  .cover-header {
    position: absolute;
    inset: var(--cover-gutter) var(--cover-gutter) auto;
    display: flex;
    align-items: start;
    justify-content: space-between;
    gap: 14px;
  }

  .cover { pointer-events: none; }
  .controls, .navigation { pointer-events: auto; }

  .cover:has(.navigation[open]) .controls { opacity: 0; }

  .controls {
    position: fixed;
    top: max(var(--cover-gutter), env(safe-area-inset-top));
    right: max(var(--cover-gutter), env(safe-area-inset-right));
    z-index: 30;
    display: flex;
    gap: 7px;
    padding: 4px;
    border-radius: 12px;
    background: #333;
    box-shadow: inset 0 0 0 1px rgb(255 255 255 / 18%), 0 3px 12px rgb(0 0 0 / 25%);
    transition: opacity 220ms ease;
  }

  .controls button, .escape {
    display: grid;
    place-items: center;
    width: var(--control-size);
    height: var(--control-size);
    padding: 0;
    border: 0;
    border-radius: 8px;
    background: #050505;
    color: var(--cover-muted);
    cursor: pointer;
  }

  .controls button:hover, .escape:hover { background: #161616; color: var(--cover-ink); }
  kbd { font: 500 var(--type-small)/var(--line-ui) var(--font-body); white-space: nowrap; }
  svg { width: 21px; height: 21px; fill: none; stroke: currentColor; stroke-width: 1.4; }

  .navigation {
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
    padding: 76px var(--cover-gutter);
    margin: 0;
    border: 0;
    background: transparent;
    color: var(--cover-ink);
    overflow: hidden;
    overscroll-behavior: contain;
    color-scheme: dark;
    transition: display var(--overlay-close) allow-discrete, overlay var(--overlay-close) allow-discrete;
  }

  .navigation[open] { display: grid; }
  .navigation::backdrop {
    background: rgb(6 5 8 / 96%);
    backdrop-filter: blur(10px);
    opacity: 0;
    transition:
      opacity var(--overlay-close) ease,
      display var(--overlay-close) allow-discrete,
      overlay var(--overlay-close) allow-discrete;
  }

  .navigation[open]::backdrop { opacity: 1; transition-duration: 420ms; }
  .navigation:not([open]), .navigation:not([open])::backdrop { pointer-events: none; }
  .scrim { position: fixed; inset: 0; border: 0; background: transparent; }
  .escape {
    position: fixed;
    top: max(var(--cover-gutter), env(safe-area-inset-top));
    right: max(var(--cover-gutter), env(safe-area-inset-right));
    z-index: 1;
    width: calc(var(--control-size) + 8px);
    height: calc(var(--control-size) + 8px);
    place-items: end start;
    padding: 0 7px 6px;
    border: 4px solid #363636;
    border-radius: 12px;
    opacity: 0;
    transform: translateY(-5px);
    transition: opacity 220ms ease, transform 300ms var(--overlay-ease), background-color 180ms ease, color 180ms ease;
  }

  .navigation[open] .escape { opacity: 1; transform: none; }
  .escape kbd { font: 500 var(--type-small)/var(--line-ui) var(--font-body); }

  .overlay-panel {
    position: relative;
    box-sizing: border-box;
    max-height: 100%;
    width: min(100%, 520px);
    height: 440px;
    border-radius: 14px;
    box-shadow: inset 0 0 0 1px rgb(247 245 242 / 19%), 0 16px 48px rgb(0 0 0 / 30%);
    opacity: 0;
    transform: var(--overlay-travel);
    transition: transform var(--overlay-close) var(--overlay-ease), opacity 260ms ease;
  }

  .navigation[open] .overlay-panel {
    opacity: 1;
    transform: none;
    transition-duration: 640ms, 380ms;
  }

  .contact-panel {
    overflow: auto;
    overscroll-behavior: contain;
    scroll-padding-block: 12px;
    scrollbar-width: none;
    background: transparent;
    box-shadow: none;
    border-radius: 0;
    transform-origin: center;
  }

  @starting-style {
    .navigation[open]::backdrop { opacity: 0; }
    .navigation[open] .overlay-panel { opacity: 0; transform: var(--overlay-travel); }
    .navigation[open] .escape { opacity: 0; transform: translateY(-5px); }
  }

  .search-panel {
    --search-font: var(--font-body);
    display: grid;
    grid-template-rows: minmax(0, 1fr);
    border-radius: 0;
    overflow: hidden;
    padding: 0;
    background: transparent;
    box-shadow: none;
    transform-origin: center;
  }

  .search-results {
    min-height: 0;
    overflow: auto;
    margin: 0;
    overscroll-behavior: contain;
    scrollbar-width: none;
  }
  .contact-panel::-webkit-scrollbar, .search-results::-webkit-scrollbar { display: none; }

  .search-results a {
    display: flex;
    align-items: center;
    gap: 12px;
    box-sizing: border-box;
    min-height: 44px;
    padding: 8px 28px;
    border-radius: 999px;
    color: #f3f3f4;
    text-decoration: none;
    font: 600 var(--type-section)/var(--line-heading) var(--search-font);
    letter-spacing: -.04em;
    transition: background-color 160ms ease, box-shadow 160ms ease;
  }

  .search-results a:hover, .search-results a:focus-visible { background: rgb(255 255 255 / 8%); }
  .search-results a.current {
    background: linear-gradient(105deg, rgb(220 225 235 / 15%), rgb(220 225 235 / 18%));
  }
  .search-results a:focus-visible { outline-offset: -2px; }
  .search-results svg { flex: none; width: 16px; height: 16px; color: #c3c8cb; stroke-width: 1.2; }
  :focus-visible { outline: 2px solid var(--cover-accent); outline-offset: 3px; }

  @media (max-width: 520px) {
    .cover { --cover-gutter: 12px; --control-size: 44px; }
    .cover-header { align-items: center; }
    .search-results a { padding-inline: 20px; gap: 8px; }
  }

  @media (max-width: 760px), (max-height: 500px) and (max-width: 1000px) {
    .cover { --cover-gutter: 12px; --control-size: 44px; padding: calc(88px + env(safe-area-inset-top)) 0 48px; }
    .navigation { padding: calc(80px + env(safe-area-inset-top)) 16px calc(24px + env(safe-area-inset-bottom)); }
    .overlay-panel { height: auto; }
    .search-results a { min-height: 48px; padding: 12px 20px; }
    .contact-panel { min-height: 0; }
  }

  @media (prefers-reduced-motion: reduce) {
    .controls { transition: none; }
    .navigation, .navigation::backdrop, .overlay-panel, .escape,
    .search-results a { transition: none; }
  }
</style>
