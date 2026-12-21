<script lang="ts">
  import { onMount } from 'svelte';
  import { asset } from '$app/paths';
  import type { AssetPath } from '$app/types';
  import poses from '../../mascot-poses.json';
  import TypingPlayground from './TypingPlayground.svelte';

  let button: HTMLButtonElement;
  let direction = $state(0);
  let playground: TypingPlayground;
  const directions = [5, 6, 7, 9, 9, 10, 11, 12, 12, 13, 14, 1, 1, 2, 3, 4];

  onMount(() => {
    const motion = matchMedia('(prefers-reduced-motion: reduce)');
    let frame = 0;
    let pointerX = 0;
    let pointerY = 0;
    function update() {
      frame = 0;
      const box = button.getBoundingClientRect();
      const x = pointerX - box.left - box.width / 2;
      const y = pointerY - box.top - box.height / 2;
      const angle = Math.atan2(y, x) * 180 / Math.PI;
      direction = Math.hypot(x, y) < 14 ? 0 : directions[(Math.round(angle / 22.5) + 16) % 16];
    }
    function follow(event: PointerEvent) {
      if (event.pointerType !== 'mouse' || motion.matches) return;
      pointerX = event.clientX;
      pointerY = event.clientY;
      if (!frame) frame = requestAnimationFrame(update);
    }
    function reset() {
      cancelAnimationFrame(frame);
      frame = 0;
      direction = 0;
    }
    function leave(event: PointerEvent) { if (!event.relatedTarget) reset(); }
    window.addEventListener('pointermove', follow, { passive: true });
    window.addEventListener('pointerout', leave);
    window.addEventListener('blur', reset);
    motion.addEventListener('change', reset);
    return () => {
      reset();
      window.removeEventListener('pointermove', follow);
      window.removeEventListener('pointerout', leave);
      window.removeEventListener('blur', reset);
      motion.removeEventListener('change', reset);
    };
  });
</script>

<button class="control-tooltip" type="button" aria-label="Playground" aria-haspopup="dialog" bind:this={button} onclick={() => playground.open()}>
  <span class="mascot" aria-hidden="true">
    <img class="front" class:active={direction === 0} src={asset('assets/landing-mascot.png')} alt="" width="1285" height="1224" />
    {#each poses as pose (pose.page)}
      <img class="pose" class:active={direction === pose.page} data-angle={pose.page} src={asset(pose.src as AssetPath)} alt=""
        style:width={pose.width} style:left={pose.left} style:top={pose.top} style:clip-path={pose.clip} />
    {/each}
  </span>
  <span class="control-label" aria-hidden="true">Playground</span>
</button>

<TypingPlayground bind:this={playground} />

<style>
  button { position: relative; display: grid; place-items: center; width: var(--control-size, 46px); height: var(--control-size, 46px); padding: 0; border: 0; border-radius: 8px; background: #050505; color: #b9b9b9; cursor: pointer; }
  button:hover { background: #161616; }
  button:focus-visible { outline: 2px solid #f3ff47; outline-offset: 3px; }
  .mascot { position: relative; display: block; width: 86%; height: 86%; overflow: hidden; }
  img { position: absolute; display: block; opacity: 0; pointer-events: none; image-rendering: pixelated; }
  img.active { opacity: 1; }
  .front { inset: 0; width: 100%; height: 100%; object-fit: contain; }
  .pose { height: auto; max-width: none; }
</style>
