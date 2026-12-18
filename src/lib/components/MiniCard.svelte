<script lang="ts">
	import Card from "#lib/components/Card.svelte";
	import { cn } from "#lib/utils.js";
	import type { Snippet } from "svelte";

	const {
		header,
		href,
		class: klass = "",
		children
	}: {
		header: Snippet | string;
		href?: string;
		class?: string;
		children?: Snippet;
	} = $props();
</script>

<Card
	{href}
	class={cn("border-l-white hover:font-normal", klass, { "hover:[&_>_h3]:font-semibold": href })}
>
	<h3>
		{#if typeof header !== "string"}{@render header()}{:else}{header}{/if}
	</h3>
	<p class="text-sm">
		{@render children?.()}
	</p>
</Card>
