<script>
  import { onMount } from 'svelte';
  import Lenis from 'lenis';
  import 'lenis/dist/lenis.css';
  import ProfileOpening from '../lib/components/ui/ProfileOpening.svelte';
  import WorkIndex from '../lib/WorkIndex.svelte';

  onMount(() => {
    /** @type {Lenis | undefined} */
    let smoothScroll;
    const reducedMotion = window.matchMedia('(prefers-reduced-motion: reduce)');
    function configureScroll() {
      smoothScroll?.destroy();
      smoothScroll = reducedMotion.matches ? undefined : new Lenis({
        autoRaf: true,
        lerp: .1,
        smoothWheel: true,
        anchors: { offset: -56, duration: .95 },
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

<svelte:head>
  <title>Lenard Lasala | Portfolio</title>
  <meta name="description" content="Lenard Lasala is a designer and AI specialist working across brand, web, and visual culture" />
</svelte:head>

<main>
  <ProfileOpening />
  <WorkIndex />
</main>