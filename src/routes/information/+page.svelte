<script>
  const bio = 'Leio is a self-taught designer and Information Technology student based in the Philippines, specializing in AI-powered ad creatives, graphic design, and digital experiences.';
  const approach = 'His approach goes beyond aesthetics. He studies high-performing creatives, analyzes what makes them effective, and translates those insights into original, performance-driven designs that help brands stand out and convert.';

  const details = [
    { title: 'Experience', items: ['Independent, 2023 — Now', 'Studio Norte, 2021 — 2023', 'Freelance, 2019 — 2021'] },
    { title: 'Clients include', items: ['Bora', 'Kalye Coffee', 'Linear Labs', 'Northwind'] },
    { title: 'Services', items: ['AI-powered ad creatives', 'Graphic design', 'Digital experiences'] },
    { title: 'Recognition', items: ['Awwwards, Honorable Mention', 'CSS Design Awards, 2025'] }
  ];
</script>

<svelte:head>
  <title>Information — Leio Lasala</title>
  <meta name="description" content="About Leio Lasala, a self-taught designer and Information Technology student based in the Philippines." />
</svelte:head>

<div class="information-page">
  <main id="information" class="text-entrance" aria-label="Information about Leio Lasala">
    <section class="bio" aria-label="Biography">
      <p>{bio}</p>
      <p class="approach">{approach}</p>
    </section>
    <div class="details">
      {#each details as detail (detail.title)}
        <section class="detail-column" aria-label={detail.title}>
          <h2><span aria-hidden="true">[</span>{detail.title}<span aria-hidden="true">]</span></h2>
          <ul>
            {#each detail.items as item (item)}<li>{item}</li>{/each}
          </ul>
        </section>
      {/each}
    </div>
  </main>
</div>

<style>
  .information-page {
    --portfolio-gutter: 10px;
    --information-copy-size: clamp(24px, 1.892vw, 36px);
    background: var(--opening-bg);
    color: var(--ink);
    font-family: var(--font-intro);
    -webkit-font-smoothing: antialiased;
  }

  main {
    padding: clamp(52px, calc(7.46vw - 49px), 93px)
      max(var(--portfolio-gutter), env(safe-area-inset-right)) 64px
      max(var(--portfolio-gutter), env(safe-area-inset-left));
  }

  .bio { width: min(1340px, 71%); }
  .bio p {
    margin: 0;
    font: 500 var(--information-copy-size)/1.139 var(--font-intro);
    letter-spacing: var(--intro-letter-spacing);
  }
  .bio .approach { margin-top: clamp(24px, 2.155vw, 41px); }
  .details {
    display: grid;
    grid-template-columns: repeat(4, minmax(0, 1fr));
    padding-top: clamp(70px, 6.096vw, 116px);
  }
  .detail-column { min-width: 0; padding-right: 16px; }
  .detail-column h2 {
    margin: 0 0 clamp(20px, 1.7vw, 32px);
    font: 400 clamp(13px, .841vw, 16px)/1.25 'Roboto Mono', monospace;
    letter-spacing: normal;
    text-transform: uppercase;
  }
  .detail-column li {
    font: 500 clamp(15px, 1.051vw, 20px)/1.4 var(--font-intro);
    letter-spacing: var(--nav-link-letter-spacing);
  }
  ul { list-style: none; margin: 0; padding: 0; }

  @media (min-width: 1101px) {
    main { padding-inline-end: max(2px, env(safe-area-inset-right)); }
    .bio { min-block-size: min(24.067vw, 458px); }
    .bio p:first-child { min-block-size: 4lh; }
  }

  @media (max-width: 1100px) {
    .bio { width: 85%; }
    .details { grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 40px 24px; }
  }

  @media (max-width: 760px) {
    .information-page { --portfolio-gutter: 16px; }
    main { padding-top: 64px; padding-bottom: 64px; }
    .bio { width: 100%; }
    .bio .approach { margin-top: 24px; }
    .details { padding-top: 64px; }
  }

  @media (max-width: 420px) {
    .details { grid-template-columns: 1fr; gap: 32px; }
  }
</style>
