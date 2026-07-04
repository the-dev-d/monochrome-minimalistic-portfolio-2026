<script lang="ts">
	import { Tween } from 'svelte/motion';
	import { cubicOut } from 'svelte/easing';

	let isUsername = $state(false);
	const opacity  = new Tween(1, { duration: 180, easing: cubicOut });

	const name     = $derived(isUsername ? 'the-dev-d'             : 'Dhaivath Lal');
	const tagline  = $derived(isUsername ? 'ships it. sometimes breaks it. fixes it.' : 'full-stack developer · linux enjoyer · kali purple user');
	const font     = $derived(isUsername ? 'var(--font-graffiti)'  : 'var(--font-mono)');
	const weight   = $derived(isUsername ? '400'                   : '800');

	async function toggle() {
		await opacity.set(0);
		isUsername = !isUsername;
		opacity.set(1);
	}

	const year = new Date().getFullYear();
</script>

<footer id="contact" class="footer">
	<!-- ── Bezel ── -->
	<div class="bezel">

		<!-- top chrome -->
		<div class="topbar">
			<div class="dots">
				<span></span><span></span><span></span>
			</div>
			<span class="topbar-label">TERM — root@odyssey:~</span>
			<span class="topbar-label">EOF</span>
		</div>

		<!-- Screen -->
		<div class="screen">
			<div class="scanlines" aria-hidden="true"></div>

			<div class="screen-content">

				<!-- prompt -->
				<p class="prompt-line">
					<span class="ps1">root@odyssey:~$</span>
					<span class="cmd">cat ./contact.info</span>
				</p>

				<!-- Big name toggle -->
				<div class="name-block">
					<button
						class="name-btn"
						style="opacity: {opacity.current}; font-family: {font}; font-weight: {weight};"
						onclick={toggle}
						title="click to toggle"
						aria-label="Toggle name"
					>
						{name}<span class="name-dot">.</span>
					</button>
					<p class="tagline" style="opacity: {opacity.current};">{tagline}</p>
				</div>

				<!-- divider -->
				<p class="divider-line" aria-hidden="true">{'─'.repeat(52)}</p>

				<!-- Links -->
				<div class="links">
					<a href="https://github.com/the-dev-d"                        target="_blank" rel="noopener noreferrer" class="link-tag">[  github  ]</a>
					<a href="https://www.linkedin.com/in/dhaivath-lal-399619247/" target="_blank" rel="noopener noreferrer" class="link-tag">[  linkedin  ]</a>
					<a href="mailto:dhaivath.lal@gieom.com"                                                                 class="link-tag">[  email  ]</a>
				</div>

				<!-- divider -->
				<p class="divider-line" aria-hidden="true">{'─'.repeat(52)}</p>

				<!-- logout -->
				<p class="prompt-line" style="margin-top: 0.25rem;">
					<span class="ps1">root@odyssey:~$</span>
					<span class="cmd">logout</span>
				</p>
				<p class="logout-msg">
					Connection to <span class="hl">the-dev-d</span> closed.
					<span class="blink" aria-hidden="true" style="display:inline-block; width:8px; height:1em; background:#1aff5e; vertical-align:middle; margin-left:4px; border-radius:1px;"></span>
				</p>

			</div>
		</div>

		<!-- bottom chrome -->
		<div class="bottom-bar">
			<span class="bottom-txt">© {year} Dhaivath Lal · built with svelte · tailwind · bun</span>
			<span class="bottom-txt">PHOSPHOR-VT220 · 80×24</span>
		</div>
	</div>
</footer>

<style>
	.footer {
		background: var(--bg);
	}

	/* ── Bezel ── */
	.bezel {
		background: #141414;
		padding: 14px 14px 0;
		box-shadow:
			inset 0 1px 0 rgba(255, 255, 255, 0.04);
	}

	/* top chrome */
	.topbar {
		display: flex;
		align-items: center;
		gap: 0.75rem;
		margin-bottom: 10px;
	}

	.dots {
		display: flex;
		gap: 5px;
	}

	.dots span {
		width: 8px;
		height: 8px;
		border-radius: 50%;
		background: #2e2e2e;
	}

	.topbar-label {
		font-family: var(--font-mono);
		font-size: 9px;
		letter-spacing: 0.1em;
		color: #3a3a3a;
		flex: 1;
		text-align: center;
	}

	.topbar-label:last-child {
		flex: 0;
		color: #2e2e2e;
	}

	/* ── Screen ── */
	.screen {
		background: #020d02;
		border-radius: 0;
		padding: 1.75rem 1.25rem;
		position: relative;
		overflow: hidden;
		box-shadow: inset 0 0 60px rgba(0, 255, 65, 0.03);
	}

	@media (min-width: 640px) {
		.screen { padding: 2.5rem 3rem; }
	}

	.scanlines {
		position: absolute;
		inset: 0;
		background: repeating-linear-gradient(
			0deg,
			transparent,
			transparent 3px,
			rgba(0, 0, 0, 0.2) 3px,
			rgba(0, 0, 0, 0.2) 4px
		);
		pointer-events: none;
		z-index: 2;
	}

	.screen-content {
		position: relative;
		z-index: 1;
		display: flex;
		flex-direction: column;
		align-items: center;
		gap: 1.25rem;
	}

	/* ── Terminal lines ── */
	.prompt-line {
		font-family: var(--font-mono);
		font-size: 11px;
		width: 100%;
	}

	.ps1 {
		color: #1aff5e;
		opacity: 0.7;
		margin-right: 0.5rem;
	}

	.cmd {
		color: #6aff9e;
	}

	.divider-line {
		font-family: var(--font-mono);
		font-size: 11px;
		color: #1aff5e;
		opacity: 0.12;
		letter-spacing: 0.05em;
		width: 100%;
	}

	/* ── Name block ── */
	.name-block {
		display: flex;
		flex-direction: column;
		align-items: center;
		gap: 0.5rem;
		padding: 1rem 0;
	}

	.name-btn {
		background: none;
		border: none;
		cursor: pointer;
		padding: 0;
		font-size: clamp(2.5rem, 6vw, 4.5rem);
		color: #39ff84;
		line-height: 0.95;
		letter-spacing: -0.02em;
		text-shadow: 0 0 40px rgba(57, 255, 132, 0.25);
		transition: text-shadow 0.2s ease;
	}

	.name-btn:hover {
		text-shadow: 0 0 60px rgba(57, 255, 132, 0.45);
	}

	.name-dot {
		color: #1aff5e;
		opacity: 0.4;
		font-weight: 200;
	}

	.tagline {
		font-family: var(--font-mono);
		font-size: 11px;
		color: #1aff5e;
		opacity: 0.45;
		letter-spacing: 0.06em;
		text-align: center;
	}

	/* ── Links ── */
	.links {
		display: flex;
		align-items: center;
		gap: 1rem;
		flex-wrap: wrap;
		justify-content: center;
	}

	@media (min-width: 480px) {
		.links { gap: 1.5rem; }
	}

	.link-tag {
		font-family: var(--font-mono);
		font-size: 11px;
		letter-spacing: 0.1em;
		color: #1aff5e;
		opacity: 0.55;
		text-decoration: none;
		transition: opacity 0.15s ease, text-shadow 0.15s ease;
	}

	.link-tag:hover {
		opacity: 1;
		text-shadow: 0 0 14px rgba(57, 255, 132, 0.5);
	}

	/* ── Logout ── */
	.logout-msg {
		font-family: var(--font-mono);
		font-size: 11px;
		color: #1aff5e;
		opacity: 0.35;
		width: 100%;
	}

	.hl {
		opacity: 0.7;
	}

	/* ── Bottom bar ── */
	.bottom-bar {
		display: flex;
		flex-direction: column;
		align-items: center;
		gap: 0.25rem;
		padding: 0.75rem 0.5rem;
	}

	@media (min-width: 640px) {
		.bottom-bar {
			flex-direction: row;
			justify-content: space-between;
			align-items: center;
		}
	}

	.bottom-txt {
		font-family: var(--font-mono);
		font-size: 9px;
		letter-spacing: 0.1em;
		color: #2e2e2e;
	}
</style>
