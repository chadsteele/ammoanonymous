<script>
  import DataRow from './DataRow.svelte';
  let { hidden = false } = $props();

    const stats = [
    { value: 71, label: 'FOUNDED BY VETERANS' },
    { value: 127, label: 'CERTIFIED PEER MENTORS' },
    { value: 932, label: 'GUNS DESTROYED' },
    { value: 23, label: 'LOCAL SUPPORT NETWORKS' }
  ];
</script>
<div>
<section class="section mantra" data-page="mantra" {hidden} aria-labelledby="mantra-title">
  <div class="container">
    <p class="eyebrow">A commitment to change</p>
    <h2 id="mantra-title">The Ammo Anonymous Mantra</h2>
    <div class="rule"></div>
    <blockquote>I admit I am addicted to the false sense of power and security I attribute to my weapon. I can see that it robs me of courage, trust, and integrity, fueling   compulsive fear and the false security of lethal force.  Its power robs me of my power. Today, I choose life, mediation, and recovery over chronic paranoia.”</blockquote>
    <p class="mantra-signoff">Clarity. Community. A better way forward.</p>
  </div>

</section>
    <DataRow {stats} />
    </div>

<style>
  .mantra { position: relative; overflow: hidden; background: var(--cream); text-align: center; }
  .mantra .container { max-width: 900px; }
  .mantra::before { content: "“"; position: absolute; top: 10px; left: 50%; transform: translateX(-50%); color: rgba(29,43,52,.035); font-family: Georgia, serif; font-size: 250px; line-height: 1; }
  .mantra .container > * { position: relative; }
  .mantra h2 { font-size: clamp(31px, 3.2vw, 43px); }
  .mantra blockquote { margin: 28px auto; font-family: Georgia, serif; font-size: clamp(20px, 2.2vw, 28px); line-height: 1.55; }
  .rule { width: 36px; height: 3px; margin: 0 auto 28px; background: var(--gold-dark); }
  .mantra-signoff { margin-bottom: 0; color: #687479; font-size: 10px; font-weight: 800; letter-spacing: .18em; text-transform: uppercase; }
</style>
