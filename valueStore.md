### `value.prechange` — formatting the store value on change

Its name "pre-change" indicates this is run **before a change**.<br>
The returned value from this function will therefore be the formatted value.

So we can force the behaviour of our `valueStore`, by running a function.

For instance, if our store can only be a number — we can format it using `store.prechange`:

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