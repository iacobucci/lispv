<script setup lang="ts">
import { Pipeline } from "../../../src/riscv/pipeline";
import { ProgramCounter } from "../../../src/riscv/programCounter";
import { Registers } from "../../../src/riscv/register";

const assemblyStore = useAssemblyStore();

const assembly = computed<string>({
	get() {
		return assemblyStore.lines.join("\n")
	},
	set(value: string) {
		assemblyStore.lines = value.split("\n")
	},
})

const simulatorStore = useSimulatorStore();
const error = ref<{ position?: number; message: string } | null>(null);

function execute() {
	try {
		error.value = null;
		Registers.clean();
		ProgramCounter.reset();
		Pipeline.run();
		simulatorStore.update();
	} catch (e: any) {
		error.value = { message: e.message, position: e.position };
	}
}

function step() {
	try {
		error.value = null;
		Pipeline.run(1);
		simulatorStore.update();
	} catch (e: any) {
		error.value = { message: e.message, position: e.position };
	}
}

function assemble() {
	try {
		error.value = null;
		assemblyStore.assemble();
	} catch (e: any) {
		error.value = { message: e.message, position: e.position };
	}
}

function resetpc() {
	error.value = null;
	simulatorStore.reset();
}

</script>

<template>
	<div class="space-y-4">
		<CodeEditor 
			v-model="assembly" 
			language="asm" 
			:error="error" 
			:show-addresses="true" 
		/>

		<div class="flex flex-wrap gap-2">
			<button 
				@click="assemble" 
				class="px-4 py-2 bg-neutral-800 hover:bg-neutral-700 text-neutral-200 text-sm font-semibold rounded-lg border border-neutral-700 transition-all active:scale-95"
			>
				🛠️ Assemble
			</button>
			<button 
				@click="execute" 
				class="px-4 py-2 bg-emerald-600 hover:bg-emerald-500 text-white text-sm font-semibold rounded-lg transition-all shadow-lg shadow-emerald-900/20 active:scale-95 flex items-center gap-2"
			>
				🚀 Full Run
			</button>
			<button 
				@click="step" 
				class="px-4 py-2 bg-indigo-600 hover:bg-indigo-500 text-white text-sm font-semibold rounded-lg transition-all shadow-lg shadow-indigo-900/20 active:scale-95 flex items-center gap-2"
			>
				⏭️ Step
			</button>
			<button 
				@click="resetpc" 
				class="px-4 py-2 bg-rose-600 hover:bg-rose-500 text-white text-sm font-semibold rounded-lg transition-all shadow-lg shadow-rose-900/20 active:scale-95"
			>
				🔄 Reset
			</button>
		</div>
	</div>
</template>


<style scoped></style>
