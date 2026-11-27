<script lang="ts">
	import InputText from './InputText.svelte';
	import InputTextarea from './InputTextarea.svelte';
	import InputPassword from './InputPassword.svelte';
	import InputEmail from './InputEmail.svelte';
	import InputTel from './InputTel.svelte';
	import InputNumber from './InputNumber.svelte';
	import InputRange from './InputRange.svelte';
	import InputCheckbox from './InputCheckbox.svelte';
	import InputRadio from './InputRadio.svelte';
	import InputCaptcha from './InputCaptcha.svelte';
	import type { InputProps } from './inputTypes.ts';

	// 三种绑定值共用一套 $bindable: 由 mode 决定实际用哪个
	let {
		value = $bindable(),
		checked = $bindable(),
		group = $bindable(),
		...props
	}: InputProps = $props();

	// 联合类型按 mode 收窄: 每个分支拿到自己的完整 props, 模板里不再出现类型断言
	const rangeProps = $derived(props.mode === 'range' ? props : undefined);
	const textProps = $derived(
		props.mode === 'text' || props.mode === 'password' || props.mode === 'email' || props.mode === 'tel'
			? props
			: undefined
	);
	const textAreaProps = $derived(props.mode === 'textarea' ? props : undefined);
	const numberProps = $derived(props.mode === 'number' ? props : undefined);
	const checkProps = $derived(props.mode === 'checkbox' ? props : undefined);
	const radioProps = $derived(props.mode === 'radio' ? props : undefined);
	const captchaProps = $derived(props.mode === 'captcha' ? props : undefined);

	// 绑定值统一成子组件需要的类型, 未绑定时给该形态的合理初值.
	const stringValue = $derived(typeof value === 'string' ? value : String(value ?? ''));
	const numericValue = $derived(typeof value === 'number' ? value : 0);
</script>

{#if rangeProps}
	<InputRange
		label={rangeProps.label}
		bind:value={() => numericValue, (next) => (value = next)}
		min={rangeProps.min}
		max={rangeProps.max}
		step={rangeProps.step}
		unit={rangeProps.unit}
		left={rangeProps.left}
		right={rangeProps.right}
	/>
{:else if numberProps}
	<InputNumber
		label={numberProps.label}
		bind:value={() => numericValue, (next) => (value = next)}
		readonly={numberProps.readonly}
		min={numberProps.min}
		max={numberProps.max}
		step={numberProps.step}
		validate={numberProps.validate}
	/>
{:else if checkProps}
	<InputCheckbox label={checkProps.label} bind:checked disabled={checkProps.disabled} />
{:else if radioProps}
	<InputRadio
		label={radioProps.label}
		value={stringValue}
		bind:group
		disabled={radioProps.disabled}
		name={radioProps.name}
	/>
{:else if captchaProps}
	<InputCaptcha
		label={captchaProps.label}
		bind:value={() => stringValue, (next) => (value = next)}
		length={captchaProps.length}
		disabled={captchaProps.disabled}
		pattern={captchaProps.pattern}
	/>
{:else if textAreaProps}
	<InputTextarea
		label={textAreaProps.label}
		bind:value={() => stringValue, (next) => (value = next)}
		readonly={textAreaProps.readonly}
		minLen={textAreaProps.minLen}
		maxLen={textAreaProps.maxLen}
		validate={textAreaProps.validate}
		row={textAreaProps.row}
	/>
{:else if textProps}
	{#if textProps.mode === 'text'}
		<InputText
			label={textProps.label}
			bind:value={() => stringValue, (next) => (value = next)}
			readonly={textProps.readonly}
			minLen={textProps.minLen}
			maxLen={textProps.maxLen}
			left={textProps.left}
			right={textProps.right}
			validate={textProps.validate}
		/>
	{:else if textProps.mode === 'password'}
		<InputPassword
			label={textProps.label}
			bind:value={() => stringValue, (next) => (value = next)}
			readonly={textProps.readonly}
			minLen={textProps.minLen}
			maxLen={textProps.maxLen}
			left={textProps.left}
			right={textProps.right}
			validate={textProps.validate}
		/>
	{:else if textProps.mode === 'email'}
		<InputEmail
			label={textProps.label}
			bind:value={() => stringValue, (next) => (value = next)}
			readonly={textProps.readonly}
			minLen={textProps.minLen}
			maxLen={textProps.maxLen}
			left={textProps.left}
			right={textProps.right}
			validate={textProps.validate}
		/>
	{:else}
		<InputTel
			label={textProps.label}
			bind:value={() => stringValue, (next) => (value = next)}
			readonly={textProps.readonly}
			minLen={textProps.minLen}
			maxLen={textProps.maxLen}
			left={textProps.left}
			right={textProps.right}
			validate={textProps.validate}
			pattern={textProps.pattern}
		/>
	{/if}
{/if}
