<script>
  import { flip } from 'svelte/animate';
  import { prefersReducedMotion } from 'svelte/motion';

  const filters = ['All', 'Brand', 'Product', 'Ads'];
  const slots = [
    { category: 'Brand', shape: 'orbit', ratio: '1.16' },
    { category: 'Product', shape: 'fold', ratio: '.89' },
    { category: 'Ads', shape: 'wave', ratio: '.87' },
    { category: 'Brand', shape: 'ring', ratio: '1.2' },
    { category: 'Product', shape: 'wave', ratio: '1.22' },
    { category: 'Ads', shape: 'orbit', ratio: '.94' }
  ];
  let active = $state('All');
  const visible = $derived(slots.filter(slot => active === 'All' || slot.category === active));

  /** @param {string} filter */
  function select(filter) {
    active = filter;
    window.scrollTo({ top: 0, behavior: 'instant' });
  }
</script>

<section id="work" aria-label="Selected work">
  <div class="filters" role="group" aria-label="Filter selected work">
    {#each filters as filter}
      <button aria-pressed={active === filter} onclick={() => select(filter)}>{filter}</button>
    {/each}
  </div>
  <div class="columns">
    {#each [0, 1] as column}
      <div class="column">
        {#each visible.filter((_, index) => index % 2 === column) as slot (slot)}
          <figure animate:flip={{ duration: prefersReducedMotion.current ? 0 : 450 }}>
            <div class="tile {slot.shape}" style:aspect-ratio={slot.ratio} aria-hidden="true">
              <div class="wire">
                {#each Array(18) as _, index}
                  <i style:--i={index}></i>
                {/each}
              </div>
            </div>
            <figcaption>{slot.category}<span class="coming-soon">Coming soon</span></figcaption>
          </figure>
        {/each}
      </div>
    {/each}
  </div>
</section>

<style>
  section { margin-inline: var(--rail) var(--edge); padding-bottom: 60px; }
  .filters {
    position: fixed;
    top: 0;
    left: var(--rail);
    height: var(--header-height);
    display: flex;
    gap: 18px;
    align-items: center;
    z-index: 11;
  }
  button {
    color: #767676;
    border: 0;
    padding: 0;
    min-height: 44px;
    position: relative;
    font: 400 var(--type-filter)/1.2 var(--font-mono);
    text-transform: uppercase;
    background: transparent;
    cursor: pointer;
    transition: color var(--quick);
  }
  button::before { content: ''; position: absolute; inset: 0 -8px; }
  button[aria-pressed="true"], button:hover { color: #111; }
  .columns { display: grid; grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 16px; }
  figure { margin: 0 0 24px; }
  figcaption { margin-top: 9px; font: 500 var(--type-home-caption)/1.35 var(--font-intro); letter-spacing: -.015em; }
  span { display: block; }
  .tile {
    display: grid;
    place-items: center;
    border-radius: 4px;
    overflow: hidden;
    background: #e8e8e6;
    color: #a4a4a0;
  }
  .wire { position: relative; width: 46%; aspect-ratio: 1; }
  i { position: absolute; inset: 0; border: 1px solid; border-radius: 50%; }
  .orbit { background: #171717; color: #989898; }
  .orbit i { transform: rotate(calc(var(--i) * 10deg)) scaleX(.48); }
  .fold i {
    border-radius: 8%;
    transform: translateY(calc((var(--i) - 8.5) * 3%)) rotate(-30deg) skewX(30deg) scale(.78, .56);
  }
  .wave { background: #d9dfe2; color: #85949b; }
  .wave i { transform: translateX(calc((var(--i) - 8.5) * 4%)) rotate(calc(var(--i) * 5deg)) scaleX(.34); }
  .ring { background: #f2f0eb; color: #a6a199; }
  .ring i { transform: scale(calc(1 - var(--i) * .04)); }
  @media (prefers-reduced-motion: no-preference) {
    figure { animation: rise-in 850ms var(--ease) backwards; }
    .column:last-child figure { animation-delay: 100ms; }
    .wire { transition: transform 1s var(--ease); }
    .tile:hover .wire { transform: scale(1.08) rotate(8deg); }
  }
  @media (max-width: 760px) {
    .filters {
      position: sticky;
      top: var(--header-height);
      background: var(--page-bg);
      z-index: 2;
      height: 44px;
    }
    .columns { gap: 10px; }
    figure { margin-bottom: 20px; }
    i { border-width: .6px; }
  }
</style>
