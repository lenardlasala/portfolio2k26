<script lang="ts">
  import { asset } from '$app/paths';
  import { onMount, untrack } from 'svelte';
  import { Tween } from 'svelte/motion';
  import { cubicOut } from 'svelte/easing';
  let { progress = 0 }: { progress?: number } = $props();
  let intro: HTMLDivElement;
  let portrait: HTMLImageElement;
  let name = $state<HTMLHeadingElement>();
  let reducedMotion = $state(false);
  const identityProgress = new Tween(0, { duration: 180, easing: cubicOut });
  $effect(() => {
    const returning = progress < untrack(() => identityProgress.target);
    identityProgress.set(progress, { duration: reducedMotion ? 0 : returning ? 120 : 180 });
  });
  type IdentityGeometry = {
    photo: { x: number; y: number; size: number };
    name: { x: number; y: number; size: number };
    target: { x: number; y: number; photoSize: number; nameSize: number };
  };
  let geometry = $state<IdentityGeometry | null>(null);
  const dockProgress = $derived(Math.min(1, identityProgress.current / .4));
  const dock = $derived(reducedMotion ? Number(dockProgress >= 1) : dockProgress * dockProgress * (3 - 2 * dockProgress));
  const photoProgress = $derived(dockProgress);
  const photoDock = $derived(reducedMotion ? dock : 1 - Math.pow(1 - photoProgress, 3));
  const interpolate = (from: number, to: number) => from + (to - from) * dock;
  const interpolatePhoto = (from: number, to: number) => from + (to - from) * photoDock;

  onMount(() => {
    let disposed = false;
    let measureFrame = 0;
    const motion = matchMedia('(prefers-reduced-motion: reduce)');
    const syncMotion = () => { reducedMotion = motion.matches; };
    syncMotion();
    motion.addEventListener('change', syncMotion);
    function measure() {
      if (!name) return;
      // Measure the resting layout so resizing during a scroll preserves the path.
      const previousTransform = intro.style.transform;
      const previousTransition = intro.style.transition;
      intro.style.transition = 'none';
      intro.style.transform = 'none';
      const imageBox = portrait.getBoundingClientRect();
      const nameBox = name.getBoundingClientRect();
      const compact = window.innerWidth <= 760 || (window.innerHeight <= 500 && window.innerWidth <= 1000);
      geometry = {
        photo: { x: imageBox.left, y: imageBox.top + window.scrollY, size: imageBox.width },
        name: { x: nameBox.left, y: nameBox.top + window.scrollY, size: parseFloat(getComputedStyle(name).fontSize) },
        target: { x: compact ? 12 : 24, y: compact ? 12 : 16, photoSize: compact ? 36 : 44,
          nameSize: Math.min(26, parseFloat(getComputedStyle(name).fontSize) * .65) }
      };
      intro.style.transform = previousTransform;
      void intro.offsetWidth;
      intro.style.transition = previousTransition;
    }
    function requestMeasure() {
      cancelAnimationFrame(measureFrame);
      measureFrame = requestAnimationFrame(measure);
    }
    measure();
    document.fonts.ready.then(() => { if (!disposed) requestMeasure(); });
    window.addEventListener('resize', requestMeasure);
    return () => { disposed = true; cancelAnimationFrame(measureFrame); window.removeEventListener('resize', requestMeasure); motion.removeEventListener('change', syncMotion); };
  });
</script>

{#snippet icon(kind: string)}
  <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
    {#if kind === 'layers'}
      <path d="m12 3 9 5-9 5-9-5 9-5Zm-9 9 9 5 9-5M3 16l9 5 9-5" />
    {:else if kind === 'web'}
      <rect x="3" y="4" width="18" height="16" rx="2" /><path d="M3 8h18m-11 4-3 3 3 3m4-6 3 3-3 3M6 6h.01M9 6h.01" />
    {:else if kind === 'rocket'}
      <path d="M14 5c3-3 6-2 6-2s1 3-2 6l-7 7-5-5 8-6Zm-7 6H3l3-5h6m-1 9v6l5-3v-6M5 16c-3 1-3 5-3 5s4 0 5-3" /><circle cx="16" cy="7" r="1.5" />
    {:else if kind === 'pen'}
      <path d="m15 4 5 5M4 20l5-1L21 7l-5-5L4 14l-1 7 7-1M4 20l4-4" />
    {:else}
      <path d="m8 5-6 7 6 7m8-14 6 7-6 7m-3-17-2 20" />
    {/if}
  </svg>
{/snippet}

<div class="profile-opening" class:identity-ready={geometry !== null} style:--copy-exit={Math.min(1, progress / .6)}>
  <div class="intro" bind:this={intro}>
    <div class="identity">
      <img class="portrait" bind:this={portrait} src={asset('assets/lenard.png')} alt="Lenard Lasala" width="128" height="128" fetchpriority="high" />
      <h1 id="intro-title" bind:this={name}>Lenard</h1>
      <p class="location">Legazpi City, Philippines</p>
    </div>
    <div class="description">
      <p>I’m a <span class="highlight">{@render icon('layers')} Product Designer</span> and an <span class="highlight">{@render icon('web')} AI Specialist</span> with 2+ years of freelance experience. I design digital experiences and use AI to turn ideas into visuals and working prototypes.</p>
      <p>Right now I'm building <span class="highlight">{@render icon('rocket')} cool new stuff</span> every day. I love turning <span class="highlight">{@render icon('pen')} rough ideas</span> into things people actually use.</p>
    </div>
  </div>
</div>

{#if geometry}
  <div class="identity-overlay" aria-hidden="true">
    <img class="docked-photo" src={asset('assets/lenard.png')} alt=""
      style:transform={`translate3d(${interpolatePhoto(geometry.photo.x, geometry.target.x)}px, ${interpolatePhoto(geometry.photo.y, geometry.target.y)}px, 0) scale(${interpolatePhoto(geometry.photo.size, geometry.target.photoSize) / geometry.photo.size})`}
      style:width={`${geometry.photo.size}px`}
      style:height={`${geometry.photo.size}px`} />
    <span class="docked-name"
      style:transform={`translate3d(${interpolate(geometry.name.x, geometry.target.x + geometry.target.photoSize + 12)}px, ${interpolate(geometry.name.y, geometry.target.y + (geometry.target.photoSize - geometry.target.nameSize * 1.25) / 2)}px, 0)`}
      style:font-size={`${interpolate(geometry.name.size, geometry.target.nameSize)}px`}
      style:color="var(--ink)">Lenard</span>
  </div>
{/if}

<style>
  .identity-ready .portrait, .identity-ready h1 { opacity: 0; }
  .identity-overlay { position: fixed; inset: 0; z-index: 29; pointer-events: none; }
  .docked-photo { position: absolute; left: 0; top: 0; display: block; object-fit: cover; border-radius: 10px; filter: grayscale(1); transform-origin: top left; will-change: transform; }
  .docked-name { position: absolute; left: 0; top: 0; font-family: var(--font-heading); font-weight: 600; line-height: var(--line-heading); letter-spacing: var(--heading-letter-spacing); white-space: nowrap; will-change: transform; }
  .profile-opening {
    position: absolute;
    inset: 0;
    display: grid;
    align-items: center;
    background: var(--opening-bg);
    color: var(--ink);
    font-family: var(--font-body);
  }
  .intro { box-sizing: border-box; width: min(100%, 1600px); margin: 0 auto; padding: 84px 30px 100px; transform: scale(calc(1 - var(--opening-progress, 0) * .12)); transform-origin: center; transition: transform 160ms ease-out; }
  .identity { transform: translateY(-24px); }
  .portrait { display: block; width: 128px; height: 128px; object-fit: cover; border-radius: 12px; filter: grayscale(1); margin: 0 0 20px; }
  h1 { margin: 0; letter-spacing: var(--heading-letter-spacing); font: 600 var(--type-title)/var(--line-heading) var(--font-heading); }
  .location { margin: 4px 0 0; color: var(--text); font: 400 var(--type-small)/var(--line-ui) var(--font-body); }
  .description { max-width: 1020px; margin-top: clamp(40px, 7svh, 72px); color: var(--text); }
  .description, .location { filter: blur(calc(var(--copy-exit, 0) * 1.5px)); opacity: max(0, calc(1 - var(--copy-exit, 0) * 1.5)); transition: filter 180ms ease-out, opacity 180ms ease-out; }
  .description p { margin: 0 0 24px; font-size: var(--type-body); line-height: var(--text-line-height); }
  .description p:last-child { margin-bottom: 0; }
  .highlight { display: inline-flex; align-items: center; vertical-align: baseline; gap: 7px; padding: 1px 9px; border-radius: 999px; background: var(--surface-alt); color: var(--ink); font-weight: 500; line-height: var(--line-card); white-space: nowrap; }
  .highlight svg { flex: none; width: 1em; height: 1em; }
  @media (max-height: 650px) and (min-width: 700px) {
    .intro { padding-top: 62px; padding-bottom: 62px; }
    .identity { transform: translateY(-12px); }
    .portrait { width: 88px; height: 88px; margin-bottom: 12px; }
    .description { margin-top: 24px; }
    .description p { margin-bottom: 14px; }
  }
  @media (max-width: 760px), (max-height: 500px) and (max-width: 1000px) {
    .profile-opening { position: relative; inset: auto; width: 100%; }
    .intro { padding: 0 24px; }
    .identity { transform: none; }
    .portrait { width: 88px; height: 88px; margin-bottom: 16px; }
    .description { margin-top: 28px; }
    .description p { line-height: var(--line-card); margin-bottom: 20px; }
    .highlight { max-width: 100%; box-sizing: border-box; gap: 5px; padding-inline: 7px; }
  }
  @media (max-height: 600px) and (max-width: 760px) {
    .portrait { width: 64px; height: 64px; margin-bottom: 12px; }
    .description { margin-top: 20px; }
    .description p { margin-bottom: 16px; }
  }
  @media (prefers-reduced-motion: reduce) { .intro { transform: none; transition: none; } .description, .location { filter: none; opacity: 1; transition: none; } }
</style>
