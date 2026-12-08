<script>
	import { onMount } from 'svelte';
	import { auth, db } from '$lib/firebase';
	import { collection, getDocs } from 'firebase/firestore';

	const ADMIN_UIDS = ['EcREZkUCnFhJ3fDwl3TL6MdKelF3'];
	const ADMIN_EMAILS = ['fabiencbien@gmail.com'];

	let loading = true;
	let isAdmin = false;
	let sponsors = [];
	let selectedSponsor = null;
	let origin = '';

	onMount(() => {
		origin = window.location.origin;
		const unsubscribe = auth.onAuthStateChanged(async (user) => {
			if (user && (ADMIN_UIDS.includes(user.uid) || ADMIN_EMAILS.includes(user.email))) {
				isAdmin = true;
				try {
					const snap = await getDocs(collection(db, 'Sponsors'));
					sponsors = snap.docs
						.map((d) => ({ id: d.id, ...d.data() }))
						.sort((a, b) => (a.businessName || '').localeCompare(b.businessName || ''));
				} catch (err) {
					console.error('Erreur chargement Sponsors:', err);
				}
			} else {
				isAdmin = false;
			}
			loading = false;
		});
		return unsubscribe;
	});

	function getQrUrl(sponsorId) {
		const scanUrl = `https://lepoilu.com/scan/${sponsorId}`;
		return `https://api.qrserver.com/v1/create-qr-code/?size=320x320&margin=12&data=${encodeURIComponent(scanUrl)}`;
	}

	function selectAndPrint(sponsor) {
		selectedSponsor = sponsor;
		setTimeout(() => {
			window.print();
		}, 250);
	}
</script>

<svelte:head>
	<title>Admin — QR Codes Commerçants | Le Poilu</title>
</svelte:head>

<main class="admin-qr-page">
	<div class="top-bar no-print">
		<a href="/compte" class="back-link"><i class="fa-solid fa-arrow-left"></i> Retour à mon compte</a>
	</div>

	{#if loading}
		<div class="state-box">
			<i class="fa-solid fa-spinner fa-spin"></i>
			<p>Vérification des droits administrateur...</p>
		</div>
	{:else if !isAdmin}
		<div class="state-box">
			<h2>Accès restreint</h2>
			<p>Cette page est réservée à l'administrateur du Poilu.</p>
			<a href="/compte" class="btn-main">Retour à mon compte</a>
		</div>
	{:else}
		<header class="admin-header no-print">
			<span class="admin-badge">ESPACE ADMIN</span>
			<h1>QR Codes Commerçants</h1>
			<p>Sélectionnez un commerçant pour prévisualiser et imprimer son chevalet QR Code.</p>
		</header>

		<div class="admin-layout">
			<section class="sponsors-list no-print">
				{#each sponsors as s}
					<div class="sponsor-row" class:selected={selectedSponsor?.id === s.id}>
						<div class="sponsor-info">
							<h4>{s.businessName || 'Sans nom'}</h4>
							<p>
								{s.city || ''} • {s.status || '—'} • <strong>{s.poilsScansCount || 0} scan(s)</strong>
							</p>
						</div>
						<div class="sponsor-btns">
							<button type="button" class="btn-small" on:click={() => (selectedSponsor = s)}>
								Voir
							</button>
							<button type="button" class="btn-small primary" on:click={() => selectAndPrint(s)}>
								<i class="fa-solid fa-print"></i> Imprimer
							</button>
						</div>
					</div>
				{/each}
			</section>

			{#if selectedSponsor}
				<section class="poster-card">
					<div class="poster-top">
						<span class="poster-brand">LE POILU • OUEST LYONNAIS</span>
						<h2>Gagnez des Poils !</h2>
						<p class="poster-shop">{selectedSponsor.businessName}</p>
					</div>

					<div class="poster-qr-wrap">
						<img src={getQrUrl(selectedSponsor.id)} alt="QR Code {selectedSponsor.businessName}" />
					</div>

					{#if selectedSponsor.promoOffer}
						<div class="poster-offer">
							<span>OFFRE EXCLUSIVE LE POILU</span>
							<strong>{selectedSponsor.promoOffer}</strong>
						</div>
					{/if}

					<p class="poster-footer">
						Scannez avec votre téléphone pour valider votre passage et obtenez <strong>+10 Poils</strong>
					pour gagner des invitations et des lots !
					</p>
				</section>
			{/if}
		</div>
	{/if}
</main>

<style>
	.admin-qr-page {
		max-width: 1050px;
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

	.state-box {
		text-align: center;
		padding: 4rem 2rem;
		background: white;
		border-radius: 24px;
		border: 1px solid #e2e8f0;
	}

	.admin-header {
		margin-bottom: 2rem;
	}

	.admin-badge {
		display: inline-block;
		background: #1e293b;
		color: white;
		font-size: 0.72rem;
		font-weight: 800;
		letter-spacing: 1px;
		padding: 0.3rem 0.85rem;
		border-radius: 999px;
		margin-bottom: 0.75rem;
	}

	.admin-header h1 {
		font-family: var(--FFTitle);
		font-size: 2rem;
		font-weight: 900;
		color: #1e293b;
		margin: 0 0 0.4rem;
	}

	.admin-header p {
		color: #64748b;
		margin: 0;
	}

	.admin-layout {
		display: grid;
		grid-template-columns: 1fr 420px;
		gap: 2rem;
		align-items: start;
	}

	.sponsors-list {
		display: flex;
		flex-direction: column;
		gap: 0.75rem;
	}

	.sponsor-row {
		background: white;
		border: 1px solid #e2e8f0;
		border-radius: 16px;
		padding: 1rem 1.25rem;
		display: flex;
		align-items: center;
		justify-content: space-between;
		gap: 1rem;
	}

	.sponsor-row.selected {
		border-color: #ff6101;
		background: #fff7ed;
	}

	.sponsor-info h4 {
		margin: 0 0 0.25rem;
		font-size: 1rem;
		font-weight: 800;
		color: #1e293b;
	}

	.sponsor-info p {
		margin: 0;
		font-size: 0.82rem;
		color: #64748b;
	}

	.sponsor-btns {
		display: flex;
		gap: 0.5rem;
		flex-shrink: 0;
	}

	.btn-small {
		background: #f1f5f9;
		color: #1e293b;
		border: none;
		border-radius: 10px;
		padding: 0.5rem 0.85rem;
		font-weight: 700;
		font-size: 0.82rem;
		cursor: pointer;
	}

	.btn-small.primary {
		background: #ff6101;
		color: white;
	}

	.btn-main {
		display: inline-block;
		background: #ff6101;
		color: white;
		padding: 0.85rem 1.5rem;
		border-radius: 999px;
		font-weight: 800;
		text-decoration: none;
		margin-top: 1rem;
	}

	.poster-card {
		background: white;
		border: 3px solid #ff6101;
		border-radius: 28px;
		padding: 2rem 1.75rem;
		text-align: center;
		box-shadow: 0 20px 40px rgba(15, 23, 42, 0.08);
	}

	.poster-brand {
		display: inline-block;
		background: #ff6101;
		color: white;
		font-weight: 900;
		font-size: 0.72rem;
		letter-spacing: 1.5px;
		padding: 0.3rem 0.9rem;
		border-radius: 999px;
		margin-bottom: 0.9rem;
	}

	.poster-top h2 {
		font-family: var(--FFTitle);
		font-size: 1.55rem;
		font-weight: 900;
		color: #1e293b;
		margin: 0 0 0.3rem;
	}

	.poster-shop {
		font-weight: 800;
		color: #ff6101;
		font-size: 1.1rem;
		margin: 0 0 1.25rem;
	}

	.poster-qr-wrap {
		background: #f8fafc;
		border: 2px dashed #cbd5e1;
		border-radius: 18px;
		padding: 0.85rem;
		display: inline-block;
		margin-bottom: 1.25rem;
	}

	.poster-qr-wrap img {
		display: block;
		width: 220px;
		height: 220px;
	}

	.poster-offer {
		background: #fff1f5;
		border: 1.5px solid #f472b6;
		border-radius: 14px;
		padding: 0.75rem 1rem;
		margin-bottom: 1rem;
	}

	.poster-offer span {
		display: block;
		font-size: 0.65rem;
		font-weight: 800;
		color: #db2777;
		letter-spacing: 0.8px;
		margin-bottom: 0.2rem;
	}

	.poster-offer strong {
		color: #1e293b;
		font-size: 0.95rem;
	}

	.poster-footer {
		color: #475569;
		font-size: 0.88rem;
		line-height: 1.5;
		margin: 0;
	}

	@media (max-width: 900px) {
		.admin-layout {
			grid-template-columns: 1fr;
		}
	}

	@media print {
		.no-print {
			display: none !important;
		}
		.admin-qr-page {
			padding: 0;
		}
		.admin-layout {
			display: block;
		}
		.poster-card {
			box-shadow: none;
			max-width: 440px;
			margin: 0 auto;
		}
	}
</style>
