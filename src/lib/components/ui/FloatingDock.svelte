<script>
  import { onMount } from 'svelte';
  const sections = [
    { id: 'work', label: 'Work' },
    { id: 'roadmap', label: 'Background' },
    { id: 'closing', label: 'Get in touch' }
  ];
  /** @type {HTMLDivElement} */
  let rail;
  let active = $state('');
  let shift = $state(0);
  onMount(() => {
    function update() {
      let next = '';
      for (const section of sections) {
        const element = document.getElementById(section.id);
        if (element && element.getBoundingClientRect().top <= innerHeight * .4) next = section.id;
      }
      active = next;
      const item = rail.querySelector(`[data-section="${next || 'work'}"]`);
      if (item instanceof HTMLElement) shift = rail.clientWidth / 2 - item.offsetLeft - item.offsetWidth / 2;
    }
    const resize = new ResizeObserver(update);
    resize.observe(rail);
    window.addEventListener('scroll', update, { passive: true });
    update();
    return () => { resize.disconnect(); window.removeEventListener('scroll', update); };
  });
  let { oncontact = () => {} } = $props();
</script>

<header class="navigation">
  <div class="rail" bind:this={rail}>
    <nav aria-label="Portfolio navigation" class="rail-track" style:transform={`translateX(${shift}px)`}>
      {#each sections as section (section.id)}
        {#if section.id === 'closing'}
          <button data-section={section.id} class:active={active === section.id} type="button" aria-haspopup="dialog" onclick={() => oncontact()}>{section.label}</button>
        {:else}
          <a data-section={section.id} class:active={active === section.id} aria-current={active === section.id ? 'location' : undefined} href={`#${section.id}`}>{section.label}</a>
        {/if}
      {/each}
    </nav>
  </div>
</header>

<style>
  .navigation { box-sizing: border-box; position: fixed; z-index: 10; inset: 12px 0 auto; height: 56px; pointer-events: none; color: var(--ink); }
  .rail { position: absolute; left: 50%; top: 6px; transform: translateX(-50%); width: min(560px, calc(100% - 280px)); overflow: hidden; mask-image: linear-gradient(90deg, transparent, #000 13%, #000 87%, transparent); }
  .rail-track { position: relative; display: flex; align-items: center; gap: 34px; width: max-content; transition: transform 450ms cubic-bezier(.22,1,.36,1); }
  a, button { display: inline-flex; align-items: center; justify-content: center; flex-shrink: 0; min-height: 44px; padding: 0; border: 0; background: transparent; color: var(--subtle); font: 400 var(--type-small)/var(--line-ui) var(--font-body); text-decoration: none; cursor: pointer; pointer-events: auto; transition: color 300ms; }
  .rail-track a, .rail-track button { text-transform: uppercase; }
  .active, a:hover, button:hover { color: var(--ink); }
  a:focus-visible, button:focus-visible { outline: 2px solid var(--ink); outline-offset: -2px; }
  @media (max-width: 600px) { .rail { width: calc(100% - 32px); } .rail-track { gap: 24px; } }
  @media (prefers-reduced-motion: reduce) { .navigation, .rail-track, a, button { transition: none; } a:hover, button:hover { transform: none; } }
</style>
