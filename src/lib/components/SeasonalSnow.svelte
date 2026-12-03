<script lang="ts">
	type Snowflake = {
		left: string;
		size: string;
		delay: string;
		duration: string;
		opacity: string;
	};

	const snowflakes: Snowflake[] = Array.from({ length: 30 }, (_, index) => ({
		left: `${(index * 37 + 11) % 100}%`,
		size: `${3 + ((index * 13) % 5)}px`,
		delay: `${-((index * 17) % 18)}s`,
		duration: `${12 + ((index * 19) % 12)}s`,
		opacity: `${0.3 + ((index * 7) % 5) / 10}`
	}));
</script>

<div class="snow-layer" aria-hidden="true">
	{#each snowflakes as flake}
		<span
			class="snowflake"
			style={`--left: ${flake.left}; --size: ${flake.size}; --delay: ${flake.delay}; --duration: ${flake.duration}; --opacity: ${flake.opacity};`}
		></span>
	{/each}
</div>

<style>
	.snow-layer {
		position: fixed;
		inset: 0;
		z-index: 80;
		pointer-events: none;
		overflow: hidden;
	}

	.snowflake {
		position: absolute;
		top: -1rem;
		left: var(--left);
		width: var(--size);
		height: var(--size);
		border-radius: 50%;
		background: var(--color-snowflake);
		opacity: var(--opacity);
		filter: blur(0.2px);
		animation: snow-fall var(--duration) linear var(--delay) infinite;
	}

	@keyframes snow-fall {
		0% {
			transform: translate3d(0, -10vh, 0);
		}

		50% {
			transform: translate3d(24px, 50vh, 0);
		}

		100% {
			transform: translate3d(-24px, 110vh, 0);
		}
	}

	@media (prefers-reduced-motion: reduce) {
		.snow-layer {
			display: none;
		}
	}
</style>
