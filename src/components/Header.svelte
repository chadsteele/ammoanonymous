<script>
  import Brand from './Brand.svelte';
  let { path, menuOpen, toggleMenu, navigate, showNotice } = $props();
</script>

<header class="site-header">
  <div class="container header-inner">
    <Brand {navigate} />
    <button class="menu-toggle" type="button" onclick={toggleMenu} aria-expanded={menuOpen} aria-controls="primary-navigation">Menu <span aria-hidden="true">☰</span></button>
    <div class={menuOpen ? "nav-shell open" : "nav-shell"} id="primary-navigation">
      <nav class="nav-links" aria-label="Main navigation">
        <a href="/" onclick={navigate} aria-current={path === "/" ? "page" : undefined}>Home</a>
        <a href="/mantra" onclick={navigate} aria-current={path === "/mantra" ? "page" : undefined}>Mantra</a>
        <a href="/12-steps" onclick={navigate} aria-current={path === "/12-steps" ? "page" : undefined}>12 Steps</a>
        <a href="/impact" onclick={navigate} aria-current={path === "/impact" ? "page" : undefined}>Impact</a>
        <a href="/get-help" onclick={navigate} aria-current={path === "/get-help" ? "page" : undefined}>Get Help</a>
        <a href="/science" onclick={navigate} aria-current={path === "/science" ? "page" : undefined}>Science</a>
        <a href="/advocacy" onclick={navigate} aria-current={path === "/advocacy" ? "page" : undefined}>Advocacy</a>
      </nav>
      <div class="nav-actions">
        <button class="nav-donate" type="button" onclick={() => showNotice("Donations are not being accepted for this educational organization.")}>Donate</button>
        <a class="nav-join" href="/advocacy" onclick={navigate}>Join</a>
        <button type="button" onclick={() => showNotice("Accounts and sign-in are not available for this educational organization.")}>Sign In</button>
      </div>
    </div>
  </div>
</header>

<style>
  .site-header :focus-visible { outline-color: var(--gold-light); }
  .site-header { position: sticky; top: 0; z-index: 20; background: var(--navy-deep); color: var(--white); border-bottom: 1px solid rgba(255,255,255,.13); }
  .header-inner { min-height: 62px; display: flex; align-items: center; gap: 34px; }
  .nav-shell { display: flex; align-items: center; justify-content: space-between; gap: 24px; flex: 1; }
  .nav-links, .nav-actions { display: flex; align-items: center; gap: 24px; }
  .nav-links a, .nav-actions a, .nav-actions button { padding: 8px 0; border: 0; background: none; color: #e7ebea; text-decoration: none; font-size: 10px; font-weight: 800; letter-spacing: .11em; text-transform: uppercase; white-space: nowrap; }
  .nav-links a:hover, .nav-links a[aria-current="page"], .nav-actions a:hover, .nav-actions button:hover { color: var(--gold-light); }
  .nav-actions { gap: 17px; }
  .nav-actions .nav-donate { padding: 12px 16px; border: 1px solid #aeb9ba; }
  .nav-actions .nav-join { padding: 13px 18px; background: var(--gold); color: var(--navy-deep); }
  .nav-actions .nav-join:hover { background: var(--gold-light); color: var(--navy-deep); }
  .menu-toggle { display: none; border: 1px solid rgba(255,255,255,.5); background: transparent; color: white; padding: 10px 12px; font-size: 11px; font-weight: 800; letter-spacing: .12em; text-transform: uppercase; }
  @media (max-width: 1150px) {
    .header-inner { gap: 20px; }
    .nav-links { gap: 14px; }
    .nav-actions { gap: 10px; }
    .nav-links a, .nav-actions a, .nav-actions button { font-size: 9px; }
  }
  @media (max-width: 1050px) {
    .header-inner { min-height: 75px; justify-content: space-between; }
    .menu-toggle { display: block; }
    .nav-shell { display: none; position: absolute; top: 100%; left: 0; right: 0; max-height: calc(100vh - 75px); overflow-y: auto; padding: 20px 28px 30px; background: var(--navy-deep); border-top: 1px solid rgba(255,255,255,.15); }
    .nav-shell.open { display: block; }
    .nav-links { display: flex; align-items: stretch; flex-direction: column; gap: 0; }
    .nav-links a { padding: 15px 0; border-bottom: 1px solid rgba(255,255,255,.1); font-size: 11px; }
    .nav-actions { justify-content: flex-start; margin-top: 20px; }
    .nav-actions a, .nav-actions button { font-size: 10px; }
  }
</style>
