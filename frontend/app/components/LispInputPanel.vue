<script setup lang="ts">

import { Interpreter } from "../../../src/lang/interpreter"
import { Compiler } from "../../../src/lang/compiler"

let lispStore = useLispStore();
let assemblyStore = useAssemblyStore();

let interpreter: Interpreter;
let compiler: Compiler;

let text = computed<string>({
	get() {
		return lispStore.lines.join("\n");
	},
	set(value: string) {
		lispStore.lines = value.split("\n");
	}
})

let result = ref<number>();

function run() {
	interpreter = new Interpreter(text.value);
	result.value = interpreter.run();
}

function compile() {
	compiler = new Compiler(text.value.split("\n"));
	let compiled = compiler.compile();
	assemblyStore.setLines(compiled);
}

</script>

<template>
	<div class="space-y-4">
		<textarea 
			rows="10" 
			class="w-full bg-neutral-950 text-emerald-400 font-mono text-sm p-4 rounded-lg border border-neutral-800 focus:ring-2 focus:ring-indigo-500/50 focus:border-blue-500 outline-none transition-all placeholder:text-neutral-700" 
			name="text" 
			placeholder="Enter Lisp code here..." 
			v-model="text"
		></textarea>
		
		<div class="flex items-center gap-3">
			<button 
				@click="run" 
				class="px-4 py-2 bg-indigo-600 hover:bg-indigo-500 text-white text-sm font-semibold rounded-lg transition-colors shadow-lg shadow-indigo-900/20 active:scale-95 flex items-center gap-2"
			>
				<span class="opacity-70">▶</span> Run Interpreter
			</button>
			<button 
				@click="compile" 
				class="px-4 py-2 bg-indigo-600 hover:bg-indigo-500 text-white text-sm font-semibold rounded-lg transition-colors shadow-lg shadow-indigo-900/20 active:scale-95 flex items-center gap-2"
			>
				<span class="opacity-70">⚡</span> Compile to RISC-V
			</button>
			
			<div v-if="result !== undefined" class="ml-auto flex items-center gap-2 px-3 py-1.5 bg-neutral-800 rounded-full border border-neutral-700">
				<span class="text-xs text-neutral-400 font-medium">Result:</span>
				<span class="text-sm font-bold text-emerald-400 font-mono">{{ result }}</span>
			</div>
		</div>
	</div>
</template>

<style scoped></style>
