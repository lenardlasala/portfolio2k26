<script lang="ts">
  import { onMount } from 'svelte';

  let enabled = $state(true);
  let context: AudioContext | undefined;
  let disposed = false;

  async function clickSound() {
    if (!enabled || disposed || typeof AudioContext === 'undefined') return;
    try {
      context ??= new AudioContext({ latencyHint: 'interactive' });
      if (context.state === 'suspended') await context.resume();
      if (!enabled || disposed) return;
      const oscillator = context.createOscillator();
      const gain = context.createGain();
      const now = context.currentTime;
      oscillator.type = 'triangle';
      oscillator.frequency.setValueAtTime(900, now);
      oscillator.frequency.exponentialRampToValueAtTime(240, now + .035);
      gain.gain.setValueAtTime(.0001, now);
      gain.gain.exponentialRampToValueAtTime(.045, now + .002);
      gain.gain.exponentialRampToValueAtTime(.0001, now + .045);
      oscillator.connect(gain);
      gain.connect(context.destination);
      oscillator.onended = () => { oscillator.disconnect(); gain.disconnect(); };
      oscillator.start(now);
      oscillator.stop(now + .05);
    } catch {
      // Audio availability must not interrupt navigation or button actions.
    }
  }

  function toggle() {
    enabled = !enabled;
    try { localStorage.setItem('portfolio-sound', String(enabled)); } catch {}
    if (enabled) clickSound();
  }

  onMount(() => {
    try { enabled = localStorage.getItem('portfolio-sound') !== 'false'; } catch {}
    function shortcut(event: KeyboardEvent) {
      if (!event.altKey || event.ctrlKey || event.metaKey || event.repeat || event.code !== 'Space') return;
      event.preventDefault();
      event.stopPropagation();
      toggle();
    }
    function buttonClick(event: MouseEvent) {
      if (!(event.target instanceof Element)) return;
      const action = event.target.closest('button, a[href], [role="button"]');
      if (!action || action.matches(':disabled, [aria-disabled="true"], [data-sound-control]')) return;
      clickSound();
    }
    window.addEventListener('keydown', shortcut, true);
    window.addEventListener('click', buttonClick, true);
    return () => {
      disposed = true;
      window.removeEventListener('keydown', shortcut, true);
      window.removeEventListener('click', buttonClick, true);
      if (context && context.state !== 'closed') context.close().catch(() => {});
    };
  });
</script>

<button class="sound-hint" data-sound-control type="button" aria-label={enabled ? 'Mute sound' : 'Enable sound'} aria-pressed={enabled} title={enabled ? 'Mute sound' : 'Enable sound'} onclick={toggle}>
  <svg viewBox="0 0 24 24" aria-hidden="true"><path d="M11 4 6 8H3v8h3l5 4V4Z" />
    {#if enabled}<path d="M15 8a6 6 0 0 1 0 8m3-11a10 10 0 0 1 0 14" />{:else}<path d="m16 9 5 6m0-6-5 6" />{/if}
  </svg>
</button>

<style>
  .sound-hint { position: fixed; bottom: max(20px, env(safe-area-inset-bottom)); left: 24px; z-index: 40; display: grid; place-items: center; width: 24px; height: 24px; padding: 0; border: 0; background: transparent; color: #9d9d9d; cursor: pointer; transition: color 150ms ease; }
  .sound-hint:hover { color: #eeeef1; }
  .sound-hint:focus-visible { outline: 1px solid currentColor; outline-offset: 5px; border-radius: 2px; }
  svg { width: 16px; height: 16px; flex: none; fill: none; stroke: currentColor; stroke-width: 1.4; stroke-linecap: round; stroke-linejoin: round; }
  @media (max-width: 760px), (pointer: coarse) { .sound-hint { width: 44px; height: 44px; left: 4px; bottom: max(4px, env(safe-area-inset-bottom)); } }
  @media (prefers-reduced-motion: reduce) { .sound-hint { transition: none; } }
</style>
