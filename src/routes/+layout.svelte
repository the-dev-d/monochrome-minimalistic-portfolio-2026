<script lang="ts">
	import '../app.css';
	import favicon from '$lib/assets/favicon.svg';

	let { children } = $props();

	type Theme = 'light' | 'dark' | 'flashlight';
	let theme = $state<Theme>('light');
	let mx = $state(-600);
	let my = $state(-600);

	function onmousemove(e: MouseEvent) {
		mx = e.clientX;
		my = e.clientY;
	}

	function ontouchmove(e: TouchEvent) {
		const t = e.touches[0];
		mx = t.clientX;
		my = t.clientY;
	}
</script>

<svelte:head>
	<link rel="icon" href={favicon} />
	<title>Dhaivath Lal | THE-DEV-D</title>
</svelte:head>

<svelte:document {onmousemove} {ontouchmove} />

<div class="app {theme}" style="background: var(--bg); color: var(--fg); min-height: 100vh; position: relative; font-family: var(--font-mono);">

	{#if theme === 'flashlight'}
		<div class="fl-overlay" style="--mx: {mx}px; --my: {my}px;"></div>
		<div class="cursor-dot" style="left: {mx}px; top: {my}px;"></div>
	{/if}

	<!-- Nav -->
	<nav class="fixed top-0 left-0 right-0 z-[150] flex items-center justify-between px-5 py-4 md:px-10 md:py-6">
		<span class="text-[11px] font-semibold tracking-widest" style="color: var(--fg);">
			dev<span style="opacity: 0.3;">.</span>
		</span>

		<div class="flex items-center gap-1.5">
			{#each (['light', 'dark', 'flashlight'] as Theme[]) as t}
				<button
					onclick={() => (theme = t)}
					class="font-mono text-[10px] tracking-wider px-2.5 py-1.5 border rounded-[1px] transition-all duration-150"
					style="
						font-family: var(--font-mono);
						background: {theme === t ? 'var(--fg)' : 'transparent'};
						color: {theme === t ? 'var(--bg)' : 'var(--muted)'};
						border-color: {theme === t ? 'var(--fg)' : 'var(--border)'};
					"
				>
					{t === 'flashlight' ? '//' : t}
				</button>
			{/each}
		</div>
	</nav>

	{@render children()}
</div>
