<script>
  import { onMount } from 'svelte';
  import { resolve } from '$app/paths';
  import { page } from '$app/state';
  import OpeningContact from './components/ui/OpeningContact.svelte';

  /** @type {HTMLDialogElement} */
  let contact;
  let philippineTime = $state('');
  let headerHeight = $state(49);

  /** @param {HTMLElement} node */
  function measureHeader(node) {
    const measure = () => { headerHeight = node.getBoundingClientRect().height; };
    measure();
    const observer = new ResizeObserver(measure);
    observer.observe(node);
    return { destroy() { observer.disconnect(); } };
  }

  onMount(() => {
    const formatter = new Intl.DateTimeFormat('en-GB', {
      timeZone: 'Asia/Manila',
      hour: '2-digit',
      minute: '2-digit',
      second: '2-digit',
      hourCycle: 'h23'
    });

    function updateTime() {
      philippineTime = formatter.format(new Date());
    }

    updateTime();
    const timer = window.setInterval(updateTime, 1000);
    return () => window.clearInterval(timer);
  });
</script>

<div class="cover" id="home" style:--header-height={`${headerHeight}px`}>
  <header class="site-header" use:measureHeader>
    <nav class="site-nav" aria-label="Primary">
      <a class="site-link site-name" href={`${resolve('/')}#home`}>Leio Lasala</a>
      <div class="site-actions">
        <span class="site-clock">
          <span class="clock-time">
            {#if philippineTime}
              <time datetime={philippineTime}>{philippineTime}</time>
            {/if}
          </span>
          <abbr title="Philippine Time (UTC+8)">PHT</abbr>
        </span>
        <div class="site-links">
          <a class="site-link" href={resolve('/information')} aria-current={page.route.id === '/information' ? 'page' : undefined}>Information</a>
          <a class="site-link" href={resolve('/playground')} aria-current={page.route.id === '/playground' ? 'page' : undefined}>Playground</a>
          <button class="site-link" type="button" aria-haspopup="dialog" onclick={() => contact.showModal()}>
            Contact
          </button>
        </div>
      </div>
    </nav>
  </header>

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
  .cover {
    --portfolio-gutter: 15px;
    --contact-ink: #f7f5f2;
    background: var(--opening-bg);
    color: var(--intro-ink);
    padding-top: var(--header-height);
    position: relative;
    z-index: 2;
  }

  .site-header {
    position: fixed;
    inset: 0 0 auto;
    z-index: 50;
    view-transition-name: portfolio-header;
    background: var(--opening-bg);
    padding-inline: max(15px, env(safe-area-inset-left))
      max(15px, env(safe-area-inset-right));
    padding-block: max(3px, env(safe-area-inset-top)) 2px;
  }

  .site-nav {
    -webkit-font-smoothing: antialiased;
    display: grid;
    grid-template-columns: repeat(2, minmax(0, 1fr));
    align-items: center;
    column-gap: 10px;
  }

  .site-actions {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 12px;
  }

  .site-links { display: contents; }

  .site-clock {
    display: inline-flex;
    gap: .2em;
    align-items: baseline;
    font: 500 var(--type-nav)/1 var(--font-intro);
    font-variant-numeric: tabular-nums;
    letter-spacing: -.03em;
    white-space: nowrap;
  }

  .clock-time { min-inline-size: 3.75em; }
  .site-clock abbr { text-decoration: none; }

  .site-nav :global(.site-link) {
    display: inline-flex;
    align-items: center;
    min-block-size: 44px;
    padding: 0;
    border: 0;
    background: none;
    color: inherit;
    font: 500 var(--type-nav)/var(--line-nav-link) var(--font-intro);
    letter-spacing: var(--nav-link-letter-spacing);
    text-decoration: none;
    text-underline-offset: .23em;
    white-space: nowrap;
    cursor: pointer;
  }

  .site-nav .site-name {
    justify-self: start;
    line-height: var(--line-nav);
    letter-spacing: var(--intro-letter-spacing);
  }

  .site-nav :global(.site-link:hover) { text-decoration: underline; }
  .site-nav :global(.site-link:focus-visible) { outline: 1px solid currentColor; outline-offset: 3px; }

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

  @media (max-width: 760px) {
    .site-header { padding-block-start: max(7px, env(safe-area-inset-top)); }

    .site-nav {
      grid-template-columns: auto minmax(0, 1fr);
      grid-template-areas: 'name links' 'clock clock';
      column-gap: 8px;
    }

    .site-actions { display: contents; }
    .site-name { grid-area: name; }

    .site-links {
      grid-area: links;
      display: flex;
      flex-wrap: wrap;
      justify-content: flex-end;
      align-items: center;
      gap: 0 12px;
    }

    .site-clock {
      grid-area: clock;
      justify-self: start;
    }
  }

  @media (max-width: 760px), (max-height: 500px) and (max-width: 1000px) {
    .contact-dialog { padding: calc(80px + env(safe-area-inset-top)) 16px calc(24px + env(safe-area-inset-bottom)); }
    .contact-panel { height: auto; min-height: 0; }
  }

  @media (prefers-reduced-motion: reduce) {
    .contact-dialog, .contact-dialog::backdrop, .contact-panel, .escape { transition: none; }
  }
</style>
