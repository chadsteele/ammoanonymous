<script>
  import { onMount } from 'svelte';
  import DataRow from './DataRow.svelte';
  import Gunsight from './Gunsight.svelte';

  let { hidden = false, navigate } = $props();

  let now = $state(Date.now());
  let year = $derived(new Date(now).getFullYear());
  let ratio = $derived((now - new Date(year, 0, 1).getTime()) /
    (new Date(year + 1, 0, 1).getTime() - new Date(year, 0, 1).getTime()));
  let stats = $derived([
    { value: Math.round(45000 * ratio), label: 'Gun Deaths' },
    { value: Math.round(30000 * ratio), label: 'Suicides' },
    { value: Math.round(15000 * ratio), label: 'Homicides' },
    { value: Math.round(600 * ratio), label: 'Mass Shootings' }
  ]);

  onMount(() => {
    const timer = setInterval(() => { now = Date.now(); }, 600_000);
    return () => clearInterval(timer);
  });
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
  <DataRow title="In {year} so far" {stats} />
</section>

<style>
  .hero :focus-visible { outline-color: var(--gold-light); }
  .hero { position: relative; overflow: hidden; background: #23343e; color: white; }
  .hero::before { content: ""; position: absolute; inset: 0; background: radial-gradient(ellipse at 75% 40%, rgba(116,139,145,.26), transparent 35%), linear-gradient(90deg, #101d27 0%, #1a2a34 50%, #30444d 100%); }
  .hero::after { content: ""; position: absolute; right: -12%; top: -48%; width: 67%; aspect-ratio: 1; border: 1px solid rgba(255,255,255,.06); border-radius: 50%; box-shadow: 0 0 0 80px rgba(255,255,255,.018), 0 0 0 160px rgba(255,255,255,.015), 0 0 0 240px rgba(255,255,255,.012); pointer-events: none; }
  .hero .container { max-width: 1036px; }
  .hero-content { position: relative; z-index: 1; min-height: 555px; display: grid; grid-template-columns: minmax(0, 1.2fr) minmax(0, 1fr); align-items: center; gap: 40px; padding-block: 82px 95px; }
  .hero-image { display: block; width: 100%; height: 100%; object-fit: cover; }
  .hero .eyebrow { color: var(--gold-light); display: flex; align-items: center; gap: 10px; text-transform: none; font-size:large }
  h1 { max-width: 760px; margin-bottom: 20px; font-size: clamp(46px, 5.2vw, 72px); font-weight: 900; line-height: .99; letter-spacing: -.025em; text-transform: none; }
  .hero-copy { max-width: 520px; margin-bottom: 30px; color: #d0d9d9; font-size: 15px; line-height: 1.75; }
  .button-row { display: flex; flex-wrap: wrap; gap: 12px; }
  .button-outline { border-color: rgba(255,255,255,.65); background: transparent; color: white; }
  .button-outline:hover { background: rgba(255,255,255,.1); }
  @media (max-width: 800px) {
    .hero-content { grid-template-columns: 1fr; gap: 36px; }
    .hero-content > :global(.gunsight) { max-width: 612px; }
  }
  @media (max-width: 600px) {
    .hero-content { min-height: 490px; padding-block: 70px; }
    h1 { font-size: clamp(42px, 11vw, 62px); }
    .hero-copy { font-size: 14px; }
  }
</style>
