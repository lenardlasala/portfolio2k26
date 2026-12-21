<section id="about" class="profile-opening" aria-labelledby="intro-title">
  <h1 id="intro-title" class="text-entrance">
    <span>Leio Lasala is a designer and</span>
    <span>AI specialist working across brand,</span>
    <span>web, and visual culture</span>
  </h1>
</section>

<style>
  .profile-opening {
    padding-block: 81px 64px;
    padding-inline: max(var(--portfolio-gutter), env(safe-area-inset-left))
      max(var(--portfolio-gutter), env(safe-area-inset-right));
  }

  h1 {
    max-inline-size: 430px;
    margin: 0;
    font: 500 var(--type-intro)/var(--line-intro) var(--font-intro);
    letter-spacing: var(--intro-letter-spacing);
    text-wrap: pretty;
    -webkit-font-smoothing: antialiased;
  }

  @media (min-width: 761px) {
    h1 span { display: block; }
  }

  @media (max-width: 760px) {
    .profile-opening { padding-block: 46px 60px; }
  }
</style>
