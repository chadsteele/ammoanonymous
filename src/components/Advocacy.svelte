<script>
  let { hidden = false, submitForm } = $props();
</script>

<section class="section advocacy" data-page="advocacy" {hidden} aria-labelledby="advocacy-title">
  <div class="container advocacy-grid">
    <div>
      <p class="eyebrow">Be part of the change</p>
      <h2 id="advocacy-title">A little more understanding goes a long way.</h2>
      <p class="section-lead">Safer communities start with people willing to listen, learn, and lead with compassion. There is a place for you in this conversation.</p>
      <ul class="advocacy-list"><li>Support the idea of trained peer facilitators</li><li>Advocate for lead exposure prevention at ranges</li><li>Promote mental health awareness among gun owners</li></ul>
    </div>
    <div class="signup">
      <p class="eyebrow">Stay in the conversation</p>
      <h3>Join the circle.</h3>
      <p>Interested in updates about this organization? Add your email to express interest.</p>
      <form name="interest" method="POST" action="/" data-netlify="true" netlify-honeypot="bot-field" onsubmit={submitForm}>
        <input type="hidden" name="form-name" value="interest">
        <input type="hidden" name="subject" data-remove-prefix value="Ammo Anonymous: New updates signup">
        <p hidden><label>Leave this field empty <input name="bot-field"></label></p>
        <label for="email">Email address</label>
        <input type="email" id="email" name="email" autocomplete="email" placeholder="you@example.com" required>
        <button type="submit" class="button">Sign up for updates <span class="arrow" aria-hidden="true">→</span></button>
      </form>
         </div>
  </div>
</section>

<style>
  .advocacy { background: var(--paper); }
  .advocacy-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 9%; }
  .advocacy-list { display: grid; gap: 15px; margin: 30px 0 0; padding: 0; list-style: none; }
  .advocacy-list li { padding-bottom: 15px; border-bottom: 1px solid var(--line); font-size: 13px; font-weight: 700; }
  .advocacy-list li::before { content: "+"; margin-right: 12px; color: var(--gold-dark); font-size: 18px; }
  .signup { align-self: center; padding: 38px; background: var(--cream); }
  .signup h3 { margin-bottom: 12px; font-size: 27px; }
  .signup p { color: #687479; font-size: 13px; line-height: 1.7; }
  .signup .button { width: 100%; margin-top: 12px; }
  .signup .form-note { margin: 13px 0 0; font-size: 11px; }
  @media (max-width: 1050px) {
    .advocacy-grid { gap: 5%; }
  }
  @media (max-width: 600px) {
    .advocacy-grid { grid-template-columns: 1fr; gap: 38px; }
    .signup { padding: 25px; }
  }
</style>
