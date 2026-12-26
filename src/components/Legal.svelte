<script>
  let { hidden = false } = $props();
</script>

<section class="section legal" data-page="legal" {hidden} aria-labelledby="legal-title">
  <div class="container">
    <div class="section-heading">
      <p class="eyebrow">Legal and safety</p>
      <h2 id="legal-title">Important information</h2>
    </div>

    <div class="legal-notices">
      <article class="legal-notice">
        <h3>Peer-support concept</h3>
        <p>Ammo Anonymous is independent and is not affiliated with Alcoholics Anonymous or the NRA. This framework is not licensed medical or psychiatric treatment.</p>
      </article>
      <article class="legal-notice">
        <h3>Legal and safety notice</h3>
        <p>Firearm and ammunition disposal must follow local, state, and federal law. Never attempt unsafe home destruction. Contact local law enforcement or a licensed firearm dealer to ask about lawful surrender and disposal.</p>
      </article>
    </div>
  </div>
</section>

<style>
  .legal { min-height: 55vh; background: var(--cream); }
  .legal-notices { display: grid; gap: 16px; max-width: 900px; margin-top: 36px; }
  .legal-notice { padding: 24px 28px; border-left: 3px solid var(--gold-dark); background: white; }
  .legal-notice h3 { margin-bottom: 10px; font-size: 21px; }
  .legal-notice p { margin-bottom: 0; color: #435158; font-size: 15px; line-height: 1.8; }
</style>
