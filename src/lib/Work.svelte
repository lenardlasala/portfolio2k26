<script lang="ts">
  import { MediaQuery } from 'svelte/reactivity';

  type Artwork = { src: string; alt: string; style?: string; video?: string };
  type Project = {
    name: string;
    code: string;
    category: string;
    details: string;
    images: Artwork[];
    posters?: boolean;
  };

  let { project, first }: { project: Project; first: boolean } = $props();
  const mobile = new MediaQuery('(max-width: 760px)');
  let desktopColumns = $state(2);
  let mobileColumns = $state(1);
  const columns = $derived(mobile.current ? mobileColumns : desktopColumns);
  let expanded = $state(false);
  let viewer: HTMLDialogElement;
  let selected = $state<Artwork>();
  let article: HTMLElement;

  function changeColumns(count: number) {
    if (mobile.current) mobileColumns = count;
    else desktopColumns = count;
    if (article.getBoundingClientRect().top < 0) article.scrollIntoView({ behavior: 'instant' });
  }
</script>

<article bind:this={article} aria-labelledby={`${project.code}-title`}>
  <header>
    <div class="toolbar">
      <h2 id={`${project.code}-title`}>
        <button type="button" aria-expanded={expanded} aria-controls={`${project.code}-details`}
          onclick={() => expanded = !expanded}>
          <span>{project.name}<span class="category">, {project.category}</span></span>
          <svg class="plus" viewBox="0 0 16 16" aria-hidden="true"><path d="M.5 8h15M8 .5v15" stroke="currentColor" /></svg>
        </button>
      </h2>
      {#if project.images.length > 1}
        <div class="layouts" role="group" aria-label={`${project.name} grid layout`}>
          {#each (mobile.current ? [1, 2] : [2, 3, 4]) as count (count)}
            {@const size = mobile.current ? count : count - 1}
            {@const across = count === 2 && !mobile.current ? 2 : size}
            <button type="button" aria-label={`${count} ${count === 1 ? 'column' : 'columns'}`}
              aria-pressed={count === columns} onclick={() => changeColumns(count)}>
              <svg viewBox="0 0 18 18" aria-hidden="true" fill="currentColor">
                {#each Array(size * across) as _, i}
                  <rect x={i % across * 18 / across} y={Math.floor(i / across) * 18 / size}
                    width={18 / across - 1} height={18 / size - 1} />
                {/each}
              </svg>
            </button>
          {/each}
        </div>
      {/if}
    </div>
    <p id={`${project.code}-details`} hidden={!expanded}>{project.details}</p>
  </header>
  <div class="gallery" class:posters={project.posters} style:--desktop={desktopColumns} style:--mobile={mobileColumns}>
    {#each project.images as image, index (image.src)}
      <figure>
        {#if image.video}
          <video controls muted playsinline loop preload="none" poster={image.src} src={image.video} aria-label={image.alt}></video>
        {:else}
          <button class="art" type="button" aria-haspopup="dialog" aria-label={`Enlarge ${image.alt}`}
            onclick={() => { selected = image; viewer.showModal(); }}>
            <img src={image.src} alt={image.alt} class={image.style}
              loading={first && index < 2 ? 'eager' : 'lazy'} decoding="async" />
          </button>
        {/if}
        <figcaption>{project.code}_{String(index + 1).padStart(2, '0')}</figcaption>
      </figure>
    {/each}
  </div>
</article>

<dialog bind:this={viewer} aria-label={selected?.alt} data-lenis-prevent>
  <button type="button" aria-label="Close image" onclick={() => viewer.close()}>
    {#if selected}<img src={selected.src} alt={selected.alt} />{/if}
    <svg viewBox="0 0 24 24" aria-hidden="true"><path d="M4 4l16 16M20 4 4 20" stroke="currentColor" /></svg>
  </button>
</dialog>

<style>
  article { min-width: 0; scroll-margin-top: var(--nav-height); }
  header {
    position: sticky;
    top: var(--nav-height);
    z-index: 1;
    background: var(--page-bg);
  }
  .toolbar, h2 button, .layouts { display: flex; align-items: center; }
  .toolbar { justify-content: space-between; gap: 6px; }
  h2, p, figcaption {
    margin: 0;
    font: 500 var(--type-small)/var(--line-ui) var(--font-body);
    letter-spacing: -.01em;
  }
  p { max-width: 52em; padding-bottom: 16px; font-weight: 400; }
  button {
    border: none;
    padding: 0;
    background: none;
    color: inherit;
    cursor: pointer;
    letter-spacing: inherit;
    text-align: left;
  }
  h2 button { gap: 15px; min-height: 44px; padding-block: 5px; text-wrap: pretty; }
  .category { color: color-mix(in srgb, var(--muted) 94%, var(--ink)); }
  .plus { width: 16px; flex-shrink: 0; }
  [aria-expanded="true"] .plus { transform: rotate(45deg); }
  .layouts { margin-right: -5px; }
  .layouts button { display: grid; place-items: center; width: 26px; height: 44px; color: var(--subtle); }
  .layouts button[aria-pressed="true"], .layouts button:hover { color: var(--ink); }
  .layouts svg { width: 17px; }
  .gallery {
    display: grid;
    grid-template-columns: repeat(var(--desktop), minmax(0, 1fr));
    gap: 15px 10px;
  }
  figure { margin: 0; }
  figcaption { padding-top: 4px; font-family: 'Roboto Mono', monospace; font-weight: 400; }
  .art, video {
    display: block;
    width: 100%;
    aspect-ratio: 16 / 9;
    background: var(--surface);
    scroll-margin-top: calc(var(--nav-height) + 52px);
  }
  .art { cursor: zoom-in; overflow: hidden; }
  .art img { display: block; width: 100%; height: 100%; object-fit: cover; }
  .art .logo, .art .inset, .posters img { object-fit: contain; }
  .art .logo { transform: scale(.7); }
  .art:has(.logo) { background: #eef2ec; }
  .art:has(.inset) { background: #c3c2ae; }
  .posters .art { aspect-ratio: 1; }
  dialog {
    position: fixed;
    inset: 0;
    width: 100%;
    height: 100dvh;
    max-width: none;
    max-height: none;
    margin: 0;
    padding: 0;
    border: 0;
    background: var(--page-bg);
    color: var(--ink);
  }
  dialog button { width: 100%; height: 100%; padding: 48px var(--gutter); cursor: zoom-out; }
  dialog img { display: block; width: 100%; height: 100%; object-fit: contain; }
  dialog svg { position: absolute; top: 12px; right: var(--gutter); width: 24px; }
  @media (max-width: 760px) {
    .gallery { grid-template-columns: repeat(var(--mobile), minmax(0, 1fr)); }
    h2 button { gap: 8px; }
    .layouts { margin-right: -9px; }
    .layouts button { width: 34px; }
    .layouts svg { width: 21px; }
  }
  @media (prefers-reduced-motion: no-preference) {
    .plus { transition: transform 220ms; }
    .layouts button { transition: color 160ms; }
    p:not([hidden]), dialog[open] { animation: fade 200ms ease-out; }
    @keyframes fade { from { opacity: 0; } }
  }
</style>
