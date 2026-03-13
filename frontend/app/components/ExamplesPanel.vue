<script setup lang="ts">
import { ref, watch } from "vue";

let selected = ref<string>("");

let lispStore = useLispStore();
let assemblyStore = useAssemblyStore();

let examples: Map<string, { where: LinesStore, content: string[] }> = new Map();

examples.set("fibonacci", {
	where: assemblyStore, content: ["# fibonacci",
		" addi i10, i0, 0",
		" addi i11, i0, 1",
		" addi i1, i0, 40 # i1 = 40",
		"loop:",
		" addi i1, i1, -4 # i -= 4",
		" add i12, i0, i11",
		" add i11, i11, i10",
		" add i10, i0, i12",
		" sw i10, 0x100(i1) # 0xff is the base address of the array, of size 4B and length 10",
		" bne i1, i0, loop # while i1 > 0"]
});

examples.set("triangular", {
	where: lispStore, content:
		["(defun triangular (args a) (if (a) (+ a (triangular (+ a (- 1) )) ) (0) ) )", "(triangular 5)"]
});

examples.set("fact-4", {
	where: lispStore, content: ["(defun times (args a b) (if (b) (+ (times a (+ b (- 1))) a ) (0) ))",
		"(defun fact (args a) (if (a) (times a (fact (+ a (- 1))) ) (1) ))",
		"(fact 4)"]
});

examples.set("fact-8", {
	where: lispStore, content: ["(defun times (args a b) (if (b) (+ (times a (+ b (- 1))) a ) (0) ))",
		"(defun fact (args a) (if (a) (times a (fact (+ a (- 1))) ) (1) ))",
		"(fact 8)"]
});

examples.set("functs-as-args", {
	where: lispStore, content: ["(defun plus (args a b) (+ a b))",
		"(defun apply (args a b c) (a b c))",
		"(apply plus 2 3)"]
});

examples.set("closures", {
	where: lispStore, content: ["(defun create (args x) (defun created (args y) (+ x y)) )",
		"(create 50)",
		"(created 200)"]
})

watch(selected, (value) => {
	let example = examples.get(value);
	if (!example)
		return;
	example.where.setLines(example.content);
});


</script>

<template>
	<div class="flex items-center space-x-3 bg-neutral-800/50 p-1.5 rounded-lg border border-neutral-700">
		<label for="examples" class="text-xs font-medium text-neutral-400 px-2 uppercase tracking-tight">Load:</label>

		<select id="examples" name="examples" v-model="selected" class="bg-neutral-900 text-sm text-neutral-200 border-none rounded focus:ring-1 focus:ring-indigo-500 py-1 pl-3 pr-8 cursor-pointer appearance-none transition-colors hover:bg-neutral-950">
			<option value="" disabled>Choose an example...</option>
			<option value="fibonacci">Fibonacci (assembly)</option>
			<option value="triangular">Triangular numbers</option>
			<option value="fact-4">Factorial of 4</option>
			<option value="fact-8">Factorial of 8 (compiled only)</option>
			<option value="functs-as-argumetns">
				Functions as arguments (interpreted only)
			</option>
			<option value="closures">
				Closures (interpreted only)
			</option>
		</select>
	</div>
</template>

<style scoped></style>
