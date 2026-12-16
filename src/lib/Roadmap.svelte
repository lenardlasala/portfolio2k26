<script>
  import { onMount } from 'svelte';
  import { slide } from 'svelte/transition';
  import { cubicOut } from 'svelte/easing';

  /** @type {Record<string, boolean>} */
  let expanded = $state({});
  let reducedMotion = $state(false);
  onMount(() => {
    const preference = window.matchMedia('(prefers-reduced-motion: reduce)');
    const update = () => reducedMotion = preference.matches;
    update();
    preference.addEventListener('change', update);
    return () => preference.removeEventListener('change', update);
  });

  const groups = [
    {
      title: 'Freelance',
      experiences: [
        {
          company: 'BTrack',
          role: 'Social Media Manager',
          dates: 'Oct ’24 – Mar ’25',
          location: 'Laguna, Philippines',
          description: 'Managed social media for BTrack.'
        },
        {
          company: 'Bora Cayenne Pepper',
          role: 'Ads Specialist',
          dates: 'Aug ’25 – Jul ’26',
          location: 'Florida, United States · Remote',
          description: 'Designed promotional ad creatives for Bora Cayenne Pepper, including sale campaigns and product-focused visuals.'
        },
        {
          company: 'Serenova Health',
          role: 'Graphic Designer',
          dates: 'Jul ’26 – Oct ’26',
          location: 'Los Angeles, United States · Remote',
          description: 'Created visual identity assets for Serenova Health, including business cards and signage.'
        }
      ]
    }
  ];
</script>

<section class="experience" id="roadmap" aria-labelledby="experience-title">
  <h2 id="experience-title">Experience</h2>
  {#each groups as group (group.title)}
    <section class="experience-group" aria-label={group.title}>
      <h3>{group.title}</h3>
      {#each group.experiences as experience, index (experience.company)}
        <div class="experience-entry" class:expanded={expanded[experience.company]}>
          <button class="entry-toggle" type="button" aria-expanded={!!expanded[experience.company]} aria-controls={`experience-details-${index}`} onclick={() => expanded[experience.company] = !expanded[experience.company]}>
            <span class="company">{experience.company}</span>
            <span class="role">{experience.role}</span>
            <span class="dates">{experience.dates}</span>
            <span class="chevron" aria-hidden="true"><svg viewBox="0 0 20 20"><path d="m5 7.5 5 5 5-5" /></svg></span>
          </button>
          <div id={`experience-details-${index}`}>
            {#if expanded[experience.company]}
              <div class="details-content" transition:slide={{ duration: reducedMotion ? 0 : 280, easing: cubicOut }}>
                <p>{experience.description}</p>
                <p class="location">{experience.location}</p>
              </div>
            {/if}
          </div>
        </div>
      {/each}
    </section>
  {/each}
</section>

<style>
  .experience { width: min(100%, 900px); margin-inline: auto; color: var(--ink); font-family: var(--font-body); scroll-margin-top: var(--nav-height, 56px); }
  h2 { margin: 0 0 24px; font: 500 var(--type-section)/var(--line-heading) var(--font-heading); }
  h3 { margin: 0 0 12px; color: var(--muted); font: 400 var(--type-body)/var(--line-ui) var(--font-body); letter-spacing: normal; }
  .experience-entry + .experience-entry { border-top: 1px solid color-mix(in srgb, var(--border) 50%, transparent); }
  .entry-toggle { display: grid; width: 100%; grid-template-columns: minmax(0, 1fr) minmax(0, 1.4fr) 140px 24px; align-items: center; gap: 16px; padding: 14px 0; border: 0; background: transparent; color: inherit; text-align: left; cursor: pointer; font: 400 var(--type-body)/var(--line-ui) var(--font-body); }
  .entry-toggle:focus-visible { outline: 1px solid var(--muted); outline-offset: 4px; border-radius: 4px; }
  .company { font-weight: 500; }
  .role { color: var(--text); }
  .dates { color: var(--muted); text-align: right; white-space: nowrap; font-variant-numeric: tabular-nums; }
  .chevron { display: grid; place-items: center; width: 24px; height: 24px; border-radius: 6px; color: var(--text); }
  .chevron svg { width: 18px; height: 18px; fill: none; stroke: currentColor; stroke-width: 1.6; stroke-linecap: round; stroke-linejoin: round; transition: transform 280ms cubic-bezier(.215, .61, .355, 1); }
  .entry-toggle:hover .chevron, .expanded .chevron { background: var(--surface-alt); }
  .expanded .chevron svg { transform: rotate(180deg); }
  .details-content { padding: 6px 40px 18px 0; }
  .details-content p { margin: 0; color: var(--text); font: 400 var(--type-body)/var(--line-card) var(--font-body); }
  .details-content .location { margin-top: 12px; color: var(--muted); font: 400 var(--type-small)/var(--line-ui) var(--font-body); }
  @media (max-width: 760px) {
    h2 { margin-bottom: 20px; }
    .entry-toggle { grid-template-columns: minmax(0, 1fr) auto 24px; gap: 4px 10px; padding: 12px 0; }
    .company { grid-column: 1; grid-row: 1; }
    .role { grid-column: 1 / 3; grid-row: 2; }
    .dates { grid-column: 2; grid-row: 1; font-size: var(--type-small); }
    .chevron { grid-column: 3; grid-row: 1 / 3; }
    .details-content { padding: 4px 0 16px; }
  }
  @media (prefers-reduced-motion: reduce) { .chevron svg { transition: none; } }
</style>
