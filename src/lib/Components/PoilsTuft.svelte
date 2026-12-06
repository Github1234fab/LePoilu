<script>
	export let variant = 'tuft'; // 'tuft' | 'underline'
	export let flip = false;
	export let size = 40;
</script>

{#if variant === 'underline'}
	<svg
		class="poils-underline-svg"
		viewBox="0 0 180 34"
		fill="none"
		xmlns="http://www.w3.org/2000/svg"
		aria-hidden="true"
	>
		<defs>
			<linearGradient id="poilsFringeGrad" x1="90" y1="0" x2="90" y2="34" gradientUnits="userSpaceOnUse">
				<stop offset="0%" stop-color="#ff6101" />
				<stop offset="55%" stop-color="#c2410c" />
				<stop offset="100%" stop-color="#6b2108" />
			</linearGradient>
			<linearGradient id="poilsFringeHi" x1="90" y1="2" x2="90" y2="24" gradientUnits="userSpaceOnUse">
				<stop offset="0%" stop-color="#fdba74" />
				<stop offset="100%" stop-color="#ff6101" stop-opacity="0" />
			</linearGradient>
		</defs>

		<!-- Masse principale avec mèches pointues façon barbe BD -->
		<path
			d="M4 3 H176 C174 10 169 15 164 17 C163 12 160 11 155 21 C151 14 147 13 141 25 C136 16 131 14 124 22 C119 14 113 15 107 28 C101 18 96 16 90 31 C84 16 79 18 73 28 C67 15 61 14 56 22 C49 14 44 16 39 25 C33 13 29 14 25 21 C20 11 17 12 16 17 C11 15 6 10 4 3 Z"
			fill="url(#poilsFringeGrad)"
			stroke="#1c0a00"
			stroke-width="2.4"
			stroke-linejoin="round"
		/>

		<!-- Ombres de mèches internes -->
		<path
			d="M25 5 C24 10 24 14 25 18 M40 5 C39 11 39 16 39 22 M56 5 C55 10 55 15 56 19 M73 5 C72 12 72 18 73 24 M90 5 C90 13 90 20 90 27 M107 5 C108 12 108 18 107 24 M124 5 C125 10 125 15 124 19 M141 5 C141 11 141 16 141 22 M155 5 C156 10 156 14 155 18"
			stroke="#431407"
			stroke-width="1.6"
			stroke-linecap="round"
			opacity="0.7"
		/>

		<!-- Reflets roux lumineux -->
		<path
			d="M32 6 C33 10 35 14 37 18 M64 6 C66 11 68 16 70 21 M84 6 C86 12 87 18 89 23 M96 6 C94 12 93 18 91 23 M116 6 C114 11 112 16 110 21 M148 6 C147 10 145 14 143 18"
			stroke="url(#poilsFringeHi)"
			stroke-width="1.8"
			stroke-linecap="round"
		/>
	</svg>
{:else}
	<svg
		class="poils-tuft-svg"
		class:flip
		width={size}
		height={size}
		viewBox="0 0 64 64"
		fill="none"
		xmlns="http://www.w3.org/2000/svg"
		aria-hidden="true"
	>
		<defs>
			<linearGradient id="poilsTuftGrad" x1="16" y1="10" x2="48" y2="56" gradientUnits="userSpaceOnUse">
				<stop offset="0%" stop-color="#fb923c" />
				<stop offset="40%" stop-color="#ff6101" />
				<stop offset="80%" stop-color="#b43c0a" />
				<stop offset="100%" stop-color="#5c1d07" />
			</linearGradient>
		</defs>

		<!-- Touffe de barbe pointue multi-mèches avec contour noir BD -->
		<path
			d="M12 46 C7 36 10 22 20 13 C18 21 20 25 24 27 C23 16 30 7 40 4 C35 14 36 21 40 26 C44 19 50 15 56 15 C51 24 49 32 43 39 C48 37 52 38 55 41 C47 48 36 54 24 53 C17 52 14 50 12 46 Z"
			fill="url(#poilsTuftGrad)"
			stroke="#1c0a00"
			stroke-width="2.8"
			stroke-linejoin="round"
		/>

		<!-- Sillons d'ombre profonds entre les mèches -->
		<path
			d="M21 47 C18 39 19 29 24 22"
			stroke="#431407"
			stroke-width="2"
			stroke-linecap="round"
			opacity="0.75"
		/>
		<path
			d="M31 48 C31 38 33 27 40 18"
			stroke="#431407"
			stroke-width="2"
			stroke-linecap="round"
			opacity="0.75"
		/>
		<path
			d="M39 45 C42 38 45 31 50 25"
			stroke="#431407"
			stroke-width="1.8"
			stroke-linecap="round"
			opacity="0.7"
		/>

		<!-- Reflets lumineux sur le haut des mèches -->
		<path
			d="M16 41 C14 34 15 26 19 20"
			stroke="#fed7aa"
			stroke-width="1.8"
			stroke-linecap="round"
			opacity="0.85"
		/>
		<path
			d="M27 42 C26 33 29 23 36 12"
			stroke="#fed7aa"
			stroke-width="1.8"
			stroke-linecap="round"
			opacity="0.85"
		/>
	</svg>
{/if}

<style>
	.poils-underline-svg {
		display: block;
		width: 100%;
		height: 15px;
		overflow: visible;
	}

	.poils-tuft-svg {
		flex-shrink: 0;
		display: inline-block;
		vertical-align: middle;
	}

	.poils-tuft-svg.flip {
		transform: scaleX(-1);
	}
</style>
