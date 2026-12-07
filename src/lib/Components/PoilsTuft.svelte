<script>
	import poilsFringe from '../assets/poils-fringe.jpg';
	import poilsFrame from '../assets/poils-frame.jpg';

	export let variant = 'frame'; // 'frame' | 'nav' | 'underline'
</script>

{#if variant === 'underline'}
	<img
		src={poilsFringe}
		alt=""
		aria-hidden="true"
		class="poils-underline-img"
	/>
{:else if variant === 'nav'}
	<span class="poils-frame-outer">
		<span class="poils-frame-border nav-variant" style="--frame-url: url({poilsFrame});">
			<span class="poils-frame-inner nav-variant">
				<slot />
			</span>
		</span>
	</span>
{:else}
	<span class="poils-frame-outer">
		<span class="poils-frame-border" style="--frame-url: url({poilsFrame});">
			<span class="poils-frame-inner">
				<slot />
			</span>
		</span>
	</span>
{/if}

<style>
	.poils-underline-img {
		display: block;
		width: 100%;
		max-width: 78px;
		height: 22px;
		object-fit: contain;
		object-position: top center;
		mix-blend-mode: multiply;
		pointer-events: none;
		user-select: none;
	}

	.poils-frame-outer {
		display: inline-block;
		position: relative;
	}

	.poils-frame-border {
		display: inline-block;
		border-style: solid;
		border-width: 24px 32px;
		border-image-source: var(--frame-url);
		border-image-slice: 32% 20%;
		border-image-repeat: round;
		mix-blend-mode: multiply;
		line-height: 1.2;
	}

	.poils-frame-inner {
		display: inline-block;
		background: #f8fafc;
		margin: -6px -8px;
		padding: 0.45rem 1.25rem;
		border-radius: 12px;
		position: relative;
		z-index: 1;
	}

	.poils-frame-border.nav-variant {
		border-width: 10px 13px;
	}

	.poils-frame-inner.nav-variant {
		background: #ffffff;
		margin: -3px -4px;
		padding: 0.15rem 0.45rem;
		border-radius: 6px;
		font-size: 0.92rem;
		white-space: nowrap;
	}

	@media (max-width: 640px) {
		.poils-frame-border {
			border-width: 18px 22px;
		}
		.poils-frame-inner {
			margin: -5px -6px;
			padding: 0.35rem 0.85rem;
		}
	}
</style>
