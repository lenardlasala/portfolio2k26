<script>
  import { onMount } from 'svelte';
  import Lenis from 'lenis';
  import 'lenis/dist/lenis.css';
  import Cover from '../lib/Cover.svelte';
  import SelectedWork from '../lib/SelectedWork.svelte';
  import ClosingSection from '../lib/ClosingSection.svelte';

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
        anchors: { duration: .65 },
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
  <meta name="description" content="Lenard Lasala — Product Designer and AI Specialist creating digital experiences, AI-assisted visuals, and prototypes." />
</svelte:head>

<main id="home">
  <Cover />
  <SelectedWork />
</main>
<ClosingSection />

<style>
  main {
    --gutter: 15px;
    --nav-height: 50px;
    position: relative;
    z-index: 1;
    padding-inline: var(--gutter);
    background: var(--page-bg);
  }
  @media (max-width: 760px) {
    main { --nav-height: 60px; }
  }
</style>
