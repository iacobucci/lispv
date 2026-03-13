<script setup lang="ts">
import { hex } from "../../../src/riscv/utils";
const simulatorStore = useSimulatorStore();
</script>

<template>
	<div class="mt-8 border-t border-neutral-800 pt-6">
		<h3 class="text-xs font-bold text-neutral-500 uppercase tracking-widest mb-3 flex items-center gap-2">
			<span class="w-1 h-1 bg-amber-500 rounded-full"></span>
			Memory inspector
		</h3>
		<div v-if="simulatorStore.memory.length > 0" class="bg-neutral-950 border border-neutral-800 rounded-lg overflow-hidden">
			<div class="max-h-96 overflow-y-auto scrollbar-thin scrollbar-thumb-neutral-700 scrollbar-track-transparent">
				<table class="w-full text-left border-collapse">
					<thead>
						<tr class="bg-neutral-900/80 border-b border-neutral-800 sticky top-0 backdrop-blur-sm z-10">
							<th class="px-4 py-2 text-[10px] font-bold text-neutral-500 uppercase tracking-wider">Address</th>
							<th class="px-4 py-2 text-[10px] font-bold text-neutral-500 uppercase tracking-wider">Value (Hex)</th>
							<th class="px-4 py-2 text-[10px] font-bold text-neutral-500 uppercase tracking-wider">Value (Dec)</th>
							<th class="px-4 py-2 text-[10px] font-bold text-neutral-500 uppercase tracking-wider">Disassembly</th>
						</tr>
					</thead>
					<tbody class="divide-y divide-neutral-800/50 font-mono text-xs">
						<tr v-for="cell in simulatorStore.memory" :key="cell.addr" class="hover:bg-neutral-900/30 transition-colors">
							<td class="px-4 py-1.5 text-neutral-400 font-bold">{{ hex(cell.addr).toUpperCase() }}</td>
							<td class="px-4 py-1.5 text-amber-400">{{ hex(cell.value).toUpperCase() }}</td>
							<td class="px-4 py-1.5 text-neutral-500">{{ cell.value }}</td>
							<td class="px-4 py-1.5 text-neutral-300 italic">{{ cell.disassembled }}</td>
						</tr>
					</tbody>
				</table>
			</div>
		</div>
		<div v-else class="bg-neutral-950 border border-neutral-800 rounded-lg p-8 flex flex-col items-center justify-center text-neutral-600 border-dashed">
			<svg xmlns="http://www.w3.org/2000/svg" class="h-8 w-8 mb-2 opacity-20" fill="none" viewBox="0 0 24 24" stroke="currentColor">
				<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 11H5m14 0a2 2 0 012 2v6a2 2 0 01-2 2H5a2 2 0 01-2-2v-6a2 2 0 012-2m14 0V9a2 2 0 00-2-2M5 11V9a2 2 0 012-2m0 0V5a2 2 0 012-2h6a2 2 0 012 2v2M7 7h10" />
			</svg>
			<p class="text-xs font-medium uppercase tracking-tight italic">No memory data available</p>
		</div>
	</div>
</template>

<style scoped></style>
