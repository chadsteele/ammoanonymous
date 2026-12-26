<script>
  import Gunsight from './Gunsight.svelte';

  let { hidden = false, navigate } = $props();
</script>

<section class="hero" data-page="home" {hidden} aria-labelledby="hero-title">
  <div class="container hero-content">
    <div>
      <p class="eyebrow">Life, Liberty, and Responsibility</p>
      <h1 id="hero-title">Courage doesn't carry.</h1>
      <h2>Safe families start with safe people. </h2>
       <h2>Guns don't make you safe or safer.</h2>
      <p class="hero-copy">A space for honest conversations, mindful choices, and a safer way forward</p>
      <div class="button-row">
        <a class="button" href="/advocacy" onclick={navigate}>Join the circle <span class="arrow" aria-hidden="true">→</span></a>
        <a class="button button-outline" href="/get-help" onclick={navigate}>Find a chapter <span class="arrow" aria-hidden="true">→</span></a>
      </div>
    </div>
    <Gunsight>
      <img class="hero-image" src="/hero-family.jpg" alt="A parent with two children in a sunlit field" width="612" height="403">
    </Gunsight>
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

<style>
  .hero :focus-visible { outline-color: var(--gold-light); }
  .hero { position: relative; overflow: hidden; background: #23343e; color: white; }
  .hero::before { content: ""; position: absolute; inset: 0; background: radial-gradient(ellipse at 75% 40%, rgba(116,139,145,.26), transparent 35%), linear-gradient(90deg, #101d27 0%, #1a2a34 50%, #30444d 100%); }
  .hero::after { content: ""; position: absolute; right: -12%; top: -48%; width: 67%; aspect-ratio: 1; border: 1px solid rgba(255,255,255,.06); border-radius: 50%; box-shadow: 0 0 0 80px rgba(255,255,255,.018), 0 0 0 160px rgba(255,255,255,.015), 0 0 0 240px rgba(255,255,255,.012); pointer-events: none; }
  .hero .container { max-width: 1036px; }
  .hero-content { position: relative; z-index: 1; min-height: 555px; display: grid; grid-template-columns: minmax(0, 1.2fr) minmax(0, 1fr); align-items: center; gap: 40px; padding-block: 82px 95px; }
  .hero-image { display: block; width: 100%; height: auto; }
  .hero .eyebrow { color: var(--gold-light); display: flex; align-items: center; gap: 10px; text-transform: none; font-size:large }
  .hero .eyebrow::before { content: ""; width: 28px; height: 2px; background: var(--gold-light); }
  h1 { max-width: 760px; margin-bottom: 20px; font-size: clamp(46px, 5.2vw, 72px); font-weight: 900; line-height: .99; letter-spacing: -.025em; text-transform: none; }
  .hero-copy { max-width: 520px; margin-bottom: 30px; color: #d0d9d9; font-size: 15px; line-height: 1.75; }
  .button-row { display: flex; flex-wrap: wrap; gap: 12px; }
  .button-outline { border-color: rgba(255,255,255,.65); background: transparent; color: white; }
  .button-outline:hover { background: rgba(255,255,255,.1); }
  .hero-bottom { position: relative; z-index: 1; background: rgba(10,20,28,.76); border-top: 1px solid rgba(255,255,255,.12); }
  .stats { display: grid; grid-template-columns: repeat(4, 1fr); }
  .stat { min-height: 107px; padding: 23px 24px 20px; border-right: 1px solid rgba(255,255,255,.14); }
  .stat:first-child { padding-left: 0; }
  .stat:last-child { border-right: 0; }
  .stat strong { display: block; margin-bottom: 7px; font-family: var(--display); font-size: 29px; line-height: 1; }
  .stat span { color: var(--gold-light); font-size: 9px; font-weight: 800; letter-spacing: .12em; line-height: 1.4; }
  .stat-note { margin: 0; padding-bottom: 13px; color: #aebabb; font-size: 10px; }
  @media (max-width: 800px) {
    .hero-content { grid-template-columns: 1fr; gap: 36px; }
    .hero-content > :global(.gunsight) { max-width: 612px; }
  }
  @media (max-width: 600px) {
    .hero-content { min-height: 490px; padding-block: 70px; }
    h1 { font-size: clamp(42px, 11vw, 62px); }
    .hero-copy { font-size: 14px; }
    .stats { grid-template-columns: repeat(2, 1fr); }
    .stat { min-height: 92px; padding: 20px 12px; border-bottom: 1px solid rgba(255,255,255,.14); }
    .stat:first-child, .stat:nth-child(3) { padding-left: 0; }
    .stat:nth-child(2) { border-right: 0; }
    .stat:nth-child(3), .stat:nth-child(4) { border-bottom: 0; }
    .stat strong { font-size: 25px; }
  }
</style>
