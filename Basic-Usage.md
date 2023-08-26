<br>

<h2>👉 Basic Usage
<br><sup><sub>           <a href='https://svelte.dev/repl/a750718bed5a4a0eac9085b90b1adc3e?version=4.2.0' target="_blank" rel="noopener noreferrer">Svelte REPL</a></sub></sup>
</h2>
At its most basic, <a href='https://github.com/Refzlund/svelte-object'>svelte-object<a> bind stores together, to create a unified reactive system. <br>
This is what allows us to have a nested Object/Array.
<br><br>
HTML tags such as <code>input</code> does not have a store associated — where as, when writing a component, you'll have a <code>valueStore</code>

<br>

##

For input-fields, we can provide a `use:bind` or `use:store`

```html
<script lang='ts'>
    import { Object, bind } from 'svelte-object'
</script>

<Object let:store>
    <input use:store={'property'} />
    <!--- OR --->
    <input use:bind={[store, s => s.property]} />
</Object>
```

##

And for **[your component](https://github.com/Refzlund/svelte-object/wiki/Component-Usage)** we provide a name or bind

```html
<Object>
    <Input name='property' />
    <!--- OR --->
    <Input bind={[store, s => s.property]} />
</Object>
```

<br>

### Nesting & Arrays

Like an object, nest things as needed

```html
<Object>
    <Array name='someArray' let:value>
        {#each value as item, k}
            <Object let:store name={k}>
                <input use:store={'name'} />
                <input use:store={'age'} type='number' />
            </Object>
            <button on:click={() => value.removeByIndex(k)}> Remove {item.name} </button>
        {/each}
        <button on:click={() => value.push({})}> Add item </button>
    </Array>
</Object>
```




<!-- Footer -->

<br><br><br>

<h1/>

<div align='center'><a href='https://github.com/Refzlund/svelte-object'><img src='https://github.com/Refzlund/svelte-object/blob/master/logo.png' width=200></img></a></div>

<br><br><br><br><br>
