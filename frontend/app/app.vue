<template>
	<div class="min-h-screen bg-neutral-950 text-neutral-200 font-sans">
		<NuxtRouteAnnouncer />
		<NuxtLayout>
			<div class="max-w-7xl mx-auto px-4 py-8">
				<header class="mb-8 border-b border-neutral-800 pb-4 flex justify-between items-center">
					<div class="flex items-center gap-4">
						<img src="/logo.svg" alt="LispV Logo" class="w-12 h-12" />
						<div>
							<h1 class="text-3xl font-bold bg-gradient-to-r from-indigo-400 to-indigo-500 bg-clip-text text-transparent">Lispv</h1>
							<p class="text-neutral-400 mt-1 text-sm">A didactic lisp-like language that compiles to rv32i assembly.</p>
						</div>
					</div>
					<div class="flex items-center space-x-4">
						<ExamplesPanel />
					</div>
				</header>
				<NuxtPage />
			</div>
		</NuxtLayout>
	</div>
</template>


<style>
body {
	margin: 0;
	padding: 0;
}
</style>
