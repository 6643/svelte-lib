<script lang="ts">
	import InputCheckField from './InputCheckField.svelte';
	import type { CheckInputProps } from './inputTypes.ts';

	type Props = Omit<CheckInputProps, 'mode'>;
	let { checked = $bindable(), label, disabled }: Props = $props();
</script>

<InputCheckField kind="checkbox" {label} bind:checked {disabled} />
