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
<sup><a href='https://github.com/Refzlund/svelte-object/wiki/Value.svelte'>Value.svelte documentation</a> (recommended read)</sup>

Jump to [Storeless Component](https://github.com/Refzlund/svelte-object/wiki/Component-Usage#storeless-component)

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

### Validating, formatting etc.

[`valueStore`](https://github.com/Refzlund/svelte-object/wiki/valueStore) handles theese goodies:

    [`store.prechange((v) => {...})`](https://github.com/Refzlund/svelte-object/wiki/valueStore#storeprechange--formatting-the-store-value-on-change) for formatting<br>
    [`store.onValidate((opts) => {...})`](https://github.com/Refzlund/svelte-object/wiki/valueStore#storeonvalidate--store-validationsvelte-repl) for validation

To show the error/warning, you can access a Writable at
```ts
    const error = store.error
    const warning = store.warning

    ...

{#if $error || $warning}
    ...
```
<sup><a href='https://github.com/Refzlund/svelte-object/wiki/Value.svelte'> Or get it from <code>&lt;Value let:error /&gt;</code> </a></sup>


<br>


### Storeless Component

If you want to simplify things, that's okay!

You can use `getParentStore` with a combination of `use:bind`:

```html
<script lang='ts'>
    import { getParentStore, bind } from 'svelte-object'

    /** Property name */
    export let name: string | undefined = undefined

    /** Object / Array, id attribute */
    export let parent: string | undefined = undefined

    $: parentStore = getParentStore(parent)
</script>

<input use:bind={[parentStore, s => s[name]]}>
```


<!-- Footer -->

<br><br><br>

<h1/>

<div align='center'><a href='https://github.com/Refzlund/svelte-object'><img src='https://github.com/Refzlund/svelte-object/blob/master/logo.png' width=200></img></a></div>

<br><br><br><br><br>