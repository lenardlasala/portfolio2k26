<script>
  import { onMount } from 'svelte';
  import Lenis from 'lenis';
  import 'lenis/dist/lenis.css';
  import ProfileOpening from '../lib/components/ui/ProfileOpening.svelte';
  import SelectedWork from '../lib/SelectedWork.svelte';
  import ClosingSection from '../lib/ClosingSection.svelte';
  /** @param {KeyboardEvent} event */
  function preventSpaceScroll(event) {
    if (event.code !== 'Space' && event.key !== ' ') return;
    if (event.target instanceof Element && event.target.closest('input, textarea, select, button, [contenteditable], [role="button"], video, audio')) return;
    event.preventDefault();
  }

  onMount(() => {
    /** @type {Lenis | undefined} */
    let smoothScroll;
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

<svelte:window onkeydowncapture={preventSpaceScroll} />

<svelte:head>
  <title>Leio Lasala | Portfolio</title>
  <meta name="description" content="Leio Lasala is a designer and AI specialist working across brand, web, and visual culture" />
</svelte:head>

<main>
  <ProfileOpening />
  <SelectedWork />
</main>
<ClosingSection />

<style>
  main { --portfolio-gutter: 15px; --nav-height: 56px; position: relative; z-index: 1; background: var(--page-bg); border-radius: 0 0 32px 32px; }
</style>
