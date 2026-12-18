<script lang="ts">
	import { onMount } from 'svelte';
	import { browser } from '$app/environment';

	let links = [
		{
			href: 'https://party-rsvp.aledwassell.dev/',
			text: 'birthday invites RSVP',
			description: "an RSVP page for my daughter's birthday party",
			icons: ['icon-[logos--solidjs-icon]', 'icon-[logos--firebase-icon]']
		},
		{
			href: 'https://whobuilt.org/',
			text: 'whobuilt.org',
			description: 'a housing developer comparison site',
			icons: ['icon-[logos--svelte-icon]']
		},
		{
			href: 'https://www.invitr.party/',
			text: 'invitr.party',
			description: 'digital party invites — no apps, no printing, just RSVPs',
			icons: [
				'icon-[logos--nextjs-icon]',
				'icon-[logos--supabase-icon]',
				'icon-[logos--vercel-icon]'
			]
		},
		{
			href: 'https://midonna.aledwassell.dev/',
			text: 'midonna',
			description: "MIDI app I've been working on",
			icons: ['icon-[logos--svelte-icon]']
		}
	];

	let isDark = $state(false);

	onMount(() => {
		if (!browser) return;

		const storedTheme = localStorage.getItem('theme');
		switch (storedTheme) {
			case 'dark':
				isDark = true;
				document.documentElement.classList.add('dark');
				break;
			case 'light':
				isDark = false;
				document.documentElement.classList.remove('dark');
				break;
			default:
				isDark = window.matchMedia('(prefers-color-scheme: dark)').matches;
				document.documentElement.classList.toggle('dark', isDark);
		}
	});

	function toggleDarkMode() {
		isDark = !isDark;

		if (browser) {
			document.documentElement.classList.toggle('dark', isDark);
			const theme = isDark ? 'dark' : 'light';
			localStorage.setItem('theme', theme);
		}
	}
</script>

<div
	class="flex min-h-dvh flex-col items-center justify-center bg-background px-5 py-4 font-bold text-text lg:px-0 dark:bg-background-dark dark:font-normal dark:text-text-dark"
>
	<div class="flex w-full flex-col space-y-3 lg:w-3xl lg:space-y-12">
		<h1 class="flex flex-wrap text-3xl break-all md:text-4xl lg:text-6xl">
			i'm<span class="text-pink-500">_</span>aled<span class="text-pink-500">_</span>wassell<span
				class="text-pink-500">/</span
			>
		</h1>
		<p class="text-base lg:text-xl">i'm a developer who loves to build things with code! 🚀</p>
		<ul class="w-full">
			{#each links as link, index (link.href)}
				{@const isLast = index === links.length - 1}
				<li
					class="flex w-full justify-end border-dashed border-text text-lg lg:text-2xl dark:border-text-dark {isLast
						? 'border-b-0'
						: 'border-b-2'}"
				>
					<a
						href={link.href}
						rel="external noopener noreferrer"
						target="_blank"
						class="flex w-full items-center justify-between gap-2 py-2.5 text-text transition-colors duration-300 hover:bg-emerald-500 hover:text-text-dark lg:py-5 dark:text-text-dark"
					>
						<div class="flex flex-col gap-1 lg:gap-2">
							{link.text}
							<p class="text-sm opacity-75">{link.description}</p>
						</div>
						<div class="flex flex-col items-center md:flex-row md:gap-2">
							{#each link.icons as icon, index (icon)}
								{@const icons = link.icons}
								{@const isLast = index === icons.length - 1}
								<span class="{icon} size-6 lg:size-12"></span>
								{#if !isLast}
									<span class="font-bold text-pink-500">+</span>
								{/if}
							{/each}
						</div>
					</a>
				</li>
			{/each}
		</ul>

		<section class="flex flex-wrap items-center justify-between">
			<button onclick={toggleDarkMode} class="cursor-pointer" aria-label="Toggle dark mode">
				{#if isDark}
					<span class="icon-[solar--sun-bold-duotone] size-6"></span>
				{:else}
					<span class="icon-[solar--moon-stars-bold] size-6"></span>
				{/if}
			</button>

			<ul class="flex flex-row text-xl">
				<li>
					<a
						href="https://www.linkedin.com/in/aled-wassell-688bba1a/"
						class="py-2 text-blue-500 transition-colors duration-300 hover:bg-blue-500 hover:text-text-dark"
						target="_blank"
					>
						[linkedin]
					</a>
				</li>
				<li>
					<a
						href="https://github.com/aledwassell"
						class="py-2 text-green-500 transition-colors duration-300 hover:bg-green-500 hover:text-text-dark"
						target="_blank"
					>
						[github]
					</a>
				</li>
				<li>
					<a
						href="https://blog.aledwassell.dev"
						class="py-2 text-pink-500 transition-colors duration-300 hover:bg-pink-500 hover:text-text-dark"
						target="_blank"
					>
						[blog]
					</a>
				</li>
			</ul>
		</section>
	</div>
</div>
