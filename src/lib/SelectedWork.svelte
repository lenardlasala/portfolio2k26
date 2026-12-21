<script lang="ts">
  import { asset } from '$app/paths';
  import Work from './Work.svelte';

  const projects = [
    {
      name: 'Serenova Health',
      code: 'SH',
      category: 'Brand identity, 2026',
      details: 'I designed business cards and signage for Serenova Health in Los Angeles, pairing a soft green wordmark with a compact monogram.',
      images: [
        { src: asset('assets/serenova-health-logo.png'), alt: 'Serenova Health wordmark', style: 'logo' },
        { src: asset('assets/serenova-health-sign.png'), alt: 'Monogram on a dark green exterior sign' },
        { src: asset('assets/serenova.png'), alt: 'Serenova Health business card against a corduroy shirt' },
        { src: asset('assets/serenova-health-business-cards-sage.png'), alt: 'Front and back of the business cards on sage stone', style: 'inset' }
      ]
    },
    {
      name: 'Bora',
      code: 'BORA',
      category: 'Ad design, 2025–26',
      details: 'I created AI-assisted ads for Bora Cayenne Pepper, from product spotlights to flash sales and payday campaigns.',
      images: [
        { src: asset('assets/bora-ad.png'), alt: 'Bora cayenne pepper offer with sliced peppers' },
        { src: asset('assets/bora-flash-sale.png'), alt: 'Bora 24-hour flash sale' },
        { src: asset('assets/bora-product-spotlight.png'), alt: 'Product spotlight on the cayenne pepper formula' },
        { src: asset('assets/bora-product-hands.png'), alt: 'Hands holding a red Bora pouch' },
        { src: asset('assets/bora-payday-sale.png'), alt: 'Bora payday sale' },
        { src: asset('assets/bora-last-chance.png'), alt: 'Last chance promotion for two pouches' }
      ],
      posters: true
    },
    {
      name: 'Sports',
      code: 'SPORT',
      category: 'Poster design',
      details: 'A series of sports posters exploring movement through motion blur, dramatic lighting and typography.',
      images: [
        { src: asset('assets/marvin-rosas.png'), alt: 'Marvin Rosas in a red San Juan Football Club poster' },
        { src: asset('assets/sports-motion.png'), alt: 'Black and white photograph of an athlete in motion' },
        { src: asset('assets/alpha-fly.jpg'), alt: 'Nike Alpha Fly 3 running shoe poster' },
        { src: asset('assets/adizero-evo-sl.jpg'), alt: 'Adidas Adizero Evo SL running shoe poster' }
      ],
      posters: true
    },
    {
      name: 'Blak Deals',
      code: 'BLAK',
      category: 'Motion design',
      details: 'A short logo animation for Blak Deals, presented on a laptop screen.',
      images: [{ src: asset('assets/blak-deals-poster.png'), alt: 'Blak Deals logo animation', video: asset('assets/blak-deals-loop.mp4') }]
    }
  ];
</script>

<section id="work" aria-label="Selected work">
  {#each projects as project, index (project.code)}
    <Work {project} first={index === 0} />
  {/each}
</section>

<style>
  section {
    display: grid;
    gap: clamp(64px, 7vw, 108px);
    padding-bottom: 100px;
    scroll-margin-top: var(--nav-height);
  }
</style>
