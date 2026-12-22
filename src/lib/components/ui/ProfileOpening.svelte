<script>
  import { onMount } from 'svelte';
  import { resolve } from '$app/paths';
  import { siDiscord, siLinkedin, siWhatsapp } from 'simple-icons';

  let time = $state('');
  onMount(() => {
    const clock = new Intl.DateTimeFormat('en-US', {
      timeZone: 'Asia/Manila', hour: 'numeric', minute: '2-digit', second: '2-digit'
    });
    const update = () => { time = clock.format(new Date()); };
    update();
    const timer = setInterval(update, 1000);
    return () => clearInterval(timer);
  });
</script>

<aside aria-label="Profile" class="text-entrance">
  <div class="intro">
    <h1>Lenard Lasala is a designer and AI specialist working across brand, web, and visual culture.</h1>
    <p>Learn more <a href={resolve('/information')}>about me</a>, explore my <a href={resolve('/playground')}>playground</a>, or <a href="mailto:lenardblasala@gmail.com">get in touch</a>.</p>
    <div class="socials">
      <a href="mailto:lenardblasala@gmail.com" aria-label="Email" title="Email">
        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" aria-hidden="true"><rect x="2" y="4" width="20" height="16" rx="2"/><path d="m3 6 9 7 9-7"/></svg>
      </a>
      <span role="img" aria-label="LinkedIn" title="LinkedIn"><svg viewBox="0 0 24 24" aria-hidden="true"><path fill="currentColor" d={siLinkedin.path}/></svg></span>
      <a href="https://wa.me/639922042859" aria-label="WhatsApp" title="WhatsApp"><svg viewBox="0 0 24 24" aria-hidden="true"><path fill="currentColor" d={siWhatsapp.path}/></svg></a>
      <a href="https://discord.com/users/1450816975419867200" target="_blank" rel="noopener noreferrer"
        aria-label="Discord" title="Discord">
        <svg viewBox="0 0 24 24" aria-hidden="true"><path fill="currentColor" d={siDiscord.path}/></svg>
      </a>
    </div>
  </div>
  <footer>
    <dl>
      <div><dt>Local time</dt><dd>{time} PHT</dd></div>
      <div><dt>Location</dt><dd>Philippines</dd></div>
    </dl>
  </footer>
</aside>

<style>
  aside {
    position: fixed;
    inset: var(--header-height) auto 0 var(--edge);
    width: calc(var(--rail) - 2 * var(--edge));
    display: flex;
    flex-direction: column;
    justify-content: space-between;
    overflow: auto;
    gap: 32px;
    font: 400 14px/20px "SF Pro Display", -apple-system, BlinkMacSystemFont, "Helvetica Neue", Arial, sans-serif;
    letter-spacing: .02em;
  }
  .intro { max-width: 360px; }
  h1, p { max-width: 360px; }
  h1, p { margin: 0; font: inherit; letter-spacing: inherit; }
  p { margin-top: 16px; }
  a { color: inherit; text-underline-offset: 2px; transition: opacity var(--quick); }
  a:hover { opacity: .55; }
  .socials { display: flex; gap: 12px; margin-top: 18px; }
  .socials a, .socials span { display: grid; place-items: center; height: 32px; }
  svg { width: 17px; }
  footer { padding-bottom: 20px; }
  dl { color: #717171; margin: 0; border-bottom: 1px solid var(--border); }
  dl div { display: flex; justify-content: space-between; align-items: center; padding: 8px 0; border-top: 1px solid var(--border); }
  dt { font: var(--type-home-meta)/1.4 var(--font-mono); text-transform: uppercase; }
  dd { margin: 0; color: var(--ink); font-size: var(--type-home-meta); }
  @media (max-width: 760px) {
    aside { position: static; margin: 10px var(--edge) 18px; width: auto; gap: 16px; }
    h1, p { max-width: none; }
    footer { padding: 0; }
    dl { display: flex; justify-content: space-between; margin: 0; }
    dl div { gap: 8px; border: 0; }
    dt { font-size: var(--type-home-meta); }
  }
</style>
