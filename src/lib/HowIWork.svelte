<script>
  /** @type {string | null} */
  let expanded = $state(null);
  const steps = [
    { title: 'Questions before mockups.', description: 'I start by understanding your business and what the design needs to achieve.' },
    { title: 'Honest estimates, kept promises.', description: 'I set clear timelines and flag delays early.' },
    { title: 'I take results personally.', description: 'I stay involved from the first idea to launch and help resolve issues.' },
    { title: 'Design with a job to do.', description: 'Every design should communicate clearly and serve a purpose.' }
  ];
</script>

<section class="process" id="how-i-work" aria-labelledby="process-title">
  <div class="inner">
    <div class="intro">
      <div><p class="process-title" id="process-title">Why I am applying to you.</p></div>
      <p class="summary">I start with the purpose, explore a few directions, and refine what works.</p>
    </div>
    <ol class="steps">
      {#each steps as step, index (step.title)}
        <li class:expanded={expanded === step.title}>
          <div class="step-copy"><h3>{step.title}</h3>{#if step.description}<p class="description" id={`process-description-${index}`}>{step.description}</p>{/if}</div>
          <button class="panel-toggle" type="button" aria-label={step.title} aria-expanded={expanded === step.title} aria-controls={`process-description-${index}`} onclick={() => expanded = expanded === step.title ? null : step.title}></button>
        </li>
      {/each}
    </ol>
  </div>
</section>

<style>
  .process { box-sizing: border-box; padding: clamp(48px, 6vw, 88px) 6%; background: var(--page-bg); color: var(--ink); font-family: var(--font-body); scroll-margin-top: 80px; }
  .inner { max-width: 1200px; margin-inline: auto; }
  .intro { display: grid; grid-template-columns: repeat(2, minmax(0, 1fr)); align-items: start; gap: 48px; }
  .process-title { margin: 0; font: 400 var(--type-body)/var(--line-card) var(--font-body); color: var(--text); }
  p { margin: 0; font-size: var(--type-body); line-height: var(--text-line-height); color: var(--text); }
  .summary { padding-top: 0; line-height: var(--line-card); }
  .steps { display: grid; grid-template-columns: repeat(4, minmax(0, 1fr)); gap: 16px; padding: 0; margin: 40px 0 0; list-style: none; }
  .steps li { position: relative; box-sizing: border-box; display: flex; align-items: center; min-height: 170px; padding: 24px; border: 1px solid var(--border); border-radius: 16px; background: var(--page-bg); }
  .step-copy { display: grid; width: 100%; }
  .step-copy h3, .step-copy .description { grid-area: 1 / 1; align-self: center; }
  h3 { margin: 0; font: 500 var(--type-body)/var(--line-card) var(--font-body); }
  h3 { opacity: 1; visibility: visible; transition: opacity 140ms ease 160ms, transform 250ms ease 160ms, visibility 0s 160ms; }
  .description { margin: 0; font-size: var(--type-body); line-height: var(--line-card); opacity: 0; visibility: hidden; transform: translateY(8px); transition: opacity 140ms ease, transform 200ms ease, visibility 0s 140ms; }
  .steps li:hover h3, .steps li:focus-within h3, .expanded h3 { opacity: 0; visibility: hidden; transform: translateY(-8px); transition: opacity 140ms ease, transform 200ms ease, visibility 0s 140ms; }
  .steps li:hover .description, .steps li:focus-within .description, .expanded .description { opacity: 1; visibility: visible; transform: none; transition: opacity 220ms ease 160ms, transform 300ms cubic-bezier(.22,1,.36,1) 160ms, visibility 0s 160ms; }
  .panel-toggle { position: absolute; inset: 0; width: 100%; border: 0; border-radius: inherit; background: transparent; cursor: pointer; }
  .panel-toggle:focus-visible { outline: 2px solid var(--muted); outline-offset: 4px; }
  @supports (animation-timeline: view()) { .steps li { animation: reveal linear both; animation-timeline: view(); animation-range: entry 0% entry 35%; } }
  @keyframes reveal { from { opacity: 0; transform: translateY(16px); } to { opacity: 1; transform: translateY(0); } }
  @media (max-width: 1100px) { .intro { gap: 32px; } .steps { grid-template-columns: repeat(2, minmax(0, 1fr)); } }
  @media (max-width: 600px) { .process { padding: 48px 24px; } .intro { grid-template-columns: 1fr; gap: 24px; } .summary { padding-top: 0; } .steps { grid-template-columns: 1fr; margin-top: 28px; } .steps li { padding: 20px; } }
  @media (prefers-reduced-motion: reduce) { .steps li { animation: none; } h3, .description, .steps li:hover h3, .steps li:focus-within h3, .expanded h3, .steps li:hover .description, .steps li:focus-within .description, .expanded .description { transition: none; transform: none; } }
</style>
