<script lang="ts">
  import TypingPlayground from './TypingPlayground.svelte';

  let playground: TypingPlayground;
</script>

<button type="button" aria-haspopup="dialog" onclick={() => playground.open()}>
  Typing game
</button>

<TypingPlayground bind:this={playground} />

<style>
  button {
    padding: 10px 16px;
    border: 1px solid var(--muted);
    border-radius: 4px;
    background: transparent;
    color: var(--ink);
    cursor: pointer;
  }

  button:hover { background: var(--surface); }
</style>
