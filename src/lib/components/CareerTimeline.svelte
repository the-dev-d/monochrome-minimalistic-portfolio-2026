<script lang="ts">
	import { fly, fade } from 'svelte/transition';
	import { cubicOut } from 'svelte/easing';

	// Each entry carries its own calendar year, stop-offset within that year,
	// and total span in stops. 12 stops = 1 full year.
	// TOTAL and the years tick array are derived from the data — nothing is hardcoded.

	type EduEntry = {
		id: string;
		label: string;
		abbr: string;
		sub: string;
		yearLabel: string; // display string, e.g. "2020–2023"
		grade: string;
		detail: string;
		year: number;      // starting calendar year
		offset: number;    // stops into that year (0–11)
		span: number;      // total stops this block covers
	};

	type WorkEntry = {
		id: string;
		title: string;
		company: string;
		duration: string;  // display string
		tech: string[];
		detail: string;
		status: 'active' | 'completed';
		year: number;      // starting calendar year
		offset: number;    // stops into that year (0–11)
		span: number;      // total stops this block covers
	};

	const edu: EduEntry[] = [
		{
			id: 'hs',
			label: 'High School',
			abbr: 'HS',
			sub: 'M.K.M H.S.S, Piravom',
			yearLabel: '2018',
			grade: '96%',
			detail:
				'Graduated with 96%, consistently ranking at the top of class and actively involved in tech-related competitions.',
			year: 2017, offset: 0, span: 14
		},
		{
			id: 'hsec',
			label: 'Higher Secondary',
			abbr: 'H.Sec',
			sub: 'M.K.M H.S.S, Piravom',
			yearLabel: '2018–2020',
			grade: '92%',
			detail:
				'Specialization in Computer Science with a score of 92%. Developed core logical and programming skills.',
			year: 2018, offset: 2, span: 26
		},
		{
			id: 'bca',
			label: 'BCA',
			abbr: 'BCA',
			sub: 'BPC College, Piravom',
			yearLabel: '2020–2023',
			grade: 'CGPA 9.13',
			detail:
				'Graduated with a CGPA of 9.13. Built strong foundations in software development, database systems, and algorithmic thinking.',
			year: 2020, offset: 4, span: 36
		},
		{
			id: 'mca',
			label: 'MCA',
			abbr: 'MCA',
			sub: 'Rajagiri College of Social Sciences',
			yearLabel: '2023–2025',
			grade: 'Grade A',
			detail:
				'Completed with an average grade of A. Gained deep expertise in full-stack development, DevOps, and applied AI solutions.',
			year: 2023, offset: 4, span: 24
		}
	];

	const work: WorkEntry[] = [
		{
			id: 'freelance',
			title: 'Frontend Developer',
			company: 'N/A',
			duration: '2021–Present',
			tech: ['HTML', 'CSS', 'JavaScript'],
			status: 'completed',
			year: 2019, offset: 7, span: 37,
			detail: 'Worked as a freelance developer, specializing in frontend development using basic HTML, CSS, and JavaScript.'
		},
		{
			id: 'tensaw',
			title: 'Backend Intern',
			company: 'Tensaw Technologies',
			duration: '6 Months',
			tech: ['Spring Boot', 'Linux'],
			detail:
				'Focused on designing and optimizing backend services, implementing RESTful APIs and working in a Linux-based development setup.',
			status: 'completed',
			year: 2022, offset: 8, span: 6
		},
		{
			id: 'globis',
			title: 'Full-Stack Intern',
			company: 'Globis',
			duration: '7 Months',
			tech: ['Express.js', 'Angular', 'Linux'],
			detail:
				'Developed end-to-end web features including APIs, admin dashboards, and responsive UI. Implemented backend routes and auth on Linux.',
			status: 'completed',
			year: 2023, offset: 2, span: 8
		},
		{
			id: 'gieom_i',
			title: 'Frontend Intern',
			company: 'Gieom Labs',
			duration: '16 Months',
			tech: ['Vue.js', 'Docker'],
			detail:
				'Built modular UI components, maintained scalable frontend architecture, and contributed to containerized deployments using Docker.',
			status: 'completed',
			year: 2023, offset: 11, span: 16
		},
		{
			id: 'gieom_f',
			title: 'Jr. Software Engineer',
			company: 'Gieom Labs',
			duration: 'Apr 2025 – Present',
			tech: ['Python', 'Angular', 'Vue.js', 'GenAI'],
			detail:
				'Working on frontend features and AI-driven integrations across web platforms. Developed UI components and GenAI tools for enterprise-grade dashboards.',
			status: 'active',
			year: 2025, offset: 3, span: 14
		}
	];

	// ── Derive all layout constants from the data ──────────────────────────────

	const allEntries = [...edu, ...work];

	const minYear = Math.min(...allEntries.map((e) => e.year));

	// Convert a year+offset pair to an absolute stop count
	function absFrom(e: { year: number; offset: number }) {
		return (e.year - minYear) * 12 + e.offset;
	}

	const TOTAL = Math.max(...allEntries.map((e) => absFrom(e) + e.span));

	function pct(m: number) {
		return `${((m / TOTAL) * 100).toFixed(3)}%`;
	}
	function wid(from: number, to: number) {
		return `${(((to - from) / TOTAL) * 100).toFixed(3)}%`;
	}
	function yearPct(y: number) {
		return pct((y - minYear) * 12);
	}

	const maxYear = minYear + Math.floor(TOTAL / 12);
	const years = Array.from({ length: maxYear - minYear + 1 }, (_, i) => minYear + i);

	// ── Overlaps ───────────────────────────────────────────────────────────────

	type Overlap = { from: number; to: number };
	const overlaps: Overlap[] = edu.flatMap((e) =>
		work.flatMap((w) => {
			const ef = absFrom(e), et = ef + e.span;
			const wf = absFrom(w), wt = wf + w.span;
			const f = Math.max(ef, wf);
			const t = Math.min(et, wt);
			return t > f ? [{ from: f, to: t }] : [];
		})
	);

	// ── Interaction ────────────────────────────────────────────────────────────

	let activeId = $state<string | null>(null);

	const activeEdu = $derived(activeId ? edu.find((x) => x.id === activeId) : undefined);
	const activeWork = $derived(activeId ? work.find((x) => x.id === activeId) : undefined);

	function toggle(id: string) {
		activeId = activeId === id ? null : id;
	}
</script>

<section id="timeline" class="tl-section px-10 py-24">
	<!-- Header -->
	<div class="section-header mb-16">
		<span class="label-tag">// git log --graph --branches=edu,career</span>
		<h2 class="section-title">Career & Education</h2>
		<p class="section-sub">Two tracks. Concurrent growth. One trajectory.</p>
	</div>

	<!-- Legend -->
	<div class="tl-legend mb-10">
		<span class="lg-item">
			<span class="lg-pip lg-edu"></span>
			<span class="lg-text">Education</span>
		</span>
		<span class="lg-op">+</span>
		<span class="lg-item">
			<span class="lg-pip lg-work"></span>
			<span class="lg-text">Career</span>
		</span>
		<span class="lg-op">=</span>
		<span class="lg-item">
			<span class="lg-pip lg-overlap"></span>
			<span class="lg-text">Concurrent</span>
		</span>
	</div>

	<!-- Scrollable timeline canvas -->
	<div class="tl-scroll">
		<div class="tl-canvas">

			<!-- Year grid lines (full-height, behind everything) -->
			{#each years as y}
				<div class="yr-grid" style="left: {yearPct(y)};"></div>
			{/each}

			<!-- Overlap highlight columns -->
			{#each overlaps as o}
				<div class="ov-col" style="left: {pct(o.from)}; width: {wid(o.from, o.to)};"></div>
			{/each}

			<!-- Year labels row -->
			<div class="tl-yr-row" aria-hidden="true">
				{#each years as y}
					<span class="tl-yr" style="left: {yearPct(y)};">{y}</span>
				{/each}
			</div>

			<!-- EDU track -->
			<div class="tl-track tl-track-edu" aria-label="Education timeline">
				<span class="tk-label tk-edu">EDU</span>
				{#each edu as e (e.id)}
					{@const ef = absFrom(e)}
					<button
						class="tl-bar tl-edu"
						class:is-active={activeId === e.id}
						style="left: {pct(ef)}; width: {wid(ef, ef + e.span)};"
						onclick={() => toggle(e.id)}
						title="{e.label} — {e.yearLabel}"
					>
						<span class="bar-name">{e.abbr}</span>
						<span class="bar-year">{e.yearLabel}</span>
					</button>
				{/each}
			</div>

			<!-- Central axis -->
			<div class="tl-axis" aria-hidden="true">
				<div class="ax-line"></div>
				{#each years as y}
					<div class="ax-tick" style="left: {yearPct(y)};"></div>
				{/each}
				<div class="ax-now" style="left: 100%;">
					<span class="now-tag">NOW</span>
					<span class="now-dot"></span>
				</div>
			</div>

			<!-- CAREER track -->
			<div class="tl-track tl-track-work" aria-label="Career timeline">
				<span class="tk-label tk-work">WORK</span>
				{#each work as w (w.id)}
					{@const wf = absFrom(w)}
					<button
						class="tl-bar tl-work"
						class:is-active={activeId === w.id}
						class:is-current={w.status === 'active'}
						style="left: {pct(wf)}; width: {wid(wf, wf + w.span)};"
						onclick={() => toggle(w.id)}
						title="{w.title} — {w.company}"
					>
						<span class="bar-name">{w.title}</span>
						<span class="bar-year">{w.company}</span>
						{#if w.status === 'active'}
							<span class="cur-pulse" aria-label="currently active"></span>
						{/if}
					</button>
				{/each}
			</div>

		</div>
	</div>

	<!-- Detail panel -->
	{#if activeEdu}
		{@const e = activeEdu}
		<div
			class="detail-panel"
			in:fly={{ y: 10, duration: 220, easing: cubicOut }}
			out:fade={{ duration: 120 }}
		>
			<div class="dp-head">
				<span class="dp-track dp-edu">EDU</span>
				<span class="dp-title">{e.label}</span>
				<span class="dp-grade">{e.grade}</span>
				<button class="dp-close" onclick={() => (activeId = null)} aria-label="close">×</button>
			</div>
			<div class="dp-sub">{e.sub} &nbsp;·&nbsp; {e.yearLabel}</div>
			<p class="dp-body">{e.detail}</p>
		</div>
	{:else if activeWork}
		{@const w = activeWork}
		<div
			class="detail-panel"
			in:fly={{ y: 10, duration: 220, easing: cubicOut }}
			out:fade={{ duration: 120 }}
		>
			<div class="dp-head">
				<span class="dp-track dp-work">WORK</span>
				<span class="dp-title">{w.title}</span>
				{#if w.status === 'active'}<span class="dp-active">● ACTIVE</span>{/if}
				<button class="dp-close" onclick={() => (activeId = null)} aria-label="close">×</button>
			</div>
			<div class="dp-sub">{w.company} &nbsp;·&nbsp; {w.duration}</div>
			<p class="dp-body">{w.detail}</p>
			<div class="dp-tags">
				{#each w.tech as t}
					<span class="dp-tag">[{t}]</span>
				{/each}
			</div>
		</div>
	{/if}

	<!-- Click hint -->
	{#if !activeId}
		<p class="tl-hint" in:fade={{ duration: 300, delay: 600 }}>
			<span class="hint-caret">▸</span> click any bar to inspect
		</p>
	{/if}
</section>

<style>
	/* ── Section shell ── */
	.tl-section {
		background: var(--bg);
		border-top: 1px solid var(--border);
	}

	.label-tag {
		display: block;
		font-family: var(--font-mono);
		font-size: 10px;
		letter-spacing: 0.18em;
		color: var(--muted);
		margin-bottom: 0.5rem;
	}

	.section-title {
		font-family: var(--font-mono);
		font-size: clamp(2rem, 4vw, 3rem);
		font-weight: 800;
		letter-spacing: -0.02em;
		color: var(--fg);
		line-height: 1;
		margin: 0 0 0.5rem;
	}

	.section-sub {
		font-family: var(--font-mono);
		font-size: 12px;
		color: var(--muted);
		margin: 0;
	}

	/* ── Legend ── */
	.tl-legend {
		display: flex;
		align-items: center;
		gap: 0.75rem;
		flex-wrap: wrap;
	}

	.lg-item {
		display: flex;
		align-items: center;
		gap: 0.4rem;
	}

	.lg-pip {
		width: 20px;
		height: 6px;
		border-radius: 1px;
	}

	.lg-edu {
		background: color-mix(in srgb, var(--fg) 55%, transparent);
		border: 1px solid color-mix(in srgb, var(--fg) 80%, transparent);
	}

	.lg-work {
		background: color-mix(in srgb, var(--fg) 18%, transparent);
		border: 1px solid color-mix(in srgb, var(--fg) 50%, transparent);
	}

	.lg-overlap {
		background: color-mix(in srgb, var(--fg) 10%, transparent);
		border: 1px dashed color-mix(in srgb, var(--fg) 35%, transparent);
	}

	.lg-text {
		font-family: var(--font-mono);
		font-size: 10px;
		letter-spacing: 0.08em;
		color: var(--muted);
	}

	.lg-op {
		font-family: var(--font-mono);
		font-size: 11px;
		color: var(--muted);
		opacity: 0.4;
	}

	/* ── Scrollable wrapper ── */
	.tl-scroll {
		overflow-x: auto;
		overflow-y: visible;
		-webkit-overflow-scrolling: touch;
		scrollbar-width: thin;
		scrollbar-color: var(--border) transparent;
		padding-bottom: 4px;
	}

	.tl-scroll::-webkit-scrollbar {
		height: 3px;
	}

	.tl-scroll::-webkit-scrollbar-track {
		background: transparent;
	}

	.tl-scroll::-webkit-scrollbar-thumb {
		background: var(--border);
		border-radius: 2px;
	}

	/* ── Canvas: single relative container ── */
	.tl-canvas {
		position: relative;
		min-width: 860px;
		height: 212px; /* yr-row(28) + gap(8) + edu-track(56) + axis(32) + work-track(56) + gap(32) */
		padding-left: 52px; /* room for track labels */
	}

	/* ── Year grid lines ── */
	.yr-grid {
		position: absolute;
		top: 0;
		bottom: 0;
		width: 1px;
		background: var(--border);
		opacity: 0.5;
		pointer-events: none;
		transform: translateX(-50%);
	}

	/* ── Overlap highlight columns ── */
	.ov-col {
		position: absolute;
		top: 28px; /* start at edu track */
		height: 144px; /* edu(56) + axis(32) + work(56) */
		background: color-mix(in srgb, var(--fg) 5%, transparent);
		border-left: 1px dashed color-mix(in srgb, var(--fg) 20%, transparent);
		border-right: 1px dashed color-mix(in srgb, var(--fg) 20%, transparent);
		pointer-events: none;
		z-index: 0;
	}

	/* ── Year label row ── */
	.tl-yr-row {
		position: absolute;
		top: 0;
		left: 52px;
		right: 0;
		height: 28px;
	}

	.tl-yr {
		position: absolute;
		transform: translateX(-50%);
		font-family: var(--font-mono);
		font-size: 9px;
		letter-spacing: 0.08em;
		color: var(--muted);
		opacity: 0.5;
		white-space: nowrap;
		line-height: 28px;
	}

	/* ── Shared track styles ── */
	.tl-track {
		position: absolute;
		left: 52px;
		right: 0;
		height: 56px;
	}

	.tl-track-edu {
		top: 36px;
	}

	.tl-track-work {
		top: 124px;
	}

	/* track label (EDU / WORK) */
	.tk-label {
		position: absolute;
		left: -50px;
		top: 50%;
		transform: translateY(-50%);
		font-family: var(--font-mono);
		font-size: 8px;
		font-weight: 700;
		letter-spacing: 0.14em;
		width: 40px;
		text-align: right;
	}

	.tk-edu {
		color: color-mix(in srgb, var(--fg) 70%, transparent);
	}

	.tk-work {
		color: color-mix(in srgb, var(--fg) 40%, transparent);
	}

	/* ── Bars ── */
	.tl-bar {
		position: absolute;
		top: 6px;
		height: 44px;
		min-width: 44px;
		border: 1px solid transparent;
		cursor: pointer;
		transition:
			border-color 0.15s ease,
			background 0.15s ease,
			opacity 0.15s ease;
		display: flex;
		flex-direction: column;
		justify-content: center;
		padding: 0 8px;
		overflow: hidden;
		border-radius: 2px;
		z-index: 1;
		text-align: left;
	}

	.tl-bar:focus-visible {
		outline: 1px solid var(--fg);
		outline-offset: 2px;
	}

	.tl-edu {
		background: color-mix(in srgb, var(--fg) 12%, transparent);
		border-color: color-mix(in srgb, var(--fg) 25%, transparent);
		border-left: 2px solid color-mix(in srgb, var(--fg) 60%, transparent);
	}

	.tl-edu:hover,
	.tl-edu.is-active {
		background: color-mix(in srgb, var(--fg) 20%, transparent);
		border-color: var(--fg);
		border-left-color: var(--fg);
	}

	.tl-work {
		background: color-mix(in srgb, var(--fg) 5%, transparent);
		border-color: color-mix(in srgb, var(--fg) 15%, transparent);
		border-left: 2px solid color-mix(in srgb, var(--fg) 35%, transparent);
	}

	.tl-work:hover,
	.tl-work.is-active {
		background: color-mix(in srgb, var(--fg) 12%, transparent);
		border-color: var(--fg);
		border-left-color: var(--fg);
	}

	.tl-work.is-current {
		border-left-color: var(--fg);
	}

	/* bar text */
	.bar-name {
		font-family: var(--font-mono);
		font-size: 10px;
		font-weight: 700;
		color: var(--fg);
		letter-spacing: 0.04em;
		white-space: nowrap;
		overflow: hidden;
		text-overflow: ellipsis;
		line-height: 1.2;
	}

	.bar-year {
		font-family: var(--font-mono);
		font-size: 8.5px;
		color: var(--muted);
		letter-spacing: 0.04em;
		white-space: nowrap;
		overflow: hidden;
		text-overflow: ellipsis;
		line-height: 1.2;
		margin-top: 1px;
	}

	/* active-job pulse dot */
	.cur-pulse {
		position: absolute;
		top: 6px;
		right: 6px;
		width: 5px;
		height: 5px;
		border-radius: 50%;
		background: var(--fg);
		animation: pulse 2s ease-in-out infinite;
	}

	@keyframes pulse {
		0%, 100% { opacity: 1; transform: scale(1); }
		50%       { opacity: 0.35; transform: scale(0.7); }
	}

	/* ── Central axis ── */
	.tl-axis {
		position: absolute;
		top: 96px;
		left: 52px;
		right: 0;
		height: 24px;
		z-index: 2;
	}

	.ax-line {
		position: absolute;
		top: 50%;
		left: 0;
		right: 0;
		height: 1px;
		background: color-mix(in srgb, var(--fg) 30%, transparent);
		transform: translateY(-50%);
	}

	.ax-tick {
		position: absolute;
		top: 50%;
		transform: translate(-50%, -50%);
		width: 1px;
		height: 8px;
		background: color-mix(in srgb, var(--fg) 45%, transparent);
	}

	/* NOW marker */
	.ax-now {
		position: absolute;
		top: 50%;
		transform: translate(-50%, -50%);
		display: flex;
		flex-direction: column;
		align-items: center;
		gap: 3px;
		z-index: 3;
	}

	.now-tag {
		font-family: var(--font-mono);
		font-size: 7px;
		font-weight: 700;
		letter-spacing: 0.14em;
		color: var(--fg);
		background: var(--bg);
		padding: 1px 3px;
		border: 1px solid var(--fg);
		line-height: 1;
		margin-top: -22px;
	}

	.now-dot {
		width: 7px;
		height: 7px;
		border-radius: 50%;
		background: var(--fg);
		box-shadow: 0 0 0 2px var(--bg), 0 0 0 3px var(--fg);
		animation: pulse 2s ease-in-out infinite;
	}

	/* ── Detail panel ── */
	.detail-panel {
		margin-top: 2rem;
		padding: 1.25rem 1.5rem;
		border: 1px solid var(--border);
		border-left: 2px solid var(--fg);
		background: color-mix(in srgb, var(--fg) 3%, transparent);
		position: relative;
	}

	.dp-head {
		display: flex;
		align-items: baseline;
		gap: 0.75rem;
		margin-bottom: 0.3rem;
		flex-wrap: wrap;
	}

	.dp-track {
		font-family: var(--font-mono);
		font-size: 8px;
		font-weight: 700;
		letter-spacing: 0.14em;
		padding: 1px 5px;
		border-radius: 1px;
	}

	.dp-edu {
		background: color-mix(in srgb, var(--fg) 20%, transparent);
		color: var(--fg);
		border: 1px solid color-mix(in srgb, var(--fg) 40%, transparent);
	}

	.dp-work {
		background: color-mix(in srgb, var(--fg) 8%, transparent);
		color: var(--fg);
		border: 1px solid color-mix(in srgb, var(--fg) 25%, transparent);
	}

	.dp-title {
		font-family: var(--font-mono);
		font-size: clamp(0.9rem, 1.5vw, 1.1rem);
		font-weight: 700;
		color: var(--fg);
		letter-spacing: -0.01em;
	}

	.dp-grade {
		font-family: var(--font-mono);
		font-size: 10px;
		color: var(--muted);
		letter-spacing: 0.06em;
	}

	.dp-active {
		font-family: var(--font-mono);
		font-size: 8px;
		letter-spacing: 0.14em;
		color: var(--fg);
		opacity: 0.7;
		animation: pulse 2s ease-in-out infinite;
	}

	.dp-close {
		margin-left: auto;
		background: none;
		border: none;
		cursor: pointer;
		font-size: 18px;
		color: var(--muted);
		line-height: 1;
		padding: 0 0 0 1rem;
		transition: color 0.15s ease;
	}

	.dp-close:hover {
		color: var(--fg);
	}

	.dp-sub {
		font-family: var(--font-mono);
		font-size: 10px;
		color: var(--muted);
		letter-spacing: 0.05em;
		margin-bottom: 0.75rem;
	}

	.dp-body {
		font-family: var(--font-mono);
		font-size: 12px;
		line-height: 1.85;
		color: var(--muted);
		margin: 0 0 0.75rem;
		max-width: 600px;
	}

	.dp-tags {
		display: flex;
		flex-wrap: wrap;
		gap: 0.4rem;
	}

	.dp-tag {
		font-family: var(--font-mono);
		font-size: 9.5px;
		color: var(--fg);
		opacity: 0.6;
		letter-spacing: 0.05em;
	}

	/* ── Hint text ── */
	.tl-hint {
		margin-top: 1.25rem;
		font-family: var(--font-mono);
		font-size: 10px;
		color: var(--muted);
		opacity: 0.4;
		letter-spacing: 0.08em;
	}

	.hint-caret {
		opacity: 0.6;
	}
</style>
