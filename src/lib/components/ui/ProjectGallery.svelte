<script lang="ts">
  import { MediaQuery } from 'svelte/reactivity';
  import GridControls from './GridControls.svelte';

  type Image = { src: string; alt: string };
  type Project = {
    name: string;
    category: string;
    description: string;
    label: string;
    logo: Image & { padded?: boolean };
    images: Image[];
  };

  let { project, first }: { project: Project; first: boolean } = $props();
  const mobile = new MediaQuery('(max-width: 760px)');
  const id = $props.id();
  let article: HTMLElement;
  let expanded = $state(false);
  const options = $derived(mobile.current ? [1, 2] : [2, 3, 4].filter(n => n <= project.images.length + 1));
  let columns = $derived(options[0]);
  const grouped = $derived(columns === options[0]);

  function setColumns(count: number) {
    columns = count;
    if (article.getBoundingClientRect().top < 0) article.scrollIntoView({ behavior: 'instant' });
  }
</script>

<article bind:this={article} aria-labelledby={`${id}-title`}>
  <header data-grid-motion>
    <div class="toolbar" data-reveal={first ? 2 : 0}>
      <h2 class="type-label" id={`${id}-title`}>{project.name}<span>, {project.category}</span></h2>
      <button class="plus" type="button" aria-expanded={expanded} aria-controls={`${id}-description`}
        aria-label={`${expanded ? 'Hide' : 'Show'} ${project.label}`} onclick={() => expanded = !expanded}>
        <svg viewBox="0 0 16 16" aria-hidden="true"><path d="M.5 8h15M8 .5v15" stroke="currentColor" /></svg>
      </button>
      <GridControls label={project.name} {options} {columns} onchange={setColumns} />
    </div>
    <div class="details" class:expanded aria-hidden={!expanded} id={`${id}-description`}>
      <div><p class="type-label">{project.description}</p></div>
    </div>
  </header>
  <div class="gallery" class:grouped style:--columns={columns}>
    <figure data-reveal={first ? 3 : 1}>
      <div class="cover" data-grid-motion>
        <img class:padded={project.logo.padded} src={project.logo.src} alt={project.logo.alt} loading={first ? 'eager' : 'lazy'} />
      </div>
    </figure>
    <div class="art" class:pair={project.images.length === 2}>
      <div class="strip">
        {#each project.images as image, index (image.src)}
          <figure data-reveal={index + 2}>
            <img data-grid-motion src={image.src} alt={image.alt} loading={first ? 'eager' : 'lazy'} decoding="async" />
          </figure>
        {/each}
      </div>
    </div>
  </div>
</article>

<style>
  article { min-width: 0; scroll-margin-top: var(--header-height); }
  header {
    position: sticky;
    top: var(--header-height);
    z-index: 1;
    background: var(--page-bg);
  }
  .toolbar { display: flex; align-items: center; }
  h2 { margin: 0; }
  h2 span { color: var(--muted); }
  .plus {
    display: grid;
    place-items: center;
    flex: none;
    width: 44px;
    height: 44px;
    margin-right: auto;
    padding: 0;
    border: none;
    background: transparent;
    color: inherit;
    cursor: pointer;
  }
  .plus svg { width: 16px; transition: transform var(--motion); }
  .plus[aria-expanded="true"] svg { transform: rotate(45deg); }
  .details {
    display: grid;
    grid-template-rows: 0fr;
    opacity: 0;
    transition: grid-template-rows var(--motion), opacity var(--motion);
  }
  .details.expanded { grid-template-rows: 1fr; opacity: 1; }
  .details > div { overflow: hidden; }
  p { margin: 0; padding-bottom: 18px; }
  .gallery {
    display: grid;
    grid-template-columns: repeat(var(--columns), minmax(0, 1fr));
    gap: 20px var(--grid-gap);
  }
  figure { margin: 0; }
  .art, .strip { display: contents; }
  .grouped .art { display: block; }
  .cover, .grouped .strip {
    display: flex;
    justify-content: center;
    align-items: center;
    gap: 2px;
    aspect-ratio: 1;
  }
  .grouped .cover, .grouped .strip { aspect-ratio: 16 / 9; }
  .cover { background: #f2f2f2; isolation: isolate; overflow: hidden; }
  .cover img { width: 48%; mix-blend-mode: multiply; }
  .cover img.padded { width: 72%; transform: translateX(-2.8%); filter: brightness(1.15); }
  .art img { display: block; width: 100%; aspect-ratio: 1; object-fit: contain; }
  .grouped .art figure { width: 26%; }
  .grouped .pair figure { width: 48%; }
  @media (max-width: 760px) {
    .grouped { grid-template-columns: minmax(0, 1fr); }
    .plus svg { width: 21px; }
  }
</style>
