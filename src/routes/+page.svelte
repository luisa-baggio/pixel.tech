<script>
	import ShaderRunner from '$lib/engine/ShaderRunner.svelte';
	import Logo from '$lib/Logo.svelte';

	const pillars = [
		{
			id: 'tel',
			title: 'TELEMETRIA ALPHA',
			desc: 'Monitoramento direto via socket para capturar dados que outros trackers ignoram.'
		},
		{
			id: 'neu',
			title: 'IA EMERGENTE',
			desc: 'Modelos de rede neural leves e focados em prever tendências de meta em tempo real.'
		},
		{
			id: 'eco',
			title: 'FOCO NO JOGADOR',
			desc: 'Desenvolvido por quem joga, para quem quer subir de nível sem fricção.'
		}
	];

	const liveLogs = [
		{ id: 1, time: 'Agora', event: 'SISTEMA_INICIALIZADO', status: 'READY' },
		{ id: 2, time: 'Agora', event: 'CONEXÃO_ESTABELECIDA', status: 'OK' }
	];
</script>

<div class="pixel-grid fixed inset-0 -z-30"></div>

<div class="fixed top-0 left-1/2 -z-15 h-dvh w-[90dvw] -translate-x-1/2 opacity-40">
	<ShaderRunner />
</div>

<div
	class="pointer-events-none absolute top-0 left-0 z-20 h-64 w-full"
	style="background: linear-gradient(to bottom, hsl(240, 20%, 4%) 0%, transparent 100%)"
></div>

<main class="relative z-10 flex flex-col items-center">
	<section class="flex min-h-dvh w-full flex-col items-center justify-center px-4">
		<div
			class="relative border border-lime-500/20 bg-black/60 p-8 shadow-[0_0_50px_rgba(0,0,0,0.5)] backdrop-blur-xl md:p-16"
		>
			<Logo />
			<div class="space-y-6 text-center">
				<h2 class="text-xs font-black tracking-[0.3em] text-lime-500 uppercase">
					A Nova Era da Inteligência Competitiva
				</h2>
				<p class="mx-auto max-w-md leading-relaxed font-light text-gray-400">
					Estamos redefinindo o rastreamento de performance. Sem legado, sem lentidão. Apenas <span
						class="text-white italic underline decoration-lime-500/50">dados puros e imediatos</span
					>.
				</p>

				<div
					class="group mt-10 border border-white/10 bg-white/5 p-6 backdrop-blur-sm transition-colors hover:border-lime-500/40"
				>
					<p class="mb-2 text-[10px] tracking-widest text-gray-500 uppercase">
						Seja um Early Adopter
					</p>
					<a
						href="mailto:contato@pixeltech.com"
						class="font-mono text-xl font-bold text-lime-400 transition-colors hover:text-white md:text-2xl"
					>
						contato@pixeltech.com
					</a>
				</div>
			</div>
		</div>
	</section>

	<section id="sobre" class="grid w-[80dvw] grid-cols-1 gap-6 py-24 md:grid-cols-3">
		{#each pillars as pillar (pillar.id)}
			<div
				class="group border border-white/5 bg-black/40 p-6 transition-all duration-500 hover:border-lime-500/30"
			>
				<div class="mb-4 h-0.5 w-8 bg-lime-500 transition-all group-hover:w-full"></div>
				<h3 class="mb-2 font-mono text-lg font-bold text-white uppercase">{pillar.title}</h3>
				<p class="text-xs leading-relaxed text-gray-500">{pillar.desc}</p>
			</div>
		{/each}
	</section>

	<section
		class="mb-40 w-[80dvw] border border-white/5 bg-black/60 p-6 font-mono text-[10px] backdrop-blur-md"
	>
		<div class="mb-4 flex items-center gap-2">
			<div class="h-2 w-2 animate-pulse rounded-full bg-lime-500"></div>
			<span class="tracking-tighter text-lime-500 uppercase">Status: Deploying Alpha v0.1</span>
		</div>
		{#each liveLogs as log (log.id)}
			<div class="flex gap-4 py-1 text-gray-500">
				<span>[{log.time}]</span>
				<span class="flex-1 text-gray-400">{log.event}</span>
				<span class="text-lime-500">// {log.status}</span>
			</div>
		{/each}
	</section>

	<footer class="w-full border-t border-white/10 bg-black/90 py-12 backdrop-blur-xl">
		<div class="mx-auto grid w-[80dvw] grid-cols-2 gap-8 md:grid-cols-3">
			<div>
				<h4 class="mb-4 font-mono text-[10px] font-bold text-lime-500 uppercase">Navegação</h4>
				<ul class="space-y-2 text-xs text-gray-500">
					<li><a href="#sobre" class="transition hover:text-lime-400">Sobre o Projeto</a></li>
					<li>
						<a href="mailto:contato@pixeltech.com" class="transition hover:text-lime-400"
							>Contato Direto</a
						>
					</li>
				</ul>
			</div>
			<div>
				<h4 class="mb-4 font-mono text-[10px] font-bold text-lime-500 uppercase">Social</h4>
				<ul class="space-y-2 text-xs text-gray-500">
					<li>
						<a href="https://twitter.com" target="_blank" class="transition hover:text-white"
							>Twitter / X</a
						>
					</li>
					<li>
						<a href="https://discord.com" target="_blank" class="transition hover:text-white"
							>Discord</a
						>
					</li>
				</ul>
			</div>
			<div class="col-span-2 md:col-span-1">
				<h4 class="mb-4 font-mono text-[10px] font-bold text-lime-500 uppercase">Status</h4>
				<p class="text-[10px] leading-relaxed text-gray-600">
					Atualmente em fase de convite. <br />
					Pixel Tech © 2026.
				</p>
			</div>
		</div>
	</footer>
</main>

<style>
	:global(html) {
		scroll-behavior: smooth;
	}
	:global(body) {
		background-color: hsl(240 20% 4%);
		color: white;
		margin: 0;
		font-family: 'Inter', sans-serif;
		overflow-x: hidden;
	}

	.pixel-grid {
		background-image:
			linear-gradient(hsl(240 12% 18% / 0.2) 1px, transparent 1px),
			linear-gradient(90deg, hsl(240 12% 18% / 0.2) 1px, transparent 1px);
		background-size: 32px 32px;
		background-color: hsl(240 20% 4%);
	}

	.neon-text-green {
		text-shadow: 0 0 10px rgba(163, 230, 53, 0.3);
	}
</style>
