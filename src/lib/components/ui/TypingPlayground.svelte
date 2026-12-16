<script lang="ts">
  import { onMount, tick } from 'svelte';

  const words = 'home what form the show open into so and one down small feel up use back play make group find most hand around time light work move build create good new look think world day first next little right place way change'.split(' ');
  const rows = ['qwertyuiop', 'asdfghjkl', 'zxcvbnm'];
  let dialog: HTMLDialogElement;
  let input: HTMLTextAreaElement;
  let passage: HTMLDivElement;
  let prompt = $state('home what form the show open into show so and one down small feel up use back play make group find most hand down around hand');
  let typed = $state('');
  let elapsed = $state(0);
  let started: number | null = null;
  let timer: ReturnType<typeof setInterval> | undefined;
  let pressed = $state('');
  let complete = $state(false);
  let attempts = $state(0);
  let mistakes = $state(0);
  let previousOverflow = '';
  let scrollLocked = false;
  const correct = $derived([...typed].filter((character, index) => character === prompt[index]).length);
  const accuracy = $derived(attempts ? Math.round((attempts - mistakes) / attempts * 1000) / 10 : 100);
  // A standard typing word is five characters, including spaces.
  const wpm = $derived(elapsed > 0 ? Math.round(correct * 12000 / elapsed) : 0);
  const nextKey = $derived(complete ? '' : prompt[typed.length]);

  function stopTimer() {
    clearInterval(timer);
    timer = undefined;
  }

  async function restart() {
    stopTimer();
    prompt = Array.from({ length: 30 }, () => words[Math.floor(Math.random() * words.length)]).join(' ');
    typed = '';
    elapsed = 0;
    started = null;
    complete = false;
    attempts = 0;
    mistakes = 0;
    pressed = '';
    await tick();
    passage.scrollTop = 0;
    input.focus({ preventScroll: true });
  }

  export async function open() {
    if (dialog.open) return;
    previousOverflow = document.documentElement.style.overflow;
    document.documentElement.style.overflow = 'hidden';
    scrollLocked = true;
    dialog.showModal();
    await restart();
  }

  function closed() {
    stopTimer();
    pressed = '';
    if (scrollLocked) document.documentElement.style.overflow = previousOverflow;
    scrollLocked = false;
  }

  async function update(value: string) {
    if (complete) return;
    const next = value.slice(0, prompt.length);
    let prefix = 0;
    while (prefix < typed.length && prefix < next.length && typed[prefix] === next[prefix]) prefix++;
    let suffix = 0;
    while (suffix < typed.length - prefix && suffix < next.length - prefix && typed[typed.length - 1 - suffix] === next[next.length - 1 - suffix]) suffix++;
    // Count inserted/replaced characters; deleting a mistake must not erase it from accuracy.
    for (let index = prefix; index < next.length - suffix; index++) {
      attempts++;
      if (next[index] !== prompt[index]) mistakes++;
    }
    typed = next;
    if (started === null && attempts) {
      started = performance.now();
      timer = setInterval(() => { if (started !== null) elapsed = performance.now() - started; }, 100);
    }
    if (started !== null) elapsed = performance.now() - started;
    if (typed.length === prompt.length) {
      elapsed = started === null ? 0 : performance.now() - started;
      complete = true;
      stopTimer();
    }
    await tick();
    const cursor = passage.querySelector('.cursor') ?? passage.lastElementChild;
    if (cursor) {
      const lineHeight = parseFloat(getComputedStyle(passage).lineHeight);
      const top = cursor.getBoundingClientRect().top - passage.getBoundingClientRect().top + passage.scrollTop;
      passage.scrollTop = Math.max(0, top - 2 * lineHeight);
    }
  }

  function keyboard(event: KeyboardEvent) {
    if (event.ctrlKey || event.metaKey || event.altKey) return;
    if (event.key === 'Tab' && !event.shiftKey) {
      event.preventDefault();
      restart();
      return;
    }
    if (event.key === 'Escape') {
      event.preventDefault();
      dialog.close();
      return;
    }
    pressed = event.key.toLowerCase();
  }

  function virtualKey(key: string) {
    if (complete) return;
    pressed = key;
    update(typed + key);
    input.focus({ preventScroll: true });
  }

  onMount(() => () => closed());
</script>

<svelte:window onkeyup={() => pressed = ''} onpointerup={() => pressed = ''} onblur={() => pressed = ''} />

<dialog class="playground" aria-labelledby="typing-title" bind:this={dialog} onclose={closed} onkeydown={keyboard} data-lenis-prevent>
  <h2 id="typing-title" class="sr-only">Playground typing test</h2>
  <button class="close" type="button" aria-label="Close playground" title="Close (Esc)" onclick={() => dialog.close()}><kbd>esc</kbd></button>
  <div class="test">
    <div class="stats" role="group" aria-label="Typing statistics">
      <div><output aria-label="Words per minute">{wpm}</output><span>WPM</span></div>
      <div><output aria-label="Accuracy">{accuracy}<small>%</small></output><span>ACC</span></div>
      <div><output aria-label="Elapsed time">{complete ? (elapsed / 1000).toFixed(1) : Math.floor(elapsed / 1000)}<small>s</small></output><span>TIME</span></div>
    </div>

    <div class="typing-area" class:complete>
      <p id="typing-prompt" class="sr-only">Type these words. {prompt}</p>
      <div class="passage" bind:this={passage} aria-hidden="true">
        {#each [...prompt] as character, index (index)}<span class="character" class:correct={index < typed.length && typed[index] === character} class:incorrect={index < typed.length && typed[index] !== character} class:cursor={!complete && index === typed.length}>{character}</span>{/each}
      </div>
      <textarea bind:this={input} aria-label="Type the displayed words" aria-describedby="typing-prompt" value={typed} maxlength={prompt.length} readonly={complete} spellcheck="false" autocapitalize="off" autocomplete="off" autocorrect="off" inputmode="text" oninput={(event) => update(event.currentTarget.value)} onpaste={(event) => event.preventDefault()} ondrop={(event) => event.preventDefault()}></textarea>
    </div>

    <p class="result" role="status">{#if complete}Complete · {wpm} WPM · {accuracy}% accuracy · {mistakes} {mistakes === 1 ? 'mistake' : 'mistakes'}{/if}</p>

    <div class="keyboard" role="group" aria-label="On-screen keyboard">
      {#each rows as row (row)}
        <div class="key-row">
          {#each [...row] as key (key)}
            <button type="button" class="key" class:pressed={pressed === key} class:next={nextKey === key} aria-label={`Type ${key}`} tabindex="-1" onclick={() => virtualKey(key)}>{key}</button>
          {/each}
        </div>
      {/each}
      <div class="key-row"><button type="button" class="key space" class:pressed={pressed === ' '} class:next={nextKey === ' '} aria-label="Type space" tabindex="-1" onclick={() => virtualKey(' ')}>SPACE</button></div>
    </div>

    <div class="instructions">
      <button type="button" onclick={restart}><kbd>tab</kbd> restart</button>
      <button type="button" onclick={() => dialog.close()}><kbd>esc</kbd> close</button>
    </div>
  </div>
</dialog>

<style>
  .playground { --game-font: 'Roboto Mono', monospace; --key-height: clamp(28px, 6.5dvh, 58px); position: fixed; inset: 0; box-sizing: border-box; width: 100%; max-width: none; height: 100dvh; max-height: none; margin: 0; padding: clamp(16px, 4dvh, 48px) clamp(20px, 8vw, 128px); border: 0; background: #0c0c0f; color: #e8e8eb; font-family: var(--game-font); overflow: auto; overscroll-behavior: contain; color-scheme: dark; }
  .playground[open] { display: grid; grid-template-columns: minmax(0, 1fr); align-items: center; }
  .playground::backdrop { background: #0c0c0f; }
  .test { display: flex; flex-direction: column; gap: clamp(10px, 3dvh, 28px); width: min(100%, 1260px); min-width: 0; margin-inline: auto; }
  .stats { display: flex; justify-content: center; gap: clamp(44px, 6vw, 96px); }
  .stats > div { display: grid; justify-items: center; gap: 5px; min-width: 64px; }
  output { font: 500 min(var(--type-title), 5dvh)/var(--line-heading) var(--game-font); letter-spacing: -.04em; font-variant-numeric: tabular-nums slashed-zero; }
  output small { margin-left: 3px; color: #85858f; font: 400 var(--type-body)/var(--line-ui) var(--game-font); letter-spacing: normal; }
  .stats span { color: #85858f; font-size: var(--type-small); letter-spacing: .15em; }
  .typing-area { position: relative; }
  .passage { max-height: 5.1em; overflow: hidden; color: #3d3d47; font: 400 min(var(--type-title), 4dvh)/1.7 var(--game-font); white-space: pre-wrap; overflow-wrap: anywhere; }
  .character { position: relative; }
  .character.correct { color: #e8e8eb; }
  .character.incorrect { color: #ef8585; background: rgb(239 133 133 / 9%); }
  .cursor::before { content: ''; position: absolute; top: 0; bottom: 0; left: -1px; width: 2px; border-radius: 1px; background: #aaaab3; animation: blink 1s step-end infinite; }
  @keyframes blink { 50% { opacity: 0; } }
  textarea { position: absolute; inset: 0; box-sizing: border-box; width: 100%; height: 100%; resize: none; opacity: 0; font-size: 16px; cursor: text; }
  .typing-area:focus-within .cursor::before { background: #ededf0; }
  .typing-area:focus-within .passage { color: #44444e; }
  .key-row { display: flex; justify-content: center; gap: 8px; }
  .key-row + .key-row { margin-top: min(8px, 1dvh); }
  .key { display: grid; place-items: center; width: clamp(26px, 4vw, 58px); height: var(--key-height); padding: 0; border: 1px solid #2c2c32; border-bottom-width: 4px; border-radius: 14px; background: #202025; color: #a6a6b0; font: 400 var(--type-body)/var(--line-ui) var(--game-font); cursor: pointer; transition: transform 90ms ease, background-color 90ms ease, color 90ms ease; }
  .key.next { outline: 3px solid #17171c; outline-offset: 3px; border-color: #494952; color: #ededf0; }
  .key.pressed, .key:active { transform: translateY(3px); background: #35353e; color: #fff; }
  .key.space { width: min(100%, 360px); color: #8d8d98; font-size: var(--type-small); letter-spacing: .08em; }
  .instructions { display: flex; justify-content: center; gap: 28px; }
  .instructions button { padding: 4px 0; border: 0; background: none; color: #8d8d98; font: 400 var(--type-body)/var(--line-ui) var(--game-font); cursor: pointer; }
  .instructions kbd { padding: 2px 7px; margin-right: 5px; border: 1px solid #2b2b32; border-radius: 6px; background: #19191e; color: #a6a6b0; font: inherit; }
  .result { min-height: 1.5em; margin: 0; color: #a6a6b0; font-size: var(--type-small); line-height: 1.5; text-align: center; }
  .close { position: fixed; top: 16px; right: 16px; display: grid; place-items: center; width: 46px; height: 46px; padding: 0; border: 1px solid #33333b; border-radius: 8px; background: #15151a; color: #aaaab3; cursor: pointer; }
  .close kbd { font: 400 var(--type-small)/var(--line-ui) var(--game-font); }
  button:focus-visible { outline: 2px solid #c0c0ca; outline-offset: 5px; }
  .sr-only { position: absolute; width: 1px; height: 1px; padding: 0; margin: -1px; overflow: hidden; clip-path: inset(50%); white-space: nowrap; border: 0; }
  @media (max-width: 600px) { .playground { --key-height: clamp(26px, 5dvh, 40px); padding-inline: 16px; } .stats { gap: clamp(12px, 5vw, 28px); } .stats > div { min-width: 48px; } .passage { font-size: var(--type-body); line-height: 1.7; } .key-row { gap: 4px; } .key { flex: 1 1 0; max-width: 36px; min-width: 0; border-radius: 8px; } .key.space { flex: none; width: 68%; max-width: none; } .instructions { gap: 20px; } .instructions button { font-size: var(--type-small); } }
  @media (max-height: 520px) { .playground { --key-height: 24px; padding-block: 12px; } .test { gap: 8px; } .passage { max-height: 4.5em; font-size: var(--type-body); line-height: 1.5; } .key { border-radius: 6px; border-bottom-width: 2px; font-size: var(--type-small); } .close { width: 32px; height: 32px; top: 8px; right: 8px; } }
  @media (prefers-reduced-motion: reduce) { .cursor::before { animation: none; } .key { transition: none; } }
</style>
