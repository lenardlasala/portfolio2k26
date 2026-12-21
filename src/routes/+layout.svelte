<script>
  import '../app.css';
  import { asset } from '$app/paths';

  let { children } = $props();
</script>

<svelte:head>
  <link rel="stylesheet" href={asset('assets/profile-fonts.css')} />
</svelte:head>

{@render children()}
