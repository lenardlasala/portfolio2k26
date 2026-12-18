<section class="work" id="work" aria-labelledby="product-design-title" tabindex="-1">
  <div class="work-inner">
    <h2 id="product-design-title">Product Design</h2>
    <div class="project-grid"></div>
  </div>
</section>

<style>
  .work { padding: 72px 0 96px; background: var(--opening-bg); color: var(--ink); font-family: var(--font-body); scroll-margin-top: 72px; }
  .work:focus { outline: none; }
  .work-inner { width: min(80%, 1440px); margin-inline: auto; }
  h2 { margin: 0 0 24px; color: var(--muted); font: 500 var(--type-title)/var(--line-heading) var(--font-heading); letter-spacing: var(--heading-letter-spacing); }
  .project-grid { display: grid; grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 24px; min-height: 40svh; }
  @media (max-width: 760px) { .work { padding: 48px 0 64px; } .work-inner { width: calc(100% - 48px); } .project-grid { grid-template-columns: 1fr; gap: 20px; } }
</style>
