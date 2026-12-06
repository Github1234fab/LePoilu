<script>
	import { fade } from 'svelte/transition';
	import { onMount } from 'svelte';
	import { db } from '$lib/firebase';
	import { collection, getDocs, query, orderBy } from 'firebase/firestore';
	import PoiluOk from '../../lib/assets/Poilu-ok.png';
	import PoilsTuft from '$lib/Components/PoilsTuft.svelte';

	const ranks = [
		{
			icon: 'fa-solid fa-seedling',
			name: 'Curieux',
			threshold: 'Dès 0 Poil',
			desc: 'Bienvenue dans la tribu ! Scannez votre premier QR Code pour démarrer.'
		},
		{
			icon: 'fa-solid fa-compass',
			name: 'Habitué',
			threshold: '50 Poils cumulés',
			desc: 'Vous soutenez déjà vos commerçants locaux et profitez de vos premiers cadeaux.'
		},
		{
			icon: 'fa-solid fa-mountain',
			name: 'Explorateur',
			threshold: '150 Poils cumulés',
			desc: "L'Ouest Lyonnais n'a plus de secrets pour vous. De nouveaux avantages vous attendent."
		},
		{
			icon: 'fa-solid fa-crown',
			name: 'Chef de Tribu',
			threshold: '300 Poils cumulés',
			desc: 'Le rang ultime : statut ambassadeur et surprises exclusives de la Tribu.'
		}
	];

	const defaultRewards = [
		{
			poils: 30,
			icon: 'fa-solid fa-mug-hot',
			title: '1 café ou viennoiserie offerte',
			partner: 'Chez nos partenaires locaux',
			tag: 'Facile à débloquer'
		},
		{
			poils: 50,
			icon: 'fa-solid fa-bag-shopping',
			title: 'Bon d’achat de 10 €',
			partner: 'Ressourcerie & commerces partenaires',
			tag: 'Populaire'
		},
		{
			poils: 100,
			icon: 'fa-solid fa-film',
			title: '2 places de cinéma',
			partner: 'Cinémas de l’Ouest Lyonnais',
			tag: 'Coup de cœur'
		}
	];

	let monthlyRewards = defaultRewards;

	onMount(async () => {
		try {
			const q = query(collection(db, 'PoilsRewards'), orderBy('poils', 'asc'));
			const snap = await getDocs(q);
			const loaded = snap.docs
				.map((d) => ({ id: d.id, ...d.data() }))
				.filter((r) => r.active !== false);
			if (loaded.length > 0) {
				monthlyRewards = loaded;
			}
		} catch (err) {
			console.warn('Utilisation des récompenses par défaut:', err);
		}
	});
</script>

<svelte:head>
	<title>Les Poils — Gagnez des récompenses locales | Le Poilu</title>
	<meta
		name="description"
		content="Découvrez Les Poils : scannez le QR Code chez vos commerçants de l'Ouest Lyonnais, cumulez des Poils et échangez-les contre des récompenses locales."
	/>
</svelte:head>

<main>
	<!-- HERO -->
	<section class="poils-hero">
		<div class="hero-content" in:fade>
			<div class="hero-text">
				<span class="eyebrow">LA FIDÉLITÉ LOCALE</span>
				<h1>Gagnez des Poils chez vos commerçants locaux.</h1>
				<p>
					À chaque passage chez un commerçant du Poilu, scannez le QR Code en caisse,
					cumulez des <strong>Poils</strong> et échangez-les contre de vraies récompenses, sur l'ensemble du territoire des 80 communes de l'Ouest Lyonnais.
				</p>
				<div class="hero-actions">
					<a href="/compte" class="btn-primary">Créer mon compte gratuit</a>
					<a href="/carnet" class="btn-secondary">Voir les commerçants</a>
				</div>
			</div>
			<div class="hero-visual">
				<img src={PoiluOk} alt="Le Poilu" class="poilu-img" />
			</div>
		</div>
	</section>

	<!-- HOW IT WORKS -->
	<section class="steps-section">
		<div class="section-header">
			<h2 class="tuft-heading">
				<PoilsTuft size={32} />
				<span>Comment ça marche ?</span>
				<PoilsTuft size={32} flip />
			</h2>
			<p>Simple, gratuit et 100 % local : en 3 étapes vous commencez à cumuler.</p>
		</div>

		<div class="steps-grid">
			<div class="step-card">
				<div class="step-num">1</div>
				<h3>Créez votre compte</h3>
				<p>
					L'inscription est 100 % gratuite et prend 30 secondes. Elle permet d'enregistrer votre
					compteur de Poils.
				</p>
			</div>
			<div class="step-card">
				<div class="step-num">2</div>
				<h3>Scannez en caisse</h3>
				<p>
					Chez un commerçant, scannez le QR Code Le Poilu en caisse pour profiter de
					son offre et gagner des Poils.
				</p>
			</div>
			<div class="step-card">
				<div class="step-num">3</div>
				<h3>Échangez vos Poils</h3>
				<p>
					Dès que vous atteignez un palier, échangez vos Poils depuis votre compte contre les
					récompenses du mois !
				</p>
			</div>
		</div>
	</section>

	<!-- MONTHLY REWARDS -->
	<section class="rewards-section">
		<div class="section-header">
			<span class="badge-orange">EXEMPLES DE RÉCOMPENSES</span>
			<h2 class="tuft-heading">
				<PoilsTuft size={32} />
				<span>Ce que vous pouvez débloquer avec vos Poils</span>
				<PoilsTuft size={32} flip />
			</h2>
			<p>
				Chaque mois, de nouveaux cadeaux locaux à échanger directement depuis votre espace
				<strong>Mon compte</strong>.
			</p>
		</div>

		<div class="rewards-grid">
			{#each monthlyRewards as reward}
				<article class="reward-card">
					<span class="reward-tag">{reward.tag}</span>
					<div class="reward-icon">
						<i class={reward.icon}></i>
					</div>
					<div class="reward-cost">{reward.poils} Poils</div>
					<h3>{reward.title}</h3>
					<p>{reward.partner}</p>
				</article>
			{/each}
		</div>

		<div class="rewards-cta">
			<a href="/compte" class="btn-primary">Voir mon compteur de Poils</a>
		</div>
	</section>

	<!-- RANKS SECTION -->
	<section class="ranks-section">
		<div class="section-header">
			<span class="badge-orange">PROGRESSION DE LA TRIBU</span>
			<h2 class="tuft-heading">
				<PoilsTuft size={32} />
				<span>Grimpez les rangs en cumulant des Poils</span>
				<PoilsTuft size={32} flip />
			</h2>
			<p>
				Même lorsque vous échangez vos Poils contre des cadeaux, votre total cumulé reste enregistré
				et vous permet de débloquer de nouveaux rangs — avec des bonus exclusifs à chaque palier.
			</p>
		</div>

		<div class="ranks-grid">
			{#each ranks as rank, i}
				<article class="rank-card" class:top-rank={i === ranks.length - 1}>
					<div class="rank-icon">
						<i class={rank.icon}></i>
					</div>
					<span class="rank-threshold">{rank.threshold}</span>
					<h3>{rank.name}</h3>
					<p>{rank.desc}</p>
				</article>
			{/each}
		</div>
	</section>

	<!-- MERCHANT SECTION -->
	<section class="merchant-section">
		<div class="merchant-box">
			<div class="merchant-text">
				<span class="merchant-badge">VOUS ÊTES COMMERÇANT ?</span>
				<h2>Attirez la tribu du Poilu dans votre boutique.</h2>
				<p>
					En créant votre vitrine sur Le Poilu, vous recevez votre <strong>QR Code en caisse</strong> :
					il fait connaître votre commerce, valide vos offres exclusives et récompense vos clients en
					Poils à chaque visite.
				</p>
				<div class="merchant-actions">
					<a href="/carnet/rejoindre" class="btn-merchant">Créer ma vitrine</a>
					<a href="/Contact" class="btn-outline">Devenir partenaire récompenses</a>
				</div>
			</div>
		</div>
	</section>
</main>

<style>
	main {
		background: #f8fafc;
		padding-bottom: 5rem;
	}

	/* HERO */
	.poils-hero {
		background: linear-gradient(135deg, #ff6101 0%, #e8843c 100%);
		color: white;
		padding: 5rem 1.5rem 6rem;
		border-radius: 0 0 60px 60px;
		position: relative;
		overflow: hidden;
		background-image:
			url("data:image/svg+xml,%3Csvg width='80' height='80' viewBox='0 0 80 80' xmlns='http://www.w3.org/2000/svg'%3E%3Cg fill='none' stroke='%23ffffff' stroke-opacity='0.09' stroke-width='2.5' stroke-linecap='round'%3E%3Cpath d='M16 32c-2-8 0-15 4-20'/%3E%3Cpath d='M24 34c-1-9 1-16 5-22'/%3E%3Cpath d='M56 66c-2-8 0-14 4-19'/%3E%3Cpath d='M64 68c-1-8 1-15 5-20'/%3E%3C/g%3E%3C/svg%3E"),
			linear-gradient(135deg, #ff6101 0%, #e8843c 100%);
	}

	.hero-content {
		max-width: 1150px;
		margin: 0 auto;
		display: grid;
		grid-template-columns: 1.25fr 0.75fr;
		gap: 3rem;
		align-items: center;
	}

	.eyebrow {
		display: inline-flex;
		align-items: center;
		gap: 0.45rem;
		background: rgba(255, 255, 255, 0.2);
		padding: 0.35rem 1rem;
		border-radius: 999px;
		font-weight: 800;
		font-size: 0.8rem;
		letter-spacing: 1.5px;
		margin-bottom: 1.25rem;
	}

	.eyebrow-poils {
		flex-shrink: 0;
	}

	.hero-text h1 {
		font-family: var(--FFTitle);
		font-size: clamp(2.1rem, 4.5vw, 3.4rem);
		font-weight: 900;
		line-height: 1.1;
		margin: 0 0 1.25rem;
	}

	.hero-text p {
		font-size: 1.15rem;
		line-height: 1.6;
		opacity: 0.95;
		margin: 0 0 2rem;
		max-width: 600px;
	}

	.hero-actions {
		display: flex;
		flex-wrap: wrap;
		gap: 1rem;
	}

	.btn-primary {
		background: #1e293b;
		color: white;
		padding: 1rem 2rem;
		border-radius: 999px;
		font-weight: 800;
		text-decoration: none;
		transition: transform 0.2s, box-shadow 0.2s;
		display: inline-block;
	}

	.btn-primary:hover {
		transform: translateY(-2px);
		box-shadow: 0 10px 20px rgba(15, 23, 42, 0.2);
	}

	.btn-secondary {
		background: rgba(255, 255, 255, 0.18);
		color: white;
		padding: 1rem 1.8rem;
		border-radius: 999px;
		font-weight: 700;
		text-decoration: none;
		border: 1px solid rgba(255, 255, 255, 0.35);
		transition: background 0.2s;
	}

	.btn-secondary:hover {
		background: rgba(255, 255, 255, 0.28);
	}

	.hero-visual {
		display: flex;
		justify-content: center;
	}

	.poilu-img {
		width: 100%;
		max-width: 320px;
		height: auto;
		filter: drop-shadow(0 20px 30px rgba(0, 0, 0, 0.2));
	}

	/* STEPS */
	.steps-section,
	.rewards-section,
	.merchant-section {
		max-width: 1100px;
		margin: 4rem auto 0;
		padding: 0 1.5rem;
	}

	.section-header {
		text-align: center;
		margin-bottom: 3rem;
	}

	.section-header h2 {
		font-family: var(--FFTitle);
		font-size: clamp(1.8rem, 3.5vw, 2.4rem);
		font-weight: 900;
		color: #1e293b;
		margin: 0 0 0.75rem;
	}

	.tuft-heading {
		display: inline-flex;
		align-items: center;
		justify-content: center;
		gap: 0.75rem;
		flex-wrap: wrap;	}

	.tuft-heading {
		display: inline-flex;
		align-items: center;
		justify-content: center;
		gap: 0.75rem;
		flex-wrap: wrap;
	}

	.section-header p {
		color: #64748b;
		font-size: 1.05rem;
		max-width: 640px;
		margin: 0 auto;
	}

	.steps-grid {
		display: grid;
		grid-template-columns: repeat(3, 1fr);
		gap: 1.5rem;
	}

	.step-card {
		background: white;
		border-radius: 24px;
		padding: 2rem;
		text-align: center;
		border: 1px solid #e2e8f0;
		box-shadow: 0 10px 25px rgba(0, 0, 0, 0.03);
	}

	.step-num {
		width: 48px;
		height: 48px;
		border-radius: 50%;
		background: #fff7ed;
		color: #ff6101;
		font-weight: 900;
		font-size: 1.25rem;
		display: flex;
		align-items: center;
		justify-content: center;
		margin: 0 auto 1.25rem;
	}

	.step-card h3 {
		font-size: 1.2rem;
		font-weight: 800;
		color: #1e293b;
		margin: 0 0 0.6rem;
	}

	.step-card p {
		color: #64748b;
		font-size: 0.95rem;
		line-height: 1.55;
		margin: 0;
	}

	/* REWARDS */
	.badge-orange {
		display: inline-block;
		background: rgba(255, 97, 1, 0.12);
		color: #ff6101;
		font-weight: 800;
		font-size: 0.8rem;
		letter-spacing: 1px;
		padding: 0.35rem 1rem;
		border-radius: 999px;
		margin-bottom: 1rem;
	}

	.rewards-grid {
		display: grid;
		grid-template-columns: repeat(3, 1fr);
		gap: 1.5rem;
		margin-bottom: 2.5rem;
	}

	.reward-card {
		background: white;
		border-radius: 24px;
		padding: 2rem 1.5rem;
		text-align: center;
		border: 1px solid #e2e8f0;
		box-shadow: 0 10px 25px rgba(0, 0, 0, 0.04);
		position: relative;
	}

	.reward-tag {
		display: inline-block;
		background: #f0fdf4;
		color: #059669;
		font-size: 0.72rem;
		font-weight: 800;
		padding: 0.25rem 0.75rem;
		border-radius: 999px;
		margin-bottom: 1rem;
	}

	.reward-icon {
		width: 56px;
		height: 56px;
		border-radius: 16px;
		background: #fff7ed;
		color: #ff6101;
		font-size: 1.5rem;
		display: flex;
		align-items: center;
		justify-content: center;
		margin: 0 auto 1rem;
	}

	.reward-cost {
		font-family: var(--FFTitle);
		font-size: 1.5rem;
		font-weight: 900;
		color: #ff6101;
		margin-bottom: 0.5rem;
	}

	.reward-card h3 {
		font-size: 1.1rem;
		font-weight: 800;
		color: #1e293b;
		margin: 0 0 0.4rem;
	}

	.reward-card p {
		color: #64748b;
		font-size: 0.9rem;
		margin: 0;
	}

	.rewards-cta {
		text-align: center;
	}

	/* RANKS */
	.ranks-section {
		max-width: 1100px;
		margin: 4rem auto 0;
		padding: 0 1.5rem;
	}

	.ranks-grid {
		display: grid;
		grid-template-columns: repeat(4, 1fr);
		gap: 1.25rem;
	}

	.rank-card {
		background: white;
		border-radius: 22px;
		padding: 1.75rem 1.25rem;
		text-align: center;
		border: 1px solid #e2e8f0;
		box-shadow: 0 10px 25px rgba(0, 0, 0, 0.03);
	}

	.rank-card.top-rank {
		border: 2px solid #ff6101;
		background: linear-gradient(180deg, #fff7ed 0%, #ffffff 100%);
	}

	.rank-icon {
		width: 50px;
		height: 50px;
		border-radius: 14px;
		background: #fff7ed;
		color: #ff6101;
		font-size: 1.35rem;
		display: flex;
		align-items: center;
		justify-content: center;
		margin: 0 auto 0.9rem;
	}

	.rank-threshold {
		display: inline-block;
		font-size: 0.72rem;
		font-weight: 800;
		color: #ff6101;
		background: rgba(255, 97, 1, 0.1);
		padding: 0.2rem 0.65rem;
		border-radius: 999px;
		margin-bottom: 0.6rem;
	}

	.rank-card h3 {
		font-size: 1.15rem;
		font-weight: 900;
		color: #1e293b;
		margin: 0 0 0.45rem;
	}

	.rank-card p {
		color: #64748b;
		font-size: 0.88rem;
		line-height: 1.5;
		margin: 0;
	}

	/* MERCHANT BOX */
	.merchant-box {
		background: linear-gradient(135deg, #1e293b 0%, #0f172a 100%);
		color: white;
		border-radius: 32px;
		padding: 3.5rem 2.5rem;
		text-align: center;
	}

	.merchant-badge {
		display: inline-block;
		background: rgba(16, 185, 129, 0.18);
		color: #34d399;
		font-weight: 800;
		font-size: 0.8rem;
		letter-spacing: 1px;
		padding: 0.35rem 1rem;
		border-radius: 999px;
		margin-bottom: 1rem;
	}

	.merchant-box h2 {
		font-family: var(--FFTitle);
		font-size: clamp(1.6rem, 3vw, 2.2rem);
		font-weight: 900;
		margin: 0 0 1rem;
	}

	.merchant-box p {
		max-width: 680px;
		margin: 0 auto 2rem;
		color: #cbd5e1;
		line-height: 1.6;
		font-size: 1.02rem;
	}

	.merchant-actions {
		display: flex;
		justify-content: center;
		flex-wrap: wrap;
		gap: 1rem;
	}

	.btn-merchant {
		background: #10b981;
		color: white;
		padding: 0.95rem 1.8rem;
		border-radius: 999px;
		font-weight: 800;
		text-decoration: none;
	}

	.btn-outline {
		background: transparent;
		color: white;
		border: 1px solid rgba(255, 255, 255, 0.35);
		padding: 0.95rem 1.8rem;
		border-radius: 999px;
		font-weight: 700;
		text-decoration: none;
	}

	@media (max-width: 900px) {
		.hero-content {
			grid-template-columns: 1fr;
			text-align: center;
		}
		.hero-text p {
			margin-left: auto;
			margin-right: auto;
		}
		.hero-actions {
			justify-content: center;
		}
		.steps-grid,
		.rewards-grid,
		.ranks-grid {
			grid-template-columns: 1fr;
		}
		.poilu-img {
			max-width: 220px;
		}
	}
</style>
