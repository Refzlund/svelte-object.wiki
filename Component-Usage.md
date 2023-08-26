<!-- Header -->

<br>

<h2>⭐ Component Usage
<br><sup><sub>           <a href='https://svelte.dev/repl/a750718bed5a4a0eac9085b90b1adc3e?version=4.2.0' target="_blank" rel="noopener noreferrer">Svelte REPL</a></sub></sup>
</h2>


<!-- Content -->


Your component is pretty simple!

```html
<script lang='ts'>
	import { Value, valueStore } from 'svelte-object'

	type T = string | undefined      // Type of our store

	export let value: T = undefined  // Initial value
	export const store = valueStore<T>(value)
</script>

<Value {store} {...$$restProps}>
	<input bind:value={$store} />
	<!-- OR -->
	<input use:bind={store} />
</Value>
```
<sup><a href='https://github.com/Refzlund/svelte-object/wiki/Value.svelte'>Value.svelte documentation</a></sup>

<br>

#### Typing `$$restProps` 

... However, `$$restProps` needs to be typed. We do this by using the type `ValueProps`

```html
<script lang='ts'>
	import { Value, valueStore, type ValueProps } from 'svelte-object'

	type T = string | undefined
	type Bind = $$Generic

	interface $$Props extends ValueProps<T, Bind> {
		// Your existing props goes here
		value: T
	}

	export let value: T = undefined
	export const store = valueStore<T>(value)
</script>

<Value {store} {...$$restProps}>
	<input bind:value={$store} />
</Value>
```
<sup><a href='https://github.com/dummdidumm/rfcs/blob/ts-typedefs-within-svelte-components/text/ts-typing-props-slots-events.md#typing-props'>Read more about <code>$$Generic</code> and <code>$$Props</code></a></sup>

<br>

### Pre-change

We can force the behaviour of our `valueStore`, by running a function.

For instance, if our store can only be a number — we can format it using `store.prechange`:

```html
<script lang='ts'>
	import { valueStore, Value, type ValueProps } from 'svelte-object'

	type T = number | undefined
	type B = $$Generic
	interface $$Props extends ValueProps<T, B> {
		value?: T
		min?: number | undefined
	}

	export let value: T = undefined
	export const store = valueStore<T>(value)
	
	export let min: number | undefined = undefined

	const elements = {
		input: undefined as HTMLInputElement | undefined
	}

	store.prechange = (v) => {
		if(!v) return
		if(min && v < min)
			v = min

		if(elements.input)
			elements.input.value = v.toString()
		return v
	}

	// If `min` changes, we update the store — which will run the prechange logic
	$: store.update(), min
</script>
```


<!-- Footer -->

<br><br><br>

<h1/>

<div align='center'><a href='https://github.com/Refzlund/svelte-object'><img src='https://github.com/Refzlund/svelte-object/blob/master/logo.png' width=200></img></a></div>

<br><br><br><br><br>