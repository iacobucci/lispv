<script setup lang="ts">
import { ref, watch } from "vue";

let selected = ref<string>("");

let assemblyStore = useAssemblyStore();

enum ExampleWhere {
	LISP,
	ASSMEBLY
};

let examples: Map<string, { where: ExampleWhere, content: string[] }> = new Map();

examples.set("fibonacci", {
	where: ExampleWhere.ASSMEBLY, content: ["# fibonacci",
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
	where: ExampleWhere.LISP, content:
		["(defun triangular (args a) (if (a) (+ a (triangular (+ a (- 1) )) ) (0) ) )", "(triangular 5)"]
});

examples.set("fact-4", {
	where: ExampleWhere.LISP, content: ["(defun times (args a b) (if (greater b 0) (+ a (times a (+ b (- 1))) ) (0) ))",
		"(defun fact (args a) (if (greater a 0) (times a (fact (+ a (- 1))) ) (1) ))",
		"(fact 4)"]
});

examples.set("fact-8", {
	where: ExampleWhere.LISP, content: ["(defun times (args a b) (if (greater b 0) (+ a (times a (+ b (- 1))) ) (0) ))",
		"(defun fact (args a) (if (greater a 0) (times a (fact (+ a (- 1))) ) (1) ))",
		"(fact 8)"]
});

examples.set("functs-as-args", {
	where: ExampleWhere.LISP, content: ["(defun plus (args a b) (+ a b))",
		"(defun apply (args a b c) (a b c))",
		"(apply plus 2 3)"]
});

examples.set("closures", {
	where: ExampleWhere.LISP, content: ["(defun create (args x) (defun created (args y) (+ x y)) )",
		"(create 50)",
		"(created 200)"]
})

watch(selected, (value) => {
	let example = examples.get(value);
	if (!example)
		return;
	if (example.where == ExampleWhere.ASSMEBLY) {
		assemblyStore.setLines(example.content);
	}
});


</script>

<template>
	<div>
		<label for="examples">Load an example:</label>

		<select id="examples" name="examples" v-model="selected">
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
