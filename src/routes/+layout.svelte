<script>
  import '../app.css';
  import { onDestroy } from 'svelte';
  import { afterNavigate, onNavigate } from '$app/navigation';
  import { asset } from '$app/paths';
  import Cover from '../lib/Cover.svelte';

  let { children } = $props();

  onNavigate((navigation) => {
    if (navigation.from?.route.id === navigation.to?.route.id ||
        !document.startViewTransition ||
        matchMedia('(prefers-reduced-motion: reduce)').matches) return;

    return new Promise((resumeNavigation) => {
      const transition = document.startViewTransition(async () => {
        resumeNavigation();
        await navigation.complete;
      });
      transition.updateCallbackDone.catch(() => resumeNavigation());
    });
  });

  /** @type {IntersectionObserver | undefined} */
  let observer;
  afterNavigate(({ from, to }) => {
    if (from?.route.id === to?.route.id || !window.IntersectionObserver) return;
    observer?.disconnect();
    observer = new IntersectionObserver((entries, current) => {
      for (const entry of entries) {
        if (!entry.isIntersecting) continue;
        entry.target.removeAttribute('data-pending');
        current.unobserve(entry.target);
      }
    });

    for (const element of document.querySelectorAll('[data-reveal]')) {
      const bounds = element.getBoundingClientRect();
      if (bounds.top < innerHeight && bounds.bottom > 0) continue;
      element.setAttribute('data-pending', '');
      observer.observe(element);
    }
  });
  onDestroy(() => observer?.disconnect());
</script>

<svelte:head>
  <meta name="theme-color" content="#ffffff" />
  <link rel="preload" href={asset('assets/fonts/switzer-medium.woff2')} as="font" type="font/woff2" crossorigin="anonymous" />
  <link rel="stylesheet" href={asset('assets/profile-fonts.css')} />
</svelte:head>

<div class="site-shell" data-theme="light">
  <Cover />
  {@render children()}
</div>

<style>
  .site-shell { display: contents; }
</style>
