<script>
  import { siLinkedin, siWhatsapp, siTelegram } from 'simple-icons';
</script>

<div id="closing" class="footer-space" aria-hidden="true"></div>
<footer class="closing" aria-label="Contact and footer navigation">
  <div class="footer-inner">
    <div class="footer-main">
      <div class="identity">
        <h2>Looks like a match?</h2>
        <nav aria-label="Footer navigation">
          <a class="secondary" href="#home">Back to top</a>
        </nav>
      </div>
      <div class="contact">
        <p>For work, collabs &amp; everything<br />else, reach me at</p>
        <a class="email" href="mailto:lenardblasala@gmail.com">
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><rect x="3" y="5" width="18" height="14" rx="2"/><path d="m4 6 8 7 8-7"/></svg>
          <span>lenardblasala@gmail.com</span>
        </a>
        <div class="socials" aria-label="Social profiles">
          <a href="https://www.linkedin.com/in/lasalalenard116/" target="_blank" rel="noopener noreferrer" aria-label="Lenard on LinkedIn" title="LinkedIn"><svg viewBox="0 0 24 24" aria-hidden="true"><path d={siLinkedin.path}/></svg></a>
          <a href="https://wa.me/639922042859" target="_blank" rel="noopener noreferrer" aria-label="Message Lenard on WhatsApp" title="WhatsApp"><svg viewBox="0 0 24 24" aria-hidden="true"><path d={siWhatsapp.path}/></svg></a>
          <button type="button" disabled aria-label="Telegram link coming soon" title="Telegram link coming soon"><svg viewBox="0 0 24 24" aria-hidden="true"><path d={siTelegram.path}/></svg></button>
        </div>
      </div>
    </div>
  </div>
</footer>

<style>
  .footer-space { height: 320px; pointer-events: none; }
  .closing { box-sizing: border-box; position: fixed; inset: auto 0 0; z-index: 0; height: 320px; padding: 52px 6% 28px; background: #101011; color: #eeeeef; font-family: var(--font-body); }
  /* Extend the footer background behind the rounded home page corners. */
  .closing::before {
    content: '';
    position: absolute;
    inset: -32px 0 100%;
    background: inherit;
    pointer-events: none;
  }
  .footer-inner { max-width: 1600px; margin-inline: auto; height: 100%; display: flex; flex-direction: column; justify-content: space-between; }
  .footer-main { display: flex; justify-content: space-between; gap: 40px; }
  h2 { margin: 0; font: 600 var(--type-section)/var(--line-heading) var(--font-heading); }
  p { margin: 0; color: #929298; font: 400 var(--type-body)/var(--line-card) var(--font-body); }
  nav { display: flex; flex-wrap: wrap; gap: 12px; margin-top: 28px; }
  nav a { box-sizing: border-box; display: inline-flex; align-items: center; justify-content: center; min-height: 44px; padding: 12px 22px; border: 1px solid; border-radius: 8px; transition: background 200ms, border-color 200ms, transform 250ms cubic-bezier(.22,1,.36,1); }
  .secondary { background: transparent; color: #f4f4ef; border-color: #63646b; }
  nav .secondary:hover { background: #24252a; border-color: #a0a1a7; }
  nav a:hover { text-decoration: none; transform: translateY(-2px); }
  nav a { font: 400 var(--type-small)/var(--line-ui) var(--font-body); }
  a { color: inherit; text-decoration: none; }
  a:hover { color: #fff; text-decoration: underline; text-underline-offset: 5px; }
  a:focus-visible { outline: 2px solid #eee; outline-offset: 5px; }
  .contact { padding-top: 2px; }
  .email { display: flex; align-items: center; gap: 12px; margin-top: 12px; font: 500 var(--type-body)/var(--line-ui) var(--font-body); }
  .email svg { width: 20px; height: 20px; flex-shrink: 0; }
  .socials { display: flex; align-items: center; gap: 8px; margin: 12px 0 0 -12px; }
  .socials a, .socials button { display: inline-flex; align-items: center; justify-content: center; width: 44px; height: 44px; padding: 0; border: 0; background: transparent; color: #b8b8bf; transition: color 180ms; }
  .socials a:hover { color: #fff; }
  .socials svg { width: 20px; height: 20px; fill: currentColor; }
  .socials button:disabled { opacity: .45; cursor: default; }
  .email span { overflow-wrap: anywhere; }
  @media (max-width: 760px), (max-height: 500px) and (max-width: 1000px) {
    .footer-space { display: none; }
    .closing { position: relative; height: auto; padding: 36px 24px calc(64px + env(safe-area-inset-bottom)); }
    .footer-main { flex-direction: column; gap: 28px; }
    .contact p br { display: none; }
    nav { margin-top: 16px; }
    .contact, .identity { min-width: 0; }
    .email { gap: 8px; }
  }
  @media (prefers-reduced-motion: reduce) { .footer-space { display: none; } .closing { position: relative; } nav a { transition: none; } nav a:hover { transform: none; } }
</style>
