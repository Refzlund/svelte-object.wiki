<br>

<h2>👉 Basic Usage
<br><sup><sub>           <a href='https://svelte-5-preview.vercel.app/#H4sIAAAAAAAACpVTTY-bMBD9KyNaCago3CNDm0MP20MjdaW9LD3wMUm8NbZlm7QrxH-vxiaBbbtSyyGEmffm880UHblAG-0ep0g2A0a7aK91lEXuWdOHvaBwGGWRVaPpyMJsZ7h2IBp5KmNn46qWAAB80Mo4eAeNhTs4GjVAHNjvVfuEnYtf4O6kHt0Cywv_lQd4XMuAFOhAo7NQwlvrGofJ47d0dYWoBK5d7RbLip3m1Hs8_jjKznElQcn7sR24Sy6NGDGFCTolrRKYC3VKAjW3stH2rK6gFOYQpZasCN1XlJbd5QdfA7Rc9jt35racQlVzMHm-t80wXVPPy8BYGAFNvYzVD4kmruBAb-uNwMJYbvB8b0zzvBBoMPGLLGS5xqZnemMl1xodcIdDoo3S6by6l5hLBz7oRJicyx5_bgOt6E3B9BtXfyv0VUpzwhhIV2Usx6H1_e5Pr9FZcS1u21Ox9LQ0QiA_lYp2syGwdnTO77sTvPteTkkKZeXllOvRnkkecwX7vicbsCLgX2eGveY2qIe49yj7LbGWTFfwFZvO8QtmoI7QqdFYalAvfoPV9Pn-8CW3znB54sfnRLVPGchRiAxiailOZ1YQsJZRFg2q50eOfbRzZsQ5u12pH9n_3ikdxL_caTinCbozF71Bmfm1ZeCVRidGumtagUmaQZ7nBq2DmRykIJssl_f7tTx4-qpZmBYuqa12q2CveW-ipQtnPb_AaHHnVRoWcZCfpEOzmlsxmodG8L6hc68Cs3ZMNC2KCqaPBmWP5pbhQ56kM7Ai-G_w1qz_uZfwtmoaxrwAWNHzSyh_o03Sou-2-nOH3-ZfIBppLnUFAAA=' target="_blank" rel="noopener noreferrer">Svelte REPL</a></sub></sup>
</h2>

At its most basic, <a href='https://github.com/Refzlund/svelte-object'>svelte-object<a> uses Svelte- Runes and Context API to create a reactive object like structure between components.

This is what allows us to nest Objects, Arrays and Values.

<br>

##

Simply use `bind:value` as you do with your everyday Svelte, and provide a name.

In this example, I have a component `Input` which I imagine most of us will have. However you can also do `<input bind:value={obj.name}>` if that rocks your boat.

```html
<script lang='ts'>
    import * as I from 'svelte-object'
    import Input from './Input.svelte'

    let pets = $state([])
    let object
	
    function onSubmit(value) { ... }
    
</script>

<I.Object bind:this={object} {onSubmit}>
    <Input name='owner'> Owners name </Input>
    <I.Array name='pets' bind:value={pets}>
        {#snippet item(prop)}
            <I.Object name={prop.index}>
                <Input name='name'> name </Input>
                <Input name='age' type='number'> Age </Input>
            </I.Object>
        {/snippet}
    </I.Array>
</I.Object>
<button onclick={() => pets.push({})}> Add pet </button>
<button onclick={() => object.submit()}> Send </button>
```



<!-- Footer -->

<br><br><br>

<h1/>

<div align='center'><a href='https://github.com/Refzlund/svelte-object'><img src='https://github.com/Refzlund/svelte-object/blob/master/logo.png' width=200></img></a></div>

<br><br><br><br><br>
