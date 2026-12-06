<svelte:head>
	<title>Le Poilu — L'agenda des événements et vitrines de l'Ouest Lyonnais</title>
	<meta name="description" content="Découvrez tous les événements, concerts et festivals de votre région, ainsi que les meilleures vitrines de l'Ouest Lyonnais." />
</svelte:head>

<script>
	import PreHero from '$lib/Components/PreHero.svelte';
	import Header from '$lib/Components/Header.svelte';
	import Hero from '$lib/Components/Hero.svelte';
	import Features from '$lib/Components/Features.svelte';
	import PublierSection from '$lib/Components/PublierSection.svelte';
	import HIW from '$lib/Components/HowItWorks.svelte';
	import Testimonials from '$lib/Components/Testimonials.svelte';
	import CTAFinal from '$lib/Components/CTAFinal.svelte';
	import EventTypes from '$lib/Components/EventTypes.svelte';
	import BonsPlansSection from '$lib/Components/BonsPlansSection.svelte';
	import './styles.css';
</script>

<main>
	<Hero />


	

	<!-- BLOC AGENDA & ÉVÉNEMENTS -->
	<section class="agenda-block">
		<div class="block-header">
			<span class="block-tag">LE POILU — L'AGENDA</span>
			<h2 class="block-title">Tout ce qui se passe <br /><span>près de chez vous</span></h2>
			<p class="block-desc">L'agenda communautaire numéro 1 de l'Ouest Lyonnais.</p>
		</div>

		<div class="agenda-content">
			<EventTypes />
			
			<!-- <div class="agenda-separator">
				<div class="sep-line"></div>
				<span class="sep-text">Votre évènement ici ?</span>
				<div class="sep-line"></div>
			</div> -->

			<PublierSection />
		</div>

			<PreHero />
	</section>
	<!-- BLOC VITRINES -->
	<div class="homepage-block vitrines-block">
		<BonsPlansSection />
	</div>

	<!-- BLOC LES POILS -->
	<section class="poils-teaser">
		<div class="poils-teaser-content">
			<span class="poils-teaser-badge">LA FIDÉLITÉ LOCALE</span>
			<h2>Gagnez des Poils chez vos commerçants !</h2>
			<p>
				Scannez le QR Code Le Poilu en caisse, cumulez des Poils et échangez-les contre des
				récompenses locales (places de cinéma, bons d'achat, gourmandises…).
			</p>
			<a href="/les-poils" class="poils-teaser-btn">C'est quoi les Poils ? →</a>
		</div>
	</section>

	<Features />
	<HIW />
	<Testimonials />
	<CTAFinal />
</main>

<style>
	main {
		display: flex;
		flex-direction: column;
		gap: 2rem;
		padding: 0 1rem 4rem;
		max-width: 1250px;
		margin: 0 auto;
	}

	.homepage-block {
		width: 100%;
		border-radius: var(--radius-lg);
		overflow: hidden;
	}

	/* AGENDA BLOCK REDESIGN */
	.agenda-block {
		background: linear-gradient(180deg, #f8fafc 0%, white 100%);
		padding: 6rem 1.5rem 3rem;
		border-radius: 60px;
		margin-bottom: 2rem;
	}

	.block-header {
		text-align: center;
		margin-bottom: 4rem;
	}

	.block-tag {
		display: inline-block;
		background: rgba(255, 97, 1, 0.1);
		color: var(--cta);
		font-weight: 800;
		font-size: 2.8rem;
		padding: 0.5rem 1.5rem;
		border-radius: 30px;
		letter-spacing: 1px;
		margin-bottom: 1.5rem;
	}

	@media (max-width: 768px) {
		.block-tag {
			font-size: 1.5rem;
			padding: 0.4rem 1.2rem;
		}
	}

	.block-title {
		font-family: var(--FFTitle);
		font-size: clamp(2.5rem, 8vw, 4.5rem);
		font-weight: 900;
		color: var(--textDark);
		line-height: 1;
		margin-bottom: 1.5rem;
	}

	.block-title span {
		background: linear-gradient(135deg, #fb8943 0%, #F96910 100%);
		background-clip: text;
		-webkit-background-clip: text;
		-webkit-text-fill-color: transparent;
	}

	/* BLOC LES POILS */
	.poils-teaser {
		background: linear-gradient(135deg, #1e293b 0%, #0f172a 100%);
		color: white;
		border-radius: 40px;
		padding: 3.5rem 2rem;
		text-align: center;
		box-shadow: 0 20px 40px rgba(15, 23, 42, 0.12);
	}

	.poils-teaser-content {
		max-width: 720px;
		margin: 0 auto;
	}

	.poils-teaser-badge {
		display: inline-block;
		background: rgba(255, 97, 1, 0.2);
		color: #fb923c;
		font-weight: 800;
		font-size: 0.8rem;
		letter-spacing: 1.5px;
		padding: 0.35rem 1rem;
		border-radius: 999px;
		margin-bottom: 1rem;
	}

	.poils-teaser h2 {
		font-family: var(--FFTitle);
		font-size: clamp(1.8rem, 4vw, 2.6rem);
		font-weight: 900;
		margin: 0 0 1rem;
		color: white;
	}

	.poils-teaser p {
		color: #cbd5e1;
		font-size: 1.05rem;
		line-height: 1.6;
		margin: 0 0 2rem;
	}

	.poils-teaser-btn {
		display: inline-block;
		background: #ff6101;
		color: white;
		font-weight: 800;
		padding: 1rem 2rem;
		border-radius: 999px;
		text-decoration: none;
		transition: transform 0.2s, box-shadow 0.2s;
	}

	.poils-teaser-btn:hover {
		transform: translateY(-2px);
		box-shadow: 0 10px 25px rgba(255, 97, 1, 0.35);
	}

	.block-desc {
		color: #64748b;
		font-size: 1.25rem;
		max-width: 600px;
		margin: 0 auto;
		line-height: 1.6;
	}

	.agenda-content {
		max-width: 1000px;
		margin: 0 auto;
		display: flex;
		flex-direction: column;
		align-items: center;
		gap: 3rem;
		margin-bottom: 4rem;
	}

	/* .agenda-separator {
		display: flex;
		align-items: center;
		gap: 2rem;
		width: 100%;
		max-width: 500px;
		margin: 5rem 0;
	}

	.sep-line {
		flex: 1;
		height: 1px;
		background: #e2e8f0;
	}

	.sep-text {
		color: #94a3b8;
		font-size: 0.9rem;
		font-weight: 700;
		text-transform: uppercase;
		letter-spacing: 1px;
		white-space: nowrap;
	} */

	@media (max-width: 768px) {
		.agenda-block {
			padding: 4rem 1rem;
		}

		/* .agenda-separator {
			margin: 3rem 0;
		} */
	}
</style>
