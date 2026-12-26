<script>
  let { hidden = false } = $props();
  let locatorResult = $state('This preview does not search for or collect your location.');

  function searchChapters(event) {
    event.preventDefault();
    locatorResult = 'Chapter listings are not available yet. No location information was sent or saved.';
  }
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
        <div class="crisis"><strong>Need immediate help?</strong> This is a peer-support concept, not emergency care. In the U.S., call or text <a href="tel:988">988</a> or visit <a href="https://988lifeline.org/">988lifeline.org</a> for confidential crisis support. If there is immediate danger, call 911 or your local emergency services.</div>
      </div>
      <div class="locator">
        <p class="eyebrow">Find connection</p>
        <h3>Find a local chapter</h3>
        <p>Explore what local peer support could look like. Chapter listings are not yet available.</p>
        <form id="locator-form" onsubmit={searchChapters}>
          <div class="field-row">
            <div><label for="state">State</label><select id="state" name="state" required><option value="">Select a state</option><option>Alabama</option><option>Alaska</option><option>Arizona</option><option>Arkansas</option><option>California</option><option>Colorado</option><option>Connecticut</option><option>Delaware</option><option>District of Columbia</option><option>Florida</option><option>Georgia</option><option>Hawaii</option><option>Idaho</option><option>Illinois</option><option>Indiana</option><option>Iowa</option><option>Kansas</option><option>Kentucky</option><option>Louisiana</option><option>Maine</option><option>Maryland</option><option>Massachusetts</option><option>Michigan</option><option>Minnesota</option><option>Mississippi</option><option>Missouri</option><option>Montana</option><option>Nebraska</option><option>Nevada</option><option>New Hampshire</option><option>New Jersey</option><option>New Mexico</option><option>New York</option><option>North Carolina</option><option>North Dakota</option><option>Ohio</option><option>Oklahoma</option><option>Oregon</option><option>Pennsylvania</option><option>Rhode Island</option><option>South Carolina</option><option>South Dakota</option><option>Tennessee</option><option>Texas</option><option>Utah</option><option>Vermont</option><option>Virginia</option><option>Washington</option><option>West Virginia</option><option>Wisconsin</option><option>Wyoming</option></select></div>
            <div><label for="zip">ZIP code</label><input id="zip" name="zip" inputmode="numeric" autocomplete="postal-code" placeholder="e.g. 10001" pattern="[0-9][0-9][0-9][0-9][0-9]" maxlength="5" required></div>
          </div>
          <button class="button" type="submit">Search chapters <span class="arrow" aria-hidden="true">→</span></button>
        </form>
        <p class="locator-note" id="locator-result" role="status">{locatorResult}</p>
      </div>
    </div>
  </div>
</section>
