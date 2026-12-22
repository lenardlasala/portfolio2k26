<script lang="ts">
  import { flushSync } from 'svelte';

  let { label, options, columns, onchange }: {
    label: string;
    options: number[];
    columns: number;
    onchange: (count: number) => void;
  } = $props();

  function select(count: number) {
    if (count === columns) return;
    if (matchMedia('(prefers-reduced-motion: reduce)').matches) {
      onchange(count);
      return;
    }

    // Measure in viewport coordinates so a shorter page can clamp scroll without a visual jump.
    const items = Array.from(document.querySelectorAll('[data-grid-motion]'));
    const before = items.map(item => item.getBoundingClientRect());
    for (const item of items) {
      for (const animation of item.getAnimations()) {
        if (animation.id === 'grid') animation.cancel();
      }
    }
    flushSync(() => onchange(count));
    const after = items.map(item => item.getBoundingClientRect());
    const styles = getComputedStyle(document.documentElement);
    const duration = parseFloat(styles.getPropertyValue('--duration'));
    const easing = styles.getPropertyValue('--ease');
    items.forEach((item, index) => {
      const start = before[index];
      const end = after[index];
      if (!start.width || !start.height || !end.width || !end.height) return;
      if (Math.min(start.top, end.top) > innerHeight || Math.max(start.bottom, end.bottom) < 0) return;
      const x = start.left - end.left;
      const y = start.top - end.top;
      if (!x && !y && start.width === end.width && start.height === end.height) return;
      const transform = `translate(${x}px, ${y}px) scale(${start.width / end.width}, ${start.height / end.height})`;
      item.animate([{ transform }, { transform: 'none' }], { id: 'grid', duration, easing });
    });
  }
</script>

<div role="group" aria-label={`${label} grid layout`}>
  {#each options as count (count)}
    {@const rows = count === 2 && options[0] === 1 ? 2 : Math.max(1, count - 1)}
    {@const across = count === 2 ? 2 : rows}
    <button type="button" aria-pressed={columns === count}
      aria-label={`${count} ${count === 1 ? 'column' : 'columns'}`} onclick={() => select(count)}>
      <svg viewBox="0 0 17 17" aria-hidden="true" fill="currentColor">
        {#each Array(rows * across) as _, i}
          <rect x={i % across * 18 / across} y={Math.floor(i / across) * 18 / rows}
            width={18 / across - 1} height={18 / rows - 1} />
        {/each}
      </svg>
    </button>
  {/each}
</div>

<style>
  div { display: flex; margin-right: -2px; }
  button {
    display: grid;
    place-items: center;
    width: 25px;
    height: 44px;
    padding: 0;
    border: none;
    background: none;
    color: var(--subtle);
    cursor: pointer;
    transition: color var(--quick);
  }
  button[aria-pressed="true"] { color: var(--ink); }
  svg { width: 16px; }
  @media (hover: hover) {
    button[aria-pressed="false"]:hover { color: var(--muted); }
  }
  @media (max-width: 760px), (pointer: coarse) {
    div { margin-right: -9px; }
    button { width: 38px; }
    svg { width: 21px; }
  }
</style>
