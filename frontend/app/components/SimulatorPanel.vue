<script setup lang="ts">
</script>

<template>
	<div class="space-y-6">
		<div class="flex items-center justify-between bg-neutral-800/50 p-3 rounded-lg border border-neutral-700">
			<ProgramCounterInspector />
			<div class="flex gap-2">
				<span class="inline-flex items-center px-2 py-0.5 rounded text-xs font-medium bg-emerald-900/30 text-emerald-400 border border-emerald-800/50">
					rv32i
				</span>
			</div>
		</div>
		
		<div>
			<h3 class="text-xs font-bold text-neutral-500 uppercase tracking-widest mb-3 flex items-center gap-2">
				<span class="w-1 h-1 bg-indigo-500 rounded-full"></span>
				Integer Registers
			</h3>
			<div class="grid grid-cols-2 sm:grid-cols-4 md:grid-cols-8 gap-2">
				<RegisterInspector v-for="i in 32" :key="i" :index="i - 1" />
			</div>
		</div>

		<MemoryInspector />
	</div>
</template>
