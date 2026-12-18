<script lang="ts" module>
	export const CLASSES = {
		programming: "before:bg-sky-500",
		tech: "before:bg-emerald-500"
	};
	export type CertType = keyof typeof CLASSES;
	export const CERT_TYPES = Object.keys(CLASSES) as CertType[];
</script>

<script lang="ts">
	import Cert from "./Cert.svelte";
	import ExpandableListSection from "./../ExpandableListSection.svelte";
</script>

<ExpandableListSection legendClass={CLASSES} class="border-violet-500" name="certs">
	<Cert
		name="Javascript"
		version="v9"
		type="programming"
		href="https://www.freecodecamp.org/certification/jackssrt/javascript-v9"
		source="freecodecamp.org"
	/>
	<Cert version="Syllabus 6.0" name="ECDL" type="tech" source="ICDL" />
</ExpandableListSection>
