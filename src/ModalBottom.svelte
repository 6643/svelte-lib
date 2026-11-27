<script lang="ts">
	import ModalBase from './ModalBase.svelte';
	import type { ModalProps } from './modalTypes.ts';

	type Props = Omit<ModalProps, 'mode'>;
	let { open = $bindable(false), ...props }: Props = $props();
</script>

<ModalBase mode="bottom" bind:open {...props} />
