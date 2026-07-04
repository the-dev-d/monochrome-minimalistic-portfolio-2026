<script lang="ts">
	import { fly } from 'svelte/transition';
	import { cubicOut } from 'svelte/easing';
	import { onMount } from 'svelte';
	import { ExternalLink } from 'lucide-svelte';

	const peers = [
		{ name: 'Shelvin Sunil Philip', img: '/peers/shelvin.jpeg',  link: 'https://www.linkedin.com/in/shelvin-sunil-philip-18b668253/' },
		{ name: 'Abhijith Suresh',      img: '/peers/abhijith.jpeg', link: 'https://www.linkedin.com/in/abhijith-suresh-793b05243/' },
		{ name: 'Joyce Mathews',        img: '/peers/joyce.jpeg',    link: 'https://www.linkedin.com/in/joyce-mathews-0b8394247/' },
		{ name: 'Kavya Nair',           img: '/peers/kavya.jpeg',    link: 'https://www.linkedin.com/in/kavya-nair-8219a822b/' },
		{ name: 'Vaishnav Mohan',       img: '/peers/vaishnav.jpeg', link: 'https://www.linkedin.com/in/vaishnav-mohan-bb8453318/' },
		{ name: 'Sreekesh K Prabhu',    img: '/peers/sreekesh.png',  link: 'https://www.linkedin.com/in/sreekesh-k-prabhu-7b835124a/' },
	];

	// Duplicate for seamless infinite loop
	const track = [...peers, ...peers];

	function initials(name: string) {
		const p = name.trim().split(' ');
		return (p[0][0] + p[p.length - 1][0]).toUpperCase();
	}

	let visible   = $state(false);
	let sectionEl: HTMLElement;

	onMount(() => {
		const obs = new IntersectionObserver(
			([e]) => { if (e.isIntersecting) { visible = true; obs.disconnect(); } },
			{ threshold: 0.15 }
		);
		obs.observe(sectionEl);
		return () => obs.disconnect();
	});
</script>

<section bind:this={sectionEl} id="peers" class="peers-section px-5 py-16 md:px-10 md:py-24">

	<span class="label-tag">// still_online</span>

	{#if visible}
		<div class="inner">

			<div in:fly={{ y: 18, duration: 600, easing: cubicOut }}>
				<h2 class="section-title">Fellow Devs</h2>
				<p class="section-sub">
					These are the people who still talk to me after my rant about why Linux is the better choice.
				</p>
			</div>

			<!-- Infinite carousel -->
			<div
				class="carousel-viewport"
				in:fly={{ y: 18, duration: 650, delay: 150, easing: cubicOut }}
			>
				<div class="carousel-track">
					{#each track as peer}
						<a
							href={peer.link}
							target="_blank"
							rel="noopener noreferrer"
							class="card"
							aria-label="Visit {peer.name} on LinkedIn"
						>
							<!-- Avatar: shows photo if file exists, falls back to initials via CSS -->
							<div
								class="avatar"
								data-initials={initials(peer.name)}
							>
								<img
									src={peer.img}
									alt={peer.name}
									class="avatar-img"
									onerror={(e) => (e.currentTarget as HTMLImageElement).remove()}
								/>
							</div>

							<div class="card-info">
								<span class="card-name">{peer.name}</span>
								<span class="card-link">
									LinkedIn <ExternalLink size={9} strokeWidth={1.5} />
								</span>
							</div>
						</a>
					{/each}
				</div>
			</div>

		</div>
	{/if}
</section>

<style>
	.peers-section {
		background: var(--bg);
		display: flex;
		flex-direction: column;
		overflow: hidden;
	}

	.label-tag {
		display: block;
		font-family: var(--font-mono);
		font-size: 10px;
		letter-spacing: 0.18em;
		color: var(--muted);
		margin-bottom: 3rem;
	}

	.inner {
		display: flex;
		flex-direction: column;
		gap: 3rem;
	}

	.section-title {
		font-family: var(--font-mono);
		font-size: clamp(2rem, 4vw, 3rem);
		font-weight: 800;
		letter-spacing: -0.02em;
		color: var(--fg);
		line-height: 1;
		margin: 0;
	}

	.section-sub {
		font-family: var(--font-mono);
		font-size: 11px;
		letter-spacing: 0.03em;
		color: var(--muted);
		margin-top: 0.5rem;
		line-height: 1.9;
	}

	/* ── Carousel ── */
	.carousel-viewport {
		position: relative;
		overflow: hidden;
		/* fade edges */
		mask-image: linear-gradient(
			to right,
			transparent 0%,
			black 8%,
			black 92%,
			transparent 100%
		);
		-webkit-mask-image: linear-gradient(
			to right,
			transparent 0%,
			black 8%,
			black 92%,
			transparent 100%
		);
	}

	@keyframes scroll-left {
		0%   { transform: translateX(0); }
		100% { transform: translateX(-50%); }
	}

	.carousel-track {
		display: flex;
		gap: 1.5rem;
		width: max-content;
		animation: scroll-left 22s linear infinite;
	}

	.carousel-track:hover {
		animation-play-state: paused;
	}

	/* ── Card ── */
	.card {
		display: flex;
		flex-direction: row;
		align-items: center;
		gap: 1rem;
		padding: 1.25rem 1.5rem;
		text-decoration: none;
		border: 1px solid var(--border);
		width: 240px;
		flex-shrink: 0;
		transition: border-color 0.2s ease, background 0.2s ease;
		background: transparent;
	}

	.card:hover {
		border-color: color-mix(in srgb, var(--fg) 30%, transparent);
		background: color-mix(in srgb, var(--fg) 4%, transparent);
	}

	.card:hover .avatar {
		border-color: var(--fg);
	}

	/* ── Avatar ── */
	.avatar {
		position: relative;
		width: 72px;
		height: 72px;
		border-radius: 50%;
		border: 1px solid var(--border);
		overflow: hidden;
		display: flex;
		align-items: center;
		justify-content: center;
		flex-shrink: 0;
		transition: border-color 0.2s ease;
		/* initials fallback via ::after — shown when img is removed */
		font-family: var(--font-mono);
		font-size: 14px;
		font-weight: 700;
		color: var(--fg);
	}

	/* Show initials when no <img> child present */
	.avatar:not(:has(img))::after {
		content: attr(data-initials);
	}

	.avatar-img {
		position: absolute;
		inset: 0;
		width: 100%;
		height: 100%;
		object-fit: cover;
		object-position: center top;
	}

	/* ── Card text ── */
	.card-info {
		display: flex;
		flex-direction: column;
		align-items: flex-start;
		gap: 0.3rem;
		min-width: 0;
	}

	.card-name {
		font-family: var(--font-mono);
		font-size: 10.5px;
		font-weight: 600;
		color: var(--fg);
		line-height: 1.4;
		opacity: 0.85;
		white-space: nowrap;
		overflow: hidden;
		text-overflow: ellipsis;
		max-width: 100%;
	}

	.card-link {
		display: flex;
		align-items: center;
		gap: 0.25rem;
		font-family: var(--font-mono);
		font-size: 9px;
		letter-spacing: 0.08em;
		text-transform: uppercase;
		color: var(--muted);
		opacity: 0.55;
	}
</style>
