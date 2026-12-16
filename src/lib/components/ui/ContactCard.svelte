<script>
  import { asset } from '$app/paths';
  /** @type {HTMLDialogElement} */
  let dialog;
  export function open() { dialog.showModal(); }
</script>

<dialog bind:this={dialog} aria-labelledby="card-name" onclick={(event) => { if (event.target === dialog) dialog.close(); }}>
  <article class="card" style:--paper-texture={`url("${asset('assets/cotton-paper.svg')}")`}>
    <header>
      <h2 id="card-name">Lenard</h2>
      <p class="role">Multimedia Specialist &amp; Web Designer</p>
      <p class="tagline">Modern graphics · Social media content</p>
    </header>
    <div class="details">
      <div class="contact-row"><span>E.</span><a href="mailto:lenardblasala@gmail.com">lenardblasala@gmail.com</a></div>
      <div class="contact-row"><span>P.</span><a href="https://wa.me/639922042859" target="_blank" rel="noopener">+63 992 204 2859</a></div>
    </div>
    <footer><span>Legazpi, Philippines</span><span>GitHub<br /><small>Coming soon</small></span><span>LinkedIn<br /><small>Coming soon</small></span><span>Design with<br />intention.</span></footer>
  </article>
</dialog>

<style>
  dialog { box-sizing: border-box; width: min(560px, calc(100vw - 48px)); max-height: calc(100dvh - 64px); padding: 0; border: 1px solid; border-color: #faf9f2 #d0cec3 #bab8ad #e9e7de; color: #26251f; background: #eee8da; border-radius: 1px 2px 1px 1px; box-shadow: 0 1px 2px rgb(40 34 20 / 18%), 0 12px 32px rgb(40 34 20 / 16%); overflow: auto; opacity: 0; transform: translateY(16px); transition: opacity 280ms ease, transform 420ms cubic-bezier(.22,1,.36,1), display 420ms allow-discrete, overlay 420ms allow-discrete; }
  dialog[open] { opacity: 1; transform: translateY(0); }
  @starting-style { dialog[open] { opacity: 0; transform: translateY(16px); } }
  dialog::backdrop { background: rgb(30 29 26 / 16%); backdrop-filter: blur(5px); -webkit-backdrop-filter: blur(5px); }
  .card { position: relative; isolation: isolate; font-family: var(--font-body); background: linear-gradient(125deg, #f5f4ee, #e3e2db); box-shadow: inset 0 0 1px rgb(255 255 255 / 65%); text-shadow: 0 1px 0 rgb(255 255 255 / 85%), 0 -0.5px 0 rgb(0 0 0 / 25%); }
  .card::before { content: ''; position: absolute; inset: 0; z-index: -1; pointer-events: none; opacity: .85; mix-blend-mode: multiply; background-image: var(--paper-texture); background-size: 240px 240px; }
  header { padding: 30px 28px 20px; text-align: center; text-transform: uppercase; }
  p, h2 { margin: 0; }
  h2 { margin: 0 0 3px; font: 500 var(--type-section)/var(--line-heading) var(--font-heading); letter-spacing: normal; }
  .role { font: 500 var(--type-small)/var(--line-ui) var(--font-heading); }
  .tagline { margin-top: 16px; font: 400 var(--type-small)/var(--line-ui) var(--font-body); }
  .details { display: grid; gap: 6px; width: min(340px, calc(100% - 56px)); margin: 0 auto; padding: 4px 0 27px; font: 400 var(--type-small)/var(--line-ui) var(--font-body); }
  .contact-row { display: grid; grid-template-columns: 42px minmax(0, 1fr); gap: 12px; }
  .contact-row a { color: inherit; text-decoration: none; overflow-wrap: anywhere; }
  .contact-row a:hover { text-decoration: underline; text-underline-offset: 4px; }
  small { color: #757165; font-size: var(--type-small); }
  footer { display: flex; justify-content: space-between; flex-wrap: wrap; gap: 8px 20px; border-top: 1px solid #c9c6bd; padding: 10px 20px; font: 400 var(--type-small)/var(--line-ui) var(--font-body); }
  a:focus-visible { outline: 2px solid currentColor; outline-offset: 3px; }
  @media (max-width: 480px) { header { padding: 28px 20px 22px; } footer { padding-inline: 20px; } }
  @media (prefers-reduced-motion: reduce) { dialog { transition: none; } dialog[open] { transform: none; } }
</style>
