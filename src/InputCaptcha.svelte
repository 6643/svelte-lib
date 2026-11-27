<script lang="ts">
	import InputCaptchaField from './InputCaptchaField.svelte';
	import type { CaptchaInputProps } from './inputTypes.ts';

	type Props = Omit<CaptchaInputProps, 'mode'>;
	let { value = $bindable(''), ...props }: Props = $props();
</script>

<InputCaptchaField bind:value {...props} />
