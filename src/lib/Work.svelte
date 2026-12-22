<script>
  import { asset } from '$app/paths';
  /** @param {HTMLVideoElement} node */
  function loopPreview(node) {
    const motion = window.matchMedia('(prefers-reduced-motion: reduce)');
    let inView = false;
    node.muted = true;
    function syncPlayback() {
      if (!inView || document.hidden || motion.matches) node.pause();
      else node.play().catch(() => {});
    }
    const observer = new IntersectionObserver(([entry]) => {
      inView = entry.isIntersecting;
      syncPlayback();
    }, { threshold: .1 });
    observer.observe(node);
    motion.addEventListener('change', syncPlayback);
    document.addEventListener('visibilitychange', syncPlayback);
    return { destroy() { observer.disconnect(); motion.removeEventListener('change', syncPlayback); document.removeEventListener('visibilitychange', syncPlayback); node.pause(); } };
  }
  const projects = [
    { title: 'Bora', category: 'AI ad creative', image: asset('assets/bora-last-chance.png'), width: 1254, height: 1254, alt: 'Red Bora last-chance promotional creative featuring two cayenne pepper pouches.' },
    { title: 'Bora', category: 'AI ad creative', image: asset('assets/bora-flash-sale.png'), width: 1122, height: 1402, alt: 'Bora cayenne pepper flash-sale creative with red product packaging and oversized 24 Hours lettering.' },
    { title: 'Bora', category: 'AI ad creative', image: asset('assets/bora-product-spotlight.png'), width: 1122, height: 1402, alt: 'Bora cayenne pepper product spotlight with white typography on a deep red background.' },
    { title: 'Bora', category: 'AI ad creative', image: asset('assets/bora-product-hands.png'), width: 306, height: 356, alt: 'Bora cayenne pepper pouch held in two hands.' },
    { title: 'Serenova Health', category: 'Brand identity', image: asset('assets/serenova-health-card.png'), document: asset('assets/serenova-health.pdf'), width: 879, height: 577, alt: 'Serenova Health business card mockup, held against a dark green corduroy shirt.' },
    { title: 'Serenova Health', category: 'Brand signage', image: asset('assets/serenova-health-sign.png'), width: 783, height: 677, alt: 'Serenova Health monogram displayed on a dark green exterior sign.' },
    { title: 'Serenova Health', category: 'Business cards', image: asset('assets/serenova-health-business-cards-sage.png'), width: 1291, height: 1218, alt: 'Two Serenova Health business card mockups on a lightly textured sage-stone background.' },
    { title: 'Blak Deals', category: 'Brand animation', video: asset('assets/blak-deals-loop.mp4'), poster: asset('assets/blak-deals-poster.png'), width: 1280, height: 720 },
    { title: 'Marvin Rosas', category: 'Sports poster', image: asset('assets/marvin-rosas.png'), width: 1080, height: 1350, alt: 'Red football poster featuring Marvin Rosas of San Juan Football Club, wearing number 10.' },
    { title: 'Alpha Fly', category: 'Ad design', image: asset('assets/alpha-fly.jpg'), width: 1080, height: 1350, alt: 'Nike Alpha Fly 3 promotional graphic featuring a running shoe on a gray background.' },
    { title: 'Adizero Evo SL', category: 'Ad design', image: asset('assets/adizero-evo-sl.jpg'), width: 1080, height: 1350, alt: 'Adidas Adizero Evo SL promotional graphic featuring a black running shoe.' },
    { title: 'Sports Motion', category: 'Sports poster', image: asset('assets/sports-motion.png'), width: 736, height: 932, alt: 'Black-and-white sports image of a player moving through blurred figures.' }
  ].map(project => ({ ...project, tags: project.category === 'Brand identity' ? ['Logo', 'Brand identity'] : project.category === 'Brand signage' ? ['Brand identity', 'Signage'] : project.category === 'Business cards' ? ['Brand identity', 'Business cards'] : project.category === 'Brand animation' ? ['Motion design', 'Branding'] : project.category === 'Sports poster' ? ['Graphic design', 'Sports'] : ['Ad design'] }));
  const serenovaProjects = projects.filter(project => project.title === 'Serenova Health');
  const boraProjects = projects.filter(project => project.title === 'Bora');
  const sportsProjects = projects.filter(project => ['Marvin Rosas', 'Alpha Fly', 'Adizero Evo SL', 'Sports Motion'].includes(project.title));
  const otherProjects = projects.filter(project => project.title !== 'Serenova Health' && project.title !== 'Bora' && !sportsProjects.includes(project));
  /** @param {HTMLElement} node */
  function masonryItem(node) {
    function measure() {
      node.style.gridRowEnd = `span ${Math.ceil(node.getBoundingClientRect().height + 8)}`;
    }
    measure();
    const observer = new ResizeObserver(measure);
    observer.observe(node);
    return { destroy() { observer.disconnect(); } };
  }
</script>


<section class="work" id="work" aria-labelledby="work-title">
  <h2 id="work-title" class="visually-hidden">Work</h2>
  <div class="serenova-row">
    {#each serenovaProjects as project (project.image)}
      <article class="project serenova-project">
        <div class="artwork"><img src={project.image} alt={project.alt} width={project.width} height={project.height} loading="lazy" decoding="async" /></div>
        <div class="caption"><h3 title={project.title}>{project.title}</h3><ul class="project-tags" aria-label="Project categories">{#each project.tags as tag (tag)}<li>{tag}</li>{/each}</ul></div>
      </article>
    {/each}
  </div>
  <div class="bora-row">
    {#each boraProjects as project (project.image)}
      <article class="project bora-project">
        <div class="artwork"><img src={project.image} alt={project.alt} width={project.width} height={project.height} loading="lazy" decoding="async" /></div>
        <div class="caption"><h3 title={project.title}>{project.title}</h3><ul class="project-tags" aria-label="Project categories">{#each project.tags as tag (tag)}<li>{tag}</li>{/each}</ul></div>
      </article>
    {/each}
  </div>
  <div class="sports-row">
    {#each sportsProjects as project (project.image)}
      <article class="project">
        <div class="artwork"><img src={project.image} alt={project.alt} width={project.width} height={project.height} loading="lazy" decoding="async" /></div>
        <div class="caption"><h3 title={project.title}>{project.title}</h3><ul class="project-tags" aria-label="Project categories">{#each project.tags as tag (tag)}<li>{tag}</li>{/each}</ul></div>
      </article>
    {/each}
  </div>
  <div class="projects">
    {#each otherProjects as project (project.image || project.video)}
      <article use:masonryItem class={['project', { featured: Boolean(project.document) }]}>
        {#if project.video}
          <video use:loopPreview class="artwork project-video" autoplay muted loop playsinline preload="auto" poster={project.poster} width={project.width} height={project.height} aria-label="Blak Deals brand animation"><source src={project.video} type="video/mp4" /><a href={project.video}>Watch the Blak Deals animation</a></video>
        {:else if project.image}
          <div class="artwork"><img src={project.image} alt={project.alt} width={project.width} height={project.height} loading="lazy" decoding="async" /></div>
        {/if}
        <div class="caption"><h3 title={project.title}>{project.title}</h3><ul class="project-tags" aria-label="Project categories">{#each project.tags as tag (tag)}<li>{tag}</li>{/each}</ul></div>
      </article>
    {/each}
  </div>
</section>

<style>
  .visually-hidden { position: absolute; width: 1px; height: 1px; padding: 0; margin: -1px; overflow: hidden; clip-path: inset(50%); white-space: nowrap; border: 0; }
  .work { box-sizing: border-box; padding: 8px 8px 64px; scroll-margin-top: var(--nav-height, 72px); color: var(--ink); font-family: var(--font-body); }
  h2, h3 { margin: 0; }
  h2 { font: 500 var(--type-section)/var(--line-heading) var(--font-heading); letter-spacing: var(--heading-letter-spacing); text-transform: uppercase; }
  .serenova-row { display: grid; grid-template-columns: 1.32fr 1fr .92fr; gap: 8px; margin-bottom: 8px; }
  .bora-row { display: grid; grid-template-columns: 1fr .8003fr .8003fr .8596fr; gap: 8px; margin-bottom: 8px; }
  .sports-row { display: grid; grid-template-columns: .8fr .8fr .8fr .7896fr; gap: 8px; margin-bottom: 8px; }
  .serenova-project .artwork { height: clamp(220px, 28vw, 440px); }
  .serenova-project .artwork img { height: 100%; object-fit: cover; }
  .bora-project .artwork img { height: auto; }
  .projects { display: grid; grid-template-columns: repeat(4, minmax(0, 1fr)); grid-auto-rows: 1px; grid-auto-flow: dense; align-items: start; column-gap: 8px; }
  .project { position: relative; isolation: isolate; min-width: 0; height: fit-content; margin: 0; overflow: hidden; border-radius: 24px; background: var(--surface); }
  .project::after { content: ''; position: absolute; inset: 0; z-index: 1; pointer-events: none; background: linear-gradient(180deg, rgb(0 0 0 / 12%) 0%, rgb(0 0 0 / 4%) 42%, rgb(0 0 0 / 78%) 100%); box-shadow: inset 0 0 0 1px rgb(255 255 255 / 7%); border-radius: inherit; }
  .featured { grid-column: auto; }
  .artwork { display: block; overflow: hidden; border-radius: inherit; background: var(--surface); }
  .artwork img { display: block; width: 100%; height: auto; }
  .project-video { width: 100%; height: auto; aspect-ratio: 1972 / 1110; }
  .caption { position: absolute; inset: auto 20px 20px; z-index: 2; display: grid; grid-template-columns: minmax(0, 1fr) auto; align-items: end; gap: 12px; margin: 0; color: #f4f4f2; text-shadow: 0 1px 8px rgb(0 0 0 / 25%); pointer-events: none; }
  h3 { min-width: 0; margin: 0; font: 500 var(--type-body)/var(--line-heading) var(--font-heading); letter-spacing: normal; overflow-wrap: anywhere; }
  .project-tags { display: flex; flex-direction: column; align-items: end; gap: 0; margin: 0; padding: 0; max-width: 100%; list-style: none; text-align: right; }
  .project-tags li { color: #b9b9bc; font: 400 var(--type-small)/var(--line-ui) var(--font-body); letter-spacing: normal; }
  @supports (animation-timeline: view()) { .project { animation: enter linear both; animation-timeline: view(); animation-range: entry 0% entry 50%; } }
  @keyframes enter { from { opacity: 0; transform: translateY(40px); } to { opacity: 1; transform: translateY(0); } }
  @media (max-width: 1000px) { .projects { grid-template-columns: repeat(3, minmax(0, 1fr)); } }
  @media (max-width: 760px) { .projects, .serenova-row, .bora-row, .sports-row { grid-template-columns: repeat(2, minmax(0, 1fr)); } .serenova-project:first-child { grid-column: 1 / -1; } .caption { inset: auto 16px 16px; } }
  @media (max-width: 480px) { .projects, .serenova-row, .bora-row, .sports-row { grid-template-columns: 1fr; } .featured, .serenova-project:first-child { grid-column: auto; } .serenova-project .artwork { height: auto; aspect-ratio: 4 / 3; } }
  @media (prefers-reduced-motion: reduce) { .project { animation: none; } }
</style>
