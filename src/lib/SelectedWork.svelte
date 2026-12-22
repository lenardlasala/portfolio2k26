<script>
  import { asset } from '$app/paths';
  import ProjectGallery from './components/ui/ProjectGallery.svelte';

  const projects = [
    {
      name: 'Bora™',
      category: 'Ad design, 2026',
      description: 'Meta Ad Campaign',
      label: 'Bora campaign',
      logo: { src: asset('assets/bora-logo-cover-hd.png'), alt: 'Bora wordmark on a pale gray background', padded: true },
      images: [
        { src: asset('assets/bora-campaign-formula-square.png'), alt: 'Bora all-in-one cayenne pepper campaign creative' },
        { src: asset('assets/bora-campaign-last-chance.png'), alt: 'Bora last chance offer with two cayenne pepper pouches' },
        { src: asset('assets/bora-campaign-basket.png'), alt: 'Bora cayenne pepper pouches above a red shopping basket' }
      ]
    },
    {
      name: 'Sulong',
      category: 'App design',
      description: 'App icon and mobile mockup',
      label: 'Sulong details',
      logo: { src: asset('assets/sulong-wordmark.png'), alt: 'Sulong wordmark' },
      images: [
        { src: asset('assets/sulong-phone-mockup-v2.png'), alt: "Sulong's gold running figure app icon on an angled iPhone home screen" },
        { src: asset('assets/sulong-runner.png'), alt: 'Gold Sulong logo over a blurred runner in grayscale' }
      ]
    }
  ];
</script>

<section id="work" aria-label="Selected work" tabindex="-1">
  {#each projects as project, index (project.name)}
    <ProjectGallery {project} first={index === 0} />
  {/each}
</section>

<style>
  section {
    display: grid;
    padding-top: 48px;
    padding-inline: max(var(--portfolio-gutter), env(safe-area-inset-left))
      max(var(--portfolio-gutter), env(safe-area-inset-right));
    gap: var(--section-space);
    scroll-margin-top: var(--header-height);
  }
  section:focus { outline: none; }
  @media (max-width: 760px) {
    section { padding-top: 24px; }
  }
</style>
