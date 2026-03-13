<template>
	<div class="grid grid-cols-1 lg:grid-cols-2 gap-8">
		<div class="space-y-8">
			<section class="bg-neutral-900/50 border border-neutral-800 rounded-xl overflow-hidden shadow-sm">
				<div class="bg-neutral-800/50 px-4 py-2 border-b border-neutral-800 flex justify-between items-center">
					<h2 class="font-semibold text-neutral-200 uppercase tracking-wider text-xs">Lisp Source</h2>
				</div>
				<div class="p-4">
					<LispInputPanel />
				</div>
			</section>

			<section class="bg-neutral-900/50 border border-neutral-800 rounded-xl overflow-hidden shadow-sm">
				<div class="bg-neutral-800/50 px-4 py-2 border-b border-neutral-800 flex justify-between items-center">
					<h2 class="font-semibold text-neutral-200 uppercase tracking-wider text-xs">Assembly Code</h2>
				</div>
				<div class="p-4">
					<AssemblyPanel />
				</div>
			</section>
		</div>

		<div class="lg:sticky lg:top-8 h-fit">
			<section class="bg-neutral-900 border border-neutral-800 rounded-xl overflow-hidden shadow-lg ring-1 ring-white/5">
				<div class="bg-neutral-800/80 px-4 py-2 border-b border-neutral-800 flex justify-between items-center">
					<h2 class="font-semibold text-indigo-400 uppercase tracking-wider text-xs">Pipeline Simulator</h2>
				</div>
				<div class="p-4">
					<SimulatorPanel />
				</div>
			</section>
		</div>
	</div>
</template>
