<script>
  import { onMount } from 'svelte';
  import Lenis from 'lenis';
  import 'lenis/dist/lenis.css';
  import Cover from '../lib/Cover.svelte';
  import Moment from '../lib/Moment.svelte';
  import Profile from '../lib/Profile.svelte';
  import Work from '../lib/Work.svelte';
  import ClosingSection from '../lib/ClosingSection.svelte';
  import SoundControls from '../lib/components/ui/SoundControls.svelte';
  let scrollY = $state(0);
  let viewportHeight = $state(0);
  const sceneProgress = $derived(viewportHeight > 0 ? Math.min(1, Math.max(0, scrollY / viewportHeight)) : 0);
  const showFor = $derived(viewportHeight > 0 && scrollY >= viewportHeight * 1.15);
  /** @type {Lenis | undefined} */
  let smoothScroll;
  /** @param {string} hash */
  function navigateScene(hash) {
    const target = document.querySelector(hash);
    if (!(target instanceof HTMLElement)) return;
    if (smoothScroll) smoothScroll.scrollTo(target, {
      offset: 0,
      duration: .65,
      easing: (t) => t * t * t * (t * (t * 6 - 15) + 10)
    });
    else target.scrollIntoView({ behavior: 'instant' });
    if (location.hash !== hash) history.pushState(null, '', hash);
  }

  /** @param {KeyboardEvent} event */
  function preventSpaceScroll(event) {
    if (event.code !== 'Space' && event.key !== ' ') return;
    if (event.target instanceof Element && event.target.closest('input, textarea, select, button, [contenteditable], [role="button"], video, audio')) return;
    event.preventDefault();
  }

  onMount(() => {
    const reducedMotion = window.matchMedia('(prefers-reduced-motion: reduce)');
    function configureScroll() {
      smoothScroll?.destroy();
      smoothScroll = reducedMotion.matches ? undefined : new Lenis({
        autoRaf: true,
        lerp: .14,
        smoothWheel: true,
        anchors: { offset: -56, duration: .65 },
        prevent: (node) => Boolean(node.closest('dialog'))
      });
    }
    configureScroll();
    reducedMotion.addEventListener('change', configureScroll);
    return () => {
      smoothScroll?.destroy();
      reducedMotion.removeEventListener('change', configureScroll);
    };
  });
</script>

<svelte:window bind:scrollY bind:innerHeight={viewportHeight} onkeydowncapture={preventSpaceScroll} />

<svelte:head>
  <title>Lenard Lasala | Portfolio</title>
  <meta name="description" content="Lenard’s portfolio, education, creative skills, and experience in graphic design and AI ad creatives." />
</svelte:head>

<SoundControls />
<main>
  <div class="landing" id="home">
    <div class="moment-anchor" id="moment" aria-hidden="true"></div>
    <div class="scene-stage">
      <Cover progress={sceneProgress} onscene={navigateScene} />
      <Moment revealFor={showFor} />
    </div>
  </div>
  <Work />
  <div class="profile-reveal"><Profile /></div>
</main>
<ClosingSection />

<style>
  .landing { position: relative; background: #000; }
  .moment-anchor { position: absolute; top: 100svh; left: 0; width: 1px; height: 1px; pointer-events: none; }
  .scene-stage { position: relative; z-index: 20; }
  main { --nav-height: 56px; position: relative; z-index: 1; background: var(--page-bg); border-radius: 0 0 32px 32px; }
  .profile-reveal :global(.resume) { min-height: calc(100dvh - var(--nav-height)); scroll-margin-top: var(--nav-height); }
</style>
