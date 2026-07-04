<script lang="ts">
	import { onMount, tick } from 'svelte';
	import { fly } from 'svelte/transition';
	import { cubicOut } from 'svelte/easing';
	import {
		Chart,
		RadarController,
		RadialLinearScale,
		PointElement,
		LineElement,
		Filler,
		Tooltip,
	} from 'chart.js';

	Chart.register(RadarController, RadialLinearScale, PointElement, LineElement, Filler, Tooltip);

	// ── Language data ──────────────────────────────────────────────
	const languages = [
		{ name: 'JavaScript', pct: 28.0 },
		{ name: 'Vue',        pct:  8.0 },
		{ name: 'Java',       pct: 16.0 },
		{ name: 'C',          pct:  1.8 },
		{ name: 'Svelte',     pct: 20.2 },
		{ name: 'TypeScript', pct: 10.0 },
		{ name: 'Python',     pct: 16.0 },
	];

	// ── Engineering aspects (0 – 100 proficiency index) ───────────
	const aspects = [
		{ name: 'Frontend Engineering',  score: 90 },
		{ name: 'Backend Engineering',   score: 82 },
		{ name: 'AI Agent Systems',      score: 76 },
		{ name: 'API & Integration',     score: 74 },
		{ name: 'Workflow Automation',   score: 68 },
		{ name: 'DevOps & Containers',   score: 63 },
		{ name: 'System Administration', score: 58 },
		{ name: 'Security Engineering',  score: 54 },
	];

	const stats = [
		['42',    'repositories'],
		['7',     'languages'],
		['23.3M', 'bytes analyzed'],
	] as const;

	let visible    = $state(false);
	let sectionEl: HTMLElement;
	let canvasEl:  HTMLCanvasElement | undefined = $state();
	let canvasEl2: HTMLCanvasElement | undefined = $state();
	let chart:     Chart | null = null;
	let chart2:    Chart | null = null;

	// ── Helpers ────────────────────────────────────────────────────
	function withAlpha(color: string, alpha: number): string {
		const rgba = color.match(/rgba?\((\d+),\s*(\d+),\s*(\d+)/);
		if (rgba) return `rgba(${rgba[1]},${rgba[2]},${rgba[3]},${alpha})`;
		const hex = color.replace('#', '');
		const r = parseInt(hex.slice(0, 2), 16);
		const g = parseInt(hex.slice(2, 4), 16);
		const b = parseInt(hex.slice(4, 6), 16);
		return `rgba(${r},${g},${b},${alpha})`;
	}

	function readTheme() {
		const app = document.querySelector('.app') ?? document.body;
		const s   = getComputedStyle(app);
		return {
			fg:     s.getPropertyValue('--fg').trim(),
			muted:  s.getPropertyValue('--muted').trim(),
			border: s.getPropertyValue('--border').trim(),
			bg:     s.getPropertyValue('--bg').trim(),
		};
	}

	function radarOptions(
		max: number,
		tickCallback: (v: string | number) => string,
		tooltipLabel: (ctx: { raw: unknown }) => string,
		theme: ReturnType<typeof readTheme>
	): Chart['options'] {
		const { fg, muted, border, bg } = theme;
		return {
			responsive:          true,
			maintainAspectRatio: true,
			animation: { duration: 1100, easing: 'easeInOutQuart' },
			scales: {
				r: {
					beginAtZero: true,
					max,
					grid:       { color: border },
					angleLines: { color: withAlpha(muted, 0.25) },
					ticks: {
						color:         muted,
						backdropColor: 'transparent',
						font:          { family: "'JetBrains Mono', monospace", size: 9 },
						callback:      tickCallback,
						maxTicksLimit: 5,
					},
					pointLabels: {
						color: fg,
						font:  { family: "'JetBrains Mono', monospace", size: 11 },
					},
				},
			},
			plugins: {
				legend: { display: false },
				tooltip: {
					backgroundColor: bg,
					borderColor:     border,
					borderWidth:     1,
					titleColor:      fg,
					bodyColor:       muted,
					padding:         10,
					titleFont: { family: "'JetBrains Mono', monospace", size: 11 },
					bodyFont:  { family: "'JetBrains Mono', monospace", size: 11 },
					callbacks: {
						title: (items) => items[0].label,
						label: tooltipLabel,
					},
				},
			},
		};
	}

	function dataset(theme: ReturnType<typeof readTheme>, data: number[]) {
		const { fg, bg } = theme;
		return {
			data,
			backgroundColor:          withAlpha(fg, 0.07),
			borderColor:              withAlpha(fg, 0.55),
			borderWidth:              1.5,
			pointBackgroundColor:     fg,
			pointBorderColor:         bg,
			pointBorderWidth:         1.5,
			pointRadius:              3.5,
			pointHoverRadius:         5,
			pointHoverBackgroundColor: fg,
			pointHoverBorderColor:    bg,
		};
	}

	function buildChart() {
		if (!canvasEl) return;
		chart?.destroy();
		const theme = readTheme();
		chart = new Chart(canvasEl, {
			type: 'radar',
			data: {
				labels:   languages.map((l) => l.name),
				datasets: [dataset(theme, languages.map((l) => l.pct))],
			},
			options: radarOptions(
				32,
				(v) => v + '%',
				(ctx) => '  ' + ctx.raw + '%',
				theme
			),
		});
	}

	function buildSkillsChart() {
		if (!canvasEl2) return;
		chart2?.destroy();
		const theme = readTheme();
		chart2 = new Chart(canvasEl2, {
			type: 'radar',
			data: {
				labels:   aspects.map((a) => a.name),
				datasets: [dataset(theme, aspects.map((a) => a.score))],
			},
			options: radarOptions(
				100,
				(v) => v + '',
				(ctx) => '  ' + ctx.raw + ' / 100',
				theme
			),
		});
	}

	function rebuildAll() {
		buildChart();
		buildSkillsChart();
	}

	onMount(() => {
		const sectionObs = new IntersectionObserver(
			async ([e]) => {
				if (e.isIntersecting) {
					visible = true;
					sectionObs.disconnect();
					await tick();
					buildChart();
					buildSkillsChart();
				}
			},
			{ threshold: 0.08 }
		);
		sectionObs.observe(sectionEl);

		const app = document.querySelector('.app');
		const themeObs = new MutationObserver(rebuildAll);
		if (app) themeObs.observe(app, { attributes: true, attributeFilter: ['class'] });

		return () => {
			sectionObs.disconnect();
			themeObs.disconnect();
			chart?.destroy();
			chart2?.destroy();
		};
	});
</script>

<section bind:this={sectionEl} id="work" class="analysis-section px-5 py-16 md:px-10 md:py-24">

	<span class="label-tag">// lang.radar</span>

	{#if visible}
		<div class="inner">

			<!-- ── Language radar ──────────────────────────────────── -->
			<div in:fly={{ y: 18, duration: 600, easing: cubicOut }}>
				<h2 class="section-title">project<span class="dot">.</span>analysis</h2>
				<p class="section-sub">42 repos · 23.3 MB analyzed · 7 languages</p>
			</div>

			<div class="body" in:fly={{ y: 18, duration: 650, delay: 120, easing: cubicOut }}>
				<div class="chart-wrap">
					<canvas bind:this={canvasEl} aria-label="Language radar chart"></canvas>
				</div>

				<div class="right-panel">
					<div class="bars">
						{#each languages as lang, i}
							<div
								class="bar-row"
								in:fly={{ x: 12, duration: 400, delay: 200 + i * 40, easing: cubicOut }}
							>
								<span class="bar-rank">{i + 1}</span>
								<span class="bar-name">{lang.name}</span>
								<div class="bar-track">
									<div
										class="bar-fill"
										style="width: {(lang.pct / languages[0].pct) * 100}%;
										       transition: width 1s {i * 40}ms cubic-bezier(0.22,1,0.36,1);"
									></div>
								</div>
								<span class="bar-pct">{lang.pct}%</span>
							</div>
						{/each}
					</div>

					<div class="stats-grid" in:fly={{ y: 12, duration: 500, delay: 650, easing: cubicOut }}>
						{#each stats as [n, l]}
							<div class="stat-cell">
								<span class="stat-n">{n}</span>
								<span class="stat-l">{l}</span>
							</div>
						{/each}
					</div>
				</div>
			</div>

			<!-- ── Engineering aspects radar ───────────────────────── -->
			<div
				class="divider"
				in:fly={{ y: 18, duration: 600, delay: 300, easing: cubicOut }}
			></div>

			<div in:fly={{ y: 18, duration: 600, delay: 350, easing: cubicOut }}>
				<h2 class="section-title">engineering<span class="dot">.</span>profile</h2>
				<p class="section-sub">proficiency index across software engineering disciplines</p>
			</div>

			<div class="body" in:fly={{ y: 18, duration: 650, delay: 450, easing: cubicOut }}>
				<div class="chart-wrap">
					<canvas bind:this={canvasEl2} aria-label="Engineering aspects radar chart"></canvas>
				</div>

				<div class="right-panel">
					<div class="bars">
						{#each aspects as aspect, i}
							<div
								class="bar-row"
								in:fly={{ x: 12, duration: 400, delay: 500 + i * 40, easing: cubicOut }}
							>
								<span class="bar-rank">{i + 1}</span>
								<span class="bar-name bar-name--wide">{aspect.name}</span>
								<div class="bar-track">
									<div
										class="bar-fill"
										style="width: {aspect.score}%;
										       transition: width 1s {i * 40}ms cubic-bezier(0.22,1,0.36,1);"
									></div>
								</div>
								<span class="bar-pct">{aspect.score}</span>
							</div>
						{/each}
					</div>
				</div>
			</div>

		</div>
	{/if}
</section>

<style>
	.analysis-section {
		background: var(--bg);
		min-height: 100vh;
		display: flex;
		flex-direction: column;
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
		flex: 1;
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

	.dot {
		color: var(--muted);
		font-weight: 200;
	}

	.section-sub {
		font-family: var(--font-mono);
		font-size: 11px;
		letter-spacing: 0.06em;
		color: var(--muted);
		margin-top: 0.5rem;
	}

	.divider {
		height: 1px;
		background: var(--border);
		margin: 1rem 0;
	}

	.body {
		display: flex;
		gap: 2rem;
		align-items: center;
		flex-wrap: wrap;
	}

	@media (min-width: 768px) {
		.body { gap: 4rem; }
	}

	.chart-wrap {
		flex: 0 0 auto;
		width: min(480px, 100%);
	}

	.right-panel {
		flex: 1;
		min-width: min(220px, 100%);
		display: flex;
		flex-direction: column;
		gap: 2.5rem;
	}

	/* ── Bars ── */
	.bars {
		display: flex;
		flex-direction: column;
		gap: 0.6rem;
	}

	.bar-row {
		display: grid;
		grid-template-columns: 1.2rem 5.5rem 1fr 3rem;
		align-items: center;
		gap: 0.5rem;
	}

	@media (min-width: 480px) {
		.bar-row { grid-template-columns: 1.2rem 7rem 1fr 3rem; }
	}

	.bar-name--wide {
		grid-column: auto;
		min-width: 0;
	}

	.bar-row:has(.bar-name--wide) {
		grid-template-columns: 1.2rem 8rem 1fr 2.5rem;
	}

	@media (min-width: 480px) {
		.bar-row:has(.bar-name--wide) { grid-template-columns: 1.2rem 13rem 1fr 2.5rem; }
	}

	.bar-rank {
		font-family: var(--font-mono);
		font-size: 9px;
		color: var(--muted);
		opacity: 0.45;
		text-align: right;
	}

	.bar-name {
		font-family: var(--font-mono);
		font-size: 11px;
		color: var(--fg);
		white-space: nowrap;
		overflow: hidden;
		text-overflow: ellipsis;
	}

	.bar-track {
		height: 2px;
		background: var(--border);
		border-radius: 1px;
		overflow: hidden;
		position: relative;
	}

	.bar-fill {
		position: absolute;
		inset: 0 auto 0 0;
		background: var(--fg);
		opacity: 0.55;
		border-radius: 1px;
		width: 0;
	}

	.bar-pct {
		font-family: var(--font-mono);
		font-size: 10px;
		color: var(--muted);
		text-align: right;
		font-variant-numeric: tabular-nums;
	}

	/* ── Stats ── */
	.stats-grid {
		display: grid;
		grid-template-columns: 1fr 1fr;
		gap: 1.25rem;
	}

	@media (min-width: 640px) {
		.stats-grid { grid-template-columns: 1fr 1fr 1fr; }
	}

	.stat-cell {
		display: flex;
		flex-direction: column;
		gap: 0.25rem;
		padding-left: 0.875rem;
		border-left: 1px solid var(--border);
	}

	.stat-n {
		font-family: var(--font-mono);
		font-size: 1.35rem;
		font-weight: 700;
		color: var(--fg);
		line-height: 1;
	}

	.stat-l {
		font-family: var(--font-mono);
		font-size: 9px;
		letter-spacing: 0.12em;
		text-transform: uppercase;
		color: var(--muted);
	}
</style>
