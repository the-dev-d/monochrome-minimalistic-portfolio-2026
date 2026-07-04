<script lang="ts">
	import { onMount } from 'svelte';
	import { fly } from 'svelte/transition';
	import { Tween } from 'svelte/motion';
	import { cubicOut } from 'svelte/easing';
	import content from '$lib/content.json';
	import OSJourney from '$lib/components/OSJourney.svelte';
	import CareerTimeline from '$lib/components/CareerTimeline.svelte';
	import ProjectAnalysis from '$lib/components/ProjectAnalysis.svelte';
	import Peers from '$lib/components/Peers.svelte';
	import Footer from '$lib/components/Footer.svelte';

	type Mode = 'formal' | 'casual';

	let isUsername = $state(false);
	const opacity = new Tween(1, { duration: 190, easing: cubicOut });

	const mode = $derived<Mode>(isUsername ? 'casual' : 'formal');
	const stats = $derived(content.stats[mode] as [string, string][]);

	let display = $state('');
	let roleIdx = 0;
	let charIdx = 0;
	let erasing = false;
	let timer: ReturnType<typeof setTimeout>;

	function advance() {
		const roles = content.hero.roles[mode];
		const word = roles[roleIdx % roles.length];
		charIdx = erasing ? charIdx - 1 : charIdx + 1;
		display = word.slice(0, charIdx);

		if (!erasing && charIdx === word.length) {
			timer = setTimeout(() => {
				erasing = true;
				advance();
			}, 2400);
			return;
		}
		if (erasing && charIdx === 0) {
			erasing = false;
			roleIdx = (roleIdx + 1) % roles.length;
			timer = setTimeout(advance, 320);
			return;
		}
		timer = setTimeout(advance, erasing ? 32 : 62);
	}

	async function toggleName() {
		await opacity.set(0);
		isUsername = !isUsername;
		clearTimeout(timer);
		display = '';
		charIdx = 0;
		erasing = false;
		roleIdx = 0;
		opacity.set(1);
		timer = setTimeout(advance, 240);
	}

	onMount(() => {
		timer = setTimeout(advance, 900);
		return () => clearTimeout(timer);
	});
</script>

<main>
	<section
		class="relative grid px-5 md:px-10"
		style="min-height: 100vh; grid-template-rows: 1fr auto;"
	>
		<!-- ── Main content ── -->
		<div class="flex items-center pt-20 pb-16 md:pt-24 md:pb-24 gap-8 lg:gap-16">

			<!-- Left: text -->
			<div
				class="text-col mode-{mode} flex flex-col justify-center min-w-0 flex-1"
				style="gap: 0; opacity: {opacity.current};"
			>
				<!-- Terminal prompt -->
				<div
					class="flex items-center gap-2 mb-5"
					in:fly={{ y: 18, duration: 650, delay: 150, easing: cubicOut }}
				>
					<span class="text-xs font-bold" style="color: var(--fg);">&gt;</span>
					<span class="prompt-text text-[11px] tracking-widest" style="color: var(--muted);">
						{content.hero.prompt[mode]}
					</span>
				</div>

				<!-- Name (clickable) -->
				<button
					class="name-btn text-[2.8rem] sm:text-6xl md:text-7xl lg:text-8xl"
					in:fly={{ y: 18, duration: 650, delay: 320, easing: cubicOut }}
					onclick={toggleName}
					aria-label={isUsername ? 'Switch to real name' : 'Switch to username'}
					title="click to toggle"
				>
					{#each content.hero.name[mode] as line, i}
						<span class="block">
							{line}{#if i === content.hero.name[mode].length - 1}<span class="dot">.</span>{/if}
						</span>
					{/each}
				</button>

				<!-- Typewriter -->
				<div
					class="flex items-center gap-1"
					style="margin-bottom: clamp(1.5rem, 2.5vw, 2.25rem);"
					in:fly={{ y: 18, duration: 650, delay: 480, easing: cubicOut }}
				>
					{#if !isUsername}
						<span class="text-xs tracking-wider" style="color: var(--muted); opacity: 0.5;">// </span>
					{/if}
					<span
						class="font-medium tracking-wide"
						style="font-size: clamp(0.75rem, 1.4vw, 0.95rem); color: var(--fg);"
					>{display}</span>
					<span
						class="blink inline-block"
						style="width: 2px; height: 1.1em; background: var(--fg); margin-left: 1px; vertical-align: middle; border-radius: 1px;"
					></span>
				</div>

				<!-- Description -->
				<p
					class="font-light"
					style="
						font-size: clamp(0.75rem, 1.15vw, 0.875rem);
						color: var(--muted);
						max-width: 440px;
						margin-bottom: clamp(2rem, 4vw, 3.25rem);
						line-height: 1.95;
					"
					in:fly={{ y: 18, duration: 650, delay: 640, easing: cubicOut }}
				>
					{#each content.hero.description[mode] as line, i}
						{line}{#if i < content.hero.description[mode].length - 1}<br />{/if}
					{/each}
				</p>

				<!-- CTAs -->
				<div
					class="flex items-center gap-8"
					in:fly={{ y: 18, duration: 650, delay: 800, easing: cubicOut }}
				>
					<a href="#work" class="btn-primary">
						<span class="bracket">[</span>{content.hero.cta.primary[mode]}<span class="bracket">]</span>
					</a>
					<a href="#contact" class="btn-ghost">
						{content.hero.cta.secondary[mode]} <span class="arrow">↗</span>
					</a>
				</div>
			</div>

			<!-- Right: photo -->
			<div
				class="w-1/4 mr-12 hidden lg:flex items-center justify-end"
				in:fly={{ y: 18, duration: 650, delay: 320, easing: cubicOut }}
			>
				<div class="photo-frame">
					<img
						src="/me.webp"
						alt={content.hero.photoAlt[mode]}
						class="photo-img"
					/>
					<div class="photo-label">
						<span>{content.hero.photoLabel[mode]}</span>
					</div>
				</div>
			</div>
		</div>

		<!-- ── Bottom bar ── -->
		<div
			class="flex items-end justify-between pb-8 md:pb-10"
			in:fly={{ y: 18, duration: 650, delay: 960, easing: cubicOut }}
		>
			<span class="text-[10px] tracking-widest" style="color: var(--muted); opacity: 0.45;">
				{content.hero.sectionLabel}
			</span>

			<div class="flex items-end gap-5 md:gap-10">
				{#each stats as [n, l]}
					<div class="flex flex-col items-end gap-0.5">
						<span class="text-xl font-bold leading-none" style="color: var(--fg);">{n}</span>
						<span class="text-[9px] tracking-widest uppercase" style="color: var(--muted);">{l}</span>
					</div>
				{/each}
			</div>
		</div>

		<!-- ── Scroll indicator ── -->
		<div
			class="absolute right-4 md:right-10 top-1/2 -translate-y-1/2 hidden sm:flex flex-col items-center gap-3"
			in:fly={{ y: 18, duration: 650, delay: 960, easing: cubicOut }}
		>
			<span
				class="text-[9px] tracking-[0.2em] uppercase"
				style="color: var(--muted); writing-mode: vertical-rl; text-orientation: mixed; opacity: 0.4;"
			>scroll</span>
			<div
				style="width: 1px; height: 56px; background: linear-gradient(to bottom, var(--muted), transparent); opacity: 0.3;"
			></div>
		</div>
	</section>
</main>

<CareerTimeline />

<OSJourney />

<ProjectAnalysis />

<Peers />

<Footer />

<style>
	/* ── Font modes ── */
	.mode-formal {
		font-family: var(--font-mono);
	}
	.mode-casual {
		font-family: var(--font-sans);
	}

	/* ── Name button ── */
	.name-btn {
		background: none;
		border: none;
		padding: 0;
		text-align: left;
		cursor: pointer;
		user-select: none;
		outline: none;
		transition: opacity 0.15s ease;
		display: block;
		width: auto;
		color: var(--fg);
		font-weight: 800;
		line-height: 0.9;
		letter-spacing: -0.02em;
	}
	.name-btn:hover { opacity: 0.8; }

	.mode-formal .name-btn {
		font-family: var(--font-mono);
		letter-spacing: -0.02em;
	}
	.mode-casual .name-btn {
		font-family: var(--font-graffiti);
		letter-spacing: 0.02em;
		line-height: 1.05;
		font-weight: 400;
	}

	.dot {
		color: var(--muted);
		font-weight: 200;
	}
	.mode-casual .dot {
		font-family: var(--font-sans);
	}

	/* ── Prompt text stays mono in casual too (terminal aesthetic) ── */
	.mode-casual .prompt-text {
		font-family: var(--font-mono);
	}

	/* ── Buttons ── */
	.btn-primary {
		display: inline-block;
		font-family: var(--font-mono);
		font-size: 11px;
		font-weight: 600;
		letter-spacing: 0.08em;
		padding: 0.875rem 1.875rem;
		background: var(--fg);
		color: var(--bg);
		border: 1px solid var(--fg);
		text-decoration: none;
		transition: background 0.18s ease, color 0.18s ease;
	}
	.btn-primary:hover {
		background: transparent;
		color: var(--fg);
	}
	.bracket {
		opacity: 0.4;
		font-weight: 300;
	}

	.btn-ghost {
		display: inline-flex;
		align-items: center;
		gap: 0.375rem;
		font-family: var(--font-mono);
		font-size: 11px;
		font-weight: 300;
		letter-spacing: 0.07em;
		color: var(--muted);
		text-decoration: none;
		transition: color 0.18s ease;
	}
	.btn-ghost:hover { color: var(--fg); }
	.btn-ghost:hover .arrow { transform: translate(2px, -2px); }
	.arrow {
		display: inline-block;
		transition: transform 0.18s ease;
	}

	/* ── Photo ── */
	.photo-frame {
		position: relative;
		width: 100%;
		aspect-ratio: 3 / 4;
		overflow: hidden;
		border: 1px solid var(--border);
	}
	.photo-img {
		width: 100%;
		height: 100%;
		object-fit: cover;
		object-position: center top;
		filter: grayscale(20%);
		transition: filter 0.35s ease;
		display: block;
	}
	.photo-frame:hover .photo-img { filter: grayscale(0%); }
	.photo-label {
		position: absolute;
		bottom: 0;
		left: 0;
		right: 0;
		padding: 0.5rem 0.75rem;
		background: linear-gradient(
			to top,
			color-mix(in srgb, var(--bg) 80%, transparent),
			transparent
		);
		font-size: 9px;
		letter-spacing: 0.12em;
		color: var(--muted);
		font-family: var(--font-mono);
		opacity: 0.7;
	}
</style>
