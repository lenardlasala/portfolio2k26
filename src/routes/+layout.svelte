<script>
  import '../app.css';
  import { onNavigate } from '$app/navigation';
  import { asset } from '$app/paths';
  import { page } from '$app/state';
  import Cover from '../lib/Cover.svelte';

  let { children } = $props();
  const darkPage = $derived(page.route.id === '/information' || page.route.id === '/playground');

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
</script>

<svelte:head>
  <meta name="theme-color" content={darkPage ? '#000000' : '#ffffff'} />
  <link rel="preload" href={asset('assets/fonts/switzer-medium.woff2')} as="font" type="font/woff2" crossorigin="anonymous" />
  <link rel="stylesheet" href={asset('assets/profile-fonts.css')} />
</svelte:head>

<div class="site-shell" data-theme={darkPage ? 'dark' : 'light'}>
  <Cover />
  {@render children()}
</div>

<style>
  .site-shell { display: contents; }
</style>
