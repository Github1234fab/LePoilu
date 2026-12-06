<script>
	import { fade, fly } from 'svelte/transition';
	import StarIcon from '$lib/Components/icons/StarIcon.svelte';
	import GiftIcon from '$lib/Components/icons/GiftIcon.svelte';
	import screenA from '$lib/assets/screen_sponsorA.webp';
	import screenB from '$lib/assets/screen_sponsorB.webp';
	import screenD from '$lib/assets/screen_sponsor_d.webp';
	
	// New screens
	import maVitrine from '$lib/assets/your_vitrine.png';
	import monOffre from '$lib/assets/your_offer.png';
	import monInterface from '$lib/assets/screen_board.png';
	import poiluPromos from '$lib/assets/poilu_promos.png';
	
	// Mock data for the visuals
	const premiumData = {
		businessName: "L'épicerie gourmande",
		category: "Épicerie fine",
		city: "Craponne",
		postalCode: "69290",
		images: [screenD] 
	};

	const basicData = {
		businessName: "Imm-Ouest",
		category: "Immobilier",
		city: "Francheville",
		postalCode: "69340",
		images: [poiluPromos]
	};
</script>

<svelte:head>
	<title>Attirez de nouveaux clients - Le Poilu</title>
</svelte:head>

<div class="page-wrapper">
	<!-- HERO SECTION -->
	<header class="hero-section">
		<div class="hero-content">
			<div class="badge-pro" in:fade={{ delay: 100 }}><i class="fa-solid fa-store"></i> Pour les commerçants locaux</div>
			<h1 in:fly={{ y: 20, duration: 600 }}>
				Création de <span class="highlight">vitrine</span> sur Le Poilu.
			</h1>
			<p class="hero-subtitle" in:fade={{ delay: 200 }}>
				Le principe est simple: 
				Vous créez votre vitrine. Vous devenez visible instantanément auprès de la tribu du Poilu.
				Et si vous choisissez de proposer une offre, la tribu du Poilu en profite.
			</p>
		</div>

		<div class="hero-visual" in:fly={{ x: 50, duration: 800, delay: 300 }}>
			<div class="comparison-grid">
				<!-- OPTION 1: SANS OFFRE (ESSENTIEL) -->
				<div class="comparison-item basic-col" in:fly={{ y: 20, delay: 400 }}>
					<div class="phone-shell">
						<div class="mockup-card">
							<div class="card-image-box">
								<img src={basicData.images[0]} alt="Exemple Basique" class="card-img placeholder-img" />
								<div class="img-gradient-overlay"></div>
							</div>
							<div class="card-body">
								<span class="card-category">{basicData.category}</span>
								<h2 class="card-title">{basicData.businessName}</h2>
								<div class="card-location">
									{basicData.city} • {basicData.postalCode}
								</div>
							</div>
						</div>
					</div>
					<div class="comparison-info">
						<a href="/carnet/rejoindre/inscription?plan=basic" class="btn-choice secondary">
							Créez votre vitrine sans offre <i class="fa-solid fa-arrow-right"></i>
						</a>
					</div>
				</div>

				<!-- OPTION 2: AVEC OFFRE (PREMIUM) -->
				<div class="comparison-item premium-col" in:fly={{ y: 20, delay: 600 }}>
					<div class="phone-shell">
						<div class="mockup-card">
							<div class="card-image-box">
								<div class="badge-premium">
									<div class="icon-small"><StarIcon /></div>
									Premium
								</div>
								<div class="badge-offer">
									<div class="icon-small"><GiftIcon /></div>
									OFFRE INCLUSE
								</div>
								<img src={premiumData.images[0]} alt="Exemple Premium" class="card-img" />
								<div class="img-gradient-overlay"></div>
							</div>
							<div class="card-body">
								<span class="card-category">{premiumData.category}</span>
								<h2 class="card-title">{premiumData.businessName}</h2>
								<div class="card-location">
									{premiumData.city} • {premiumData.postalCode}
								</div>
							</div>
						</div>
					</div>
					<div class="comparison-info">
						<a href="/carnet/rejoindre/inscription?plan=premium" class="btn-choice primary pulse-button">
							Créez votre vitrine avec offre <i class="fa-solid fa-star"></i>
						</a>
					</div>
				</div>
			</div>
		</div>
	</header>
	
	<!-- QUICK ACTION SECTION (REMOVED FINAL CTA DOWN, MOVED UP) -->
	<section class="final-cta">
		<h2>Prêt à booster votre activité ?</h2>
		<a href="/espace-commercant/rejoindre" class="cta-button">
			Créez votre vitrine <i class="fa-solid fa-star"></i>
		</a>
		<p class="sub-cta">Sans engagement. Annulable à tout moment.</p>
	</section>

	<!-- STEPS SECTION -->
	<section class="steps-section">
		<h2 class="section-title">Comment ça marche ?</h2>
		<div class="steps-grid">
			<div class="step-card">
				<div class="step-number">1</div>
				<h3>Vous créez votre vitrine</h3>
				<p>Renseignez vos infos, téléchargez vos photos et choisissez l'option qui vous convient.</p>
			</div>
			<div class="step-line"></div>
			<div class="step-card">
				<div class="step-number">2</div>
				<h3>Vous créez votre offre</h3>
				<p>Ex: "30% sur les achats avant 11h", "-20% le mardi", "Dessert offert"...</p>
			</div>
			<div class="step-line"></div>
			<div class="step-card">
				<div class="step-number">3</div>
				<h3>Vous créez votre dynamique</h3>
				<p>La tribu vous présente l'offre sur son téléphone pour en profiter lors du passage en caisse.</p>
			</div>
		</div>
	</section>

	<!-- SHOWCASE SECTION (NEW) -->
	<section class="showcase-section">
		<h2 class="section-title">L'application "All-in-one" de l'ouest Lyonnais</h2>
		<p class="section-subtitle">
			Une interface moderne et intuitive qui met votre commerce en valeur.
		</p>

		<div class="app-screens">
			<div class="screen-item" in:fly={{ y: 50, duration: 800 }}>
				<div class="phone-shell small-phone">
					<img src={maVitrine} alt="Votre vitrine" class="mockup-full-img" />
				</div>
				<div class="screen-caption">Votre vitrine</div>
			</div>
			
			<div class="screen-item center-screen" in:fly={{ y: 50, duration: 800, delay: 200 }}>
				<div class="phone-shell">
					<div class="mock-screen mock-offer-screen">
						<div class="mock-offer-header">
							<span class="mock-badge-top">ÉPICERIE FINE</span>
							<h4>L'Épicerie Gourmande</h4>
							<p>Brindas • 69126</p>
						</div>
						<div class="mock-offer-card">
							<div class="mock-offer-tag">OFFRE EXCLUSIVE</div>
							<div class="mock-offer-discount">-20%</div>
							<p class="mock-offer-desc">sur tout le magasin sur présentation de l'app</p>
							<div class="mock-offer-btn">DÉCOUVRIR L'OFFRE</div>
						</div>
						<div class="mock-offer-about">
							<h5>Notre Histoire</h5>
							<p>Produits locaux en direct du producteur : fromages, charcuterie, vins...</p>
						</div>
						<div class="mock-offer-actions">
							<span class="mock-action-primary"><i class="fa-solid fa-phone"></i> Appeler</span>
							<span class="mock-action-secondary"><i class="fa-solid fa-location-dot"></i> Itinéraire</span>
						</div>
					</div>
				</div>
				<div class="screen-caption">Votre offre</div>
			</div>
			
			<div class="screen-item" in:fly={{ y: 50, duration: 800, delay: 400 }}>
				<div class="phone-shell small-phone">
					<div class="mock-screen mock-dash-screen">
						<div class="mock-dash-top">
							<div class="mock-dash-brand">
								<span class="mock-dash-title">Mon commerce</span>
								<span class="mock-dash-status">● En ligne</span>
							</div>
							<div class="mock-dash-stats">
								<div class="mock-stat">
									<strong>248</strong>
									<span>Vues</span>
								</div>
								<div class="mock-stat">
									<strong>42</strong>
									<span>Clics</span>
								</div>
								<div class="mock-stat">
									<strong>18</strong>
									<span>Favoris</span>
								</div>
							</div>
						</div>
						<div class="mock-dash-menu">
							<div class="mock-menu-row">
								<span class="mock-menu-ico blue"><i class="fa-solid fa-pen"></i></span>
								<span>Modifier ma fiche</span>
								<i class="fa-solid fa-chevron-right mock-chev"></i>
							</div>
							<div class="mock-menu-row">
								<span class="mock-menu-ico pink"><i class="fa-solid fa-tag"></i></span>
								<span>Gérer mon offre</span>
								<i class="fa-solid fa-chevron-right mock-chev"></i>
							</div>
							<div class="mock-menu-row">
								<span class="mock-menu-ico green"><i class="fa-solid fa-images"></i></span>
								<span>Mes photos</span>
								<i class="fa-solid fa-chevron-right mock-chev"></i>
							</div>
						</div>
						<div class="mock-dash-footer-card">
							<span><i class="fa-solid fa-calendar-plus"></i> Publier un événement</span>
							<small>100% gratuit</small>
						</div>
					</div>
				</div>
				<div class="screen-caption">Votre interface de gestion</div>
			</div>
		</div>
	</section>

	<!-- EXAMPLES SECTION -->
	<section class="examples-section">
		<h2 class="section-title">Des exemples concrets</h2>
		<p class="section-subtitle">Quel que soit votre métier, vous avez une offre à proposer.</p>

		<div class="examples-grid">
			<!-- Example 1 -->
			<div class="example-card">
				<div class="example-icon"><i class="fa-solid fa-bread-slice"></i></div>
				<div class="example-content">
					<h3>Boulangerie</h3>
					<div class="offer-box">"1 Croissant offert pour tout achat de 10€"</div>
					<p class="result">
						<i class="fa-solid fa-chart-line"></i> +15 paniers moyens augmentés / semaine
					</p>
				</div>
			</div>

			<!-- Example 2 -->
			<div class="example-card">
				<div class="example-icon"><i class="fa-solid fa-scissors"></i></div>
				<div class="example-content">
					<h3>Coiffeur</h3>
					<div class="offer-box">"-20% sur la coupe Homme le Mardi matin"</div>
					<p class="result"><i class="fa-solid fa-clock"></i> Remplissage des créneaux creux</p>
				</div>
			</div>

			<!-- Example 3 -->
			<div class="example-card">
				<div class="example-icon"><i class="fa-solid fa-utensils"></i></div>
				<div class="example-content">
					<h3>Restaurateur</h3>
					<div class="offer-box">"Le café offert pour tout Menu du Jour"</div>
					<p class="result">
						<i class="fa-solid fa-heart"></i> Fidélisation de la clientèle locale
					</p>
				</div>
			</div>
		</div>
	</section>
</div>

<style>
	:global(body) {
		margin: 0;
		font-family: 'Poppins', sans-serif;
	}

	.page-wrapper {
		background: #ffffff;
		overflow-x: hidden;
	}

	/* --- HERO --- */
	.hero-section {
		min-height: 80vh;
		max-width: var(--desktop);
		margin: 0 auto;
		display: grid;
		grid-template-columns: 1fr 1fr;
		align-items: center;
		padding: var(--spacing-xl) var(--spacing-md);
		gap: var(--spacing-xl);
	}

	.hero-content h1 {
		font-family: var(--FFTitle);
		font-size: 3.5rem;
		line-height: 1.1;
		margin-bottom: var(--spacing-md);
		color: var(--text);
	}

	.highlight {
		color: var(--cta);
		position: relative;
		white-space: nowrap;
	}

	.highlight::after {
		content: '';
		position: absolute;
		bottom: 5px;
		left: 0;
		width: 100%;
		height: 15px;
		background: #fbd5c6;
		z-index: -1;
		opacity: 0.6;
		transform: rotate(-2deg);
	}

	.hero-subtitle {
		font-size: 1.3rem;
		color: var(--secondary);
		margin-bottom: var(--spacing-lg);
		line-height: 1.6;
		max-width: 90%;
	}

	.badge-pro {
		display: inline-flex;
		align-items: center;
		gap: 8px;
		background: #fff5f2;
		color: var(--cta);
		padding: 6px 16px;
		border-radius: 50px;
		font-weight: 800;
		font-size: 0.8rem;
		margin-bottom: var(--spacing-md);
		text-transform: uppercase;
		border: 1px solid #fbd5c6;
		letter-spacing: 0.05em;
	}

	.btn-choice {
		display: flex;
		align-items: center;
		justify-content: center;
		gap: 8px;
		padding: 12px;
		border-radius: 12px;
		text-decoration: none;
		font-weight: 700;
		font-size: 0.9rem;
		transition: all 0.2s ease;
		box-shadow: 0 8px 20px rgba(0, 0, 0, 0.15);
	}

	.btn-choice.secondary {
		background: #f1f3f5;
		color: #495057;
	}

	.btn-choice.secondary:hover {
		background: #e9ecef;
		box-shadow: 0 10px 25px rgba(0, 0, 0, 0.2);
		transform: scale(1.02);
	}

	.btn-choice.primary {
		background: var(--cta);
		color: white;
		box-shadow: 0 10px 25px rgba(217, 70, 122, 0.5);
	}

	.btn-choice.primary:hover {
		background: var(--ctaHover);
		transform: scale(1.02);
		box-shadow: 0 15px 35px rgba(217, 70, 122, 0.6);
	}

	.pulse-button {
		animation: pulse-small 2s infinite;
	}

	@keyframes pulse-small {
		0% { box-shadow: 0 10px 25px rgba(217, 70, 122, 0.5), 0 0 0 0 rgba(217, 70, 122, 0.6); }
		70% { box-shadow: 0 10px 25px rgba(217, 70, 122, 0.5), 0 0 0 20px rgba(217, 70, 122, 0); }
		100% { box-shadow: 0 10px 25px rgba(217, 70, 122, 0.5), 0 0 0 0 rgba(217, 70, 122, 0); }
	}

	/* --- Comparison Grid --- */
	.comparison-grid {
		display: grid;
		grid-template-columns: 1fr 1fr;
		gap: 30px;
		align-items: end;
	}

	.comparison-item {
		display: flex;
		flex-direction: column;
		align-items: center;
		gap: 15px;
	}

	/* --- Mockup Components --- */
	.phone-shell {
		width: 100%;
		max-width: 200px;
		background: #000;
		border: 4px solid #1a1a1a;
		border-radius: 36px;
		overflow: hidden;
		box-shadow: 0 25px 50px -12px rgba(0, 0, 0, 0.4);
		position: relative;
	}

	.mockup-card {
		background: white;
		display: flex;
		flex-direction: column;
		height: 380px; /* Aligned with a taller smartphone aspect ratio */
	}

	.card-image-box {
		height: 220px;
		position: relative;
		overflow: hidden;
		flex-shrink: 0;
	}

	.card-img {
		width: 100%;
		height: 100%;
		object-fit: cover;
	}

	.badge-premium, .badge-offer {
		position: absolute;
		padding: 4px 8px;
		border-radius: 4px;
		font-size: 0.6rem;
		font-weight: 800;
		text-transform: uppercase;
		display: flex;
		align-items: center;
		gap: 4px;
		z-index: 2;
	}

	.badge-premium {
		top: 10px;
		left: 10px;
		background: rgba(17, 24, 39, 0.9);
		color: #facc15;
	}

	.badge-offer {
		bottom: 10px;
		right: 10px;
		background: rgba(255, 255, 255, 0.95);
		color: var(--primary);
	}

	.card-body {
		padding: 15px;
		display: flex;
		flex-direction: column;
		flex: 1;
	}

	.card-category {
		color: var(--accent);
		font-size: 0.55rem;
		font-weight: 700;
		text-transform: uppercase;
		margin-bottom: 5px;
	}

	.card-title {
		font-size: 1rem;
		font-weight: 800;
		color: var(--text);
		margin-bottom: 5px;
		line-height: 1.2;
	}

	.card-location {
		font-size: 0.7rem;
		color: #6c757d;
	}

	.img-gradient-overlay {
		position: absolute;
		inset: 0;
		background: linear-gradient(to top, rgba(0,0,0,0.4), transparent);
	}

	.icon-small {
		width: 12px;
		height: 12px;
	}
	
	.icon-small :global(svg) {
		width: 100%;
		height: 100%;
	}

	.comparison-info .btn-choice {
		padding: 10px;
		font-size: 0.85rem;
		margin-top: 10px;
	}

	/* --- STEPS --- */
	.steps-section {
		background: #f8f9fa;
		padding: var(--spacing-xl) var(--spacing-md);
		text-align: center;
	}

	.section-title {
		font-size: 2.5rem;
		margin-bottom: var(--spacing-xl);
		color: var(--text);
		font-family: var(--FFTitle);
	}

	.steps-grid {
		max-width: 1000px;
		margin: 0 auto;
		display: flex;
		justify-content: space-between;
		align-items: flex-start;
		position: relative;
	}

	.step-card {
		flex: 1;
		display: flex;
		flex-direction: column;
		align-items: center;
		gap: 15px;
		padding: 0 20px;
	}

	.step-number {
		width: 50px;
		height: 50px;
		background: var(--cta);
		color: white;
		font-size: 1.5rem;
		font-weight: 700;
		border-radius: 50%;
		display: flex;
		align-items: center;
		justify-content: center;
		margin-bottom: 10px;
	}

	.step-card h3 {
		font-size: 1.2rem;
		margin-bottom: 5px;
	}
	.step-card p {
		font-size: 0.95rem;
		color: var(--secondary);
	}

	.step-line {
		flex: 0.5;
		height: 2px;
		background: #e9ecef;
		margin-top: 25px;
	}

	/* --- SHOWCASE --- */
	.showcase-section {
		padding: var(--spacing-xl) var(--spacing-md);
		text-align: center;
		background: white;
		overflow: hidden;
	}

	.app-screens {
		display: flex;
		justify-content: center;
		align-items: flex-end; /* Align bottom to handle different sizes if any */
		gap: 30px;
		padding-top: 30px;
		flex-wrap: wrap;
	}

	.screen-item {
		display: flex;
		flex-direction: column;
		align-items: center;
		gap: 15px;
		width: 230px;
	}

	.small-phone {
		transform: scale(0.95);
		opacity: 0.95;
	}

	.mockup-full-img {
		width: 100%;
		height: 380px;
		object-fit: cover;
		object-position: top center;
		background: #ffffff;
		display: block;
	}

	/* HTML/CSS PHONE MOCKUPS */
	.mock-screen {
		width: 100%;
		height: 380px;
		background: #f8fafc;
		display: flex;
		flex-direction: column;
		text-align: left;
		font-family: var(--FFBody, system-ui, sans-serif);
		overflow: hidden;
	}

	.mock-offer-header {
		background: linear-gradient(135deg, #1e293b 0%, #0f172a 100%);
		color: white;
		padding: 16px 14px 14px;
	}

	.mock-badge-top {
		display: inline-block;
		background: rgba(255, 255, 255, 0.16);
		color: #f8fafc;
		font-size: 0.6rem;
		font-weight: 800;
		letter-spacing: 0.6px;
		padding: 2px 7px;
		border-radius: 999px;
		margin-bottom: 6px;
	}

	.mock-offer-header h4 {
		margin: 0;
		font-size: 0.95rem;
		font-weight: 800;
		color: white;
	}

	.mock-offer-header p {
		margin: 2px 0 0;
		font-size: 0.72rem;
		opacity: 0.8;
	}

	.mock-offer-card {
		margin: 12px 12px 10px;
		background: linear-gradient(135deg, #fff1f5 0%, #ffe4ec 100%);
		border: 1.5px solid #f472b6;
		border-radius: 14px;
		padding: 12px;
		text-align: center;
	}

	.mock-offer-tag {
		font-size: 0.6rem;
		font-weight: 800;
		color: #db2777;
		letter-spacing: 0.5px;
	}

	.mock-offer-discount {
		font-size: 1.7rem;
		font-weight: 900;
		color: #be185d;
		line-height: 1.1;
		margin: 4px 0;
	}

	.mock-offer-desc {
		font-size: 0.7rem;
		color: #475569;
		margin: 0 0 10px;
		line-height: 1.3;
	}

	.mock-offer-btn {
		background: #db2777;
		color: white;
		font-size: 0.68rem;
		font-weight: 800;
		padding: 7px 10px;
		border-radius: 8px;
		letter-spacing: 0.4px;
	}

	.mock-offer-about {
		padding: 4px 14px 8px;
		flex: 1;
	}

	.mock-offer-about h5 {
		margin: 0 0 4px;
		font-size: 0.78rem;
		font-weight: 800;
		color: #1e293b;
	}

	.mock-offer-about p {
		margin: 0;
		font-size: 0.68rem;
		color: #64748b;
		line-height: 1.35;
	}

	.mock-offer-actions {
		display: flex;
		gap: 8px;
		padding: 10px 12px 12px;
		background: white;
		border-top: 1px solid #e2e8f0;
	}

	.mock-action-primary,
	.mock-action-secondary {
		flex: 1;
		text-align: center;
		font-size: 0.68rem;
		font-weight: 700;
		padding: 7px 6px;
		border-radius: 8px;
	}

	.mock-action-primary {
		background: #db2777;
		color: white;
	}

	.mock-action-secondary {
		background: #f1f5f9;
		color: #1e293b;
	}

	/* DASHBOARD MOCKUP */
	.mock-dash-top {
		background: linear-gradient(135deg, #1e293b 0%, #0f172a 100%);
		color: white;
		padding: 14px 12px;
	}

	.mock-dash-brand {
		display: flex;
		justify-content: space-between;
		align-items: center;
		margin-bottom: 12px;
	}

	.mock-dash-title {
		font-size: 0.85rem;
		font-weight: 800;
	}

	.mock-dash-status {
		font-size: 0.65rem;
		font-weight: 700;
		color: #34d399;
		background: rgba(16, 185, 129, 0.15);
		padding: 2px 7px;
		border-radius: 999px;
	}

	.mock-dash-stats {
		display: grid;
		grid-template-columns: repeat(3, 1fr);
		gap: 6px;
	}

	.mock-stat {
		background: rgba(255, 255, 255, 0.1);
		border-radius: 10px;
		padding: 8px 4px;
		text-align: center;
	}

	.mock-stat strong {
		display: block;
		font-size: 0.92rem;
		font-weight: 900;
		color: white;
	}

	.mock-stat span {
		font-size: 0.62rem;
		color: #cbd5e1;
	}

	.mock-dash-menu {
		padding: 12px;
		display: flex;
		flex-direction: column;
		gap: 8px;
		flex: 1;
	}

	.mock-menu-row {
		background: white;
		border: 1px solid #e2e8f0;
		border-radius: 10px;
		padding: 9px 10px;
		display: flex;
		align-items: center;
		gap: 8px;
		font-size: 0.74rem;
		font-weight: 700;
		color: #1e293b;
	}

	.mock-menu-ico {
		width: 24px;
		height: 24px;
		border-radius: 7px;
		display: flex;
		align-items: center;
		justify-content: center;
		font-size: 0.7rem;
	}

	.mock-menu-ico.blue { background: #eff6ff; color: #2563eb; }
	.mock-menu-ico.pink { background: #fdf2f8; color: #db2777; }
	.mock-menu-ico.green { background: #ecfdf5; color: #059669; }

	.mock-chev {
		margin-left: auto;
		font-size: 0.65rem;
		color: #94a3b8;
	}

	.mock-dash-footer-card {
		margin: 0 12px 12px;
		background: linear-gradient(135deg, #2563eb 0%, #1d4ed8 100%);
		color: white;
		border-radius: 10px;
		padding: 10px 12px;
		display: flex;
		justify-content: space-between;
		align-items: center;
		font-size: 0.72rem;
		font-weight: 700;
	}

	.mock-dash-footer-card small {
		background: rgba(255, 255, 255, 0.2);
		padding: 2px 6px;
		border-radius: 6px;
		font-size: 0.6rem;
	}

	.center-screen {
		z-index: 2;
		width: 250px;
	}

	.center-screen .phone-shell {
		border-color: #2a2a2a;
		box-shadow: 0 30px 60px -12px rgba(0, 0, 0, 0.5);
	}

	.screen-caption {
		font-weight: 700;
		color: var(--text);
		font-size: 1rem;
		margin-top: 5px;
	}

	/* --- EXAMPLES --- */
	.examples-section {
		padding: var(--spacing-xl) var(--spacing-md);
		max-width: var(--desktop);
		margin: 0 auto;
		text-align: center;
	}

	.section-subtitle {
		font-size: 1.2rem;
		color: var(--secondary);
		margin-top: -30px;
		margin-bottom: var(--spacing-xl);
	}

	.examples-grid {
		display: grid;
		grid-template-columns: repeat(3, 1fr);
		gap: var(--spacing-lg);
	}

	.example-card {
		background: white;
		border: 1px solid #eee;
		border-radius: var(--radius-lg);
		padding: 30px;
		transition: transform 0.3s ease;
		box-shadow: 0 5px 15px rgba(0, 0, 0, 0.03);
	}

	.example-card:hover {
		transform: translateY(-10px);
		box-shadow: 0 15px 30px rgba(0, 0, 0, 0.08);
	}

	.example-icon {
		font-size: 2.5rem;
		color: var(--secondary);
		margin-bottom: 20px;
	}

	.offer-box {
		background: #fff5f2;
		color: var(--cta);
		font-weight: 700;
		padding: 10px;
		border-radius: 8px;
		margin: 15px 0;
		font-size: 0.95rem;
		border: 1px dashed var(--ctaFade);
	}

	.result {
		font-size: 0.85rem;
		color: #10b981;
		font-weight: 600;
	}

	/* --- FINAL CTA --- */
	.final-cta {
		background: #073b4c;
		color: white;
		text-align: center;
		padding: var(--spacing-xl) var(--spacing-md);
	}

	.final-cta h2 {
		color: white;
		margin-bottom: var(--spacing-lg);
		font-size: 2.5rem;
	}

	.cta-button {
		display: inline-flex;
		align-items: center;
		gap: 10px;
		background: var(--cta);
		color: white;
		padding: 15px 30px;
		border-radius: 50px;
		font-weight: 700;
		font-size: 1.2rem;
		text-decoration: none;
		transition: all 0.3s ease;
		box-shadow: 0 5px 20px rgba(0, 0, 0, 0.3);
	}

	.cta-button:hover {
		transform: scale(1.05);
		background: var(--ctaHover);
		box-shadow: 0 10px 30px rgba(0, 0, 0, 0.4);
	}

	.sub-cta {
		margin-top: 15px;
		opacity: 0.7;
		font-size: 0.9rem;
	}

	/* RESPONSIVE */
	@media (max-width: 1024px) {
		.hero-section {
			grid-template-columns: 1fr;
			text-align: center;
		}

		.hero-content h1 {
			font-size: 2.5rem;
		}
		.hero-subtitle {
			margin: 0 auto var(--spacing-lg) auto;
		}

		.comparison-grid {
			grid-template-columns: 1fr;
			max-width: 400px;
			margin: var(--spacing-md) auto 0;
			gap: 40px;
		}

		.steps-grid {
			flex-direction: column;
			align-items: center;
			gap: 30px;
		}
		.step-line {
			display: none;
		}

		.examples-grid {
			grid-template-columns: 1fr;
		}
	}
</style>
