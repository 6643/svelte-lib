<script lang="ts">
	import InputNumberField from './InputNumberField.svelte';
	import type { NumberInputProps } from './inputTypes.ts';

	type Props = Omit<NumberInputProps, 'mode'>;
	let { value = $bindable(0), ...props }: Props = $props();
</script>

<InputNumberField bind:value {...props} />
