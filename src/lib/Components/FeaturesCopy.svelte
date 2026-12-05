<script>
	import FeatureFlipCard from '$lib/Components/FLipCard.svelte';
	import PoiluFace from '../assets/Poilu-outils.png';
	import Details from '../assets/details.jpg';
	import Events from '../assets/events-v2.jpg';
	import Filters from '../assets/filters.jpg';
	import Favoris from '../assets/favoris.jpg';
	import Creation from '../assets/creation.jpg';
	import Paiements from '../assets/Paiements.jpg';

	const features = [
		{
			icon: 'fa-solid fa-hand-pointer',
			title: 'Vous scrollez',
			description: `Visualisez tous les événements en une seule fois, en scrollant. C'est intuitif.<br><br>Les évènements sont classés par ordre chronologique, des plus proches dans le temps en haut, aux plus éloignés dans le temps, en bas.`,
			img: Events,
			alt: ''
		},
		{
			icon: 'fa-solid fa-sliders',
			title: 'Vous filtrez',
			description: 'Pour affiner votre recherche, vous pouvez filtrer les évènements par ville, par date et par catégorie.<br><br>Vous voulez trouver quelque chose à faire près de chez vous, filtrez avec les noms de ville.<br><br>Vous voulez sortir ce week-end, filtrez avec "ce week-end".<br><br>Vous voulez trouver une fête, filtrez avec "fête", dans le menu déroulant - Catégorie.',
			img: Filters
		},
		{
			icon: 'fa-solid fa-bullhorn',
			title: `Vous créez`,
			description: `Créez vos évènements depuis l'application, en un clin d'œil.<br><br>Vous renseignez le titre, la date, les horaires, le lieu, la catégorie et une description. Les images et les liens vers la billetterie et vers votre site sont inclus.<br><br>Ensuite, vous publiez ! Votre évènement va passer par l'administration qui s'assure que tout est bien conforme et votre annonce est immédiatement visible par tous les utilisateurs de l'application.`,
			img: Creation
		},
		{
			icon: 'fa-solid fa-heart',
			title: 'Vous likez et vous partagez',
			description: 'Chaque annonce qui retient votre attention, vous la likez, en cliquant sur le petit cœur. Vous retrouvez aussitôt toutes vos annonces likées dans votre section "Favoris".<br><br>Vous pouvez les partager avec vos amis, sur les réseaux, par mail, par sms, etc.<br><br>Quand une annonce ne retient plus votre attention, vous cliquez sur le cœur et elle disparaît aussitôt de vos favoris.',
			img: Favoris
		},
		{
			icon: 'fa-solid fa-list-check',
			title: 'Vous consultez',
			description: 'Vous pouvez consulter à tout moment vos favoris, votre espace "mes annonces", dans lequel vous retrouverez toutes les annonces que vous avez créées avec leur statut.<br><br>Par exemple "en attente de validation" ou "publiée".',
			img: Paiements
		},
		{
			icon: 'fa-solid fa-ticket',
			title: 'Vous réservez',
			description: "Vous verrez des annonces avec un bouton 'Réserver'. En cliquant dessus, vous serez redirigé vers la billetterie en ligne de l'évènement, où vous pourrez choisir vos places et finaliser votre réservation en toute simplicité.<br><br>Fini les files d'attente, tout se passe directement depuis l'application !",
			img: Details
		}
	];
</script>

<section class="features">
	<div class="features-header">
		<h2 class="section-title">Vous cherchez quelque chose à faire sur le Poilu ?</h2>
		<p class="section-subtitle">
			Une appli tout-en-un pour vivre tous les événements de votre région.
		</p>
		<img class="poilu-face" src={PoiluFace} alt="Personnage le poilu de face" />
	</div>
	<div class="features-grid">
		{#each features as f}
			<FeatureFlipCard {...f} />
		{/each}
	</div>
</section>

<style>
	.features {
		background-color: #f7f7f7;
		border-radius: var(--radius-lg);
		height: 100%;
		display: flex;
		flex-direction: column;
		align-items: center;
		justify-content: center;
		z-index: 0;
		position: relative;
		box-shadow: var(--shadow);
		margin-bottom: 100px;
	}

	.features-header {
		display: flex;
		flex-direction: column;
		align-items: center;
		justify-content: center;
		margin-top: var(--spacing-xl);
		padding: var(--spacing-lg);
		margin-bottom: var(--spacing-lg);
	}
	.section-title {
		font-weight: 900;
		font-family: var(--FFTitle);
		text-align: center;
		font-size: clamp(1.8rem, 4vw, 2.5rem);
		color: var(--text);
		margin-bottom: var(--spacing-sm);
		transition: transform var(--transition-normal);
	}
	.section-title:hover {
		transform: scale(1.02);
	}
	.section-subtitle {
		font-family: var(--FFTitle);
		color: var(--text);
		font-size: clamp(1rem, 2.5vw, 1.2rem);
		text-align: center;
		font-weight: 500;
	}

	.features-grid {
		display: grid;
		grid-template-columns: repeat(3, 1fr);
		gap: var(--spacing-md);
		padding: var(--spacing-md);
		width: 100%;
		height: 100%;
	}

	.poilu-face {
		height: clamp(200px, 30vw, 350px);
		margin-top: var(--spacing-md);
		filter: drop-shadow(0 8px 16px rgba(0, 0, 0, 0.3));
		transition: transform var(--transition-slow);
	}
	.poilu-face:hover {
		transform: scale(1.05) rotate(2deg);
	}

	@media (max-width: 1024px) {
		.features-grid {
			grid-template-columns: repeat(2, 1fr);
			gap: var(--spacing-md);
		}
		.features-header {
			margin-top: var(--spacing-lg);
		}
	}

	@media (max-width: 768px) {
		.features-grid {
			grid-template-columns: 1fr;
			padding: var(--spacing-md);
		}
		.features-header {
			margin-top: var(--spacing-md);
			padding: var(--spacing-md) var(--spacing-sm);
		}
		.section-title {
			font-size: clamp(1.5rem, 4vw, 1.8rem);
		}
		.section-subtitle {
			font-family: var(--FFTitle);
			text-align: center;
			margin-top: var(--spacing-sm);
			font-size: clamp(0.9rem, 2vw, 1rem);
		}
	}

	@media (max-width: 480px) {
		.features-header {
			padding: var(--spacing-sm);
		}
		.features-grid {
			padding: var(--spacing-sm);
			/* gap: var(--spacing-sm); */
			gap: 50px;
		}
	}
</style>
