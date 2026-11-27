<script lang="ts">
	import InputTextField from './InputTextField.svelte';
	import type { TextAreaInputProps } from './inputTypes.ts';

	type Props = Omit<TextAreaInputProps, 'mode'>;
	let { value = $bindable(''), ...props }: Props = $props();
</script>

<InputTextField mode="textarea" bind:value {...props} />
