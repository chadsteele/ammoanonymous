<script>
  let { hidden = false } = $props();
</script>

<section class="section science" data-page="science" {hidden} aria-labelledby="science-title">
  <div class="container">
    <div class="section-top">
      <div class="section-heading"><p class="eyebrow">Understanding the why</p><h2 id="science-title">Knowledge is a powerful first step.</h2></div>
      <p class="section-lead">Explore some of the physical and psychological factors that can shape our relationship with fear and safety.</p>
    </div>
    <div class="cards">
      <article class="card"><span class="card-number">01 / THE RESPONSE</span><h3>Adrenaline &amp; cortisol</h3><p>Stress hormones help us respond to threats. When stress persists, heightened vigilance can make it harder to feel safe or assess situations calmly.</p></article>
      <article class="card"><span class="card-number">02 / THE PATTERN</span><h3>Behavioral addiction</h3><p>Reward and relief can reinforce repetitive behavior. Compulsive acquisition can be distressing; a qualified clinician can help assess individual patterns.</p></article>
      <article class="card"><span class="card-number">03 / THE EXPOSURE</span><h3>Lead &amp; neurotoxicity</h3><p>Lead from ammunition and firing ranges can harm the nervous system, affecting mood and cognition. Lead is toxic and can be chemically addictive.</p></article>
      <article class="card"><span class="card-number">04 / THE MIND</span><h3>Fear &amp; perception</h3><p>Scelerophobia is the irrational fear of strangers, crime or criminals. Paranoid sceleraphobia plus homicidal ideation is a mental disease, addiction and rationale for all who carry.  It is not courage.</p></article>
    </div>
    <p class="resource-line">Learn more: <a class="text-link" href="https://www.cdc.gov/niosh/lead/prevention/index.html">CDC: preventing lead exposure</a> · <a class="text-link" href="https://www.nimh.nih.gov/health/topics/anxiety-disorders">NIMH: anxiety disorders</a></p>
  </div>
</section>

<style>
  .science { background: #e9edeb; }
  .science .card { background: rgba(255,255,255,.65); border-color: #d2dad6; }
  .science .card-number { margin-bottom: 30px; }
  @media (max-width: 600px) {
    .science .card-number { margin-bottom: 22px; }
  }
</style>
