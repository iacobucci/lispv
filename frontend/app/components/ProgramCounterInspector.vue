<script setup lang="ts">
import { hex } from "../../../src/riscv/utils";
const simulatorStore = useSimulatorStore();
</script>

<template>
	<div class="flex items-center gap-3">
		<div class="flex items-center gap-2 px-3 py-1.5 bg-neutral-900 rounded-md border border-neutral-700 shadow-inner">
			<span class="text-[10px] font-bold text-neutral-500 uppercase tracking-widest">Program Counter</span>
			<span class="text-lg font-mono font-bold text-indigo-400 tracking-wider">
				{{ hex(simulatorStore.pc).toUpperCase() }}
			</span>
		</div>
	</div>
</template>

<style scoped></style>
