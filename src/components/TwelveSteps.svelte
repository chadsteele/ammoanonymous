<script>
  let { hidden = false } = $props();

  const steps = [
    {
      title: 'Responsibility: Admitting Powerlessness Over Guns and Ammo',
      quote: 'We admitted we were powerless over our compulsive relationship with firearms and ammunition—that our lives had become unmanageable.',
      description: 'We stop blaming politics, crime statistics, or other people. We take responsibility for our own behavior: the compulsive buying, the hoarding, the constant threat-scanning, the inability to leave the house unarmed, and the way guns became our primary source of identity and security.'
    },
    {
      title: 'Honest Inventory of Beliefs: Examining Fear and Scelerophobia',
      quote: 'Came to believe that a power greater than our own paranoia—whether clarity, community, or a higher purpose—could restore us to rational peace.',
      description: 'We examine the beliefs that drove our dependency: the conviction that catastrophe is imminent, that everyone is a threat, that only lethal force can protect us, and that we are one incident away from disaster.'
    },
    {
      title: 'Surrender of Control: Turning Over the Need to Dominate',
      quote: 'Made a decision to turn our will and our armed readiness over to the care of truth, accountability, and the people we love.',
      description: 'We stop treating the gun as the final authority in our lives. We choose to let reality, evidence, and trusted relationships guide our decisions instead of fear-driven command.'
    },
    {
      title: 'Total Accounting: Time, Money, and Investment',
      quote: 'Made a searching and fearless inventory of what guns and ammunition have cost us in time, money, energy, and human relationships.',
      description: 'We calculate the total investment:',
      items: [
        'Total dollars spent on firearms, ammunition, accessories, storage, training, insurance, and maintenance.',
        'Total hours spent researching, buying, cleaning, stockpiling, and obsessively planning around guns.',
        'Time lost to anxiety, vigilance, and avoidance of family or community life.',
        'What that money and time could have built—savings, health, education, family experiences, and peace of mind.'
      ]
    },
    {
      title: 'Admission to Self and Others: Naming the Full Truth',
      quote: 'Admitted to ourselves, to a trusted person, and to our higher power the exact nature of our compulsive attachment and the harm it caused.',
      description: 'We stop hiding the stockpile, the spending, the fear, and the behavior. We tell the truth to someone who will hold us accountable—without minimizing, joking, or dressing the habit up as "preparedness."'
    },
    {
      title: 'Readiness for Change: Willingness to Remove the Ritual',
      quote: 'Were entirely ready to have the rituals, fear loops, and false security of gun dependency removed from our lives.',
      description: 'We acknowledge that the problem is not only the object but the ritual: the constant shopping, the range escape, the dopamine of acquisition, the fantasy of control, and the identity built around weaponry.'
    },
    {
      title: 'Humility: Asking for Help to Let Go',
      quote: 'Humbly asked our community, mentors, and higher purpose to help us release the need to be armed against the world.',
      description: 'We accept that we cannot white-knuckle this alone. We ask for support in facing the vulnerability, grief, and identity loss that comes with disarming.'
    },
    {
      title: 'Reparations: Making Amends for Financial and Relational Harm',
      quote: 'Made a list of all persons we had harmed through fear-driven spending, neglect, intimidation, or obsession, and became willing to make amends to them all.',
      description: 'We account for the money drained from household needs, the relationships strained by paranoia and controlling behavior, the friends and family frightened or alienated by our obsession, and the conversations we dominated with threat and doom.'
    },
    {
      title: 'Direct Amends: Repaying Costs and Restoring Trust',
      quote: 'Made direct amends to such people wherever possible, except when doing so would injure them or others.',
      description: 'Where appropriate, we make financial and relational reparations:',
      items: [
        'Repaying debts incurred for gun and ammo purchases.',
        'Redirecting proceeds from surrendered firearms and ammunition toward family needs, debt relief, or community safety programs.',
        'Apologizing specifically for fear-driven control, intimidation, and broken promises.',
        'Rebuilding trust through consistent, disarmed behavior over time.'
      ]
    },
    {
      title: 'Continued Inventory: Daily Vigilance Against Relapse',
      quote: 'Continued to take personal inventory of our fear, spending, and avoidance, and promptly admitted when we slipped back into old patterns.',
      description: 'We monitor our triggers: doom-scrolling, threat hype, isolation, political outrage, and the urge to buy "just one more" for security. We correct mistakes immediately and honestly.'
    },
    {
      title: 'Maintenance of Peace: Seeking Clarity Through Stillness and Community',
      quote: 'Sought through meditation, honest dialogue, and community support to improve our conscious contact with reality, peace, and rational safety.',
      description: 'We practice grounding, counseling, and peer fellowship. We learn to distinguish real risk from manufactured fear and to rely on community and evidence-based safety rather than lethal self-reliance.'
    },
    {
      title: 'Full Disarmament and Service: Destroying the Guns and Helping Others',
      quote: 'Having had a spiritual and behavioral awakening as the result of these steps, we carried this message to others and practiced these principles in all our affairs—beginning with the permanent, lawful surrender and destruction of all our firearms and ammunition.',
      description: 'We complete the recovery by legally and safely disposing of and destroying all firearms, ammunition, reloading supplies, and lethal components through law enforcement, licensed dealers, or certified destruction services. We keep no hidden cache, no "just in case" weapon, and no secret stash. We then help others who are trapped in the same fear-driven cycle.'
    }
  ];
</script>

<section class="section twelve-steps" data-page="12-steps" {hidden} aria-labelledby="steps-title">
  <div class="container">
    <div class="section-heading">
      <p class="eyebrow">A path forward</p>
      <h2 id="steps-title">The Ammo Anonymous 12 Steps</h2>
    </div>
    <p class="section-lead">Ammo Anonymous is a fellowship of people who admit that their relationship with firearms, ammunition, and the identity of armed preparedness has become compulsive, fear-driven, and unmanageable. Our program is spiritual in principle, not religious in dogma, and requires rigorous honesty, financial accountability, and the permanent removal of lethal capacity from our lives.</p>
    <ol class="steps-list">
      {#each steps as step, index}
        <li>
          <details>
            <summary><span class="step-number">Step {index + 1}</span><span>{step.title}</span></summary>
            <div class="step-content">
              <blockquote>“{step.quote}”</blockquote>
              <p>{step.description}</p>
              {#if step.items}
                <ul>
                  {#each step.items as item}
                    <li>{item}</li>
                  {/each}
                </ul>
              {/if}
            </div>
          </details>
        </li>
      {/each}
    </ol>
  </div>
</section>

<style>
  .twelve-steps { background: var(--cream); }
  .twelve-steps .section-lead { max-width: 900px; }
  .steps-list { display: grid; gap: 12px; margin: 36px 0 0; padding: 0; list-style: none; }
  details { border: 1px solid var(--line); background: white; }
  summary { display: flex; align-items: baseline; gap: 18px; padding: 22px 24px; cursor: pointer; font-family: var(--display); font-size: 20px; font-weight: 900; }
  summary::after { content: "+"; margin-left: auto; color: var(--gold-dark); font-size: 24px; }
  details[open] summary::after { content: "−"; }
  summary:focus-visible { outline: 3px solid var(--gold-dark); outline-offset: -3px; }
  .step-number { flex-shrink: 0; color: var(--gold-dark); font-size: 12px; letter-spacing: .1em; text-transform: uppercase; }
  .step-content { max-width: 900px; padding: 0 24px 24px; color: #435158; font-size: 14px; line-height: 1.75; }
  .step-content blockquote { margin: 0 0 18px; padding-left: 16px; border-left: 3px solid var(--gold); color: var(--ink); font-family: Georgia, serif; font-size: 17px; }
  .step-content p:last-child, .step-content ul:last-child { margin-bottom: 0; }
  .step-content ul { padding-left: 24px; }
  @media (max-width: 600px) {
    summary { gap: 12px; padding: 18px; font-size: 18px; }
    .step-content { padding: 0 18px 18px; }
  }
</style>
