<script>
	import ShaderRunner from '$lib/engine/ShaderRunner.svelte';
	import Logo from '$lib/Logo.svelte';

	const pillars = [
		{
			id: 'tel',
			title: 'TELEMETRIA',
			desc: 'Inspeção de pacotes de baixa latência para ingestão de dados com precisão de frame.'
		},
		{
			id: 'neu',
			title: 'ANÁLISE NEURAL',
			desc: 'Modelos proprietários de ML treinados em 10PB de histórico competitivo.'
		},
		{
			id: 'eco',
			title: 'AGNÓSTICO AO ECOSSISTEMA',
			desc: 'Integração contínua entre ambientes de jogos distintos.'
		}
	];

	const liveLogs = [
		{ id: 1, time: '14:02:01', event: 'PACKET_INGEST_SUCCESS', status: 'OK' },
		{ id: 2, time: '14:02:05', event: 'NEURAL_SYNC_ACTIVE', status: 'WAIT' },
		{ id: 3, time: '14:02:09', event: 'LATENCY_THRESHOLD_CHECK', status: 'OK' },
		{ id: 4, time: '14:02:13', event: 'ECOSYSTEM_BRIDGE_INIT', status: 'OK' },
		{ id: 5, time: '14:02:17', event: 'COMPETITIVE_INDEX_UPDATE', status: 'OK' }
	];

	const features = [
		{
			id: 'real-time',
			title: 'Inteligência em Tempo Real',
			desc: 'Análise competitiva instantânea em todos os principais títulos de esports.'
		},
		{
			id: 'predictive',
			title: 'Modelagem Preditiva',
			desc: 'Previsões baseadas em IA para resultados de torneios e desempenho de jogadores.'
		},
		{
			id: 'integration',
			title: 'Integração Universal',
			desc: 'Conecte-se com qualquer plataforma, engine ou estrutura competitiva.'
		},
		{
			id: 'security',
			title: 'Segurança Corporativa',
			desc: 'Criptografia de nível bancário e conformidade com padrões da indústria.'
		},
		{
			id: 'scalability',
			title: 'Escalabilidade Infinita',
			desc: 'Processe milhões de fluxos de dados simultâneos sem degradação.'
		},
		{
			id: 'api',
			title: 'API Abrangente',
			desc: 'Acesso programático total a todos os sistemas de análise e inteligência.'
		}
	];

	const pricingPlans = [
		{
			name: 'RECON',
			price: 'R$ 1.499',
			period: '/mês',
			features: ['Até 5 equipes', 'Análise básica', 'Suporte da comunidade', 'Acesso padrão à API'],
			cta: 'Iniciar Teste'
		},
		{
			name: 'COMPETIDOR',
			price: 'R$ 4.999',
			period: '/mês',
			features: [
				'Até 50 equipes',
				'Análise avançada',
				'Suporte prioritário',
				'Integrações personalizadas',
				'Gerente de conta dedicado'
			],
			cta: 'Começar Agora',
			highlighted: true
		},
		{
			name: 'DOMÍNIO',
			price: 'Sob Consulta',
			period: '',
			features: [
				'Equipes ilimitadas',
				'Suíte de inteligência completa',
				'Suporte dedicado 24/7',
				'Soluções sob medida',
				'Implantação on-premise'
			],
			cta: 'Falar com Vendas'
		}
	];

	const testimonials = [
		{
			quote:
				'A Pixel Trawl transformou nossa forma de recrutar talentos. A inteligência competitiva é inigualável.',
			author: 'Alex Park',
			role: 'Diretor de Esports, T1 Entertainment'
		},
		{
			quote:
				'As análises em tempo real nos deram a vantagem necessária nas finais. Uma plataforma disruptiva.',
			author: 'Jordan Chen',
			role: 'Head Coach, FaZe Clan'
		},
		{
			quote:
				'A integração foi imediata. Agora temos visibilidade total sobre nossas operações competitivas.',
			author: 'Morgan Silva',
			role: 'Líder de Operações, 100 Thieves'
		}
	];
</script>

<div class="pixel-grid fixed inset-0 -z-30"></div>

<div class="fixed top-0 left-1/2 -z-15 h-dvh w-[90dvw] -translate-x-1/2 opacity-60">
	<ShaderRunner />
</div>

<div
	class="pointer-events-none absolute top-0 left-0 z-20 h-96 w-full"
	style="background: linear-gradient(to bottom, hsl(240, 20%, 4%) 0%, hsl(240, 20%, 4%) 30%, transparent 100%)"
></div>

<main class="relative z-10 flex flex-col items-center">
	<section class="flex min-h-dvh w-full flex-col items-center justify-center px-4">
		<div
			class="relative border border-lime-500/20 bg-black/40 p-12 shadow-[0_0_50px_rgba(0,0,0,0.8)] backdrop-blur-md"
		>
			<Logo />
			<div class="space-y-6 text-center">
				<h2 class="text-sm font-black tracking-[0.4em] text-lime-500 uppercase">
					Inteligência Competitiva Corporativa
				</h2>
				<p class="max-w-xl leading-relaxed font-light text-gray-400">
					Síntese de dados de última geração para o circuito profissional moderno. Facilitamos a <span
						class="text-white italic underline decoration-lime-500/50"
						>consciência ambiental total</span
					> através de precisão algorítmica.
				</p>
				<div class="flex justify-center gap-4 pt-4">
					<button
						class="bg-lime-500 px-8 py-3 font-bold tracking-tighter text-black uppercase transition-colors hover:bg-white"
						>Inicializar Nó</button
					>
					<button
						class="border border-lime-500/50 px-8 py-3 font-bold tracking-tighter text-lime-500 uppercase transition-all hover:bg-lime-500/10"
						>Whitepaper</button
					>
				</div>
			</div>
		</div>
	</section>

	<section class="grid w-[80dvw] grid-cols-1 gap-8 py-24 md:grid-cols-3">
		{#each pillars as pillar (pillar.id)}
			<div
				class="group border border-white/5 bg-black/60 p-8 backdrop-blur-sm transition-all duration-500 hover:border-lime-500/50"
			>
				<div class="mb-4 h-1 w-12 bg-lime-500 transition-all duration-500 group-hover:w-full"></div>
				<h3 class="mb-2 font-mono text-xl font-bold text-white uppercase">{pillar.title}</h3>
				<p class="text-sm leading-relaxed text-gray-500 group-hover:text-gray-300">{pillar.desc}</p>
			</div>
		{/each}
	</section>

	<section class="mb-20 w-[80dvw] border border-white/10 bg-black/40 p-8 backdrop-blur-xl">
		<div class="mb-6 flex items-center justify-between">
			<h4 class="font-mono text-xs tracking-widest text-lime-500 uppercase text-shadow-sm">
				Fluxo de Ingestão ao Vivo
			</h4>
			<div class="h-2 w-2 animate-pulse rounded-full bg-red-500"></div>
		</div>
		<div class="space-y-2 font-mono text-[10px]">
			{#each liveLogs as log (log.id)}
				<div
					class="flex gap-4 border-b border-white/5 py-2 text-gray-400 transition-colors hover:text-white"
				>
					<span class="text-gray-600">[{log.time}]</span>
					<span class="flex-1">{log.event}</span>
					<span class={log.status === 'OK' ? 'text-lime-500' : 'text-yellow-500'}
						>// {log.status}</span
					>
				</div>
			{/each}
		</div>
	</section>

	<section
		class="relative mb-40 w-[80dvw] border border-white/10 bg-black/20 p-20 backdrop-blur-xl"
	>
		<h2 class="mb-12 text-4xl font-black tracking-tighter text-white uppercase italic">
			O Protocolo de <span class="text-lime-500">Verticalidade</span>
		</h2>
		<div class="grid grid-cols-2 gap-12 lg:grid-cols-4">
			<div class="space-y-2">
				<div class="text-3xl font-light text-white">99.9%</div>
				<div class="text-[10px] tracking-widest text-gray-500 uppercase">SLA de Uptime</div>
			</div>
			<div class="space-y-2">
				<div class="text-3xl font-light text-white">&lt;2ms</div>
				<div class="text-[10px] tracking-widest text-gray-500 uppercase">Jitter de Pacotes</div>
			</div>
			<div class="space-y-2 text-lime-500">
				<div class="text-3xl font-bold italic">NÍVEL-PRO</div>
				<div class="text-[10px] tracking-widest uppercase opacity-60">Acesso de Segurança</div>
			</div>
			<div class="space-y-2">
				<div class="text-3xl font-light text-white">Global</div>
				<div class="text-[10px] tracking-widest text-gray-500 uppercase">Clusters de Borda</div>
			</div>
		</div>
	</section>

	<section class="mb-40 w-[80dvw]">
		<h2 class="mb-12 text-center text-4xl font-black tracking-tighter text-white uppercase">
			Suíte Completa de Recursos
		</h2>
		<div class="grid grid-cols-1 gap-6 md:grid-cols-2 lg:grid-cols-3">
			{#each features as feature (feature.id)}
				<div
					class="group border border-white/5 bg-black/60 p-8 backdrop-blur-sm transition-all duration-500 hover:border-lime-500/50"
				>
					<div
						class="mb-4 h-1 w-8 bg-lime-500 transition-all duration-500 group-hover:w-full"
					></div>
					<h3 class="mb-2 font-mono text-lg font-bold text-white uppercase">{feature.title}</h3>
					<p class="text-sm leading-relaxed text-gray-500 group-hover:text-gray-300">
						{feature.desc}
					</p>
				</div>
			{/each}
		</div>
	</section>

	<section class="mb-40 w-[80dvw]">
		<h2 class="mb-12 text-center text-4xl font-black tracking-tighter text-white uppercase">
			Preços Transparentes
		</h2>
		<div class="grid grid-cols-1 gap-8 md:grid-cols-3">
			{#each pricingPlans as plan (plan.name)}
				<div
					class={`relative border p-8 backdrop-blur-xl transition-all duration-500 ${plan.highlighted ? 'border-lime-500/50 bg-black/80 shadow-[0_0_30px_rgba(163,230,53,0.2)]' : 'border-white/10 bg-black/40 hover:border-white/20'}`}
				>
					{#if plan.highlighted}
						<div
							class="absolute -top-4 left-1/2 -translate-x-1/2 bg-lime-500 px-4 py-1 text-xs font-bold text-black uppercase"
						>
							Mais Popular
						</div>
					{/if}
					<h3 class="mb-2 font-mono text-xl font-bold text-white uppercase">{plan.name}</h3>
					<div class="mb-6">
						<span class={`text-4xl font-bold ${plan.highlighted ? 'text-lime-500' : 'text-white'}`}
							>{plan.price}</span
						>
						<span class="ml-2 text-gray-400">{plan.period}</span>
					</div>
					<ul class="mb-8 space-y-3">
						{#each plan.features as f}
							<li class="flex items-start gap-3 text-sm text-gray-400">
								<span class="font-bold text-lime-500">✓</span>
								<span>{f}</span>
							</li>
						{/each}
					</ul>
					<button
						class={`w-full py-3 font-bold tracking-tighter uppercase transition-all ${plan.highlighted ? 'bg-lime-500 text-black hover:bg-white' : 'border border-lime-500/50 text-lime-500 hover:bg-lime-500/10'}`}
					>
						{plan.cta}
					</button>
				</div>
			{/each}
		</div>
	</section>

	<section class="mb-40 w-[80dvw]">
		<h2 class="mb-12 text-center text-4xl font-black tracking-tighter text-white uppercase">
			Líderes de Esports Confiam
		</h2>
		<div class="grid grid-cols-1 gap-8 md:grid-cols-3">
			{#each testimonials as t (t.author)}
				<div class="border border-white/10 bg-black/40 p-8 backdrop-blur-xl">
					<p class="mb-6 leading-relaxed text-gray-300 italic">"{t.quote}"</p>
					<div class="border-t border-white/10 pt-4">
						<p class="font-bold text-white">{t.author}</p>
						<p class="text-sm text-gray-500">{t.role}</p>
					</div>
				</div>
			{/each}
		</div>
	</section>

	<section
		class="mb-40 w-[80dvw] border border-white/10 bg-black/40 p-16 text-center backdrop-blur-xl"
	>
		<h2 class="mb-6 text-4xl font-black tracking-tighter text-white uppercase">
			Pronto para Dominar?
		</h2>
		<p class="mx-auto mb-8 max-w-2xl leading-relaxed text-gray-400">
			Junte-se às maiores organizações de esports do mundo que usam Pixel Trawl para inteligência
			competitiva.
		</p>
		<div class="flex justify-center gap-4">
			<button
				class="bg-lime-500 px-8 py-3 font-bold tracking-tighter text-black uppercase transition-colors hover:bg-white"
				>Teste Grátis</button
			>
			<button
				class="border border-lime-500/50 px-8 py-3 font-bold tracking-tighter text-lime-500 uppercase transition-all hover:bg-lime-500/10"
				>Agendar Demo</button
			>
		</div>
	</section>

	<footer class="relative w-full border-t border-white/10 bg-black/95 py-12 backdrop-blur-xl">
		<div class="mx-auto mb-8 grid w-[80dvw] grid-cols-2 gap-8 md:grid-cols-4">
			<div>
				<h4 class="mb-4 font-mono text-xs font-bold text-lime-500 uppercase">Produto</h4>
				<ul class="space-y-2 text-sm text-gray-400">
					<li><a href="#" class="transition hover:text-white">Recursos</a></li>
					<li><a href="/" class="transition hover:text-white">Preços</a></li>
					<li><a href="/" class="transition hover:text-white">Segurança</a></li>
				</ul>
			</div>
			<div>
				<h4 class="mb-4 font-mono text-xs font-bold text-lime-500 uppercase">Empresa</h4>
				<ul class="space-y-2 text-sm text-gray-400">
					<li><a href="/" class="transition hover:text-white">Sobre</a></li>
					<li><a href="/" class="transition hover:text-white">Blog</a></li>
					<li><a href="/" class="transition hover:text-white">Carreiras</a></li>
				</ul>
			</div>
			<div>
				<h4 class="mb-4 font-mono text-xs font-bold text-lime-500 uppercase">Recursos</h4>
				<ul class="space-y-2 text-sm text-gray-400">
					<li><a href="/" class="transition hover:text-white">Docs</a></li>
					<li><a href="/" class="transition hover:text-white">API</a></li>
					<li><a href="/" class="transition hover:text-white">Suporte</a></li>
				</ul>
			</div>
			<div>
				<h4 class="mb-4 font-mono text-xs font-bold text-lime-500 uppercase">Legal</h4>
				<ul class="space-y-2 text-sm text-gray-400">
					<li><a href="/" class="transition hover:text-white">Privacidade</a></li>
					<li><a href="/" class="transition hover:text-white">Termos</a></li>
				</ul>
			</div>
		</div>
		<div
			class="mx-auto flex w-[80dvw] flex-col items-center justify-between border-t border-white/10 pt-8 md:flex-row"
		>
			<p class="mb-4 text-sm text-gray-600 md:mb-0">
				© 2026 Pixel Trawl. Todos os direitos reservados.
			</p>
			<div class="flex gap-6">
				<a href="/" class="text-gray-400 transition hover:text-lime-500">Twitter</a>
				<a href="/" class="text-gray-400 transition hover:text-lime-500">Discord</a>
				<a href="/" class="text-gray-400 transition hover:text-lime-500">GitHub</a>
			</div>
		</div>
	</footer>
</main>

<style>
	:global(body) {
		background-color: hsl(240 20% 4%);
		color: white;
		margin: 0;
		font-family: 'Inter', sans-serif;
		overflow-x: hidden;
	}

	.pixel-grid {
		background-image:
			linear-gradient(hsl(240 12% 18% / 0.3) 1px, transparent 1px),
			linear-gradient(90deg, hsl(240 12% 18% / 0.3) 1px, transparent 1px);
		background-size: 40px 40px;
		background-color: hsl(240 20% 4%);
	}

	.neon-text-green {
		text-shadow: 0 0 15px rgba(163, 230, 53, 0.4);
	}
</style>
