<!-- Header -->

<br>

## `valueStore`


<!-- Content -->

```ts
import { valueStore } from 'svelte-object'

const store = valueStore(initialValue)
```

It's a writable store that
<br><a href='https://github.com/Refzlund/svelte-object/wiki/valueStore#bidirectional-binding'><b>    1.  </b></a> can be bidirectionally bound to nearest `Object` / `Array` parent
<br><a href='https://github.com/Refzlund/svelte-object/wiki/valueStore#storeprechange--formatting-the-store-value-on-change'><b>    2.  </b></a> can be formatted when value changed
<br><a href='https://github.com/Refzlund/svelte-object/wiki/valueStore#storeonvalidate--store-validationsvelte-repl'><b>    3.  </b></a> can have validation


<br>


### Bidirectional binding

Bidirectional means when this store updates, the parent store will also be updated, and vice versa.

By using `store.setName(name: string)` the store can be bound to the nearest parent.

`store.setParent(parentId: string)` will instead of using the nearest parent, use a parent with the given `id` attribute.


<br><br>


### `store.prechange` — formatting the store value on change

Its name "pre-change" indicates this is run **before a change**.<br>
The returned value from this function will therefore be the formatted value.

So we can force the behaviour of our `valueStore`, by running a function.

For instance, if our store has a `min` value — we can format it using `store.prechange`:

```ts
export let min: number | undefined = undefined

store.prechange = (v) => {
	if(v === undefined)
		return
	if(min !== undefined && v < min)
		v = min

	return v
}

// If `min` changes, we update the store — which will run the prechange logic
$: store.update(), min
```



<br><br>



<h3>
<code>store.onValidate</code> — store validation
<br><sub><a href=''>Svelte REPL</a></sub>
</h3>


To validate a store, you can use<br>
```ts
store.validate()

validate(trigger: 'forced' | 'change' | 'blur' = 'forced')
```

`trigger` will indicate what triggered the validation. `'forced'` will be interpreted as both `'change'` and `'blur'`<br>

> **Note**  
> You can update ALL `valueStore`s in an `Object` or `Array` by ex.
> ```html
> <Object let:store>
>     ...
>     store.validate()
> ```

<br>

To create validation, **set** `store.onValidate` to your validation method:

```ts

store.onValidate = (ValidationEvent) => { ... return error(...) }

type ValidationEvent = {
	trigger: { blur: boolean, change: boolean }
	value: T
	error(
		errorMessage: string,
		show?: (value: T) => boolean,
		update?: (value: T) => string
	)
	warning(
		warningMessage: string,
		show?: (value: T) => boolean,
		update?: (value: T) => string
	)
}
```

These are called when the store value updates: <br><br>

`show?: (value: T) => boolean` the error will show as long as this returns `true`<br>
ex: `(value) => value < min`

`update?: (value: T) => string` the error message will be updated to the returned string<br>
ex: `(value) => (value.length - min) + ' over character limit'`

<br>

To trigger `store.validate('blur')` you may attach it to an element:

```html
<input on:blur={() => store.validate('blur')} />
```

<br>

#### Accessing the error and warning

The `store.error` and `store.warning` are `Writable<{ message: string, show?: ..., update?: ... }>`

The values of the stores are emitted from `<Value let:error let:warning>`

So you can show them like

```html
<Value let:error let:warning>
    {#if error}
        <span>{error.message}</span>
...
```

<!-- Footer -->

<br><br><br>

<h1/>

<div align='center'><a href='https://github.com/Refzlund/svelte-object'><img src='https://github.com/Refzlund/svelte-object/blob/master/logo.png' width=200></img></a></div>

<br><br><br><br><br>