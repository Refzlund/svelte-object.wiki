<br>

<h2>👉 Basic Usage
<br><sup><sub>           <a href='https://svelte.dev/repl/a750718bed5a4a0eac9085b90b1adc3e?version=4.2.0' target="_blank" rel="noopener noreferrer">Svelte REPL</a></sub></sup>
</h2>

At its most basic, <a href='https://github.com/Refzlund/svelte-object'>svelte-object<a> uses Svelte- Runes and Context API to create a reactive object like structure between components.

This is what allows us to nest Objects, Arrays and Values.

<br>

##

Simply use `bind:value` as you do with your everyday Svelte, and provide a name.

```html
<script lang='ts'>
    import { Object } from 'svelte-object'
    import Input from '$components'

    let pets = []
    let object

    function onSubmit(value) { ... }
    
</script>

<Object bind:this={object} {onSubmit}>
    <Input name='owner'> Owners name </Input>
    <Array name='pets' bind:value={pets}>
        {#snippet item(prop)}
            <Object name={prop.index}>
                <Input name='age' type='number'> name </Input>
                <Input name='age' type='number'> Age </Input>
            </Object>
        {/snippet}
    </Array>
</Object>
<Button onclick={() => pets.push({})}> Add pet </Button>
<Button onclick={() => object.submit()}> Send </Button>
```



<!-- Footer -->

<br><br><br>

<h1/>

<div align='center'><a href='https://github.com/Refzlund/svelte-object'><img src='https://github.com/Refzlund/svelte-object/blob/master/logo.png' width=200></img></a></div>

<br><br><br><br><br>
