<script>
	import { page } from '$app/stores';
	import { onMount } from 'svelte';
	import { fade, fly } from 'svelte/transition';
	import { auth, db } from '$lib/firebase';
	import {
		doc,
		getDoc,
		setDoc,
		addDoc,
		collection,
		updateDoc,
		increment,
		serverTimestamp
	} from 'firebase/firestore';

	const POILS_PER_SCAN = 10;

	$: sponsorId = $page.params.sponsorId;

	let loading = true;
	let user = null;
	let sponsor = null;
	let status = 'idle'; // 'idle' | 'need_login' | 'not_found' | 'already_scanned' | 'success' | 'error'
	let errorMsg = '';
	let newBalance = 0;

	function getTodayKey() {
		const now = new Date();
		const y = now.getFullYear();
		const m = String(now.getMonth() + 1).padStart(2, '0');
		const d = String(now.getDate()).padStart(2, '0');
		return `${y}-${m}-${d}`;
	}

	onMount(() => {
		const unsubscribe = auth.onAuthStateChanged(async (u) => {
			user = u && !u.isAnonymous ? u : null;
			await processScan();
		});
		return unsubscribe;
	});

	async function processScan() {
		loading = true;
		errorMsg = '';

		try {
			// 1. Load sponsor info
			const sponsorRef = doc(db, 'Sponsors', sponsorId);
			const sponsorSnap = await getDoc(sponsorRef);

			if (!sponsorSnap.exists()) {
				status = 'not_found';
				loading = false;
				return;
			}

			sponsor = { id: sponsorSnap.id, ...sponsorSnap.data() };

			// 2. Require a real user account to credit Poils
			if (!user) {
				status = 'need_login';
				loading = false;
				return;
			}

			// 3. Record scan (no daily limit for now)
			const today = getTodayKey();
			await addDoc(collection(db, 'PoilsScans'), {
				userId: user.uid,
				userEmail: user.email || '',
				sponsorId,
				sponsorName: sponsor.businessName || '',
				poilsEarned: POILS_PER_SCAN,
				dateKey: today,
				createdAt: serverTimestamp()
			});

			// 5. Credit user Poils & totalPoils
			const userRef = doc(db, 'Users', user.uid);
			await setDoc(
				userRef,
				{
					poils: increment(POILS_PER_SCAN),
					totalPoils: increment(POILS_PER_SCAN),
					updatedAt: serverTimestamp()
				},
				{ merge: true }
			);

			// 6. Increment sponsor scan counter (best-effort)
			try {
				await updateDoc(sponsorRef, {
					poilsScansCount: increment(1)
				});
			} catch (e) {
				console.warn('Could not increment sponsor scan count:', e);
			}

			const updatedUser = await getDoc(userRef);
			newBalance = updatedUser.exists() ? updatedUser.data()?.poils || POILS_PER_SCAN : POILS_PER_SCAN;
			status = 'success';
		} catch (err) {
			console.error('Erreur scan Poils:', err);
			errorMsg = "Une erreur s'est produite lors de la validation. Veuillez réessayer.";
			status = 'error';
		} finally {
			loading = false;
		}
	}
</script>

<svelte:head>
	<title>Validation Poils — Le Poilu</title>
</svelte:head>

<main class="scan-page">
	<div class="scan-card" in:fly={{ y: 20, duration: 400 }}>
		{#if loading}
			<div class="scan-loading">
				<i class="fa-solid fa-spinner fa-spin"></i>
				<p>Validation de votre passage en cours...</p>
			</div>
		{:else if status === 'not_found'}
			<div class="scan-icon error">
				<i class="fa-solid fa-circle-xmark"></i>
			</div>
			<h1>Commerce introuvable</h1>
			<p class="scan-desc">Ce QR Code ne correspond à aucune vitrine active sur Le Poilu.</p>
			<a href="/carnet" class="btn-main">Découvrir Les Vitrines</a>
		{:else if status === 'need_login'}
			<div class="scan-icon orange">
				<i class="fa-solid fa-qrcode"></i>
			</div>
			<span class="shop-badge">{sponsor?.businessName}</span>
			<h1>Gagnez +{POILS_PER_SCAN} Poils !</h1>
			<p class="scan-desc">
				Connectez-vous ou créez votre compte gratuit en 30 secondes pour créditer vos
				<strong>{POILS_PER_SCAN} Poils</strong> chez <strong>{sponsor?.businessName}</strong>.
			</p>
			{#if sponsor?.promoOffer}
				<div class="offer-box">
					<span class="offer-label">Offre du commerçant</span>
					<p>{sponsor.promoOffer}</p>
				</div>
			{/if}
			<a href={`/compte?redirect=${encodeURIComponent(`/scan/${sponsorId}`)}`} class="btn-main">
				Me connecter / Créer un compte
			</a>
		{:else if status === 'success'}
			<div class="scan-icon success" in:fade>
				<i class="fa-solid fa-circle-check"></i>
			</div>
			<span class="poils-gained">+{POILS_PER_SCAN} POILS GAGNÉS !</span>
			<h1>Passage validé chez {sponsor?.businessName}</h1>
			{#if sponsor?.promoOffer}
				<div class="offer-box active">
					<span class="offer-label">Présentez cet écran en caisse</span>
					<p>{sponsor.promoOffer}</p>
				</div>
			{/if}
			<div class="balance-pill">
				Votre nouveau solde : <strong>{newBalance} Poils</strong>
			</div>
			<div class="scan-actions">
				<a href="/compte" class="btn-main">Voir mes Poils & récompenses</a>
				<a href="/carnet" class="btn-ghost">Retour aux Vitrines</a>
			</div>
		{:else if status === 'already_scanned'}
			<div class="scan-icon info">
				<i class="fa-solid fa-clock"></i>
			</div>
			<h1>Déjà validé aujourd'hui</h1>
			<p class="scan-desc">
				Vous avez déjà gagné vos Poils chez <strong>{sponsor?.businessName}</strong> aujourd'hui.
				Revenez demain ou scannez un autre commerçant du Carnet !
			</p>
			<div class="balance-pill">
				Votre solde actuel : <strong>{newBalance} Poils</strong>
			</div>
			<div class="scan-actions">
				<a href="/compte" class="btn-main">Voir mon compte</a>
				<a href="/carnet" class="btn-ghost">Voir les autres commerçants</a>
			</div>
		{:else}
			<div class="scan-icon error">
				<i class="fa-solid fa-triangle-exclamation"></i>
			</div>
			<h1>Oups…</h1>
			<p class="scan-desc">{errorMsg}</p>
			<button type="button" class="btn-main" on:click={processScan}>Réessayer</button>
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
		font-size: 2.2rem;
		margin: 0 auto 1.25rem;
	}

	.scan-icon.success { background: #ecfdf5; color: #10b981; }
	.scan-icon.orange { background: #fff7ed; color: #ff6101; }
	.scan-icon.info { background: #eff6ff; color: #2563eb; }
	.scan-icon.error { background: #fef2f2; color: #ef4444; }

	.shop-badge,
	.poils-gained {
		display: inline-block;
		font-weight: 900;
		font-size: 0.85rem;
		letter-spacing: 0.8px;
		padding: 0.35rem 1rem;
		border-radius: 999px;
		margin-bottom: 0.9rem;
	}

	.shop-badge {
		background: #f1f5f9;
		color: #1e293b;
	}

	.poils-gained {
		background: #fff7ed;
		color: #ff6101;
		border: 1px solid #fed7aa;
	}

	h1 {
		font-family: var(--FFTitle);
		font-size: 1.7rem;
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

	.offer-box.active {
		background: #f0fdf4;
		border-color: #34d399;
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

	.offer-box.active .offer-label {
		color: #059669;
	}

	.offer-box p {
		margin: 0;
		font-weight: 800;
		color: #1e293b;
		font-size: 1rem;
	}

	.balance-pill {
		background: #f8fafc;
		border: 1px solid #e2e8f0;
		border-radius: 14px;
		padding: 0.85rem 1rem;
		margin-bottom: 1.5rem;
		color: #334155;
		font-size: 0.95rem;
	}

	.balance-pill strong {
		color: #ff6101;
		font-size: 1.1rem;
	}

	.scan-actions {
		display: flex;
		flex-direction: column;
		gap: 0.75rem;
	}

	.btn-main {
		display: inline-block;
		width: 100%;
		background: #ff6101;
		color: white;
		font-weight: 800;
		padding: 1rem 1.5rem;
		border-radius: 999px;
		text-decoration: none;
		border: none;
		cursor: pointer;
		font-size: 1rem;
		box-sizing: border-box;
	}

	.btn-ghost {
		display: inline-block;
		width: 100%;
		background: #f1f5f9;
		color: #334155;
		font-weight: 700;
		padding: 0.9rem 1.5rem;
		border-radius: 999px;
		text-decoration: none;
		box-sizing: border-box;
	}
</style>
