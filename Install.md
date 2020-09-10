# How to setup the indexed-pdb?

Clearly you can't use indexedDB in the node environment. But if you want to emulate the behavior in the NodeJs environment then you can use **[fake-indexeddb](https://www.npmjs.com/package/fake-indexeddb)**

We currently do not support the emulation in the NodeJs environment and I don't think you should use **fake-indexeddb** in nodeJs env.

## Setting up in WebApp

Using **indexed-pdb** in the web app ( Angular, React, or Vue.js ) is pretty straight forward.

`npm i indexed-pdb`

After installing it from the npm registry just import it into your working project

` import { openDB } from 'indexed-pdb' `

## Using Directly In a browser

### Using the modules method directly via unpkg:

```JavaScript

<script type="module">
  import { openDB} from 'https://unpkg.com/indexed-pdb?module';

  async function doDatabaseStuff() {
    const db = await openDB(…);
  }
</script>

```

### Using external script reference
```JavaScript
<script src="https://unpkg.com/indexed-pdb@1.0.10/build/iife/index-min.js"></script>
<script>
  async function doDatabaseStuff() {
    const db = await ipdb.openDB(…);
  }
</script>
```
> Make sure to use the correct and latest version of indexed-pdb in **unpkg** URL





