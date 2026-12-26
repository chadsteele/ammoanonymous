<script>
  let { hidden = false } = $props();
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
      <p>Interested in updates about this concept? Add your email to express interest.</p>
      <form name="interest" method="POST" action="/" data-netlify="true" netlify-honeypot="bot-field">
        <input type="hidden" name="form-name" value="interest">
        <p hidden><label>Leave this field empty <input name="bot-field"></label></p>
        <label for="email">Email address</label>
        <input type="email" id="email" name="email" autocomplete="email" placeholder="you@example.com" required>
        <button type="submit" class="button">Sign up for updates <span class="arrow" aria-hidden="true">→</span></button>
      </form>
      <p class="form-note">Submission requires Netlify Forms to be enabled on the deployed site.</p>
    </div>
  </div>
</section>
