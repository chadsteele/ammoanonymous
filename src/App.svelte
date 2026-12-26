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
          <button class="nav-donate" type="button" onclick={() => showNotice("Donations are not being accepted for this educational concept.")}>Donate</button>
          <a class="nav-join" href="/advocacy" onclick={navigate}>Join</a>
          <button type="button" onclick={() => showNotice("Accounts and sign-in are not available for this educational concept.")}>Sign In</button>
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
        <p class="footer-copy">AmmoAnonymous.org is an independent educational and advocacy concept. It is not affiliated with the NRA or Alcoholics Anonymous (AA). This site is not a substitute for professional care.</p>
      </div>
      <nav class="footer-links" aria-label="Footer navigation"><a href="/mantra" onclick={navigate}>Our mantra</a><a href="/get-help" onclick={navigate}>Get help</a><a href="/advocacy" onclick={navigate}>Get involved</a></nav>
    </div>
  </footer>
  <a class="button floating-help" href="/get-help" onclick={navigate}>Get help <span class="arrow" aria-hidden="true">→</span></a>
  <div class="notice" role="status" hidden={!notice}><span>{notice}</span><button type="button" aria-label="Dismiss message" onclick={() => notice = ""}>×</button></div>
