<script lang="ts">
	import Card from "#lib/components/Card.svelte";
	import ExternalLink from "#lib/components/ExternalLink.svelte";
	import CodeIcon from "@iconify-svelte/lucide/code";
	import PaletteIcon from "@iconify-svelte/lucide/palette";
	import LanguagesIcon from "@iconify-svelte/lucide/languages";
	import MusicIcon from "@iconify-svelte/lucide/music";
	import avatar from "#lib/assets/bioavatar.png";
	import BioSection from "./BioSection.svelte";
	import ProjectsSection from "../ProjectsSection.svelte";
	import ExpandableListSection from "../ExpandableListSection.svelte";

	const DESCRIPTION =
		"hai, im jackie~ :3\ni'm an 18 year old bisexual femboy :3c\ni like programming, linguistics, drawing, and music! :D";
</script>

<svelte:head>
	<link rel="icon" href={avatar} />
	<title>jackssrt</title>
	<meta name="og:title" content="jackssrt" />
	<meta name="description" content={DESCRIPTION} />
	<meta name="og:description" content={DESCRIPTION} />
	<meta name="og:image" content={avatar} />
	<meta
		name="keywords"
		content="femboy, bisexual, programming, programmer, drawing, linguistics, music"
	/>
	<meta name="author" content="jackssrt" />
	<link rel="canonical" href="https://jackssrt.com/bio" />
	<meta name="og:url" content="https://jackssrt.com/bio" />
	<meta name="robots" content="noindex" />
</svelte:head>

<BioSection gradientClass="bg-linear-to-b from-fuchsia-500 to-sky-500">
	{#snippet title()}
		<h1 class="text-2xl font-bold">jackieee <span class="font-normal">:3</span></h1>
	{/snippet}
	<enhanced:img
		class="absolute top-0 right-0 h-24 w-24 border-r-2 border-white p-1"
		src="#lib/assets/bioavatar.png"
		alt="my profile picture"
	></enhanced:img>
	<p>
		hai :D im jack :3 <br />18,
		<span
			title="i like both :3"
			class="bg-linear-120 from-[#D70070] via-[#9C4E97] to-[#0035A9] bg-clip-text text-transparent decoration-0"
			>bisexual</span
		>
		<span
			title="i- uh like being cute and wearing feminine clothes qwq"
			class="bg-[linear-gradient(120deg,#d560a8,#e5aece,white,#56cff8,white,#e5aece,#d560a8)] bg-clip-text text-transparent decoration-0"
			>femboy</span
		>~
	</p>
	{#snippet buttons()}
		<Card href="https://discord.com/users/304603833248514048" class="">discord</Card>
		<Card href="https://mstdn.party/@jackssrt" class="" rel="me">mastodon</Card>
	{/snippet}
</BioSection>
<BioSection class="border-l-red-500" title="programming">
	{#snippet icon()}
		<CodeIcon />
	{/snippet}
	<ProjectsSection class="border-l-red-500" />
</BioSection>
<BioSection class="border-l-orange-500" title="linguistics">
	{#snippet icon()}
		<LanguagesIcon />
	{/snippet}
	<p>i like languages a lot especially grammar c:<br />ex 1000+ streak on duolingo</p>
	<ul>
		<li>swedish: native</li>
		<li>english: C2</li>
		<li>french: C1 input, B2 output :c</li>
	</ul>
</BioSection>
<BioSection class="border-l-violet-500" title="drawing">
	{#snippet icon()}
		<PaletteIcon />
	{/snippet}
	<p>
		i draw digitally with
		<ExternalLink href="https://krita.org/" class="text-violet-500">krita</ExternalLink>
		sometimes<br />
		art page wip c.c
	</p>
</BioSection>
{#snippet item(
	url: `https://musicbrainz.org/release/${string}`,
	name: string,
	artist: string,
	cover: string
)}
	<Card href={url} class="flex flex-row gap-1 border-b-white p-2">
		<enhanced:img src={cover} alt="album cover" class="h-24 w-24"></enhanced:img>
		<div class="flex flex-col">
			<span>{name}</span>
			<span class="text-sm group-hover:font-normal">{artist}</span>
		</div>
	</Card>
{/snippet}
<BioSection class="border-l-emerald-500" title="music">
	{#snippet icon()}
		<MusicIcon />
	{/snippet}
	<p>
		i've been listening to music since i was a kid,<br />i am quite literally always listening to
		something...<br />and recently i've started archiving the music i listen to<br />i have about 3
		200 tracks from 500 albums :D<br />
	</p>
	<ExpandableListSection class="border-l-emerald-500" name="some of my favorite albums">
		{@render item(
			"https://musicbrainz.org/release/72ffb467-8ba6-4a44-bd3b-fd5bf40fbfaa",
			"Le bleu a des yeux",
			"Rêves",
			"https://coverartarchive.org/release/72ffb467-8ba6-4a44-bd3b-fd5bf40fbfaa/36426784811.jpg"
		)}
		{@render item(
			"https://musicbrainz.org/release/ada3880b-7522-47cc-b526-81d2aadb5a4a",
			"CHASER",
			"femtanyl",
			"https://coverartarchive.org/release/ada3880b-7522-47cc-b526-81d2aadb5a4a/36728337154.png"
		)}
		{@render item(
			"https://musicbrainz.org/release/878cf95a-1ed9-4eea-911b-b054059d79b4",
			"Identity",
			"Geoxor",
			"https://beta.geoxor.moe/covers/identity.png"
		)}
		{@render item(
			"https://musicbrainz.org/release/c4292ea2-40be-4d7b-af0a-5b83c59b05d9",
			"NODA: le monde et les humains",
			"Ptite Soeur",
			"https://coverartarchive.org/release/c4292ea2-40be-4d7b-af0a-5b83c59b05d9/46319086084.jpg"
		)}
		{@render item(
			"https://musicbrainz.org/release/eec646e4-d4ae-4108-abe2-ce6fe7841f5c",
			"Dreams",
			"Geoxor",
			"https://coverartarchive.org/release/eec646e4-d4ae-4108-abe2-ce6fe7841f5c/43750138015.jpg"
		)}
		{@render item(
			"https://musicbrainz.org/release/2c9fdecb-1358-4c71-bbe2-49ee760c5bac",
			"PASSENGERPRINCESS",
			"passengerprincess",
			"https://coverartarchive.org/release/2c9fdecb-1358-4c71-bbe2-49ee760c5bac/43557037433.jpg"
		)}
	</ExpandableListSection>
</BioSection>
