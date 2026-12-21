<script>
  import { asset } from '$app/paths';
  import PlaygroundButton from '../../lib/components/ui/PlaygroundButton.svelte';

  const experiments = [
    { title: 'Liquid type', year: 2026 },
    { title: 'Chrome study', year: 2026 },
    { title: 'Motion poster', year: 2025 },
    { title: 'Gen portraits', year: 2025 }
  ];
</script>

<svelte:head>
  <title>Playground — Leio Lasala</title>
  <meta name="description" content="Experiments, sketches, and AI explorations in progress by Leio Lasala." />
  <link rel="stylesheet" href={asset('assets/project-fonts.css')} />
</svelte:head>

<main class="playground">
  <div class="text-entrance">
    <h1>Playground — experiments, sketches, and AI explorations in progress.</h1>
    <div class="experiments">
      {#each experiments as { title, year } (title)}
        <figure>
          <div class="placeholder" aria-hidden="true">Image placeholder</div>
          <figcaption>{title}<span>, {year}</span></figcaption>
        </figure>
      {/each}
    </div>
  </div>
  <div class="play"><PlaygroundButton /></div>
</main>

<style>
  .playground {
    padding: 140px max(21px, env(safe-area-inset-right)) 80px max(21px, env(safe-area-inset-left));
    font-family: var(--font-information);
    background: var(--opening-bg);
  }

  h1 {
    max-inline-size: 720px;
    margin: 0;
    font: 500 var(--type-information-bio)/1.25 var(--font-information);
    letter-spacing: normal;
  }

  .experiments {
    display: grid;
    grid-template-columns: repeat(4, minmax(0, 1fr));
    gap: 28px 4px;
    margin-block-start: 115px;
  }

  figure { margin: 0; }

  .placeholder {
    display: grid;
    place-items: center;
    aspect-ratio: 1;
    background: var(--surface);
    color: var(--muted);
    font-size: var(--type-small);
    text-align: center;
  }

  figcaption {
    margin-block-start: 14px;
    font: 400 var(--type-information-detail)/1.21 var(--font-information);
  }

  figcaption span { color: var(--muted); }
  .play { margin-block-start: 56px; }

  @media (max-width: 760px) {
    .playground { padding: 64px max(16px, env(safe-area-inset-right)) 64px max(16px, env(safe-area-inset-left)); }
    .experiments { grid-template-columns: repeat(2, minmax(0, 1fr)); margin-block-start: 56px; }
  }
</style>
