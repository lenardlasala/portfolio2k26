<script>
  import { asset } from '$app/paths';
</script>

<svelte:head>
  <title>About | Lenard Lasala</title>
  <meta name="description" content="About Lenard Lasala, a self-taught designer and Information Technology student based in the Philippines." />
</svelte:head>

<main id="information" class="text-entrance">
  <img src={asset('assets/lenard.png')} alt="Lenard Lasala" width="1254" height="1254" />
  <section class="bio">
    <h1>About</h1>
    <div>
      <p>Lenard Lasala is a self-taught designer and Information Technology student based in the Philippines, specializing in AI-powered ad creatives, graphic design, and digital experiences.</p>
      <p>His approach goes beyond aesthetics. He studies high-performing creatives, analyzes what makes them effective, and translates those insights into original, performance-driven designs that help brands stand out and convert.</p>
    </div>
  </section>

  <div class="details">
    <section>
      <h2>Education</h2>
      <span>Bicol University</span>
      <span>Bachelor of Science in Information Technology</span>
    </section>
    <section>
      <h2>Services</h2>
      <ul>
        <li>AI-powered ad creatives</li>
        <li>Graphic Design</li>
        <li>Meta Ads</li>
        <li>Digital experiences</li>
      </ul>
    </section>
  </div>

  <section aria-label="Experience">
    <ul class="details">
      <li><time>2026</time>Bora&trade;</li>
      <li><time>2026</time>Serenova Health</li>
      <li><time>2025</time>Sulong</li>
    </ul>
  </section>
</main>

<style>
  main {
    display: grid;
    grid-template-columns: 44.75% 1fr;
    row-gap: 64px;
    padding: 0 var(--edge) 80px;
    font: 400 13px/1.4 var(--font-body);
    letter-spacing: -.015em;
  }

  img {
    width: min(56%, 400px);
    height: auto;
    border-radius: 4px;
  }

  .bio {
    display: flex;
    flex-direction: column;
    justify-content: space-between;
    gap: 32px;
    max-width: 520px;
  }

  h1, h2, time {
    display: block;
    margin: 0;
    font: inherit;
    letter-spacing: inherit;
    color: #767676;
  }

  p {
    margin: 0;
    font: 400 14px/1.42 var(--font-body);
  }

  .details section > span { display: block; }
  p + p { margin-top: 8px; }
  ul { padding: 0; margin: 0; list-style: none; }
  .details { display: grid; align-content: start; gap: 24px; }

  @media (max-width: 760px) {
    main {
      grid-template-columns: 1fr 1fr;
      gap: 36px 16px;
      padding-bottom: 48px;
    }
    img { grid-column: 1 / -1; width: min(64%, 280px); }
    .bio { grid-column: 1 / -1; gap: 12px; }
  }
</style>
