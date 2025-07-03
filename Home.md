**VERSION:** All at V2.0

Welcome to the documentation for WyvernJS. Please see the side panel for docs regarding the four modules, below is a quickstart.

## Quickstart
Just download the files in `/main` include whichever features you like as either `ES modules` or just plain `<script>` tags.

> [!NOTE]
> No CDNs are supported so far. Straight download is the only option currently. 

```html
<!-- script tags for browser -->
<script src="diwu.js"></script>
<script src="tianfeng.js"></script>
<script src="firewyrm.js"></script>
<script src="shuihu.js"></script>
```

```js
// ES module imports
import {dw, diwu} from 'diwu.js';
import {tf, tianfeng} from 'tianfeng.js';
import {fw, firewyrm} from 'firewyrm.js';
import {sh, shuihu} from 'shuihu.js';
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