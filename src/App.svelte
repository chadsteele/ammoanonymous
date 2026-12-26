<script>
  import { onMount, tick } from 'svelte';
  import Hero from './components/Hero.svelte';
  import Mantra from './components/Mantra.svelte';
  import Impact from './components/Impact.svelte';
  import Help from './components/Help.svelte';
  import Science from './components/Science.svelte';
  import Advocacy from './components/Advocacy.svelte';

  const titles = {
    '/': 'Choose clarity',
    '/mantra': 'Our mantra',
    '/impact': 'Impact',
    '/get-help': 'Get help',
    '/science': 'Science',
    '/advocacy': 'Advocacy'
  };
  const normalizedPath = () => window.location.pathname.replace(/\/+$/, '') || '/';
  let path = $state(normalizedPath());
  let menuOpen = $state(false);
  let notice = $state('');
  let main;
  let known = $derived(Object.hasOwn(titles, path));

  $effect(() => {
    document.documentElement.classList.toggle('route-home', path === '/');
    document.body.classList.toggle('menu-open', menuOpen);
  });

  function isPageVisible(page) {
    return known && (path === '/' || path === `/${page}`);
  }

  function closeMenu() {
    menuOpen = false;
  }

  function toggleMenu() {
    menuOpen = !menuOpen;
  }

  function showNotice(message) {
    notice = message;
    closeMenu();
  }

  async function updateRoute() {
    path = normalizedPath();
    closeMenu();
    notice = '';
    await tick();
    window.scrollTo({ top: 0, behavior: 'instant' });
    main.focus({ preventScroll: true });
  }

  function navigate(event) {
    const link = event.currentTarget;
    if (event.defaultPrevented || event.button !== 0 || event.metaKey || event.ctrlKey || event.shiftKey || event.altKey || link.target || link.hasAttribute('download')) return;
    const url = new URL(link.href, window.location.href);
    if (url.origin !== window.location.origin || !Object.hasOwn(titles, url.pathname)) return;
    event.preventDefault();
    if (window.location.pathname !== url.pathname) history.pushState({}, '', url.pathname);
    updateRoute();
  }

  onMount(() => {
    const resize = () => { if (window.innerWidth > 1050) closeMenu(); };
    window.addEventListener('resize', resize);
    window.addEventListener('popstate', updateRoute);
    return () => {
      window.removeEventListener('resize', resize);
      window.removeEventListener('popstate', updateRoute);
      document.documentElement.classList.remove('route-home');
      document.body.classList.remove('menu-open');
    };
  });
</script>

<svelte:head>
  <title>Ammo Anonymous | {titles[path] || 'Page not found'}</title>
</svelte:head>

<a class="skip-link" href="#main">Skip to content</a>
  <header class="site-header">
    <div class="container header-inner">
      <a class="brand" href="/" onclick={navigate} aria-label="Ammo Anonymous home">
        <img class="brand-mark" src="/logo-mark.svg" alt="" width="76" height="44">
        <span class="brand-name">Ammo<span>Anonymous</span></span>
      </a>
      <button class="menu-toggle" type="button" onclick={toggleMenu} aria-expanded={menuOpen} aria-controls="primary-navigation">Menu <span aria-hidden="true">☰</span></button>
      <div class={menuOpen ? "nav-shell open" : "nav-shell"} id="primary-navigation">
        <nav class="nav-links" aria-label="Main navigation">
          <a href="/" onclick={navigate} aria-current={path === "/" ? "page" : undefined}>Home</a>
          <a href="/mantra" onclick={navigate} aria-current={path === "/mantra" ? "page" : undefined}>Mantra</a>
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

<main id="main" tabindex="-1" bind:this={main}>
  <div class="route-intro" hidden={path === '/'}><div class="container"><a href="/" onclick={navigate}>{known ? '← Back to all sections' : '← Page not found. Back to all sections'}</a></div></div>
  <Hero hidden={!isPageVisible('home')} {navigate} />
  <Mantra hidden={!isPageVisible('mantra')} />
  <Impact hidden={!isPageVisible('impact')} />
  <Help hidden={!isPageVisible('get-help')} />
  <Science hidden={!isPageVisible('science')} />
  <Advocacy hidden={!isPageVisible('advocacy')} />
</main>

<footer class="footer">
    <div class="container footer-inner">
      <div>
        <a class="brand" href="/" onclick={navigate} aria-label="Ammo Anonymous home"><img class="brand-mark" src="/logo-mark.svg" alt="" width="76" height="44"><span class="brand-name">Ammo<span>Anonymous</span></span></a>
        <p class="footer-copy">AmmoAnonymous.org is an independent educational and advocacy organization. It is not affiliated with the NRA or Alcoholics Anonymous (AA). This site is not a substitute for professional care.</p>
      </div>
      <nav class="footer-links" aria-label="Footer navigation"><a href="/mantra" onclick={navigate}>Our mantra</a><a href="/get-help" onclick={navigate}>Get help</a><a href="/advocacy" onclick={navigate}>Get involved</a></nav>
    </div>
  </footer>
  <a class="button floating-help" href="/get-help" onclick={navigate}>Get help <span class="arrow" aria-hidden="true">→</span></a>
  <div class="notice" role="status" hidden={!notice}><span>{notice}</span><button type="button" aria-label="Dismiss message" onclick={() => notice = ""}>×</button></div>

<style>
  .site-header :focus-visible, .footer :focus-visible, .floating-help:focus-visible { outline-color: var(--gold-light); }
  .skip-link { position: fixed; left: 1rem; top: -5rem; z-index: 100; padding: .8rem 1rem; background: white; color: var(--ink); }
  .skip-link:focus { top: 1rem; }
  .site-header { position: relative; z-index: 20; background: var(--navy-deep); color: var(--white); border-bottom: 1px solid rgba(255,255,255,.13); }
  .header-inner { min-height: 62px; display: flex; align-items: center; gap: 34px; }
  .brand { display: inline-flex; align-items: center; gap: 11px; text-decoration: none; flex-shrink: 0; }
  .brand-mark { display: block; width: 76px; height: 44px; object-fit: contain; flex-shrink: 0; }
  .brand-name { font-family: var(--display); font-size: 18px; font-weight: 900; line-height: .95; letter-spacing: .035em; text-transform: uppercase; }
  .brand-name span { display: block; color: #b6c0c3; font-size: 10px; letter-spacing: .2em; margin-top: 5px; }
  .nav-shell { display: flex; align-items: center; justify-content: space-between; gap: 24px; flex: 1; }
  .nav-links, .nav-actions { display: flex; align-items: center; gap: 24px; }
  .nav-links a, .nav-actions a, .nav-actions button { padding: 8px 0; border: 0; background: none; color: #e7ebea; text-decoration: none; font-size: 10px; font-weight: 800; letter-spacing: .11em; text-transform: uppercase; white-space: nowrap; }
  .nav-links a:hover, .nav-links a[aria-current="page"], .nav-actions a:hover, .nav-actions button:hover { color: var(--gold-light); }
  .nav-actions { gap: 17px; }
  .nav-actions .nav-donate { padding: 12px 16px; border: 1px solid #aeb9ba; }
  .nav-actions .nav-join { padding: 13px 18px; background: var(--gold); color: var(--navy-deep); }
  .nav-actions .nav-join:hover { background: var(--gold-light); color: var(--navy-deep); }
  .menu-toggle { display: none; border: 1px solid rgba(255,255,255,.5); background: transparent; color: white; padding: 10px 12px; font-size: 11px; font-weight: 800; letter-spacing: .12em; text-transform: uppercase; }
  .footer { padding: 46px 0 85px; background: var(--navy-deep); color: white; }
  .footer-inner { display: flex; justify-content: space-between; align-items: flex-start; gap: 30px; }
  .footer-copy { max-width: 490px; margin: 16px 0 0; color: #aebbbd; font-size: 11px; line-height: 1.7; }
  .footer-links { display: flex; flex-wrap: wrap; gap: 20px; }
  .footer-links a { color: #d1dada; font-size: 10px; font-weight: 800; letter-spacing: .1em; text-decoration: none; text-transform: uppercase; }
  .floating-help { position: fixed; right: 24px; bottom: 24px; z-index: 30; box-shadow: 0 5px 20px rgba(0,0,0,.2); }
  .route-intro { padding: 20px 0; background: #e9edeb; }
  .route-intro a { color: var(--ink); font-size: 11px; font-weight: 800; letter-spacing: .1em; text-decoration: none; text-transform: uppercase; }
  .route-intro a:hover { color: var(--gold-dark); }
  .notice { position: fixed; z-index: 50; left: 50%; bottom: 25px; width: min(440px, calc(100% - 32px)); transform: translateX(-50%); padding: 18px 48px 18px 20px; border-left: 3px solid var(--gold-dark); background: white; box-shadow: 0 5px 30px rgba(0,0,0,.25); color: var(--ink); font-size: 13px; line-height: 1.5; }
  .notice button { position: absolute; right: 12px; top: 10px; border: 0; background: none; color: var(--ink); font-size: 23px; }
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
  @media (max-width: 600px) {
    .footer-inner { display: block; }
    .footer-links { margin-top: 26px; }
    .floating-help { right: 14px; bottom: 14px; min-height: 45px; }
  }
</style>
