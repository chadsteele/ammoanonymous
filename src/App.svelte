<script>
  import { onMount, tick } from 'svelte';
  import Header from './components/Header.svelte';
  import Footer from './components/Footer.svelte';
  import Hero from './components/Hero.svelte';
  import Mantra from './components/Mantra.svelte';
  import TwelveSteps from './components/TwelveSteps.svelte';
  import Impact from './components/Impact.svelte';
  import Help from './components/Help.svelte';
  import Science from './components/Science.svelte';
  import Advocacy from './components/Advocacy.svelte';
  import Legal from './components/Legal.svelte';

  const titles = {
    '/': 'Courage doesn\'t Carry',
    '/mantra': 'Our mantra',
    '/12-steps': 'The 12-step program',
    '/impact': 'Impact',
    '/get-help': 'Get help',
    '/science': 'Science',
    '/advocacy': 'Advocacy',
    '/legal': 'Legal and safety'
  };
  const normalizedPath = () => window.location.pathname.replace(/\/+$/, '') || '/';
  let path = $state(normalizedPath());
  let menuOpen = $state(false);
  let notice = $state('');
  let main;
  let known = $derived(Object.hasOwn(titles, path));
  const submittingForms = new WeakSet();
  const formConfirmations = {
    'interest': 'Thank you for signing up for updates.',
    'chapter-interest': 'Thank you for sharing your interest in local peer support.',
    'chapter-start': 'Thank you for your request to start a chapter.'
  };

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

  async function submitForm(event) {
    event.preventDefault();
    const form = event.currentTarget;
    if (submittingForms.has(form)) return;

    submittingForms.add(form);
    const button = form.querySelector('button[type="submit"]');
    button.disabled = true;
    form.setAttribute('aria-busy', 'true');

    try {
      const response = await fetch('/', {
        method: 'POST',
        headers: { 'Content-Type': 'application/x-www-form-urlencoded' },
        body: new URLSearchParams(new FormData(form)).toString()
      });
      if (!response.ok) throw new Error(`Form submission failed with status ${response.status}`);
      form.reset();
      showNotice(formConfirmations[form.getAttribute('name')]);
    } catch (error) {
      console.error('Form submission failed:', error);
      showNotice('Your submission could not be sent. Please try again.');
    } finally {
      submittingForms.delete(form);
      button.disabled = false;
      form.removeAttribute('aria-busy');
    }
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
<Header {path} {menuOpen} {toggleMenu} {navigate} {showNotice} />

<main id="main" tabindex="-1" bind:this={main}>
  <div class="route-intro" hidden={path === '/'}><div class="container"><a href="/" onclick={navigate}>{known ? '← Back to all sections' : '← Page not found. Back to all sections'}</a></div></div>
  <Hero hidden={!isPageVisible('home')} {navigate} />
  <Mantra hidden={!isPageVisible('mantra')} />
  <Impact hidden={!isPageVisible('impact')} />
  <Help hidden={!isPageVisible('get-help')} {submitForm} />
  <TwelveSteps hidden={!isPageVisible('12-steps') && !isPageVisible('get-help')} />
  <Science hidden={!isPageVisible('science')} />
  <Advocacy hidden={!isPageVisible('advocacy')} {submitForm} />
  <Legal hidden={!isPageVisible('legal')} />
</main>

<Footer {navigate} />
  <a class="button floating-help" href="/get-help" onclick={navigate}>Get help <span class="arrow" aria-hidden="true">→</span></a>
  <div role="status" aria-live="polite" aria-atomic="true">
    {#if notice}<div class="notice"><span>{notice}</span><button type="button" aria-label="Dismiss message" onclick={() => notice = ""}>×</button></div>{/if}
  </div>

<style>
  .floating-help:focus-visible { outline-color: var(--gold-light); }
  .skip-link { position: fixed; left: 1rem; top: -5rem; z-index: 100; padding: .8rem 1rem; background: white; color: var(--ink); }
  .skip-link:focus { top: 1rem; }
  .floating-help { position: fixed; right: 24px; bottom: 24px; z-index: 30; box-shadow: 0 5px 20px rgba(0,0,0,.2); }
  .route-intro { padding: 20px 0; background: #e9edeb; }
  .route-intro a { color: var(--ink); font-size: 11px; font-weight: 800; letter-spacing: .1em; text-decoration: none; text-transform: uppercase; }
  .route-intro a:hover { color: var(--gold-dark); }
  .notice { position: fixed; z-index: 50; left: 50%; bottom: 90px; width: min(440px, calc(100% - 32px)); transform: translateX(-50%); padding: 18px 48px 18px 20px; border-left: 3px solid var(--gold-dark); background: white; box-shadow: 0 5px 30px rgba(0,0,0,.25); color: var(--ink); font-size: 13px; line-height: 1.5; }
  .notice button { position: absolute; right: 12px; top: 10px; border: 0; background: none; color: var(--ink); font-size: 23px; }
  @media (max-width: 600px) {
    .floating-help { right: 14px; bottom: 14px; min-height: 45px; }
  }
</style>
