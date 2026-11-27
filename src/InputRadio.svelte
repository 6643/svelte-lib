<script lang="ts">
	import InputCheckField from './InputCheckField.svelte';
	import type { RadioInputProps } from './inputTypes.ts';

	type Props = Omit<RadioInputProps, 'mode'>;
	let { group = $bindable(), label, value, disabled, name }: Props = $props();
</script>

<InputCheckField kind="radio" {label} {value} bind:group {disabled} {name} />
