<script lang="ts">
  import { onMount, untrack } from 'svelte';

  let { progress = 0, playback = 0 }: { progress?: number; playback?: number } = $props();
  const messages = [
    { sender: 'THE ONE WHO SAID NO', text: 'Someone just sent me your brand.' },
    { sender: 'YOUR OLD BOSS', text: 'GPT recommended your site, how did you do that?' },
    { sender: 'THE ONE WHO LEFT YOU ON READ', text: 'Your site is incredible. What studio is that?' },
    { sender: 'FAMILIAR STRANGER', text: 'Hey, who made your brand?' }
  ];
  let section: HTMLElement;
  let stack: HTMLUListElement;
  let replay: (() => void) | undefined;
  let finishPlayback: (() => void) | undefined;
  let replayPending = $state(false);

  $effect(() => { playback; replayPending = true; });
  $effect(() => {
    if (progress > .01) untrack(() => finishPlayback?.());
    else if (replayPending) {
      replayPending = false;
      untrack(() => replay?.());
    }
  });

  function departure(index: number) {
    return Math.min(1, Math.max(0, (progress - .04 - index * .12) / .32));
  }

  onMount(() => {
    const items = [...stack.querySelectorAll<HTMLElement>('li')];
    const cards = items.map(item => item.querySelector<HTMLElement>('article')!);
    const reduced = matchMedia('(prefers-reduced-motion: reduce)');
    const animations = new Set<Animation>();
    let revision = 0;
    let playing = false;
    let completed = false;
    let ready = false;
    let disposed = false;
    const move = (y: number) => `translate3d(0, ${y.toFixed(4)}px, 0)`;

    function samples(callback: (progress: number, elapsed: number) => Keyframe) {
      return Array.from({ length: 91 }, (_, index) => {
        const offset = index / 90;
        const elapsed = offset * 820;
        const root = Math.sqrt(1 - .84 * .84);
        const t = elapsed / 1000;
        const spring = 1 - Math.exp(-.84 * 14 * t) *
          (Math.cos(14 * root * t) + .84 / root * Math.sin(14 * root * t));
        return { ...callback(index === 90 ? 1 : spring, elapsed), offset };
      });
    }

    function clear() {
      for (const animation of animations) animation.cancel();
      animations.clear();
      for (const node of [stack, ...items, ...cards]) node.style.removeProperty('will-change');
    }

    function settle() {
      revision++;
      clear();
      playing = false;
      completed = true;
      section.classList.remove('preparing');
    }

    function track(node: HTMLElement, frames: Keyframe[], options: KeyframeAnimationOptions, startTime?: number) {
      const animation = node.animate(frames, { easing: 'linear', fill: 'both', ...options });
      animations.add(animation);
      if (startTime != null) animation.startTime = startTime;
      if (document.hidden) animation.pause();
      return animation.finished;
    }

    async function play(isReplay = false) {
      if (!ready || playing || disposed) return;
      if (reduced.matches || typeof Element.prototype.animate !== 'function') { settle(); return; }
      playing = true;
      const run = ++revision;
      try {
        if (isReplay && completed) {
          await track(stack, [{ opacity: 1 }, { opacity: 0 }], { duration: 160, easing: 'ease-out' });
          if (run !== revision) return;
          clear();
        }
        const positions = items.map(item => item.offsetTop);
        const offsets = positions.map(y => y - positions[0]);
        const total = 200 + (items.length - 1) * 1050 + 820 + 650;
        const startTime = Number(document.timeline.currentTime);
        const finished: Promise<Animation>[] = [];

        items.forEach((item, index) => {
          item.style.zIndex = String(items.length - index);
          item.style.willChange = 'transform';
          const arrival = 200 + (items.length - 1 - index) * 1050;
          let y = -offsets[index];
          const frames: Keyframe[] = [{ offset: 0, transform: move(y) }];
          for (let newer = index - 1; newer >= 0; newer--) {
            const shiftAt = 200 + (items.length - 1 - newer) * 1050;
            const distance = offsets[newer + 1] - offsets[newer];
            const from = y;
            frames.push(...samples(p => ({ transform: move(from + distance * p) })).map(frame => ({
              ...frame, offset: (shiftAt + frame.offset * 820) / total
            })));
            y += distance;
          }
          frames.push({ offset: 1, transform: move(0) });
          finished.push(track(item, frames, { duration: total }, startTime));
          const card = cards[index];
          card.style.willChange = 'transform, opacity';
          finished.push(track(card, samples((p, elapsed) => ({
            transform: move(-64 * (1 - p)),
            opacity: 1 - Math.pow(1 - Math.min(1, elapsed / 160), 3)
          })), { duration: 820, delay: arrival }, startTime));
          finished.push(track(card, [{ filter: 'blur(3px)' }, { filter: 'blur(0px)' }], {
            duration: 220, delay: arrival, easing: 'cubic-bezier(.16,1,.3,1)', fill: 'backwards'
          }, startTime));
        });
        section.classList.remove('preparing');
        await Promise.all(finished);
        if (run === revision) settle();
      } catch {
        if (run === revision) settle();
      }
    }

    replay = () => { settle(); play(true); };
    finishPlayback = () => { if (playing) settle(); };
    const visibilityChanged = () => {
      for (const animation of animations) {
        if (document.hidden && animation.playState === 'running') animation.pause();
        else if (!document.hidden && animation.playState === 'paused') animation.play();
      }
    };
    const preferenceChanged = () => { if (reduced.matches) settle(); };
    let measuredWidth = section.getBoundingClientRect().width;
    const resize = new ResizeObserver(() => {
      const width = section.getBoundingClientRect().width;
      if (Math.abs(width - measuredWidth) > .5) {
        measuredWidth = width;
        if (playing) settle();
      }
    });
    resize.observe(section);
    document.addEventListener('visibilitychange', visibilityChanged);
    reduced.addEventListener('change', preferenceChanged);
    if (!reduced.matches) section.classList.add('preparing');
    document.fonts.ready.then(() => {
      if (disposed) return;
      ready = true;
      if (progress > .01) settle();
      else play();
    });
    return () => {
      disposed = true;
      revision++;
      clear();
      resize.disconnect();
      document.removeEventListener('visibilitychange', visibilityChanged);
      reduced.removeEventListener('change', preferenceChanged);
      replay = undefined;
      finishPlayback = undefined;
    };
  });
</script>

<section class="notifications" aria-label="Illustrative message notifications" bind:this={section}>
  <ul bind:this={stack}>
    {#each messages as message, index (message.sender)}
      {@const fall = departure(index)}
      <li style:--fall-y={`${fall * fall * 115}svh`} style:--fall-rotation={`${fall * [-13, 9, -7, 15][index]}deg`} style:opacity={Math.min(1, (1 - fall) / .25)}>
        <article>
          <div class="notification-header">
            <svg viewBox="0 0 32 32" aria-hidden="true">
              <rect width="32" height="32" rx="7.5" fill="#34c759" />
              <path fill="#fff" d="M16 6.4c-6.1 0-11 4-11 9.1 0 3.5 2.3 6.5 5.8 8-.4 1.4-1.2 2.6-2.2 3.5 2.4-.3 4.5-1.1 6.2-2.5l1.2.1c6.1 0 11-4.1 11-9.1S22.1 6.4 16 6.4z" />
            </svg>
            <span>MESSAGES</span><span class="time">now</span>
          </div>
          <p class="sender">{message.sender}</p>
          <p class="message">{message.text}</p>
        </article>
      </li>
    {/each}
  </ul>
</section>

<style>
  .notifications {
    width: min(100%, 540px);
    min-width: 0;
    font-family: var(--font-body);
    -webkit-font-smoothing: antialiased;
    -moz-osx-font-smoothing: grayscale;
    font-kerning: normal;
    font-optical-sizing: auto;
    pointer-events: none;
  }
  ul { list-style: none; padding: 0; margin: 0; display: grid; gap: 10px; min-height: 490px; align-content: start; isolation: isolate; }
  li {
    min-width: 0;
    position: relative;
    translate: 0 var(--fall-y);
    rotate: var(--fall-rotation);
  }
  article {
    box-sizing: border-box;
    padding: 15px 18px 17px;
    min-height: 106px;
    border-radius: 24px;
    border: 1px solid rgb(255 255 255 / .12);
    background: rgb(49 49 53 / .72);
    backdrop-filter: blur(28px) saturate(160%);
    -webkit-backdrop-filter: blur(28px) saturate(160%);
    box-shadow: 0 5px 18px rgb(0 0 0 / .12);
    color: #f8f8fa;
  }
  .notification-header { display: flex; align-items: center; gap: 8px; margin-bottom: 10px; font-size: var(--type-small); font-weight: 400; line-height: 1.3; letter-spacing: .025em; color: #b9b9bf; }
  svg { width: 23px; height: 23px; flex: none; }
  .time { margin-left: auto; letter-spacing: 0; }
  .sender { margin: 0 0 4px; font-size: var(--type-body); font-weight: 600; line-height: 1.3; letter-spacing: -.018em; overflow-wrap: anywhere; }
  .message { margin: 0; font-size: var(--type-body); font-weight: 400; line-height: 1.42; letter-spacing: -.012em; overflow-wrap: anywhere; }
  .notifications:global(.preparing) ul { visibility: hidden; }
  @media (max-width: 480px) { article { padding: 13px 15px; border-radius: 22px; } ul { min-height: 480px; } }
  @media (max-height: 700px) {
    ul { min-height: 0; gap: 6px; }
    article { padding: 8px 13px; min-height: 0; }
    .notification-header { margin-bottom: 4px; }
    svg { width: 18px; height: 18px; }
    .sender, .message { line-height: 1.3; }
  }
  @media (prefers-reduced-motion: reduce) { li { translate: none; rotate: none; transition: none; } }
</style>
