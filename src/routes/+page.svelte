<script>
	import ShaderRunner from '$lib/engine/ShaderRunner.svelte';
</script>

<!-- Pixel grid background (on both sides) -->

<div class="pixel-grid absolute inset-0 -z-30 min-h-dvh"></div>
<div class="m-50 mt-30 flex flex-col items-center justify-center">
	<div class="fixed -z-15 h-dvh w-[80dvw]">
		<ShaderRunner />
	</div>
	<div
		class="relative mx-auto flex min-h-dvh w-full flex-col items-center justify-center bg-black/40 backdrop-blur-sm"
	>
		<div class="pointer-events-none m-50 px-6 select-none">
			<pre
				class="neon-text-green font-mono text-[8px] leading-[0.75]
			       tracking-[-0.06em] text-lime-400 drop-shadow-[0_0_10px_rgba(132,255,0,0.8)]
			       md:text-xs md:leading-[0.8] md:tracking-[-0.05em]">
    ▄███████▄  ▄█  ▀████    ▐████▀    ▄████████  ▄█             ███        ▄████████  ▄████████    ▄█    █▄
   ███    ███ ███    ███▌   ████▀    ███    ███ ███         ▀█████████▄   ███    ███ ███    ███   ███    ███
   ███    ███ ███▌    ███  ▐███      ███    █▀  ███            ▀███▀▀██   ███    █▀  ███    █▀    ███    ███
   ███    ███ ███▌    ▀███▄███▀     ▄███▄▄▄     ███             ███   ▀  ▄███▄▄▄     ███         ▄███▄▄▄▄███▄▄
 ▀█████████▀  ███▌    ████▀██▄     ▀▀███▀▀▀     ███             ███     ▀▀███▀▀▀     ███        ▀▀███▀▀▀▀███▀
   ███        ███    ▐███  ▀███      ███    █▄  ███             ███       ███    █▄  ███    █▄    ███    ███
   ███        ███   ▄███     ███▄    ███    ███ ███▌    ▄       ███       ███    ███ ███    ███   ███    ███
  ▄████▀      █▀   ████       ███▄   ██████████ █████▄▄██      ▄████▀     ██████████ ████████▀    ███    █▀
			</pre>
		</div>

		<!-- Example floating pixel elements -->
		<div class="absolute top-20 left-6 h-3 w-3 bg-green-500 opacity-40"></div>
		<div class="absolute top-24 left-6 h-3 w-3 bg-green-500 opacity-20"></div>
		<div class="absolute top-20 left-10 h-3 w-3 bg-green-500 opacity-20"></div>
	</div>
</div>

<style>
	.pixel-grid {
		background-image:
			linear-gradient(hsl(240 12% 18% / 0.3) 1px, transparent 1px),
			linear-gradient(90deg, hsl(240 12% 18% / 0.3) 1px, transparent 1px);
		background-color: hsl(240 20% 4%);
	}
</style>
