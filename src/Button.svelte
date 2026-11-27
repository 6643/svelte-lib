<script lang="ts">
	import ButtonIcon from './ButtonIcon.svelte';
	import ButtonText from './ButtonText.svelte';
	import ButtonFilled from './ButtonFilled.svelte';
	import ButtonOutlined from './ButtonOutlined.svelte';
	import type { ButtonProps } from './buttonTypes.ts';

	let { mode, ...props }: ButtonProps = $props();
</script>

{#if mode === 'icon'}
	<ButtonIcon {...props} />
{:else if mode === 'text'}
	<ButtonText {...props} />
{:else if mode === 'filled'}
	<ButtonFilled {...props} />
{:else}
	<ButtonOutlined {...props} />
{/if}
