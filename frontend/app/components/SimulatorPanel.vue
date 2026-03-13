<script setup lang="ts">
</script>

<template>
	<table>
		<ProgramCounterInspector></ProgramCounterInspector>
		<div class="grid grid-cols-8 gap-2">
			<RegisterInspector v-for="i in 32" :key="i" :index="i - 1" />
		</div>
		<MemoryInspector></MemoryInspector>
	</table>
</template>
