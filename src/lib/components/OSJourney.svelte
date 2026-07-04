<script lang="ts">
	import { fade } from 'svelte/transition';
	import { cubicOut } from 'svelte/easing';
	import { Tween } from 'svelte/motion';
	import type { SvelteComponent } from 'svelte';
	import {
		History,
		Monitor,
		Layers,
		Cpu,
		HardDrive,
		Terminal,
		Code2,
		ShieldCheck
	} from 'lucide-svelte';

	type Entry = {
		title: string;
		subtitle: string;
		badge?: string;
		// eslint-disable-next-line @typescript-eslint/no-explicit-any
		icon: new (...args: any[]) => SvelteComponent;
		narrative: string[];
		target: string[];
	};

	const odyssey: Entry[] = [
		{
			title: 'Windows Migration',
			subtitle: 'The Beginning',
			icon: History,
			narrative: [
				'Windows is a good OS which is a go-to for most users in a reasonably speced system, but for users who want max performance, full privacy or extreme customisability it is not.',
				"My first machine was my dad's old laptop. Running Windows on that device felt like the system was constantly taking its last breath. Booting took ages, and running more than one application felt like asking for a miracle.",
				"At some point, you stop asking 'How do I fix this?' and start asking 'Is there a better way?' That curiosity led to my first breakout into the world of Linux."
			],
			target: ['General Consumers', 'Gamers', 'Enterprise Users']
		},
		{
			title: 'Ubuntu',
			subtitle: 'The Gateway',
			icon: Monitor,
			narrative: [
				'The international hub of Linux. Ubuntu introduced me to two things that changed everything: long-term stability and the power of the terminal.',
				'At first, the terminal looks intimidating. But once you realize you can manage almost everything from a few commands, it becomes the most powerful tool on your system.',
				'This is where Linux stopped feeling like an experiment and started feeling like a daily driver.'
			],
			target: ['Linux Beginners', 'Devs', 'Open Source Enthusiasts']
		},
		{
			title: 'Kubuntu & Mint',
			subtitle: 'Discovering UI',
			icon: Layers,
			narrative: [
				'Kubuntu introduced KDE Plasma—the playground of Linux customization where every widget can be tuned.',
				'Linux Mint focused on simplicity and familiarity, providing a bridge for those transitioning from Windows.',
				'This stage revealed that Linux is not just functional—it can also be beautiful and highly personalized.'
			],
			target: ['Windows Switchers', 'UI Aficionados', 'Desktop Productives']
		},
		{
			title: 'Pop!_OS',
			subtitle: 'Power Users',
			icon: Cpu,
			narrative: [
				'Built by System76, Pop!_OS takes a practical approach: make Linux developer-friendly and GPU-ready out of the box.',
				'Handling NVIDIA drivers and CUDA environments seamlessly, it became my base for deep learning experiments.',
				'Instead of fighting drivers, I focused on the work itself.'
			],
			target: ['Developers', 'ML Enthusiasts', 'GPU Users']
		},
		{
			title: 'Manjaro & Fedora',
			subtitle: 'The Edge',
			icon: HardDrive,
			narrative: [
				'Manjaro delivered the power of Arch with the AUR—cutting edge software in an approachable package.',
				'Fedora, backed by Red Hat, represents the enterprise innovation pipeline. Technologies that later appear in enterprise systems start their journey in Fedora.',
				'Together, they represent the balance between bleeding-edge innovation and enterprise-grade stability.'
			],
			target: ['Advanced Users', 'Upstream Devs', 'IT Professionals']
		},
		{
			title: 'Security Distros',
			subtitle: 'Cybersecurity',
			icon: Terminal,
			narrative: [
				'Kali Linux and Parrot OS are not just OSes—they are full security toolkits for pentesting, forensics, and auditing.',
				'This stage represented a major shift in perspective.',
				'Instead of simply using systems, the goal became understanding how they are built, how they break, and how they can be secured.'
			],
			target: ['Ethical Hackers', 'Pentest Students', 'Security Researchers']
		},
		{
			title: 'NixOS',
			subtitle: 'System as Code',
			icon: Code2,
			narrative: [
				'NixOS flips the idea of manual configuration upside down. Instead of tweaking configs over time, you define the entire system configuration as code.',
				'Your entire environment becomes reproducible, version controlled, and instantly deployable on any machine. It is essentially Infrastructure as Code for personal development environments.',
				'I left it because although some things just plain work there, some things are a pain to get working—and as a developer I need things working. I see a future where NixOS solves these issues.'
			],
			target: ['DevOps Engineers', 'System Architects', 'Automation Fans']
		},
		{
			title: 'Kali Purple',
			subtitle: 'Current System',
			badge: 'LAPTOP',
			icon: ShieldCheck,
			narrative: [
				'Traditionally Kali is associated with offense, but Kali Purple represents a shift toward defensive security operations—threat monitoring, analytics, and incident response.',
				"It brings the simplicity of a Debian system which just works with most things when someone says 'works on Linux', plus security tooling built in.",
				'This represents my current hybrid mindset: combining development, infrastructure thinking, and security awareness into a single working environment.'
			],
			target: ['Security Analysts', 'Blue-Teamers', 'Cyber Defense']
		},
		{
			title: 'Bazzite',
			subtitle: 'Desktop System',
			badge: 'DESKTOP',
			icon: Monitor,
			narrative: [
				'Bazzite is an immutable Linux distribution optimized for desktop use and gaming.',
				'It provides a rock-solid, reliable experience out of the box without sacrificing performance.',
				'It serves as my primary desktop pick.'
			],
			target: ['Desktop Users', 'Gamers', 'Linux Enthusiasts']
		}
	];

	let activeIdx = $state(7); // start on Kali Purple (current)
	let visible = $state(true);
	const screenOpacity = new Tween(1, { duration: 120, easing: cubicOut });

	async function select(idx: number) {
		if (idx === activeIdx) return;
		await screenOpacity.set(0);
		activeIdx = idx;
		visible = false;
		await new Promise<void>((r) => setTimeout(r, 30));
		visible = true;
		screenOpacity.set(1);
	}

	const active = $derived(odyssey[activeIdx]);
</script>

<section id="os-journey" class="os-section px-3 lg:px-10 py-24">
	<div class="section-header mb-16">
		<span class="label-tag">// odyssey</span>
		<h2 class="section-title">OS Journey</h2>
		<p class="section-sub">Every distro left something behind.</p>
	</div>

	<div class="layout">
		<!-- ── Left: CRT terminal ── -->
		<div class="crt-wrap">
			<div class="crt-bezel">
				<!-- top bar -->
				<div class="crt-topbar">
					<div class="crt-dots">
						<span></span><span></span><span></span>
					</div>
					<span class="crt-label">TERM — /usr/share/odyssey</span>
					<span class="crt-step">{String(activeIdx + 1).padStart(2, '0')}/{odyssey.length}</span>
				</div>

				<div class="crt-screen" style="opacity: {screenOpacity.current};">
					<!-- scan lines overlay -->
					<div class="scanlines" aria-hidden="true"></div>

					{#if visible}
						<div class="crt-content" in:fade={{ duration: 180, easing: cubicOut }}>
							<!-- prompt header -->
							<div class="crt-prompt">
								<span class="crt-ps1">root@odyssey:~$</span>
								<span class="crt-cmd">cat {active.title.toLowerCase().replace(/[^a-z0-9]/g, '-')}.log</span>
							</div>

							<!-- title block -->
							<div class="crt-title-block">
								<span class="crt-index">[{String(activeIdx + 1).padStart(2, '0')}]</span>
								<span class="crt-entry-title">{active.title}</span>
								{#if active.badge}
									<span class="crt-badge">{active.badge}</span>
								{/if}
							</div>
							<div class="crt-subtitle">// {active.subtitle}</div>

							<div class="crt-divider">{'─'.repeat(48)}</div>

							<!-- narrative -->
							{#each active.narrative as para, i}
								<p class="crt-para">
									<span class="crt-lineno">{String(i + 1).padStart(2, '0')} &nbsp;</span>{para}
								</p>
							{/each}

							<div class="crt-divider">{'─'.repeat(48)}</div>

							<!-- targets -->
							<div class="crt-target-row">
								<span class="crt-target-label">TARGET:</span>
								{#each active.target as t}
									<span class="crt-tag">[{t}]</span>
								{/each}
							</div>

							<div class="crt-cursor-line">
								<span class="crt-ps1">root@odyssey:~$</span>
								<span class="crt-block-cursor">█</span>
							</div>
						</div>
					{/if}
				</div>

				<!-- bottom bezel -->
				<div class="crt-bottom">
					<span class="crt-model">PHOSPHOR-VT220 &nbsp;•&nbsp; 80×24</span>
				</div>
			</div>
		</div>

		<!-- ── Right: OS selector list ── -->
		<div class="os-list">
			{#each odyssey as entry, i}
				<button
					class="os-item"
					class:active={i === activeIdx}
					onclick={() => select(i)}
				>
					<span class="os-num">{String(i + 1).padStart(2, '0')}</span>

					<span class="os-icon">
						<entry.icon size={14} strokeWidth={1.5} />
					</span>

					<span class="os-name">{entry.title}</span>

					{#if entry.badge}
						<span class="os-badge">{entry.badge}</span>
					{/if}

					<span class="os-sub">{entry.subtitle}</span>

					<span class="os-bar" aria-hidden="true"></span>
				</button>
			{/each}
		</div>
	</div>
</section>

<style>
	/* ── Section shell ── */
	.os-section {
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

	/* ── Two-column layout ── */
	.layout {
		display: grid;
		grid-template-columns: 1fr 320px;
		gap: 3rem;
		align-items: start;
	}

	@media (max-width: 900px) {
		.layout {
			grid-template-columns: 1fr;
		}
		.os-list {
			order: -1;
			display: grid;
			grid-template-columns: repeat(auto-fill, minmax(160px, 1fr));
		}
	}

	/* ── CRT bezel ── */
	.crt-wrap {
		position: sticky;
		top: 6rem;
	}

	.crt-bezel {
		background: #181818;
		border-radius: 6px;
		padding: 4px 4px 3px;
		box-shadow:
			0 0 0 1px #2a2a2a,
			0 24px 80px rgba(0, 0, 0, 0.7),
			inset 0 1px 0 rgba(255, 255, 255, 0.04);
	}

	@media (min-width: 640px) {
		.crt-bezel { padding: 14px 14px 10px; }
	}

	/* top chrome */
	.crt-topbar {
		display: flex;
		align-items: center;
		gap: 0.5rem;
		margin-bottom: 10px;
	}

	.crt-dots {
		display: flex;
		gap: 5px;
	}

	.crt-dots span {
		width: 8px;
		height: 8px;
		border-radius: 50%;
		background: #333;
	}

	.crt-label {
		flex: 1;
		font-family: var(--font-mono);
		font-size: 9px;
		letter-spacing: 0.1em;
		color: #444;
		text-align: center;
	}

	.crt-step {
		font-family: var(--font-mono);
		font-size: 9px;
		color: #444;
	}

	/* screen */
	.crt-screen {
		background: #020d02;
		padding: 1.5rem 1.75rem;
		min-height: 420px;
		position: relative;
		overflow: hidden;
		border-radius: 2px;
		box-shadow: inset 0 0 40px rgba(0, 255, 65, 0.04);
	}

	/* scan lines */
	.scanlines {
		position: absolute;
		inset: 0;
		background: repeating-linear-gradient(
			0deg,
			transparent,
			transparent 3px,
			rgba(0, 0, 0, 0.18) 3px,
			rgba(0, 0, 0, 0.18) 4px
		);
		pointer-events: none;
		z-index: 2;
	}

	.crt-content {
		position: relative;
		z-index: 1;
		width: 100%;
		min-width: 0;
		overflow: hidden;
	}

	/* phosphor green palette */
	.crt-ps1 {
		color: #1aff5e;
		font-size: 11px;
		opacity: 0.7;
		margin-right: 0.5rem;
	}

	.crt-cmd {
		color: #6aff9e;
		font-size: 11px;
	}

	.crt-prompt {
		margin-bottom: 1.25rem;
		font-family: var(--font-mono);
		overflow: hidden;
		text-overflow: ellipsis;
		white-space: nowrap;
	}

	.crt-title-block {
		display: flex;
		align-items: baseline;
		gap: 0.6rem;
		margin-bottom: 0.2rem;
	}

	.crt-index {
		font-family: var(--font-mono);
		font-size: 11px;
		color: #1aff5e;
		opacity: 0.5;
	}

	.crt-entry-title {
		font-family: var(--font-mono);
		font-size: clamp(1.1rem, 2vw, 1.4rem);
		font-weight: 700;
		color: #39ff84;
		letter-spacing: 0.03em;
		text-shadow: 0 0 18px rgba(57, 255, 132, 0.5);
	}

	.crt-badge {
		font-family: var(--font-mono);
		font-size: 8px;
		font-weight: 600;
		letter-spacing: 0.15em;
		color: #020d02;
		background: #39ff84;
		padding: 1px 6px;
		border-radius: 1px;
	}

	.crt-subtitle {
		font-family: var(--font-mono);
		font-size: 11px;
		color: #1aff5e;
		opacity: 0.5;
		margin-bottom: 0.75rem;
		letter-spacing: 0.05em;
	}

	.crt-divider {
		font-family: var(--font-mono);
		font-size: 10px;
		color: #1aff5e;
		opacity: 0.2;
		margin: 0.75rem 0;
		overflow: hidden;
		white-space: nowrap;
		max-width: 100%;
	}

	.crt-para {
		font-family: var(--font-mono);
		font-size: 11.5px;
		line-height: 1.85;
		color: #a8ffcc;
		margin: 0 0 0.65rem;
	}

	.crt-lineno {
		color: #1aff5e;
		opacity: 0.35;
		user-select: none;
	}

	.crt-target-row {
		display: flex;
		flex-wrap: wrap;
		gap: 0.4rem;
		align-items: center;
		margin-bottom: 1rem;
	}

	.crt-target-label {
		font-family: var(--font-mono);
		font-size: 10px;
		color: #1aff5e;
		opacity: 0.5;
		letter-spacing: 0.1em;
		margin-right: 0.25rem;
	}

	.crt-tag {
		font-family: var(--font-mono);
		font-size: 9.5px;
		color: #39ff84;
		opacity: 0.75;
		letter-spacing: 0.05em;
	}

	.crt-cursor-line {
		font-family: var(--font-mono);
		display: flex;
		align-items: center;
		gap: 0.25rem;
		margin-top: 0.5rem;
	}

	.crt-block-cursor {
		color: #39ff84;
		animation: crt-blink 1.1s step-end infinite;
		font-size: 13px;
	}

	@keyframes crt-blink {
		0%, 100% { opacity: 1; }
		50%       { opacity: 0; }
	}

	/* bottom chrome */
	.crt-bottom {
		margin-top: 8px;
		text-align: center;
	}

	.crt-model {
		font-family: var(--font-mono);
		font-size: 8px;
		letter-spacing: 0.12em;
		color: #333;
	}

	/* ── OS selector list ── */
	.os-list {
		display: flex;
		flex-direction: column;
		gap: 2px;
	}

	.os-item {
		display: grid;
		grid-template-columns: 24px 18px 1fr auto;
		grid-template-rows: auto auto;
		column-gap: 0.5rem;
		row-gap: 0;
		align-items: center;
		padding: 0.6rem 0.75rem;
		background: none;
		border: 1px solid transparent;
		text-align: left;
		cursor: pointer;
		transition: border-color 0.15s ease, background 0.15s ease;
		position: relative;
		border-radius: 2px;
	}

	.os-item:hover {
		background: color-mix(in srgb, var(--fg) 4%, transparent);
		border-color: var(--border);
	}

	.os-item.active {
		background: color-mix(in srgb, var(--fg) 6%, transparent);
		border-color: var(--fg);
	}

	.os-num {
		font-family: var(--font-mono);
		font-size: 9px;
		color: var(--muted);
		opacity: 0.5;
		grid-column: 1;
		grid-row: 1;
		line-height: 1;
	}

	.os-icon {
		grid-column: 2;
		grid-row: 1;
		color: var(--muted);
		display: flex;
		align-items: center;
		transition: color 0.15s ease;
		line-height: 1;
	}

	.os-item.active .os-icon,
	.os-item:hover .os-icon {
		color: var(--fg);
	}

	.os-name {
		grid-column: 3;
		grid-row: 1;
		font-family: var(--font-mono);
		font-size: 11px;
		font-weight: 600;
		color: var(--muted);
		letter-spacing: 0.02em;
		transition: color 0.15s ease;
		line-height: 1;
		white-space: nowrap;
		overflow: hidden;
		text-overflow: ellipsis;
	}

	.os-item.active .os-name,
	.os-item:hover .os-name {
		color: var(--fg);
	}

	.os-badge {
		grid-column: 4;
		grid-row: 1;
		font-family: var(--font-mono);
		font-size: 7px;
		font-weight: 700;
		letter-spacing: 0.12em;
		color: var(--bg);
		background: var(--fg);
		padding: 1px 4px;
		border-radius: 1px;
		opacity: 0.7;
		line-height: 1.4;
	}

	.os-sub {
		grid-column: 3 / 5;
		grid-row: 2;
		font-family: var(--font-mono);
		font-size: 9px;
		color: var(--muted);
		opacity: 0.45;
		margin-top: 1px;
		letter-spacing: 0.04em;
	}

	.os-bar {
		position: absolute;
		left: 0;
		top: 50%;
		transform: translateY(-50%);
		width: 2px;
		height: 0;
		background: var(--fg);
		border-radius: 1px;
		transition: height 0.2s cubicOut;
	}

	.os-item.active .os-bar {
		height: 60%;
	}
</style>
