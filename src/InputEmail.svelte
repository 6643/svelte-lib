<script lang="ts">
	import InputTextField from './InputTextField.svelte';
	import type { EmailInputProps } from './inputTypes.ts';

	type Props = Omit<EmailInputProps, 'mode'>;
	let { value = $bindable(''), right, ...props }: Props = $props();
</script>

<InputTextField mode="email" bind:value rightSlot={right} {...props} />
