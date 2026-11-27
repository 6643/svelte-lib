<script lang="ts">
	import InputTextField from './InputTextField.svelte';
	import type { PasswordInputProps } from './inputTypes.ts';

	type Props = Omit<PasswordInputProps, 'mode'>;
	let { value = $bindable(''), right, ...props }: Props = $props();
</script>

<InputTextField mode="password" bind:value rightSlot={right} {...props} />
