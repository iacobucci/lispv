<script setup lang="ts">
import { ref, onMounted, watch, nextTick, computed } from 'vue';

const props = defineProps<{
	modelValue: string;
	language: 'lisp' | 'asm';
	error?: { message: string } | null;
	showLineNumbers?: boolean;
	showAddresses?: boolean;
}>();

const emit = defineEmits(['update:modelValue']);

const textarea = ref<HTMLTextAreaElement | null>(null);
const gutter = ref<HTMLDivElement | null>(null);

const handleInput = (e: Event) => {
	const target = e.target as HTMLTextAreaElement;
	emit('update:modelValue', target.value);
	nextTick(syncScroll);
};

const syncScroll = () => {
	if (textarea.value && gutter.value) {
		gutter.value.scrollTop = textarea.value.scrollTop;
	}
};

const lines = computed(() => props.modelValue.split('\n'));

const gutterData = computed(() => {
	if (props.language === 'lisp') {
		return lines.value.map((_, i) => (i + 1).toString());
	} else {
		let currentAddr = 0;
		return lines.value.map((line) => {
			const cleanLine = line.replace(/#.*/, '').trim();
			if (cleanLine === '' || cleanLine.includes(':')) {
				return '';
			}
			const addrText = `0x${currentAddr.toString(16).padStart(4, '0')}`;
			currentAddr += 4;
			return addrText;
		});
	}
});

watch(() => props.modelValue, () => {
	nextTick(syncScroll);
});

onMounted(() => {
	syncScroll();
});
</script>

<template>
	<div class="relative font-mono text-sm border border-neutral-800 rounded-lg overflow-hidden bg-neutral-950 flex flex-col h-[400px]">
		<div class="flex flex-grow min-h-0 overflow-hidden">
			<!-- Gutter (Line Numbers / Addresses) -->
			<div 
				ref="gutter"
				v-if="props.showLineNumbers || props.showAddresses" 
				class="bg-neutral-900 border-r border-neutral-800 text-neutral-600 text-right select-none py-4 px-2 min-w-[4.5rem] overflow-hidden"
			>
				<div v-for="(val, i) in gutterData" :key="i" class="leading-6 h-6">
					<span v-if="language === 'asm'" class="text-[10px] font-mono opacity-50">{{ val }}</span>
					<span v-else>{{ val }}</span>
				</div>
			</div>

			<!-- Editor Core -->
			<div class="relative flex-grow overflow-hidden bg-neutral-950">
				<textarea
					ref="textarea"
					:value="props.modelValue"
					@input="handleInput"
					@scroll="syncScroll"
					spellcheck="false"
					:class="[
						'w-full h-full p-4 bg-neutral-950 outline-none resize-none leading-6 font-mono m-0 border-none whitespace-pre overflow-auto',
						language === 'lisp' ? 'text-emerald-400 caret-emerald-500' : 'text-amber-400 caret-amber-500'
					]"
					:placeholder="language === 'lisp' ? '(defun ...)' : 'addi i1, i0, 10'"
				></textarea>
			</div>
		</div>
		
		<!-- Error Message Footer -->
		<div v-if="error" class="bg-rose-950/30 border-t border-rose-900/50 px-4 py-2 flex items-center gap-2 shrink-0">
			<span class="text-rose-400 text-[10px] font-bold uppercase tracking-widest border border-rose-400/30 px-1 rounded italic">Error</span>
			<span class="text-rose-200 text-xs">{{ error.message }}</span>
		</div>
	</div>
</template>

<style scoped>
/* Perfect alignment */
textarea {
	line-height: 1.5rem; /* 24px */
}

/* Custom Scrollbar */
textarea::-webkit-scrollbar {
	width: 10px;
	height: 10px;
}
textarea::-webkit-scrollbar-track {
	background: transparent;
}
textarea::-webkit-scrollbar-thumb {
	background: #262626;
	border: 2px solid #0a0a0a;
	border-radius: 5px;
}
textarea::-webkit-scrollbar-thumb:hover {
	background: #404040;
}
</style>
