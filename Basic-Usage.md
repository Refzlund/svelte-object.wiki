<br>

## 👉 Basic Usage

At its most basic, `svelte-object` bind stores together, to create a unified reactive system.<br>
This is what allows us to have a nested Object/Array.

HTML tags such as `input` does not have a store associated — where as, when writing a component, you'll have a `valueStore`

For input-fields, we therefore provide `use:bind`

> Note: The `use:bind='property'` and `bind='property'` is an [upcoming feature](https://github.com/Refzlund/svelte-object/issues/4)

```html
<script lang='ts'>
    import { Object, bind } from 'svelte-object'
</script>

<Object let:store>
    <input use:bind='property' />
    <!--- OR --->
    <input use:bind={[store, s => s.property]} />
</Object>
```

And for **your component** we provide a name or bind

```html
<Object let:store>
    <Input name='property' />
    <!--- OR --->
    <Input bind='property' />
    <!--- OR --->
    <Input bind={[store, s => s.property]} />
</Object>
```

<br>
<br>

### Nesting





<!-- Footer -->

<br><br><br>

<h1/>

<div align='center'><a href='https://github.com/Refzlund/svelte-object'><img src='https://github.com/Refzlund/svelte-object/blob/master/logo.png' width=200></img></a></div>

<br><br><br><br><br>
