<script>
  import Brand from './Brand.svelte';
  let { navigate } = $props();
</script>

<footer class="footer">
  <div class="container">
    <p class="crisis"><strong>Need immediate help?</strong> In the U.S., call or text <a href="tel:988">988</a> or visit <a href="https://988lifeline.org/">988lifeline.org</a>. If there is immediate danger, call 911 or your local emergency services.</p>
    <div class="footer-inner">
      <Brand {navigate} />
      <nav class="footer-links" aria-label="Footer navigation"><a href="/mantra" onclick={navigate}>Our mantra</a><a href="/get-help" onclick={navigate}>Get help</a><a href="/advocacy" onclick={navigate}>Get involved</a><a href="/legal" onclick={navigate}>Legal and safety</a></nav>
    </div>
  </div>
</footer>

<style>
  .footer :focus-visible { outline-color: var(--gold-light); }
  .footer { padding: 46px 0 85px; background: var(--navy-deep); color: white; }
  .crisis { margin: 0 0 32px; padding: 17px 20px; border-left: 3px solid var(--warning); background: rgba(255,255,255,.06); color: #d6dfde; font-size: 13px; line-height: 1.7; }
  .crisis strong, .crisis a { color: white; }
  .crisis a { text-underline-offset: 3px; }
  .footer-inner { display: flex; justify-content: space-between; align-items: flex-start; gap: 30px; }
  .footer-links { display: flex; flex-wrap: wrap; gap: 20px; }
  .footer-links a { color: #d1dada; font-size: 10px; font-weight: 800; letter-spacing: .1em; text-decoration: none; text-transform: uppercase; }
  @media (max-width: 600px) {
    .footer-inner { display: block; }
    .footer-links { margin-top: 26px; }
  }
</style>
