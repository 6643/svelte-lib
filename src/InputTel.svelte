<script lang="ts">
	import InputTextField from './InputTextField.svelte';
	import type { TelInputProps } from './inputTypes.ts';

	type Props = Omit<TelInputProps, 'mode'>;
	let { value = $bindable(''), right, ...props }: Props = $props();
</script>

<InputTextField mode="tel" bind:value rightSlot={right} {...props} />
