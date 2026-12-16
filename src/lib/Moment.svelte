<script lang="ts">
  import { asset } from '$app/paths';

  let { active = true, revealFor = false }: { active?: boolean; revealFor?: boolean } = $props();
</script>

<svelte:head>
  <link rel="stylesheet" href={asset('assets/moment-fonts.css')} />
</svelte:head>

<section data-active={active} data-for={active && revealFor} aria-labelledby="moment-title" inert={!active}>
  <h2 id="moment-title" aria-label={revealFor ? 'I design for that moment.' : 'I design that moment.'}>
    <span class="words" aria-hidden="true">
      <span class="row"><span class="base">I DESIGN</span></span>
      <span class="row"><em>for</em><span class="base">THAT MOMENT.</span></span>
    </span>
  </h2>
</section>

<style>
  section { position: relative; height: 100svh; pointer-events: none; visibility: hidden; }
  section[data-active='true'] { visibility: visible; }
  section[data-active='true'] h2 { pointer-events: auto; }
  h2 {
    position: absolute;
    top: 50%;
    left: 50%;
    transform: translate(-50%, -50%);
    width: min(230px, 92vw);
    margin: 0;
    color: #e7e7e7;
    font: 600 var(--type-section)/.9 var(--font-heading);
    letter-spacing: var(--heading-letter-spacing);
    text-align: center;
  }
  .row { display: flex; justify-content: center; align-items: baseline; }
  .base { white-space: nowrap; }
  em {
    font-family: 'Perfectly Nineties', serif;
    font-weight: 600;
    font-style: italic;
    transform-origin: center bottom;
    max-width: 34px;
    margin-right: 4px;
    transition: transform 420ms cubic-bezier(.22,1,.36,1), opacity 320ms ease,
      max-width 320ms cubic-bezier(.22,1,.36,1), margin-right 320ms ease;
  }
  section[data-for='false'] em {
    max-width: 0; margin-right: 0; opacity: 0;
    transform: perspective(500px) translateY(16px) rotateX(-100deg);
  }
  @media (prefers-reduced-motion: reduce) { em, section { transition: none; } }
</style>
