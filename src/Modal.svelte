<script lang="ts">
	import ModalBottom from './ModalBottom.svelte';
	import ModalTop from './ModalTop.svelte';
	import ModalLeft from './ModalLeft.svelte';
	import ModalRight from './ModalRight.svelte';
	import type { ModalProps } from './modalTypes.ts';

	let { mode, open = $bindable(false), ...props }: ModalProps = $props();
</script>

{#if mode === 'bottom'}
	<ModalBottom bind:open {...props} />
{:else if mode === 'top'}
	<ModalTop bind:open {...props} />
{:else if mode === 'left'}
	<ModalLeft bind:open {...props} />
{:else}
	<ModalRight bind:open {...props} />
{/if}
