<script setup lang="ts">

defineProps<{
	index: number
}>();

const simulatorStore = useSimulatorStore();

</script>

<template>
	<div 
		class="p-2 rounded-lg border flex flex-col transition-all group hover:scale-105"
		:class="[
			index === 11 
				? 'bg-rose-950/30 border-rose-800/50 ring-1 ring-rose-500/20' 
				: 'bg-neutral-950 border-neutral-800 hover:border-neutral-700'
		]"
	>
		<div class="flex items-center justify-between mb-1">
			<span 
				class="text-[10px] font-bold uppercase tracking-tighter"
				:class="index === 11 ? 'text-rose-400' : 'text-neutral-500 group-hover:text-indigo-400'"
			>
				i{{ index }}
			</span>
			<span v-if="index === 11" class="text-[8px] px-1 rounded bg-rose-500/20 text-rose-400 font-bold uppercase">Ans</span>
		</div>
		
		<div class="flex flex-col">
			<span class="text-xs font-mono font-bold leading-none break-all" :class="index === 11 ? 'text-rose-200' : 'text-neutral-200'">
				{{ simulatorStore.registers.at(index)?.toString(16).padStart(2, '0').toUpperCase() }}
			</span>
			<span class="text-[9px] font-mono opacity-40 leading-tight" :class="index === 11 ? 'text-rose-300' : 'text-neutral-400'">
				{{ simulatorStore.registers.at(index) }}
			</span>
		</div>
	</div>
</template>

<style scoped>
</style>
