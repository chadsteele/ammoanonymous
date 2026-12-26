<script>
  let { navigate } = $props();
</script>

<a class="brand" href="/" onclick={navigate} aria-label="Ammo Anonymous home">
  <span class="brand-name">Ammo<span>Anonymous</span></span>
  <img class="brand-mark" src="/logo-mark.svg" alt="" width="76" height="44">

</a>

<style>
  .brand { display: inline-flex; align-items: center; gap: 11px; color: inherit; text-decoration: none; flex-shrink: 0; }
  .brand:focus-visible { outline-color: var(--gold-light); }
  .brand-mark { display: block; width: 76px; height: 44px; object-fit: contain; flex-shrink: 0; }
  .brand-name { font-family: var(--display); font-size: 18px; font-weight: 900; line-height: .95; letter-spacing: .035em; text-align: right; text-transform: uppercase; }
  .brand-name span { display: block; color: #b6c0c3; font-size: 10px; letter-spacing: .2em; margin-top: 5px; }
</style>
