<script lang="ts">
	import ButtonBase from './ButtonBase.svelte';
	import type { ButtonProps } from './buttonTypes.ts';

	type Props = Omit<ButtonProps, 'mode'>;
	let props: Props = $props();
</script>

<ButtonBase mode="outlined" {...props} />
