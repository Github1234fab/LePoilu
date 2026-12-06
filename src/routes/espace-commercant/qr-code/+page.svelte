<script>
	import { onMount } from 'svelte';
	import { auth, db } from '$lib/firebase';
	import { collection, query, where, getDocs } from 'firebase/firestore';
	import { goto } from '$app/navigation';

	let loading = true;
	let sponsor = null;
	let scanUrl = '';
	let qrImageUrl = '';

	onMount(() => {
		const unsubscribe = auth.onAuthStateChanged(async (user) => {
			if (!user || user.isAnonymous) {
				goto('/compte?redirect=/espace-commercant/qr-code');
				return;
			}
			try {
				const q = query(collection(db, 'Sponsors'), where('userId', '==', user.uid));
				const snap = await getDocs(q);
				if (!snap.empty) {
					sponsor = { id: snap.docs[0].id, ...snap.docs[0].data() };
					scanUrl = `${window.location.origin}/scan/${sponsor.id}`;
					qrImageUrl = `https://api.qrserver.com/v1/create-qr-code/?size=320x320&margin=12&data=${encodeURIComponent(scanUrl)}`;
				}
			} catch (err) {
				console.error('Erreur chargement QR Code:', err);
			} finally {
				loading = false;
			}
		});
		return unsubscribe;
	});

	function printPoster() {
		window.print();
	}
</script>

<svelte:head>
	<title>Mon QR Code en caisse — Le Poilu</title>
</svelte:head>

<main class="qr-page">
	<div class="top-bar no-print">
		<a href="/compte" class="back-link"><i class="fa-solid fa-arrow-left"></i> Retour à mon espace</a>
	</div>

	{#if loading}
		<div class="state-box">
			<i class="fa-solid fa-spinner fa-spin"></i>
			<p>Chargement de votre QR Code...</p>
		</div>
	{:else if !sponsor}
		<div class="state-box">
			<h2>Aucune vitrine trouvée</h2>
			<p>Créez votre vitrine commerçant pour obtenir votre QR Code Le Poilu.</p>
			<a href="/carnet/rejoindre" class="btn-print">Créer ma vitrine</a>
		</div>
	{:else}
		<header class="qr-header no-print">
			<h1>Votre QR Code en caisse</h1>
			<p>
				Imprimez ce chevalet et posez-le près de votre caisse. À chaque scan, vos clients
				valident votre offre et gagnent <strong>+10 Poils</strong> !
			</p>
			<div class="qr-stats-pill">
				<i class="fa-solid fa-qrcode"></i>
				<span>{sponsor.poilsScansCount || 0} scan(s) validé(s) dans votre commerce</span>
			</div>
			<div class="qr-actions">
				<button type="button" class="btn-print" on:click={printPoster}>
					<i class="fa-solid fa-print"></i> Imprimer mon chevalet QR Code
				</button>
			</div>
		</header>

		<!-- PRINTABLE COUNTER POSTER -->
		<section class="poster-card">
			<div class="poster-top">
				<span class="poster-brand">LE POILU • OUEST LYONNAIS</span>
				<h2>Scannez & gagnez des Poils !</h2>
				<p class="poster-shop">{sponsor.businessName}</p>
			</div>

			<div class="poster-qr-wrap">
				<img src={qrImageUrl} alt="QR Code Le Poilu pour {sponsor.businessName}" />
			</div>

			{#if sponsor.promoOffer}
				<div class="poster-offer">
					<span>OFFRE EXCLUSIVE LE POILU</span>
					<strong>{sponsor.promoOffer}</strong>
				</div>
			{/if}

			<p class="poster-footer">
				Scannez avec votre téléphone pour valider votre passage et cumuler <strong>+10 Poils</strong>
				échangeables contre des récompenses locales.
			</p>
		</section>
	{/if}
</main>

<style>
	.qr-page {
		max-width: 720px;
		margin: 0 auto;
		padding: 2rem 1.5rem 5rem;
	}

	.top-bar {
		margin-bottom: 1.5rem;
	}

	.back-link {
		color: #64748b;
		font-weight: 700;
		text-decoration: none;
		display: inline-flex;
		align-items: center;
		gap: 0.5rem;
	}

	.back-link:hover {
		color: #1e293b;
	}

	.state-box {
		text-align: center;
		padding: 4rem 2rem;
		background: white;
		border-radius: 24px;
		border: 1px solid #e2e8f0;
	}

	.qr-header {
		text-align: center;
		margin-bottom: 2.5rem;
	}

	.qr-header h1 {
		font-family: var(--FFTitle);
		font-size: 2rem;
		font-weight: 900;
		color: #1e293b;
		margin: 0 0 0.75rem;
	}

	.qr-header p {
		color: #64748b;
		max-width: 540px;
		margin: 0 auto 1.25rem;
		line-height: 1.55;
	}

	.qr-stats-pill {
		display: inline-flex;
		align-items: center;
		gap: 0.5rem;
		background: #fff7ed;
		color: #c2410c;
		font-weight: 800;
		font-size: 0.9rem;
		padding: 0.5rem 1.1rem;
		border-radius: 999px;
		margin-bottom: 1.5rem;
	}

	.btn-print {
		background: #ff6101;
		color: white;
		border: none;
		padding: 0.95rem 1.8rem;
		border-radius: 999px;
		font-weight: 800;
		font-size: 1rem;
		cursor: pointer;
		text-decoration: none;
		display: inline-flex;
		align-items: center;
		gap: 0.6rem;
	}

	.poster-card {
		background: white;
		border: 3px solid #ff6101;
		border-radius: 32px;
		padding: 2.5rem 2rem;
		text-align: center;
		max-width: 460px;
		margin: 0 auto;
		box-shadow: 0 20px 50px rgba(15, 23, 42, 0.08);
	}

	.poster-brand {
		display: inline-block;
		background: #ff6101;
		color: white;
		font-weight: 900;
		font-size: 0.75rem;
		letter-spacing: 1.5px;
		padding: 0.35rem 1rem;
		border-radius: 999px;
		margin-bottom: 1rem;
	}

	.poster-top h2 {
		font-family: var(--FFTitle);
		font-size: 1.75rem;
		font-weight: 900;
		color: #1e293b;
		margin: 0 0 0.35rem;
	}

	.poster-shop {
		font-weight: 800;
		color: #ff6101;
		font-size: 1.15rem;
		margin: 0 0 1.5rem;
	}

	.poster-qr-wrap {
		background: #f8fafc;
		border: 2px dashed #cbd5e1;
		border-radius: 20px;
		padding: 1rem;
		display: inline-block;
		margin-bottom: 1.5rem;
	}

	.poster-qr-wrap img {
		display: block;
		width: 240px;
		height: 240px;
	}

	.poster-offer {
		background: #fff1f5;
		border: 1.5px solid #f472b6;
		border-radius: 14px;
		padding: 0.85rem 1rem;
		margin-bottom: 1.25rem;
	}

	.poster-offer span {
		display: block;
		font-size: 0.68rem;
		font-weight: 800;
		color: #db2777;
		letter-spacing: 0.8px;
		margin-bottom: 0.2rem;
	}

	.poster-offer strong {
		color: #1e293b;
		font-size: 1rem;
	}

	.poster-footer {
		color: #475569;
		font-size: 0.9rem;
		line-height: 1.5;
		margin: 0;
	}

	@media print {
		.no-print {
			display: none !important;
		}
		.qr-page {
			padding: 0;
		}
		.poster-card {
			box-shadow: none;
			margin: 0 auto;
		}
	}
</style>
