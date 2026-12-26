<script>
  let { children } = $props();
</script>

<div class="gunsight">
  <div class="content">
    {@render children?.()}
  </div>
  <div class="sight" aria-hidden="true">
    <span class="center"></span>
  </div>
</div>

<style>
  .gunsight { position: relative; width: 100%; aspect-ratio: 1; overflow: hidden; border: 3px solid #000; border-radius: 50%; }
  .content { height: 100%; animation: zoom 10s ease-in-out infinite alternate; }
  .sight { position: absolute; top: 50%; left: 50%; width: 100%; aspect-ratio: 1; overflow: hidden; border-radius: 50%; box-shadow: 0 0 0 9999px #000; transform: translate(-50%, -50%); pointer-events: none; }
  .sight::before, .sight::after { content: ""; position: absolute; background: #000; }
  .sight::before { top: 50%; left: 0; width: 100%; height: 1px; transform: translateY(-50%); }
  .sight::after { top: 0; left: 50%; width: 1px; height: 100%; transform: translateX(-50%); }
  .center { position: absolute; top: 50%; left: 50%; width: 11px; height: 11px; border-radius: 50%; background: #000; transform: translate(-50%, -50%); }
  @keyframes zoom {
    from { transform: scale(1); }
    to { transform: scale(1.15); }
  }
  @media (prefers-reduced-motion: reduce) {
    .content { animation: none; }
  }
</style>
