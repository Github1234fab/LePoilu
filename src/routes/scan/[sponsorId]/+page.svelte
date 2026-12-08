<script>
	import { page } from '$app/stores';
	import { onMount } from 'svelte';
	import { fly } from 'svelte/transition';
	import { db } from '$lib/firebase';
	import { doc, getDoc } from 'firebase/firestore';
	import IOS from '$lib/assets/ios.png';
	import Android from '$lib/assets/android.png';

	const downloadLinks = {
		ios: 'https://apps.apple.com/fr/app/le-poilu-officiel/id6759300549',
		android: 'https://play.google.com/store/apps/details?id=com.gralypho.lepoilu'
	};

	$: sponsorId = $page.params.sponsorId;

	let loading = true;
	let sponsor = null;

	onMount(async () => {
		try {
			const sponsorSnap = await getDoc(doc(db, 'Sponsors', sponsorId));
			if (sponsorSnap.exists()) {
				sponsor = { id: sponsorSnap.id, ...sponsorSnap.data() };
			}
		} catch (err) {
			console.error('Erreur chargement commerce:', err);
		} finally {
			loading = false;
		}
	});
</script>

<svelte:head>
	<title>Gagnez des Poils sur l'app — Le Poilu</title>
</svelte:head>

<main class="scan-page">
	<div class="scan-card" in:fly={{ y: 20, duration: 400 }}>
		{#if loading}
			<div class="scan-loading">
				<i class="fa-solid fa-spinner fa-spin"></i>
				<p>Chargement...</p>
			</div>
		{:else}
			<div class="scan-icon orange">
				<i class="fa-solid fa-mobile-screen-button"></i>
			</div>

			{#if sponsor}
				<span class="shop-badge">{sponsor.businessName}</span>
			{/if}

			<h1>Gagnez +10 Poils dans l'application Le Poilu !</h1>
			<p class="scan-desc">
				Pour valider votre passage et cumuler vos <strong>Poils</strong>, scannez ce QR Code
				directement depuis l'application mobile <strong>Le Poilu</strong>.
			</p>

			{#if sponsor?.promoOffer}
				<div class="offer-box">
					<span class="offer-label">Offre du commerçant</span>
					<p>{sponsor.promoOffer}</p>
				</div>
			{/if}

			<p class="download-label">Téléchargez gratuitement l'application :</p>
			<div class="store-buttons">
				<a href={downloadLinks.ios} target="_blank" rel="noopener noreferrer">
					<img src={IOS} alt="Télécharger sur l'App Store" />
				</a>
				<a href={downloadLinks.android} target="_blank" rel="noopener noreferrer">
					<img src={Android} alt="Télécharger sur Google Play" />
				</a>
			</div>

			<a href="/les-poils" class="learn-more">En savoir plus sur Les Poils →</a>
		{/if}
	</div>
</main>

<style>
	.scan-page {
		min-height: 75vh;
		display: flex;
		align-items: center;
		justify-content: center;
		padding: 2rem 1.25rem;
		background: #f8fafc;
	}

	.scan-card {
		background: white;
		border-radius: 28px;
		padding: 2.5rem 2rem;
		max-width: 460px;
		width: 100%;
		text-align: center;
		box-shadow: 0 20px 50px rgba(15, 23, 42, 0.08);
		border: 1px solid #e2e8f0;
	}

	.scan-loading {
		padding: 2rem 0;
		color: #64748b;
	}

	.scan-loading i {
		font-size: 2.5rem;
		color: #ff6101;
		margin-bottom: 1rem;
	}

	.scan-icon {
		width: 72px;
		height: 72px;
		border-radius: 50%;
		display: flex;
		align-items: center;
		justify-content: center;
		font-size: 2rem;
		margin: 0 auto 1.25rem;
		background: #fff7ed;
		color: #ff6101;
	}

	.shop-badge {
		display: inline-block;
		font-weight: 900;
		font-size: 0.85rem;
		padding: 0.35rem 1rem;
		border-radius: 999px;
		margin-bottom: 0.9rem;
		background: #f1f5f9;
		color: #1e293b;
	}

	h1 {
		font-family: var(--FFTitle);
		font-size: 1.65rem;
		font-weight: 900;
		color: #1e293b;
		margin: 0 0 0.75rem;
		line-height: 1.2;
	}

	.scan-desc {
		color: #475569;
		font-size: 0.98rem;
		line-height: 1.55;
		margin: 0 0 1.5rem;
	}

	.offer-box {
		background: #fff1f5;
		border: 1.5px solid #f472b6;
		border-radius: 16px;
		padding: 1rem 1.25rem;
		margin-bottom: 1.5rem;
	}

	.offer-label {
		display: block;
		font-size: 0.72rem;
		font-weight: 800;
		text-transform: uppercase;
		letter-spacing: 0.6px;
		color: #db2777;
		margin-bottom: 0.3rem;
	}

	.offer-box p {
		margin: 0;
		font-weight: 800;
		color: #1e293b;
		font-size: 1rem;
	}

	.download-label {
		font-weight: 700;
		color: #1e293b;
		font-size: 0.9rem;
		margin: 0 0 0.9rem;
	}

	.store-buttons {
		display: flex;
		justify-content: center;
		gap: 0.85rem;
		flex-wrap: wrap;
		margin-bottom: 1.5rem;
	}

	.store-buttons img {
		height: 46px;
		width: auto;
		border-radius: 8px;
		transition: transform 0.2s;
	}

	.store-buttons img:hover {
		transform: scale(1.04);
	}

	.learn-more {
		color: #ff6101;
		font-weight: 700;
		font-size: 0.9rem;
		text-decoration: none;
	}

	.learn-more:hover {
		text-decoration: underline;
	}
</style>
