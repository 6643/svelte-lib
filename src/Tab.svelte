<script lang="ts">
	import TabBottom from './TabBottom.svelte';
	import TabTop from './TabTop.svelte';
	import TabLeft from './TabLeft.svelte';
	import TabMenu from './TabMenu.svelte';
	import TabNav from './TabNav.svelte';
	import type { TabProps } from './tabTypes.ts';

	let { mode, ...props }: TabProps = $props();
</script>

{#if mode === 'bottom'}
	<TabBottom {...props} />
{:else if mode === 'top'}
	<TabTop {...props} />
{:else if mode === 'left'}
	<TabLeft {...props} />
{:else if mode === 'menu'}
	<TabMenu {...props} />
{:else}
	<TabNav {...props} />
{/if}
