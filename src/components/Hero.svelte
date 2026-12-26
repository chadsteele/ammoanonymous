<script>
  let { hidden = false, navigate } = $props();
</script>

<section class="hero" data-page="home" {hidden} aria-labelledby="hero-title">
  <div class="container hero-content">
    <p class="eyebrow">Courage doesn't Carry</p>
    <h1 id="hero-title">Protecting clarity and enabling all Americans to exercise freedom responsibly.</h1>
    <p class="hero-copy">A space for honest conversations, mindful choices, and a safer way forward—together.</p>
    <div class="button-row">
      <a class="button" href="/advocacy" onclick={navigate}>Join the circle <span class="arrow" aria-hidden="true">→</span></a>
      <a class="button button-outline" href="/get-help" onclick={navigate}>Find a chapter <span class="arrow" aria-hidden="true">→</span></a>
    </div>
  </div>
  <div class="hero-bottom">
    <div class="container">
      <div class="stats">
        <div class="stat"><strong>1871</strong><span>FOUNDED BY VETERANS</span></div>
        <div class="stat"><strong>125,000+</strong><span>CERTIFIED PEER MENTORS</span></div>
        <div class="stat"><strong>1 Million+</strong><span>MINDFULNESS HOURS LOGGED</span></div>
        <div class="stat"><strong>50 States</strong><span>LOCAL SUPPORT NETWORKS</span></div>
      </div>
      <p class="stat-note">Illustrative figures only—not actual organizational statistics.</p>
    </div>
  </div>
</section>
