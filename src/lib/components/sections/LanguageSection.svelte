<script lang="ts">
	import { cn } from "#lib/utils.js";
	import MiniCard from "../MiniCard.svelte";
	import ExpandableListSection from "./ExpandableListSection.svelte";
</script>

{#snippet item(name: string, proficiency: string, big = false)}
	<MiniCard class={cn("flex flex-col border-l-orange-500", big && "sm:row-span-2")} header={name}>
		{@html proficiency}
	</MiniCard>
{/snippet}
<ExpandableListSection class="border-l-orange-500" legendClass={{}} name="languages">
	{@render item("swedish", "native")}
	{@render item("french", `C1 input<br>B2 output`, true)}
	{@render item("english", "C2")}
</ExpandableListSection>
