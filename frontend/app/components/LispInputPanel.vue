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
	<textarea rows="10" cols="60" name="text" placeholder="Enter text" v-model="text"></textarea>
	<button @click="run">run</button>
	<button @click="compile">compile</button>
	<div>{{result}}</div>
</template>

<style scoped></style>
