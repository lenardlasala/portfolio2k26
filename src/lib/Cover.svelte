<script lang="ts">
  import { onMount, tick } from 'svelte';
  import { asset } from '$app/paths';
  import OpeningContact from './components/ui/OpeningContact.svelte';
  import SoundControls from './components/ui/SoundControls.svelte';
  import TypingPlayground from './components/ui/TypingPlayground.svelte';

  let panel: HTMLDialogElement;
  let closeButton: HTMLButtonElement;
  let playground: TypingPlayground;
  let view = $state<'Navigation' | 'Information' | 'Contact'>('Navigation');
  let time = $state('');
  let dark = $state(false);

  onMount(() => {
    dark = document.documentElement.dataset.theme === 'dark';
    const clock = new Intl.DateTimeFormat('en-GB', {
      timeZone: 'Asia/Manila', timeStyle: 'medium', hourCycle: 'h23'
    });
    const update = () => time = clock.format(new Date());
    update();
    const interval = setInterval(update, 1000);
    return () => clearInterval(interval);
  });

  function toggleTheme() {
    dark = !dark;
    const theme = dark ? 'dark' : 'light';
    document.documentElement.dataset.theme = theme;
    document.querySelector('meta[name="theme-color"]')?.setAttribute('content', dark ? '#101011' : '#ffffff');
    try { localStorage.setItem('portfolio-theme', theme); } catch {}
  }

  async function show(next: typeof view) {
    view = next;
    await tick();
    if (!panel.open) panel.showModal();
    panel.scrollTop = 0;
    closeButton.focus();
  }

  function shortcut(event: KeyboardEvent) {
    if (!event.ctrlKey || event.altKey || event.metaKey || event.shiftKey || event.repeat ||
        event.key.toLowerCase() !== 'c' || document.querySelector('dialog[open]') ||
        window.getSelection()?.toString() ||
        (event.target instanceof Element && event.target.closest('input, textarea, [contenteditable]'))) return;
    event.preventDefault();
    show('Navigation');
  }
</script>

<svelte:window onkeydown={shortcut} />

{#snippet clock()}
  <span class="clock" title="Philippine Standard Time">{time} PHT</span>
{/snippet}

{#snippet links()}
  <button type="button" aria-haspopup="dialog" onclick={() => show('Information')}>Information</button>
  <button type="button" aria-haspopup="dialog" onclick={() => { panel.close(); playground.open(); }}>Playground</button>
  <button type="button" aria-haspopup="dialog" onclick={() => show('Contact')}>Contact</button>
{/snippet}

<header class="bar">
  <a href="#home">Lenard Lasala</a>
  <nav aria-label="Main">
    {@render clock()}
    {@render links()}
  </nav>
  <button class="menu" type="button" aria-label="Open navigation" aria-haspopup="dialog"
    aria-keyshortcuts="Control+C" onclick={() => show('Navigation')}>
    <svg viewBox="0 0 24 24" aria-hidden="true"><path d="M0 7h24M0 17h24" /></svg>
  </button>
</header>

<h1 class="type-heading">Lenard Lasala is a product designer and AI specialist creating digital experiences, visuals, and prototypes.</h1>

<dialog bind:this={panel} aria-label={view} data-lenis-prevent>
  <div class="bar">
    <a href="#home" onclick={() => panel.close()}>Lenard Lasala</a>
    <button class="close" type="button" aria-label={`Close ${view}`} bind:this={closeButton} onclick={() => panel.close()}>
      <svg viewBox="0 0 24 24" aria-hidden="true"><path d="M4 4l16 16M20 4 4 20" /></svg>
    </button>
  </div>
  {#if view === 'Navigation'}
    <nav aria-label="Portfolio">
      {@render links()}
      {@render clock()}
    </nav>
  {:else if view === 'Contact'}
    <div class="contact"><OpeningContact /></div>
  {/if}
  <section hidden={view !== 'Information'} aria-label="About Lenard">
    <img src={asset('assets/lenard.png')} alt="Lenard Lasala" width="128" height="128" loading="lazy" />
    <p class="type-heading">I’m based in Legazpi City, Philippines. I’ve been freelancing for over two years, designing digital experiences and using AI to turn rough ideas into visuals and working prototypes.</p>
    <div class="actions">
      <a href="#work" onclick={() => panel.close()}>View work</a>
      <button type="button" onclick={() => show('Contact')}>Get in touch</button>
      <button type="button" onclick={toggleTheme}>{dark ? 'Light' : 'Dark'} mode</button>
      <SoundControls />
    </div>
  </section>
</dialog>
<TypingPlayground bind:this={playground} />

<style>
  .bar, .actions, .clock {
    font: 500 var(--type-small)/var(--line-ui) var(--font-body);
    letter-spacing: -.01em;
  }
  .bar {
    position: sticky;
    top: 0;
    z-index: 2;
    display: flex;
    justify-content: space-between;
    align-items: center;
    height: var(--nav-height);
    margin-inline: calc(-1 * var(--gutter));
    padding-inline: var(--gutter);
    background: var(--page-bg);
  }
  header nav {
    display: flex;
    align-items: center;
    justify-content: space-between;
    width: max(410px, calc(50% - 5px));
  }
  .clock { font-variant-numeric: tabular-nums; white-space: nowrap; }
  a, button {
    display: inline-flex;
    align-items: center;
    min-height: 44px;
    padding: 0;
    color: inherit;
    text-decoration: none;
    letter-spacing: inherit;
    border: none;
    background: none;
    cursor: pointer;
    transition: opacity 160ms;
  }
  @media (hover: hover) {
    a:hover, button:hover { opacity: .55; }
  }
  .menu, .close { width: 44px; justify-content: center; margin-right: -8px; }
  .menu { display: none; }
  svg { width: 24px; stroke: currentColor; fill: none; }
  h1 {
    max-width: 17.5em;
    margin: 0;
    padding-block: 80px 63px;
    letter-spacing: -.025em;
    text-wrap: pretty;
  }
  dialog {
    --page-bg: #000;
    position: fixed;
    inset: 0;
    width: 100%;
    height: 100dvh;
    max-width: none;
    max-height: none;
    box-sizing: border-box;
    border: none;
    margin: 0;
    padding: 0 var(--gutter) 36px;
    background: var(--page-bg);
    color: white;
    color-scheme: dark;
    overscroll-behavior: contain;
  }
  dialog::backdrop { background: #000; }
  dialog nav {
    display: flex;
    flex-direction: column;
    align-items: flex-start;
    font: 500 var(--type-title)/var(--line-heading) var(--font-heading);
    letter-spacing: var(--heading-letter-spacing);
  }
  dialog nav, section, .contact { padding-top: clamp(32px, 9vh, 100px); }
  dialog .clock { margin-top: 48px; }
  .contact { max-width: 540px; margin: auto; }
  section { max-width: 32em; }
  section img { display: block; object-fit: cover; }
  .actions { display: flex; flex-wrap: wrap; gap: 0 24px; align-items: center; }
  @media (max-width: 760px) {
    header nav { display: none; }
    .menu { display: inline-flex; }
    h1 { padding-block: 54px 60px; }
  }
  @media (prefers-reduced-motion: no-preference) {
    dialog[open] { animation: reveal 200ms ease-out; }
    @keyframes reveal { from { opacity: 0; transform: translateY(6px); } }
  }
  @media (prefers-reduced-motion: reduce) {
    a, button { transition: none; }
  }
</style>
