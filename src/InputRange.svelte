<script lang="ts">
	import InputRangeField from './InputRangeField.svelte';
	import type { RangeInputProps } from './inputTypes.ts';

	type Props = Omit<RangeInputProps, 'mode'>;
	let { value = $bindable(0), ...props }: Props = $props();
</script>

<InputRangeField bind:value {...props} />
