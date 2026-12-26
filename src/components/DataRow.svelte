<script>
  import { onMount } from 'svelte';

  let { stats, title } = $props();
  let progress = $state(0);
  let row;

  onMount(() => {
    if (window.matchMedia('(prefers-reduced-motion: reduce)').matches) {
      progress = 1;
      return;
    }

    let frame;
    const observer = new IntersectionObserver(entries => {
      for (const entry of entries) {
        cancelAnimationFrame(frame);
        progress = 0;
        if (entry.isIntersecting) {
          const start = performance.now();
          function countUp(now) {
            const elapsed = Math.min((now - start) / 1800, 1);
            progress = 1 - (1 - elapsed) ** 3;
            if (elapsed < 1) frame = requestAnimationFrame(countUp);
          }
          frame = requestAnimationFrame(countUp);
        }
      }
    });
    observer.observe(row);
    return () => {
      observer.disconnect();
      cancelAnimationFrame(frame);
    };
  });
</script>

<div class="hero-bottom" bind:this={row}>
  <div class="container">
    {#if title}
      <p class="eyebrow stats-title">{title}</p>
    {/if}
    <div class="stats">
      {#each stats as stat}
        <div class="stat">
          <strong aria-hidden="true">{Math.floor(stat.value * progress).toLocaleString('en-US')}</strong>
          <span class="sr-only">{stat.value.toLocaleString('en-US')}</span>
          <span class="stat-label">{stat.label}</span>
        </div>
      {/each}
    </div>
  </div>
</div>

<style>
  .hero-bottom { position: relative; z-index: 1; background: rgba(10,20,28,.76); border-top: 1px solid rgba(255,255,255,.12); color: white; }
  .container { max-width: 1036px; }
  .stats-title { display: flex; align-items: center; gap: 10px; margin: 0; padding-top: 20px; color: var(--gold-light); font-size: 18px; text-transform: none; }
  .stats { display: grid; grid-template-columns: repeat(4, 1fr); }
  .stat { min-height: 107px; padding: 23px 24px 20px; border-right: 1px solid rgba(255,255,255,.14); }
  .stat:first-child { padding-left: 0; }
  .stat:last-child { border-right: 0; }
  .stat strong { display: block; margin-bottom: 7px; font-family: var(--display); font-size: 29px; line-height: 1; }
  .stat-label { color: var(--gold-light); font-size: 9px; font-weight: 800; letter-spacing: .12em; line-height: 1.4; }
  .sr-only { position: absolute; width: 1px; height: 1px; padding: 0; margin: -1px; overflow: hidden; clip: rect(0, 0, 0, 0); white-space: nowrap; border: 0; }
  @media (max-width: 600px) {
    .stats { grid-template-columns: repeat(2, 1fr); }
    .stat { min-height: 92px; padding: 20px 12px; border-bottom: 1px solid rgba(255,255,255,.14); }
    .stat:nth-child(odd) { padding-left: 0; }
    .stat:nth-child(even) { border-right: 0; }
    .stat:nth-last-child(2):nth-child(odd), .stat:last-child { border-bottom: 0; }
    .stat strong { font-size: 25px; }
  }
</style>
