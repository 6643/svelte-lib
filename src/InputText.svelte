<script lang="ts">
	import InputTextField from './InputTextField.svelte';
	import type { TextInputProps } from './inputTypes.ts';

	type Props = Omit<TextInputProps, 'mode'>;
	let { value = $bindable(''), right, ...props }: Props = $props();
</script>

<InputTextField mode="text" bind:value rightSlot={right} {...props} />
