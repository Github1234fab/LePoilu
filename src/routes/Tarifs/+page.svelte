<script>
	import PoiluJumelles from '../../lib/assets/Poilu-jumelles.png';
	import CarteTerritoire from '../../lib/assets/Carte_territoire_le_poilu.jpg';
	import { fade } from 'svelte/transition';

	const includedFeatures = [
		{
			icon: 'fa-solid fa-image',
			title: 'Photo & visuel',
			desc: 'Ajoutez votre affiche ou une photo pour attirer l’œil.'
		},
		{
			icon: 'fa-solid fa-link',
			title: 'Site & réseaux',
			desc: 'Renvoyez directement vers votre site web ou vos pages sociales.'
		},
		{
			icon: 'fa-solid fa-ticket',
			title: 'Lien billetterie',
			desc: 'Facilitez les réservations en un clic depuis l’application.'
		},
		{
			icon: 'fa-solid fa-bolt',
			title: 'Modération < 24h',
			desc: 'Validation rapide par notre équipe avant mise en ligne.'
		}
	];

	const publishLink = '/publier?plan=premium';
</script>

<svelte:head>
	<title>Publication d'évènement — Le Poilu</title>
	<meta
		name="description"
		content="Faites rayonner vos événements gratuitement sur l'application Le Poilu. Touchez une audience locale qualifiée en quelques minutes."
	/>
</svelte:head>

<main>
	<!-- PREMIUM HERO SECTION -->
	<section class="publish-hero">
		<div class="hero-overlay"></div>
		<div class="hero-content">
			<div class="hero-text" in:fade>
				<span class="eyebrow">ORGANISEZ, PUBLIEZ, RAYONNEZ</span>
				<h1>Propulsez votre événement au cœur de la vie locale.</h1>
				<p>
					Le Poilu couvre 80 communes de l'Ouest Lyonnais, c'est son territoire !
					Publiez votre événement gratuitement ici et apparaissez instantanément sur l'application mobile, Le Poilu.
				</p>
				<div class="hero-actions">
					<a href={publishLink} class="btn-primary">Publier</a>
				</div>
			</div>
			<div class="hero-visual">
				<img class="poilu-jumelles" src={PoiluJumelles} alt="Illustration Le Poilu" />
			</div>
		</div>
	</section>

	<!-- STRATEGY SECTION: WEB TO APP -->
	<section id="how" class="strategy-section">
		<div class="strategy-container">
			<header class="section-header">
				<h2>Un territoire - Des évènements - Un agenda</h2>
				<p>Publier un événement gratuitement n'a jamais été aussi simple</p>
			</header>

			<div class="territory-map-wrapper">
				<img
					class="territory-map"
					src={CarteTerritoire}
					alt="Carte du territoire du Poilu dans l'Ouest Lyonnais"
				/>
			</div>

			<div class="strategy-grid">
				<div class="strategy-item">
					<div class="step-num">1</div>
					<h3>Créez votre annonce</h3>
					<p>Remplissez les détails de votre événement, joignez un visuel et les liens vers votre site et votre billeterie</p>
				</div>
				<div class="strategy-connector">
					<i class="fa-solid fa-arrow-right"></i>
				</div>
				<div class="strategy-item">
					<div class="step-num">2</div>
					<h3>Publication 100% gratuite</h3>
					<p>Pas de frais, pas d'abonnement. Publier votre évènement, modéré en moins de 24h.</p>
				</div>
				<div class="strategy-connector">
					<i class="fa-solid fa-arrow-right"></i>
				</div>
				<div class="strategy-item">
					<div class="step-num">3</div>
					<h3>Visibilité sur l'App</h3>
					<p>Une fois validée, votre annonce est visible par tous les utilisateurs de l'application Le Poilu.</p>
				</div>
			</div>
		</div>
	</section>

	<!-- INCLUDED FEATURES SECTION -->
	<section id="publier" class="included-section">
		<div class="section-header">
			<h2 class="title-vibrant">Tout est inclus, gratuitement</h2>
			<p>Associations, mairies, clubs, médiathèques, cinémas, salles de spectacle, commerçants, particuliers, etc : diffusez vos événements sans frais dans tout l'Ouest Lyonnais.</p>
		</div>

		<div class="included-grid">
			{#each includedFeatures as item}
				<div class="included-item">
					<div class="included-icon">
						<i class={item.icon}></i>
					</div>
					<h3>{item.title}</h3>
					<p>{item.desc}</p>
				</div>
			{/each}
		</div>

		<div class="included-cta">
			<a class="btn-primary" href={publishLink}>
				Publier un événement
			</a>
			<p class="included-note"><i class="fa-solid fa-circle-check"></i> 100% gratuit et sans engagement</p>
		</div>
	</section>
</main>

<style>
	main {
		background-color: #f8fafc;
		min-height: 100vh;
		padding-bottom: 5rem;
	}

	/* PREMIUM HERO */
	.publish-hero {
		position: relative;
		background: linear-gradient(135deg, #1e293b 0%, #0f172a 100%);
		padding: 6rem 1.5rem 8rem;
		color: white;
		overflow: hidden;
		border-radius: 0 0 60px 60px;
	}

	.hero-overlay {
		position: absolute;
		top: 0; left: 0; right: 0; bottom: 0;
		background-image: radial-gradient(circle at 80% 20%, rgba(16, 185, 129, 0.1) 0%, transparent 40%);
		pointer-events: none;
	}

	.hero-content {
		max-width: 1200px;
		margin: 0 auto;
		display: grid;
		grid-template-columns: 1.2fr 0.8fr;
		gap: 4rem;
		align-items: center;
		position: relative;
		z-index: 2;
	}

	.eyebrow {
		display: block;
		color: #10b981;
		font-weight: 800;
		letter-spacing: 2px;
		font-size: 0.85rem;
		margin-bottom: 1.5rem;
	}

	.hero-text h1 {
		font-family: var(--FFTitle);
		font-size: clamp(2.2rem, 5vw, 3.8rem);
		font-weight: 900;
		line-height: 1.1;
		margin-bottom: 2rem;
	}

	.hero-text p {
		font-size: 1.25rem;
		opacity: 0.9;
		line-height: 1.6;
		margin-bottom: 3rem;
		max-width: 650px;
	}

	.hero-actions {
		display: flex;
		gap: 1.5rem;
	}

	.btn-primary {
		background: #10b981;
		color: white;
		padding: 1.25rem 2.5rem;
		border-radius: 50px;
		font-weight: 800;
		text-decoration: none;
		transition: transform 0.2s, box-shadow 0.2s;
	}

	.btn-secondary {
		background: rgba(255, 255, 255, 0.1);
		backdrop-filter: blur(10px);
		color: white;
		padding: 1.25rem 2.5rem;
		border-radius: 50px;
		font-weight: 800;
		text-decoration: none;
		border: 1px solid rgba(255, 255, 255, 0.2);
		transition: background 0.2s;
	}

	.btn-primary:hover { transform: translateY(-3px); box-shadow: 0 10px 20px rgba(16, 185, 129, 0.3); }
	.btn-secondary:hover { background: rgba(255, 255, 255, 0.2); }

	.poilu-jumelles {
		width: 100%;
		height: auto;
		filter: drop-shadow(0 20px 40px rgba(0,0,0,0.5));
		animation: float 6s ease-in-out infinite;
	}

	@keyframes float {
		0%, 100% { transform: translateY(0); }
		50% { transform: translateY(-20px); }
	}

	/* STRATEGY SECTION */
	.strategy-section {
		padding: 6rem 1.5rem;
		max-width: 1200px;
		margin: -4rem auto 4rem;
		position: relative;
		z-index: 3;
	}

	.strategy-container {
		background: white;
		border-radius: 32px;
		padding: 4rem;
		box-shadow: 0 25px 50px -12px rgba(0, 0, 0, 0.08);
	}

	.section-header {
		text-align: center;
		margin-bottom: 4rem;
	}

	.section-header h2 {
		font-family: var(--FFTitle);
		font-size: 2.2rem;
		font-weight: 900;
		color: #1e293b;
		margin-bottom: 1rem;
	}

	.section-header p {
		color: #64748b;
		font-size: 1.1rem;
		font-weight: 600;
	}

	.territory-map-wrapper {
		display: flex;
		justify-content: center;
		margin: 0 auto 3rem;
	}

	.territory-map {
		width: 100%;
		max-width: 420px;
		height: auto;
		object-fit: contain;
		border-radius: 16px;
	}

	.strategy-grid {
		display: flex;
		align-items: flex-start;
		justify-content: space-between;
		gap: 2rem;
	}

	.strategy-item {
		flex: 1;
		text-align: center;
	}

	.step-num {
		width: 50px;
		height: 50px;
		background: #f1f5f9;
		color: #10b981;
		border-radius: 50%;
		display: flex;
		align-items: center;
		justify-content: center;
		margin: 0 auto 1.5rem;
		font-weight: 900;
		font-size: 1.25rem;
	}

	.strategy-item h3 {
		font-family: var(--FFTitle);
		font-weight: 800;
		color: #1e293b;
		margin-bottom: 1rem;
	}

	.strategy-item p {
		color: #64748b;
		line-height: 1.6;
		font-size: 0.95rem;
	}

	.strategy-connector {
		padding-top: 1.5rem;
		color: #cbd5e1;
		font-size: 1.5rem;
	}

	/* INCLUDED FEATURES SECTION */
	.included-section {
		padding: 4rem 1.5rem;
		max-width: 1100px;
		margin: 0 auto;
	}

	.title-vibrant {
		font-family: var(--FFTitle);
		font-size: 2.5rem;
		font-weight: 900;
		background: linear-gradient(135deg, #10b981 0%, #059669 100%);
		background-clip: text;
		-webkit-background-clip: text;
		-webkit-text-fill-color: transparent;
	}

	.included-grid {
		display: grid;
		grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
		gap: 1.5rem;
		margin-bottom: 3rem;
	}

	.included-item {
		background: white;
		border-radius: 20px;
		padding: 2rem 1.5rem;
		text-align: center;
		border: 1px solid #e2e8f0;
		box-shadow: 0 10px 25px rgba(0, 0, 0, 0.03);
	}

	.included-icon {
		width: 52px;
		height: 52px;
		background: #f0fdf4;
		color: #10b981;
		border-radius: 14px;
		display: flex;
		align-items: center;
		justify-content: center;
		font-size: 1.3rem;
		margin: 0 auto 1.25rem;
	}

	.included-item h3 {
		font-size: 1.1rem;
		font-weight: 800;
		color: #1e293b;
		margin-bottom: 0.5rem;
	}

	.included-item p {
		color: #64748b;
		font-size: 0.92rem;
		line-height: 1.5;
		margin: 0;
	}

	.included-cta {
		display: flex;
		flex-direction: column;
		align-items: center;
		gap: 1.25rem;
	}

	.included-note {
		color: #64748b;
		font-weight: 600;
		font-size: 0.9rem;
		margin: 0;
	}

	.included-note i {
		color: #10b981;
		margin-right: 0.5rem;
	}

	/* MOBILE ADAPTATION */
	@media (max-width: 900px) {
		.hero-content { grid-template-columns: 1fr; text-align: center; gap: 2rem; }
		.hero-text p { margin: 0 auto 3rem; }
		.hero-actions { justify-content: center; flex-direction: column; }
		.hero-visual { max-width: 300px; margin: 0 auto; }
		
		.strategy-grid { flex-direction: column; align-items: center; }
		.strategy-connector { transform: rotate(90deg); padding: 0.5rem 0; }
		.strategy-container { padding: 2rem; }

		.pricing-card.recommended { transform: none; margin: 1rem 0; }
	}
</style>
