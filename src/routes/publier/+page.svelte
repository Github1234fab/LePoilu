<script>
	import { page } from '$app/stores';
	import { fade, fly, slide } from 'svelte/transition';
	import { onMount } from 'svelte';

	let plan = 'free';

	// Reactive statement to get plan from URL
	$: plan = $page.url.searchParams.get('plan') || 'free';

	// Form data
	let ad = {
		title: '',
		description: '',
		location: '', // Lieu
		municipality: '', // Communes
		category: '',
		date: '',
		time: '',
		// Contact (for guest submissions)
		contactEmail: '',
		// Paid fields
		image: null,
		ticketingUrl: '',
		advertiserUrl: '',
		customStartTime: '',
		customEndTime: ''
	};

	const communes = [
		'L\'Arbresle',
		'Aveize',
		'Beauvallon',
		'Bessenay',
		'Bibost',
		'Brignais',
		'Brindas',
		'Brullioles',
		'Brussieu',
		'Bully',
		'Chabanière',
		'Chambost-Longessaigne',
		'Chaponost',
		'Charbonnières-les-Bains',
		'Châtelus',
		'Chaussan',
		'Chazelles-sur-Lyon',
		'Chevrières',
		'Chevinay',
		'Coise',
		'Courzieu',
		'Craponne',
		'Dommartin',
		'Duerne',
		'Éveux',
		'Fleurieux-sur-l\'Arbresle',
		'Francheville',
		'Grammond',
		'Grézieu-la-Varenne',
		'Grézieu-le-Marché',
		'Haute-Rivoire',
		'La Chapelle-sur-Coise',
		'Larajasse',
		'Lentilly',
		'Les Halles',
		'Longessaigne',
		'Marcy-l\'Étoile',
		'Maringes',
		'Messimy',
		'Meys',
		'Millery',
		'Montagny',
		'Montromant',
		'Montrottier',
		'Mornant',
		'Nuelles',
		'Orliénas',
		'Pollionnay',
		'Pomeys',
		'Riverie',
		'Rontalon',
		'Saint-André-la-Côte',
		'Saint-Bel',
		'Saint-Clément-les-Places',
		'Saint-Denis-sur-Coise',
		'Saint-Didier-sous-Riverie',
		'Saint-Genis-l\'Argentière',
		'Saint-Genis-les-Ollières',
		'Saint-Germain-Nuelles',
		'Saint-Julien-sur-Bibost',
		'Saint-Laurent-d\'Agny',
		'Saint-Laurent-de-Chamousset',
		'Saint-Martin-en-Haut',
		'Saint-Pierre-la-Palud',
		'Saint-Symphorien-sur-Coise',
		'Sainte-Catherine',
		'Sainte-Consorce',
		'Sainte-Foy-l\'Argentière',
		'Sarcey',
		'Savigny',
		'Soucieu-en-Jarrest',
		'Sourcieux-les-Mines',
		'Souzy',
		'Taluyers',
		'Thurins',
		'Vaugneray',
		'Villechenève',
		'Viricelles',
		'Virigneux',
		'Vourles',
		'Yzeron',
		'Autre'
	];

	let horaires = [
		'Toute la journée',
		'08h00 - 12h00',
		'09h00 - 18h00',
		'10h00 - 19h00',
		'14h00 - 18h00',
		'18h00 - 22h00',
		'19h00 - 23h00',
		'20h00 - 00h00',
		'Personnalisé'
	];

	let categories = [
		'Atelier',
		'Bal',
		'Brocante',
		'Ciné-débat',
		'Cinéma',
		'Cirque',
		'Conférence',
		'Concert',
		'Conte',
		'Comédie',
		'Culture et loisir',
		'Danse',
		'Démonstration',
		'Exposition',
		'Festival',
		'Foire',
		'Gastronomie',
		'Humour',
		'Jeu / Animation',
		'Jeune public',
		'Marché',
		'Marché artisanal',
		'Marché de Noël',
		'Portes ouvertes',
		'Randonnée',
		'Rencontre',
		'Repas / Soirée',
		'Spectacle',
		'Sport',
		'Stage',
		'Soirée',
		'Théâtre',
		'Visite guidée',
		'Vide maison'
	];

	function handleImageUpload(e) {
		if (e.target.files && e.target.files[0]) {
			ad.image = e.target.files[0];
		}
	}

	import { initFirebase } from '$lib/firebase';
	import { collection, addDoc, serverTimestamp, updateDoc, doc, getDoc } from 'firebase/firestore';
	import { signInAnonymously } from 'firebase/auth';
	import { ref, uploadBytes, getDownloadURL } from 'firebase/storage';

	let loading = false;
	let error = null;
	let uploadProgress = null; // Track upload status
	let auth, db, storage; // Local instances
	let isLoggedIn = false;
	let showSuccessModal = false;
	let submittedTitle = '';

	function resetForm() {
		ad = {
			title: '',
			description: '',
			location: '',
			municipality: '',
			category: '',
			date: '',
			time: '',
			contactEmail: '',
			image: null,
			ticketingUrl: '',
			advertiserUrl: '',
			customStartTime: '',
			customEndTime: ''
		};
		showSuccessModal = false;
	}

	onMount(() => {
		const firebase = initFirebase();
		if (firebase) {
			auth = firebase.auth;
			db = firebase.db;
			storage = firebase.storage;

			// Listen for auth state changes
			auth.onAuthStateChanged((user) => {
				isLoggedIn = !!(user && !user.isAnonymous);
			});
		} else {
			error = 'Erreur de configuration Firebase. Vérifiez la console.';
		}
	});

	async function uploadImageToStorage(file, submissionId) {
		if (!storage) {
			throw new Error('Firebase Storage non initialisé');
		}

		try {
			// Generate unique filename with timestamp
			const timestamp = Date.now();
			const fileExtension = file.name.split('.').pop();
			const filename = `${timestamp}.${fileExtension}`;

			// Create reference to storage location
			const storageRef = ref(storage, `ads/${submissionId}/${filename}`);

			// Upload file
			uploadProgress = "Téléchargement de l'image...";
			await uploadBytes(storageRef, file);

			// Get download URL
			const downloadURL = await getDownloadURL(storageRef);
			uploadProgress = null;

			return downloadURL;
		} catch (err) {
			uploadProgress = null;
			console.error('Erreur upload image:', err);
			throw new Error("Échec du téléchargement de l'image");
		}
	}

	async function handleSubmit() {
		loading = true;
		error = null;

		if (!auth || !db) {
			error = 'Firebase non initialisé. Vérifiez vos clés API.';
			loading = false;
			return;
		}

		try {
			// 1. Ensure user is authenticated (Anonymous or real)
			let user = auth.currentUser;
			if (!user) {
				const userCred = await signInAnonymously(auth);
				user = userCred.user;
			}

			// 2. Prepare Ad Data for Firestore
			const adData = {
				titre: ad.title,
				description: ad.description,
				lieu: ad.location,
				ville: ad.municipality,
				catégorie: ad.category,
				date: ad.date,
				horaire:
					ad.time === 'Personnalisé' ? `${ad.customStartTime} - ${ad.customEndTime}` : ad.time,
				contact: (user && !user.isAnonymous ? user.email : ad.contactEmail.trim()) || 'guest@lepoilu.fr',
				contactPhone: '',
				userId: user.uid,
				status: 'pending',
				paid: plan === 'free' || plan === 'premium',
				createdAt: serverTimestamp(),
				tier: plan === 'free' ? 'free' : 'single',
				lienBilletterie: ad.ticketingUrl,
				lienAnnonceur: ad.advertiserUrl,
				image: '' // Placeholder
			};

			// 3. Create Document in Firestore 'Submissions'
			const docRef = await addDoc(collection(db, 'Submissions'), adData);
			const submissionId = docRef.id;

			// 3.5. Upload image if provided (for paid plans)
			if (ad.image && plan !== 'free') {
				try {
					const imageUrl = await uploadImageToStorage(ad.image, submissionId);
					// Update the document with the image URL
					await updateDoc(doc(db, 'Submissions', submissionId), {
						image: imageUrl
					});
				} catch (uploadError) {
					console.error('Image upload failed:', uploadError);
					// Continue anyway - the ad is created, just without image
					error = `Évènement créé mais l'image n'a pas pu être téléchargée: ${uploadError.message}`;
				}
			}

			// 4. If Plan is FREE or PREMIUM (temporarily free), we stop here (or redirect to success)
			if (plan === 'free' || plan === 'premium') {
				// Free & Premium ads don't need payment
				const isFromApp = $page.url.searchParams.get('from_app') === 'true' || (typeof document !== 'undefined' && document.cookie.includes('from_app=true'));
				if (isFromApp) {
					window.location.href = `/succes?from_app=true&type=${plan}`;
				} else {
					submittedTitle = ad.title;
					showSuccessModal = true;
					loading = false;
				}
				return;
			}

			// 4.5. If Plan is CREDIT, deduct credit and proceed
			if (plan === 'credit') {
				// Check if user has credits
				const userDocRef = doc(db, 'Users', user.uid);
				const userDoc = await getDoc(userDocRef);

				if (!userDoc.exists()) {
					error = 'Profil utilisateur introuvable.';
					loading = false;
					return;
				}

				const userData = userDoc.data();
				const currentCredits = userData?.subscription?.credits || 0;

				if (currentCredits <= 0) {
					error = "Vous n'avez plus de crédits. Veuillez en acheter.";
					loading = false;
					return;
				}

				// Deduct one credit
				await updateDoc(userDocRef, {
					'subscription.credits': currentCredits - 1
				});

				// Update the submission to mark it as paid with credit
				await updateDoc(doc(db, 'Submissions', submissionId), {
					paid: true,
					tier: 'single',
					paymentMethod: 'credit'
				});

				// Only redirect if no error occurred (especially image upload)
				if (!error) {
					// Redirect to success
					const isFromApp = $page.url.searchParams.get('from_app') === 'true' || (typeof document !== 'undefined' && document.cookie.includes('from_app=true'));
					if (isFromApp) {
						window.location.href = '/succes?from_app=true&type=credit';
					} else {
						alert('Évènement publié avec succès ! Un crédit a été déduit.');
						window.location.href = '/compte';
					}
				} else {
					// Show error but don't redirect - credit was already deducted
					loading = false;
				}
				return;
			}

			// 5. If PAID, proceed to Stripe Checkout with submissionId
			const response = await fetch('/api/checkout', {
				method: 'POST',
				headers: {
					'Content-Type': 'application/json'
				},
				body: JSON.stringify({
					type: 'ad',
					planId: plan,
					submissionId: submissionId, // CRITICAL: Link payment to doc
					data: {
						// Pass minimal info if needed for Stripe metadata display
						title: ad.title,
						email: user.email || ''
					}
				})
			});

			const result = await response.json();

			if (!response.ok) {
				throw new Error(result.error || 'Erreur lors de la création de la session');
			}

			if (result.url) {
				window.location.href = result.url;
			}
		} catch (err) {
			console.error('Erreur:', err);
			error = err.message;
			if (error.includes('Missing or insufficient permissions')) {
				error = 'Erreur de permission. Vérifiez que vous êtes connecté.';
			}
		} finally {
			loading = false;
		}
	}
</script>

<svelte:head>
	<title>Publication d'évènement - Le Poilu</title>
</svelte:head>

<div class="page-container">
	<div class="content-wrapper">
		<header class="header-section" in:fly={{ y: -20, duration: 800 }}>
			<h1 class="title-responsive">
				Publication d'événement <span class="highlight">Gratuite</span>
			</h1>
			<p class="subtitle-responsive">
				Partagez votre événement gratuitement avec la communauté de l'Ouest Lyonnais.
			</p>
		</header>

		{#if !isLoggedIn}
			<div class="optional-login-banner" in:fade={{ duration: 400 }}>
				<span>
					<i class="fa-solid fa-user-check"></i>
					Vous publiez régulièrement ? Connectez-vous pour retrouver et gérer vos annonces.
				</span>
				<a href="/compte?redirect=%2Fpublier%3Fplan%3Dpremium" class="optional-login-link">
					Se connecter
				</a>
			</div>
		{/if}

		<form
			class="form-card shadow-lg"
			on:submit|preventDefault={handleSubmit}
			in:fade={{ duration: 600, delay: 200 }}
		>
			{#if !isLoggedIn}
				<div class="form-group">
					<label for="contactEmail">Votre email de contact *</label>
					<input
						type="email"
						id="contactEmail"
						bind:value={ad.contactEmail}
						placeholder="Ex: contact@votre-association.fr"
						required
					/>
				</div>
			{/if}
			<!-- Common Fields -->
			<div class="form-group">
				<label for="title">Titre de l'évènement *</label>
				<input
					type="text"
					id="title"
					bind:value={ad.title}
					placeholder="Ex: Concert Jazz, Vide-grenier..."
					required
				/>
			</div>

			<div class="form-group">
				<label for="description">Description (Optionnel)</label>
				<textarea
					id="description"
					bind:value={ad.description}
					rows="5"
					placeholder="Détails de votre évènement..."
				></textarea>
			</div>

			<div class="grid-2">
				<div class="form-group">
					<label for="location">Lieu (Nom de la salle, Parc...) </label>
					<input
						type="text"
						id="location"
						bind:value={ad.location}
						placeholder="Ex: Salle des fêtes"
					/>
				</div>
				<div class="form-group">
					<label for="municipality">Commune *</label>
					<select id="municipality" bind:value={ad.municipality} required>
						<option value="" disabled selected>Choisir...</option>
						{#each communes as commune}
							<option value={commune}>{commune}</option>
						{/each}
					</select>
				</div>
			</div>

			<div class="grid-2">
				<div class="form-group">
					<label for="category">Catégorie *</label>
					<select id="category" bind:value={ad.category} required>
						<option value="" disabled selected>Choisir...</option>
						{#each categories as cat}
							<option value={cat}>{cat}</option>
						{/each}
					</select>
				</div>
				<!-- Date & Time placeholders, better implementation would use date picker -->
				<div class="form-group">
					<label for="date">Date *</label>
					<input type="date" id="date" bind:value={ad.date} required />
				</div>
			</div>

			<div class="form-group">
				<label for="time">Horaire</label>
				<select id="time" bind:value={ad.time}>
					<option value="" disabled selected>Choisir...</option>
					{#each horaires as horaire}
						<option value={horaire}>{horaire}</option>
					{/each}
				</select>
				{#if ad.time === 'Personnalisé'}
					<div class="custom-time-group" transition:slide>
						<div class="time-input">
							<label for="startTime">Début</label>
							<input type="time" id="startTime" bind:value={ad.customStartTime} required />
						</div>
						<div class="time-input">
							<label for="endTime">Fin</label>
							<input type="time" id="endTime" bind:value={ad.customEndTime} required />
						</div>
					</div>
				{/if}
			</div>

			<!-- Media & Links Fields -->
			<div class="premium-fields" in:fly={{ y: 20, duration: 400 }}>
				<div class="premium-banner">
					<i class="fa-solid fa-image"></i> Visuel et liens (optionnels)
				</div>

				<div class="form-group">
					<label for="image">Image de couverture</label>
					<div class="upload-area">
						<input type="file" id="image" on:change={handleImageUpload} accept="image/*" />
						<div class="upload-placeholder">
							<i class="fa-solid fa-cloud-arrow-up"></i>
							<span>{ad.image ? ad.image.name : 'Cliquez ou glissez votre image'}</span>
						</div>
					</div>
				</div>

				<div class="grid-2">
					<div class="form-group">
						<label for="ticketing">Lien vers la billetterie</label>
						<div class="url-input-group">
							<span class="url-prefix">https://</span>
							<input
								type="text"
								id="ticketing"
								bind:value={ad.ticketingUrl}
								placeholder="vos-billets.com"
							/>
						</div>
					</div>
					<div class="form-group">
						<label for="advertiser">Lien vers l'annonceur</label>
						<div class="url-input-group">
							<span class="url-prefix">https://</span>
							<input
								type="text"
								id="advertiser"
								bind:value={ad.advertiserUrl}
								placeholder="votre-site.com"
							/>
						</div>
					</div>
				</div>
			</div>

			<p class="disclaimer-text">
				<i class="fa-solid fa-circle-info"></i> Vérifiez bien vos informations avant de valider. Une
				fois soumis, votre évènement sera relu par notre équipe de modération avant d'être publié.
			</p>

			{#if uploadProgress}
				<div class="upload-progress">
					<i class="fa-solid fa-spinner fa-spin"></i>
					<span>{uploadProgress}</span>
				</div>
			{/if}

			<div class="actions">
				<a href="/Tarifs" class="btn btn-secondary">Retour</a>
				<button type="submit" class="btn btn-primary" disabled={loading}>
					{#if loading}
						<i class="fa-solid fa-spinner fa-spin"></i> Traitement...
					{:else}
						Publier gratuitement
						<i class="fa-solid fa-arrow-right"></i>
					{/if}
				</button>
			</div>
			{#if error}
				<p class="error-text">{error}</p>
			{/if}
		</form>
	</div>
</div>

{#if showSuccessModal}
	<div class="modal-backdrop" in:fade={{ duration: 200 }}>
		<div class="modal-card" in:fly={{ y: 20, duration: 300 }}>
			<div class="modal-icon">
				<i class="fa-solid fa-circle-check"></i>
			</div>
			<h2>Événement envoyé !</h2>
			<p class="modal-text">
				Merci ! {#if submittedTitle}<strong>« {submittedTitle} »</strong>{:else}Votre événement{/if} a bien été transmis à notre équipe.
				Il sera vérifié sous 24h avant d'apparaître sur l'application Le Poilu.
			</p>
			<div class="modal-actions">
				{#if isLoggedIn}
					<a href="/compte" class="btn btn-primary">Voir mes annonces</a>
				{:else}
					<a href="/" class="btn btn-primary">Retour à l'accueil</a>
				{/if}
				<button type="button" class="btn btn-secondary" on:click={resetForm}>
					Publier un autre événement
				</button>
			</div>
		</div>
	</div>
{/if}

<style>
	/* .page-container {
		min-height: 100vh;
		padding-bottom: var(--spacing-xl);
		background: var(--lightBg);
	} */

	.content-wrapper {
		padding-top: var(--spacing-lg);
		max-width: 800px;
		margin: 0 auto;
		padding-left: var(--spacing-md);
		padding-right: var(--spacing-md);
	}

	.header-section {
		text-align: center;
		margin-bottom: var(--spacing-md);
	}

	.header-section h1 {
		color: var(--text);
		font-weight: 700;
		margin-bottom: var(--spacing-xs);
	}

	.highlight {
		color: var(--cta);
	}

	.header-section p {
		color: var(--secondary);
	}

	.form-card {
		background: white;
		border-radius: var(--radius-lg);
		padding: var(--spacing-lg);
		border: 1px solid var(--border);
		box-shadow: var(--shadow);
	}

	.form-group {
		margin-bottom: var(--spacing-md);
	}

	label {
		display: block;
		margin-bottom: 0.5rem;
		font-weight: 500;
		color: var(--text);
	}

	input,
	select,
	textarea {
		width: 100%;
		padding: 12px 16px;
		border: 2px solid var(--border);
		border-radius: var(--radius-sm);
		font-family: var(--FFBody);
		font-size: 1rem;
		transition: all var(--transition-fast);
		background: #fafafa;
	}

	input:focus,
	select:focus,
	textarea:focus {
		outline: none;
		border-color: var(--cta);
		box-shadow: 0 0 0 4px var(--ctaFade);
		background: white;
	}

	/* Premium Section */
	.premium-fields {
		background: #fff5f2;
		padding: var(--spacing-md);
		border-radius: var(--radius-md);
		border: 1px dashed var(--cta);
		margin-bottom: var(--spacing-md);
		position: relative;
	}

	.premium-banner {
		color: var(--cta);
		font-weight: 700;
		margin-bottom: var(--spacing-md);
		display: flex;
		align-items: center;
		gap: 8px;
	}

	.upload-area {
		position: relative;
		border: 2px dashed var(--border);
		border-radius: var(--radius-md);
		padding: var(--spacing-lg);
		text-align: center;
		transition: all var(--transition-fast);
		background: white;
		cursor: pointer;
	}

	.upload-area:hover {
		border-color: var(--cta);
	}

	.upload-area input {
		position: absolute;
		top: 0;
		left: 0;
		width: 100%;
		height: 100%;
		opacity: 0;
		cursor: pointer;
	}

	.upload-placeholder {
		display: flex;
		flex-direction: column;
		align-items: center;
		gap: 10px;
		color: var(--secondary);
	}

	.upload-placeholder i {
		font-size: 2rem;
		color: var(--cta);
	}

	/* Actions */
	.actions {
		display: flex;
		justify-content: flex-end;
		gap: var(--spacing-sm);
		margin-top: var(--spacing-lg);
		padding-top: var(--spacing-md);
		border-top: 1px solid var(--border);
	}

	.btn {
		padding: 12px 24px;
		border-radius: 50px;
		font-weight: 600;
		cursor: pointer;
		transition: all var(--transition-fast);
		border: none;
		display: flex;
		align-items: center;
		gap: 8px;
		font-family: var(--FFBody);
		text-decoration: none;
		font-size: 1rem;
	}

	.btn-primary {
		background: var(--cta);
		color: var(--ctaText);
	}

	.btn-primary:hover {
		background: var(--ctaHover);
		transform: translateY(-2px);
		box-shadow: 0 5px 15px var(--ctaFade);
	}

	.btn-secondary {
		background: transparent;
		color: var(--text);
		border: 2px solid var(--border);
	}

	.btn-secondary:hover {
		background: var(--lightBg);
	}

	@media (max-width: 768px) {
		.actions {
			flex-direction: column-reverse;
		}

		.btn {
			width: 100%;
			justify-content: center;
		}
	}

	.custom-time-group {
		display: grid;
		grid-template-columns: 1fr 1fr;
		gap: var(--spacing-sm);
		margin-top: var(--spacing-sm);
		padding: var(--spacing-sm);
		background: var(--lightBg);
		border-radius: var(--radius-sm);
		border: 1px solid var(--border);
	}

	.time-input label {
		font-size: 0.9rem;
		margin-bottom: 0.2rem;
		color: var(--secondary);
	}

	/* URL Input Group Styling */
	.url-input-group {
		display: flex;
		align-items: center;
		border: 2px solid var(--border);
		border-radius: var(--radius-sm);
		background: #fafafa;
		transition: all var(--transition-fast);
		overflow: hidden;
	}

	.url-input-group:focus-within {
		border-color: var(--cta);
		box-shadow: 0 0 0 4px var(--ctaFade);
		background: white;
	}

	.url-prefix {
		padding: 12px 12px 12px 16px;
		color: var(--secondary);
		font-weight: 600;
		background: rgba(0, 0, 0, 0.05);
		border-right: 1px solid var(--border);
		font-family: var(--FFBody);
		flex-shrink: 0;
	}

	.url-input-group input {
		border: none;
		border-radius: 0;
		box-shadow: none !important;
		background: transparent;
		padding-left: 12px;
		height: 100%;
	}

	.url-input-group input:focus {
		outline: none;
		background: transparent;
	}

	.disclaimer-text {
		font-size: 0.9rem;
		color: var(--secondary);
		background: #fff8e1;
		padding: 1rem;
		border-radius: var(--radius-sm);
		border-left: 4px solid #ffc107;
		margin-top: var(--spacing-lg);
		display: flex;
		gap: 10px;
		align-items: center;
	}

	.disclaimer-text i {
		color: #ffc107;
		font-size: 1.1rem;
	}

	.free-plan-note {
		display: flex;
		align-items: center;
		gap: 10px;
		padding: 1rem;
		background: #e6f7ff;
		border-left: 4px solid #1890ff;
		border-radius: var(--radius-sm);
		color: var(--text);
		margin-top: var(--spacing-md);
		font-family: var(--FFBody);
	}

	.free-plan-note i {
		color: #1890ff;
		font-size: 1.2rem;
	}

	.error-text {
		color: #ef4444;
		text-align: center;
		margin-top: 10px;
		font-weight: 600;
	}

	.upload-progress {
		display: flex;
		align-items: center;
		justify-content: center;
		gap: 10px;
		padding: 1rem;
		background: #e6f7ff;
		border-left: 4px solid #1890ff;
		border-radius: var(--radius-sm);
		color: var(--text);
		margin-top: var(--spacing-md);
		font-family: var(--FFBody);
		font-weight: 600;
	}

	.upload-progress i {
		color: #1890ff;
		font-size: 1.2rem;
	}

	/* .contact-section {
		margin-top: var(--spacing-lg);
		padding-top: var(--spacing-md);
		border-top: 1px solid var(--border);
	}

	.section-title {
		font-size: 1.2rem;
		font-weight: 700;
		color: var(--text);
		margin-bottom: var(--spacing-xs);
	}

	.section-subtitle {
		color: var(--secondary);
		font-size: 0.9rem;
		margin-bottom: var(--spacing-md);
	} */
	.optional-login-banner {
		display: flex;
		align-items: center;
		justify-content: space-between;
		gap: 1rem;
		background: #f0fdf4;
		border: 1px solid #bbf7d0;
		border-radius: 14px;
		padding: 0.9rem 1.25rem;
		margin-bottom: 1.5rem;
		color: #166534;
		font-size: 0.92rem;
		font-weight: 500;
		flex-wrap: wrap;
	}

	.optional-login-banner i {
		color: #10b981;
		margin-right: 0.45rem;
	}

	.optional-login-link {
		color: #059669;
		font-weight: 700;
		text-decoration: none;
		white-space: nowrap;
		padding: 0.4rem 0.9rem;
		border-radius: 999px;
		background: white;
		border: 1px solid #a7f3d0;
		transition: background 0.2s;
	}

	.optional-login-link:hover {
		background: #ecfdf5;
	}

	.modal-backdrop {
		position: fixed;
		inset: 0;
		background: rgba(15, 23, 42, 0.6);
		backdrop-filter: blur(4px);
		display: flex;
		align-items: center;
		justify-content: center;
		padding: 1.5rem;
		z-index: 1000;
	}

	.modal-card {
		background: white;
		border-radius: 24px;
		padding: 2.5rem 2rem;
		max-width: 460px;
		width: 100%;
		text-align: center;
		box-shadow: 0 25px 50px rgba(0, 0, 0, 0.2);
	}

	.modal-icon {
		font-size: 3.5rem;
		color: #10b981;
		margin-bottom: 1rem;
	}

	.modal-card h2 {
		font-family: var(--FFTitle);
		font-size: 1.75rem;
		font-weight: 800;
		color: #1e293b;
		margin: 0 0 0.75rem;
	}

	.modal-text {
		color: #475569;
		font-size: 0.98rem;
		line-height: 1.6;
		margin: 0 0 2rem;
	}

	.modal-actions {
		display: flex;
		flex-direction: column;
		gap: 0.75rem;
	}

	.modal-actions .btn {
		width: 100%;
		justify-content: center;
		text-decoration: none;
	}
</style>
