**VERSION:** All at V2.0

Welcome to the documentation for WyvernJS. Please see the side panel for docs regarding the four modules, below is a quickstart.

## Quickstart and Install
Just download the files in `/main` include whichever features you like (no need for all four) as either `ES modules` or just plain `<script>` tags.

**NPM:**
```cmd
npm i @mchen_dragon/wyvernjs
```
> [!NOTE]
> See below for compatibility with NodeJS.

**Browser CDN:**
```html
<!-- script tags for browser -->
<script src="https://cdn.jsdelivr.net/npm/@mchen_dragon/wyvernjs@1.0.0/main/diwu.js"></script>
<script src="https://cdn.jsdelivr.net/npm/@mchen_dragon/wyvernjs@1.0.0/main/tianfeng.js"></script>
<script src="https://cdn.jsdelivr.net/npm/@mchen_dragon/wyvernjs@1.0.0/main/firewyrm.js"></script>
<script src="https://cdn.jsdelivr.net/npm/@mchen_dragon/wyvernjs@1.0.0/main/shuihu.js"></script>

<!-- or all at once -->
<script src="https://cdn.jsdelivr.net/npm/@mchen_dragon/wyvernjs@1.0.0/main/wyvern.js"></script>
```

```js
// ES module imports
import {dw, diwu} from 'https://cdn.jsdelivr.net/npm/@mchen_dragon/wyvernjs@1.0.0/main/diwu.js';
import {tf, tianfeng} from 'https://cdn.jsdelivr.net/npm/@mchen_dragon/wyvernjs@1.0.0/main/tianfeng.js';
import {fw, firewyrm} from 'https://cdn.jsdelivr.net/npm/@mchen_dragon/wyvernjs@1.0.0/main/firewyrm.js';
import {sh, shuihu} from 'https://cdn.jsdelivr.net/npm/@mchen_dragon/wyvernjs@1.0.0/main/shuihu.js';

// All at once
import {dw, diwu, tf, tianfeng, fw, firewyrm, sh, shuihu} from 'https://cdn.jsdelivr.net/npm/@mchen_dragon/wyvernjs@1.0.0/main/wyvern.js';
```

Then initialize them:
```js
dw.init()
// accepts params like {on:false, off:false, once:false} to turn off the event shorthands

tf.init()
// accepts two params: (context, options). Context defaults to window,
// but you can have tf populate something else, e.g. tf itself to avoid
// polluting window.
// options can disable unwanted features, like exposing body to window:
// {bodyInWindow: false}
```