<script>
  import Roadmap from './Roadmap.svelte';
  import { asset } from '$app/paths';
  import { siJavascript, siHtml5, siCss3, siBootstrap, siTailwindcss, siReact, siPython, siPhp, siNodedotjs, siWordpress, siWoocommerce, siElementor, siVisualstudiocode, siGithub, siCanva, siAdobelightroom, siFigma } from 'simple-icons';


  const groups = [
    { title: 'Front-End', items: [{ name: 'JavaScript', path: siJavascript.path }, { name: 'HTML', path: siHtml5.path }, { name: 'CSS', path: siCss3.path }] },
    { title: 'Frameworks & Libraries', items: [{ name: 'React', path: siReact.path }, { name: 'Tailwind CSS', path: siTailwindcss.path }, { name: 'Bootstrap', path: siBootstrap.path }] },
    { title: 'Back-End', items: [{ name: 'Python', path: siPython.path }, { name: 'PHP', path: siPhp.path }, { name: 'Node.js', path: siNodedotjs.path }] },
    { title: 'Design Tools', items: [{ name: 'Canva', path: siCanva.path }, { name: 'Lightroom', path: siAdobelightroom.path }, { name: 'Figma', path: siFigma.path }] },
    { title: 'CMS & Platforms', items: [{ name: 'WordPress', path: siWordpress.path }, { name: 'WooCommerce', path: siWoocommerce.path }, { name: 'Elementor', path: siElementor.path }] },
    { title: 'Dev Tools & AI', items: [{ name: 'VS Code', path: siVisualstudiocode.path }, { name: 'Git / GitHub', path: siGithub.path }, { name: 'ChatGPT', image: asset('assets/software/chatgpt.png') }] }
  ];
</script>

<section class="resume" id="profile" aria-label="Experience and skills" tabindex="-1">
  <div class="about-inner">
    <div class="roadmap-block"><Roadmap /></div>
    <section class="content-section" aria-labelledby="skills-title"><h2 id="skills-title">Tech Stack</h2>
            <div class="skill-groups">
              {#each groups as group (group.title)}
                <section class="skill-group"><h3>{group.title}</h3><ul class="skills">{#each group.items as item (item.name)}<li><span class="skill-name">{item.name}</span>{#if 'image' in item}<img src={item.image} alt="" width="32" height="32" />{:else}<svg class="tech-logo" viewBox="0 0 24 24" aria-hidden="true"><path d={item.path} /></svg>{/if}</li>{/each}</ul></section>
              {/each}
            </div>
    </section>
  </div>
</section>

<style>
  .roadmap-block + .content-section { margin-top: clamp(32px, 4vw, 48px); }
  h2 { margin: 0 0 28px; font: 500 var(--type-section)/var(--line-heading) var(--font-heading); letter-spacing: var(--heading-letter-spacing); }
  @supports (animation-timeline: view()) { .content-section { animation: section-enter linear both; animation-timeline: view(); animation-range: entry 0% entry 35%; } }
  @keyframes section-enter { from { opacity: 0; transform: translateY(24px); } to { opacity: 1; transform: none; } }
  @media (prefers-reduced-motion: reduce) { .content-section { animation: none; } }
  .resume { box-sizing: border-box; min-height: calc(100dvh - var(--nav-height, 56px)); padding: 0 6% 64px; color: var(--ink); font-family: var(--font-body); scroll-margin-top: var(--nav-height, 56px); }
  .resume:focus { outline: none; }
  .about-inner { width: min(100%, 1100px); margin-inline: auto; }
  h3 { margin: 0 0 18px; font: 500 var(--type-body)/var(--line-card) var(--font-body); }
  ul { margin: 0; padding: 0; list-style: none; }
  .skill-groups { display: grid; grid-template-columns: repeat(3, minmax(0, 1fr)); align-items: start; gap: 40px 24px; }
  .skill-group h3 { margin-bottom: 18px; text-align: center; }
  .skills { display: flex; flex-wrap: wrap; justify-content: center; gap: 24px 16px; }
  .skills li { display: grid; grid-template-rows: 18px 32px; justify-items: center; align-items: center; text-align: center; gap: 10px; width: 84px; min-width: 0; }
  .skill-name { font-size: var(--type-small); line-height: var(--line-ui); white-space: nowrap; color: var(--muted); }
  .skills img { width: 32px; height: 32px; object-fit: contain; filter: grayscale(1); opacity: .65; }
  .tech-logo { width: 32px; height: 32px; fill: var(--icon); }
  @media (max-width: 1100px) { .skill-groups { grid-template-columns: repeat(2, minmax(0, 1fr)); } }
  @media (max-width: 600px) { .resume { padding: 0 24px 48px; } .skill-groups { grid-template-columns: 1fr; gap: 32px; } }
</style>
