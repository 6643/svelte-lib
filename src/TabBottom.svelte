<script lang="ts">
	import TabBase from './TabBase.svelte';
	import type { TabProps } from './tabTypes.ts';

	type Props = Omit<TabProps, 'mode'>;
	let props: Props = $props();
</script>

<TabBase mode="bottom" {...props} />
