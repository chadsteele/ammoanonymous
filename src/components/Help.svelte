<script>
  let { hidden = false, submitForm } = $props();
</script>

<section class="section help" data-page="get-help" {hidden} aria-labelledby="help-title">
  <div class="container">
    <div class="help-grid">
      <div>
        <p class="eyebrow">You don't have to do this alone</p>
        <h2 id="help-title">A first step toward something better.</h2>
        <p class="section-lead">A proposed 12-step peer recovery framework invites reflection, accountability, and connection for people concerned about compulsive firearm-related behavior or trauma.</p>
        <div class="help-points">
          <div class="help-point"><span class="point-icon" aria-hidden="true">1</span><div><strong>Start where you are</strong><p>Recognize patterns without judgment and consider what change could look like.</p></div></div>
          <div class="help-point"><span class="point-icon" aria-hidden="true">2</span><div><strong>Find support</strong><p>Talk to a trusted person or a qualified mental health professional.</p></div></div>
          <div class="help-point"><span class="point-icon" aria-hidden="true">3</span><div><strong>Move forward together</strong><p>Build practical habits around de-escalation, well-being, and safety.</p></div></div>
        </div>
      </div>
      <div class="locator">
        <p class="eyebrow">Find connection</p>
        <h3>Find a local chapter</h3>
        <p>Chapter listings are not available yet. Share your location to express interest in local peer support.</p>
        <form id="locator-form" name="chapter-interest" method="POST" action="/" data-netlify="true" netlify-honeypot="bot-field" onsubmit={submitForm}>
          <input type="hidden" name="form-name" value="chapter-interest">
          <input type="hidden" name="subject" data-remove-prefix value="Ammo Anonymous: New local chapter interest">
          <p hidden><label>Leave this field empty <input name="bot-field"></label></p>
          <div class="field-row">
            <div><label for="state">State</label><select id="state" name="state" required><option value="">Select a state</option><option>Alabama</option><option>Alaska</option><option>Arizona</option><option>Arkansas</option><option>California</option><option>Colorado</option><option>Connecticut</option><option>Delaware</option><option>District of Columbia</option><option>Florida</option><option>Georgia</option><option>Hawaii</option><option>Idaho</option><option>Illinois</option><option>Indiana</option><option>Iowa</option><option>Kansas</option><option>Kentucky</option><option>Louisiana</option><option>Maine</option><option>Maryland</option><option>Massachusetts</option><option>Michigan</option><option>Minnesota</option><option>Mississippi</option><option>Missouri</option><option>Montana</option><option>Nebraska</option><option>Nevada</option><option>New Hampshire</option><option>New Jersey</option><option>New Mexico</option><option>New York</option><option>North Carolina</option><option>North Dakota</option><option>Ohio</option><option>Oklahoma</option><option>Oregon</option><option>Pennsylvania</option><option>Rhode Island</option><option>South Carolina</option><option>South Dakota</option><option>Tennessee</option><option>Texas</option><option>Utah</option><option>Vermont</option><option>Virginia</option><option>Washington</option><option>West Virginia</option><option>Wisconsin</option><option>Wyoming</option></select></div>
            <div><label for="zip">ZIP code</label><input id="zip" name="zip" inputmode="numeric" autocomplete="postal-code" placeholder="e.g. 10001" pattern="[0-9][0-9][0-9][0-9][0-9]" maxlength="5" required></div>
          </div>
          <button class="button" type="submit">Send chapter interest <span class="arrow" aria-hidden="true">→</span></button>
        </form>
      </div>
    </div>
    <section class="chapter-start" aria-labelledby="chapter-start-title">
      <div>
        <p class="eyebrow">Build community</p>
        <h3 id="chapter-start-title">Start a chapter</h3>
        <p>Interested in bringing peer support to your community? Send a request to start a local chapter.</p>
        <p>Submitting this form expresses interest; it does not automatically create or publish a chapter.</p>
      </div>
      <div class="locator">
        <form name="chapter-start" method="POST" action="/" data-netlify="true" netlify-honeypot="bot-field" onsubmit={submitForm}>
          <input type="hidden" name="form-name" value="chapter-start">
          <input type="hidden" name="subject" data-remove-prefix value="Ammo Anonymous: New chapter start request">
          <p hidden><label>Leave this field empty <input name="bot-field"></label></p>
          <div class="field-row">
            <div><label for="chapter-name">Name</label><input id="chapter-name" name="name" autocomplete="name" required></div>
            <div><label for="chapter-email">Email address</label><input id="chapter-email" name="email" type="email" autocomplete="email" required></div>
          </div>
          <div class="field-row">
            <div><label for="chapter-city">City</label><input id="chapter-city" name="city" autocomplete="address-level2" required></div>
            <div><label for="chapter-state">State</label><input id="chapter-state" name="state" autocomplete="address-level1" required></div>
          </div>
          <button class="button" type="submit">Request a chapter <span class="arrow" aria-hidden="true">→</span></button>
        </form>
       
      </div>
    </section>
  </div>
</section>

<style>
  .help :focus-visible { outline-color: var(--gold-light); }
  .help { background: var(--navy); color: white; }
  .help .eyebrow { color: var(--gold-light); }
  .help-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 11%; align-items: start; }
  .help .section-lead { color: #becacc; }
  .help-points { display: grid; gap: 20px; margin-top: 30px; }
  .help-point { display: flex; gap: 16px; }
  .help-point strong { display: block; margin-bottom: 5px; font-size: 13px; }
  .help-point p { margin-bottom: 0; color: #becacc; font-size: 13px; line-height: 1.6; }
  .point-icon { display: grid; flex: 0 0 29px; height: 29px; place-items: center; border: 1px solid var(--gold-light); border-radius: 50%; color: var(--gold-light); font-size: 15px; }
  .locator { padding: 32px; border: 1px solid rgba(255,255,255,.16); background: #20313c; }
  .locator h3 { margin-bottom: 10px; font-size: 27px; }
  .locator > p { color: #becacc; font-size: 13px; line-height: 1.65; }
  .field-row { display: grid; grid-template-columns: 1fr 1fr; gap: 12px; margin-top: 23px; }
  .locator .button { width: 100%; margin-top: 14px; }
  .locator .locator-note { margin: 15px 0 0; color: #c4d0d0; font-size: 12px; }
  .chapter-start { display: grid; grid-template-columns: 1fr 1fr; gap: 11%; align-items: start; margin-top: 70px; padding-top: 70px; border-top: 1px solid rgba(255,255,255,.16); }
  .chapter-start h3 { margin-bottom: 16px; font-size: 32px; }
  .chapter-start > div > p:not(.eyebrow) { color: #becacc; font-size: 14px; line-height: 1.7; }
  .chapter-start .field-row:first-of-type { margin-top: 0; }
  .locator .chapter-note { margin: 15px 0 0; color: #c4d0d0; font-size: 12px; }
  @media (max-width: 1050px) {
    .help-grid, .chapter-start { gap: 5%; }
  }
  @media (max-width: 600px) {
    .help-grid, .chapter-start { grid-template-columns: 1fr; gap: 38px; }
    .locator { padding: 25px; }
    .chapter-start { margin-top: 50px; padding-top: 50px; }
    .chapter-start .field-row { grid-template-columns: 1fr; }
  }
</style>
