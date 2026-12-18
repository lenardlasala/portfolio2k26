<script>
  import { onDestroy } from 'svelte';
  import { siLinkedin, siWhatsapp, siTelegram, siDiscord } from 'simple-icons';

  const contactEmail = 'lenardblasala@gmail.com';
  let copyState = $state('');
  /** @type {ReturnType<typeof setTimeout> | undefined} */
  let copyTimer;

  onDestroy(() => clearTimeout(copyTimer));

  async function copyEmail() {
    clearTimeout(copyTimer);
    try {
      await navigator.clipboard.writeText(contactEmail);
      copyState = 'Copied';
    } catch {
      copyState = 'Copy unavailable';
    }
    copyTimer = setTimeout(() => { copyState = ''; }, 2000);
  }
</script>

<div class="contact">
  <header>
    <p>You’ve got something that matters. I am here to take it further — with care, clarity, and the kind of outcome that makes you smile in disbelief. Tell me what’s on your mind, and I'll get back within 24 hours.</p>
    <h2 id="opening-contact-title">Let’s make it happen.</h2>
  </header>

  <div class="details">
    <div class="email-row">
      <a href={`mailto:${contactEmail}`} class="email">
        <svg viewBox="0 0 24 24" aria-hidden="true"><rect x="2" y="4.5" width="20" height="15" rx="2"/><path d="m3 6 9 7 9-7"/></svg>
        <span>{contactEmail}</span>
      </a>
      <div class="copy-wrap">
        <button class="copy" type="button" aria-label="Copy email address" onclick={copyEmail}>
          <svg viewBox="0 0 24 24" aria-hidden="true"><rect x="7" y="3" width="13" height="16" rx="2"/><path d="M16 19v2H4V7h3"/></svg>
        </button>
        <span class="copy-status" class:visible={Boolean(copyState)} role="status" aria-atomic="true">{copyState}</span>
      </div>
    </div>
    <div class="socials" role="group" aria-label="Social profiles">
      <a href="https://www.linkedin.com/in/lasalalenard116/" target="_blank" rel="noopener noreferrer" aria-label="Lenard on LinkedIn"><svg viewBox="0 0 24 24" aria-hidden="true"><path d={siLinkedin.path}/></svg></a>
      <a href="https://wa.me/639922042859" target="_blank" rel="noopener noreferrer" aria-label="Message Lenard on WhatsApp"><svg viewBox="0 0 24 24" aria-hidden="true"><path d={siWhatsapp.path}/></svg></a>
      <button type="button" disabled aria-label="Telegram link coming soon" title="Telegram link coming soon"><svg viewBox="0 0 24 24" aria-hidden="true"><path d={siTelegram.path}/></svg></button>
      <button type="button" disabled aria-label="Discord link coming soon" title="Discord link coming soon"><svg viewBox="0 0 24 24" aria-hidden="true"><path d={siDiscord.path}/></svg></button>
    </div>
  </div>

  <a class="book-call" href={`mailto:${contactEmail}?subject=Call%20request`} aria-label="Book a call by email">
    Book a call
    <svg viewBox="0 0 24 24" aria-hidden="true"><rect x="3" y="5" width="18" height="16" rx="2"/><path d="M3 10h18M7 2v6M17 2v6"/></svg>
  </a>
</div>

<style>
  .contact {
    color: #f4f4f5;
    font-family: var(--font-body);
    padding: 4px;
  }

  header p, h2 {
    margin: 0;
    font: 600 var(--type-section)/var(--line-heading) var(--font-body);
    letter-spacing: var(--heading-letter-spacing);
  }

  header p { max-width: 560px; color: #9d9d9d; }
  h2 { margin-top: 22px; }
  .details { margin-top: 24px; }

  .email-row { display: flex; align-items: center; gap: 8px; }
  .email { display: flex; align-items: center; gap: 10px; min-width: 0; color: inherit; text-decoration: none; font-size: var(--type-body); font-weight: 400; line-height: var(--line-ui); letter-spacing: normal; }
  .email span { overflow-wrap: anywhere; }
  svg { flex: none; width: 18px; height: 18px; fill: none; stroke: currentColor; stroke-width: 1.7; stroke-linecap: round; stroke-linejoin: round; }
  .copy-wrap { position: relative; flex: none; }
  .copy { display: grid; place-items: center; width: 36px; height: 36px; padding: 0; border: 0; border-radius: 6px; color: #b5b5bb; background: transparent; cursor: pointer; }
  .copy:hover { background: #252528; }
  .copy-status {
    position: absolute;
    bottom: calc(100% + 8px);
    left: 50%;
    padding: 6px 10px;
    border: 1px solid #3a3a40;
    border-radius: 6px;
    background: #242427;
    color: #eeeef1;
    font: 400 var(--type-small)/var(--line-ui) var(--font-body);
    white-space: nowrap;
    pointer-events: none;
    opacity: 0;
    transform: translate(-50%, 3px);
    transition: opacity 150ms ease, transform 180ms ease;
  }
  .copy-status.visible { opacity: 1; transform: translate(-50%, 0); }

  .socials { display: flex; gap: 16px; margin-top: 12px; }
  .socials a, .socials button { display: grid; place-items: center; width: 36px; height: 36px; padding: 4px; box-sizing: border-box; border: 0; color: #e5e5e8; background: transparent; border-radius: 5px; }
  .socials svg { width: 20px; height: 20px; fill: currentColor; stroke: none; }
  .socials button:disabled { color: #b5b5b9; cursor: default; }
  .book-call { display: inline-flex; align-items: center; justify-content: center; gap: 8px; min-height: 40px; padding: 0 16px; margin-top: 24px; border-radius: 999px; background: linear-gradient(130deg, #29292c, #242427); color: inherit; font-size: var(--type-body); font-weight: 400; line-height: var(--line-ui); letter-spacing: normal; text-decoration: none; }
  .book-call svg { width: 16px; height: 16px; }
  a, button { transition: color 180ms ease, background-color 180ms ease; }
  a:hover, .copy:hover { color: #fff; }
  .socials a:hover { background: #252528; }
  .book-call:hover { background: #353539; }
  :focus-visible { outline: 2px solid #b9b9be; outline-offset: 5px; }

  @media (max-width: 760px), (pointer: coarse) {
    .copy, .socials a, .socials button { width: 44px; height: 44px; }
    .book-call { min-height: 44px; }
    .email { gap: 8px; }
    .socials { gap: 12px; }
    .copy-status { left: auto; right: 0; transform: translateY(3px); }
    .copy-status.visible { transform: translateY(0); }
  }

  @media (prefers-reduced-motion: reduce) {
    a, button, .copy-status { transition: none; }
  }
</style>

