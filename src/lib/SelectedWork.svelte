<script>
  import { asset } from '$app/paths';
  let expanded = $state(false);
  let sulongExpanded = $state(false);
</script>

<section class="work" id="work" aria-labelledby="bora-title" tabindex="-1">
  <div class="project-grid">
    <article class="project-card">
      <div class="project-meta">
        <h2 id="bora-title">Bora</h2><span class="project-detail">, Ad design, 2026</span>
        <button class="project-plus" type="button" aria-expanded={expanded} aria-controls="bora-description" aria-label={expanded ? 'Hide Bora campaign' : 'Show Bora campaign'} onclick={() => expanded = !expanded}></button>
      </div>
      <div class={['cover-stage', { expanded }]}>
        <p id="bora-description" class="project-description" aria-hidden={!expanded}>Meta Ad Campaign</p>
        <div class="logo-cover">
          <div class="logo-position">
            <img src={asset('assets/bora-logo-cover-hd.png')} alt="Bora wordmark on a pale gray background" width="1672" height="941" />
          </div>
        </div>
      </div>
    </article>
    <div class="campaign-preview" role="group" aria-label="Bora campaign images">
      <img src={asset('assets/bora-campaign-formula-square.png')} alt="Bora all-in-one cayenne pepper campaign creative" width="1254" height="1254" decoding="async" />
      <img src={asset('assets/bora-campaign-last-chance.png')} alt="Bora last chance offer with two cayenne pepper pouches" width="1254" height="1254" decoding="async" />
      <img src={asset('assets/bora-campaign-basket.png')} alt="Bora cayenne pepper pouches above a red shopping basket" width="1254" height="1254" decoding="async" />
    </div>
    <article class="project-card sulong-card" aria-labelledby="sulong-title">
      <div class="project-meta">
        <h2 id="sulong-title">Sulong</h2><span class="project-detail">, App design</span>
        <button class="project-plus" type="button" aria-expanded={sulongExpanded} aria-controls="sulong-description" aria-label={sulongExpanded ? 'Hide Sulong details' : 'Show Sulong details'} onclick={() => sulongExpanded = !sulongExpanded}></button>
      </div>
      <div class={['cover-stage', { expanded: sulongExpanded }]}>
        <p id="sulong-description" class="project-description" aria-hidden={!sulongExpanded}>App icon and mobile mockup</p>
        <div class="logo-cover">
          <div class="logo-position">
            <img src={asset('assets/sulong-wordmark.png')} alt="Sulong wordmark" width="430" height="187" loading="lazy" decoding="async" />
          </div>
        </div>
      </div>
    </article>
    <div class="campaign-preview sulong-preview" role="group" aria-label="Sulong project images">
      <img src={asset('assets/sulong-phone-mockup-v2.png')} alt="Sulong's gold running figure app icon on an angled iPhone home screen" width="546" height="546" loading="lazy" decoding="async" />
      <img src={asset('assets/sulong-runner.png')} alt="Gold Sulong logo over a blurred runner in grayscale" width="1080" height="1080" loading="lazy" decoding="async" />
    </div>
  </div>
</section>

<style>
  .work {
    --campaign-duration: 560ms;
    --campaign-ease: cubic-bezier(.45, 0, .2, 1);
    padding-block: 17px 96px;
    padding-inline: max(var(--portfolio-gutter), env(safe-area-inset-left))
      max(var(--portfolio-gutter), env(safe-area-inset-right));
    background: var(--opening-bg);
    color: var(--ink);
    scroll-margin-top: 72px;
  }

  .work:focus { outline: none; }

  .project-meta {
    display: flex;
    align-items: center;
    min-height: 27px;
    margin-bottom: 20px;
    white-space: nowrap;
    font: 500 var(--type-nav)/1.2 var(--font-intro);
    letter-spacing: var(--nav-link-letter-spacing);
    color: var(--intro-ink);
    -webkit-font-smoothing: antialiased;
  }

  h2 { margin: 0; font: inherit; }
  .project-detail { color: var(--subtle); }

  .project-plus {
    position: relative;
    display: inline-block;
    flex: none;
    width: 24px;
    height: 24px;
    margin-left: 20px;
    padding: 0;
    border: 0;
    background: none;
    color: inherit;
    cursor: pointer;
  }

  .project-plus::before { pointer-events: none; }
  .project-plus:focus-visible { outline: 1px solid currentColor; outline-offset: 5px; }
  .project-plus::after { transition: transform 420ms var(--campaign-ease); }
  .project-plus[aria-expanded='true']::after { transform: translate(-50%, -50%) rotate(0deg); }

  .project-plus::before, .project-plus::after {
    content: '';
    position: absolute;
    top: 50%;
    left: 50%;
    width: 24px;
    height: 1px;
    background: currentColor;
    transform: translate(-50%, -50%);
  }

  .project-plus::after { transform: translate(-50%, -50%) rotate(90deg); }

  .cover-stage { position: relative; aspect-ratio: 16 / 9; }

  .project-description {
    position: absolute;
    inset: 0 0 auto;
    margin: 0;
    font: 500 var(--type-nav)/1.3 var(--font-intro);
    letter-spacing: var(--nav-link-letter-spacing);
    color: var(--intro-ink);
    -webkit-font-smoothing: antialiased;
    opacity: 0;
    visibility: hidden;
    transform: translateY(-4px);
    transition: opacity 300ms ease, transform var(--campaign-duration) var(--campaign-ease), visibility 0s 300ms;
  }

  .cover-stage.expanded .project-description {
    opacity: 1;
    visibility: visible;
    transform: none;
    transition-delay: 100ms, 40ms, 0ms;
  }

  .logo-cover {
    position: absolute;
    inset: 0;
    overflow: hidden;
    background: #f2f2f2;
    isolation: isolate;
    clip-path: inset(0);
    transition: clip-path var(--campaign-duration) var(--campaign-ease);
  }

  .cover-stage.expanded .logo-cover { clip-path: inset(60px 0 0); }

  .logo-position {
    position: absolute;
    inset-inline: 0;
    bottom: 0;
    aspect-ratio: 16 / 9;
    display: grid;
    place-items: center;
  }

  .logo-cover img {
    display: block;
    width: 72%;
    height: auto;
    transform: translateX(-2.8%);
    filter: brightness(1.15);
    mix-blend-mode: multiply;
    opacity: .72;
  }

  .project-grid {
    display: grid;
    grid-template-columns: repeat(2, minmax(0, 1fr));
    gap: 64px 10px;
  }

  .sulong-card .logo-cover img {
    width: 48%;
    transform: none;
    filter: none;
    opacity: 1;
  }

  .campaign-preview {
    align-self: end;
    aspect-ratio: 16 / 9;
    display: flex;
    justify-content: center;
    align-items: center;
    gap: 2px;
    min-width: 0;
  }

  .campaign-preview img {
    display: block;
    width: 26%;
    height: auto;
    aspect-ratio: 1;
    object-fit: contain;
    border-radius: 2px;
  }

  .sulong-preview img { width: 48%; }

  @media (max-width: 760px) {
    .work { padding-block-end: 64px; }
    .project-grid { grid-template-columns: 1fr; gap: 20px; }
    .sulong-card { margin-top: 28px; }
    .project-plus { width: 44px; height: 44px; margin-block: -8.5px; margin-left: 10px; }
  }

  @media (prefers-reduced-motion: reduce) {
    .project-plus::after, .project-description, .logo-cover { transition: none; }
  }
</style>
