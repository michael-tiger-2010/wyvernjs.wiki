The TianFeng library (`tf`) provides utility functions for JSX-like DOM tree creation, state management, and common JavaScript tasks. By default, all methods are attached to `window` unless configured otherwise.

---

#### 🚩 **tf.init([context], [options])**
Initializes TianFeng utilities in the specified context.

**Parameters:**
- `context` (Object, *optional*): Target object for attaching utilities (default: `window`)
- `options` (Object, *optional*): Configuration flags for utilities:
  ```js
  {
    selector: boolean,       // DOM selector ($)
    setTask: boolean,        // Task scheduler
    persist: boolean,        // Persistent storage
    bodyInWindow: boolean,   // Shortcut to document.body
    query: boolean,          // URL query manager
    validate: boolean,       // Validation helpers
    conform: boolean,        // Input formatting
    fetchhelp: boolean,      // Fetch utilities
    safeJSON: boolean,       // JSON parsing
    throttle: boolean,       // Function throttling
    device: boolean,         // Device detection
    tree: boolean,           // DOM creation
    stores: boolean,         // State management
    async: boolean           // Async/Await Utils
  }
  ```
  *All options default to `true` if omitted.*

**Example:**
```js
tf.init(myApp, {persist: false, device: true});
```

---

### ✏️ **DOM Utilities**
Easy way to select elements. JQuery-like syntax.

#### **`$(selector: string): Element | NodeList`** (selector)
Enhanced DOM selector:
- `#id` → `getElementById()`
- `.class+` → `querySelectorAll()` (Use as a shortnhand. Not standard CSS.)
- `tag` → `querySelector()`

**Example:**
```js
$('#header');          // Single element
$('.item+');           // NodeList of matches
```

---

### ⏰ **Task Scheduling** (setTask)
A more fleshed-out `setInterval()`.

#### **`setTask(fn: function, delay: number, args?: Array, iterations?: number): Symbol`**
Improved `setInterval` with control object.

**Control Object:**
```js
{
  stop: () => void,     // Cancels the task
  iterations: number    // Total iterations
}
```

#### **`clearTask(id: Symbol): void`**
Cancels a scheduled task.

#### **`changeTask(id: Symbol, {delay: number}): void`**
Modifies task delay.

**Example:**
```js
const task = setTask(() => {
  console.log("Running!");
  if(this.iterations > 20){
    this.stop();
  }
}, 1000);

clearTask(task);  // Cancel task
```

---

### 📦 **Persistent Storage** (persist)
Proxy-based `localStorage` wrapper.

**Usage:**
```js
persist.user = {name: "John"};  // Auto-saves to localStorage
console.log(persist.user);      // Retrieves value
```

---

### 🔗 **URL Utilities** (query)
Query parameter manager.

**Methods:**
```js
query.page = 2;          // Sets ?page=2
console.log(query.page); // Reads value
delete query.page;       // Removes parameter
```

---

### ✅ **Validation** (validate)
Regex-based validators with auto-form binding.

**Methods:**
```js
validate.email("test@example.com");  // → true/false
validate.phone("+1234567890");       // → true/false
```

**Supported Types:**
`required`, `email`, `phone`, `alphabetic`, `numeric`, `password`, `url`, `creditCard`, `zipCode`, `date`

---

### ❎ **Input Formatting** (conform)
Formats input values.

**Methods:**
```js
conform.phone("1234567890");    // → "(123) 456-7890"
conform.date("2023-05-01");     // → "2023-05-01"
conform.email("Test@DOM.com");  // → "test@dom.com"
```

**Supported Types:** `phone`, `date`, `url`, `email`, `alphabetic`, `creditCard`, `simplePhone`

---

### 🫴 **Fetch Helpers** (fetchhelp)
Removes the extra `.then()` from `fetch()`.

#### **`fetchJson(url: string, options?: Object): Promise<Object>`**
Fetches and parses JSON. Rejects promise on error.

#### **`fetchText(url: string, options?: Object): Promise<string>`**
Fetches text response. Rejects promise on error.

#### **`fetchFresh(url: string, options?: Object): Promise<string>`**
Cache-busting fetch with `?refresh=timestamp`. Rejects promise on error.

---

### 🛟 **Safe JSON Parsing** (safeJSON)

#### **`safeParse(json: string): any`**
Returns parsed JSON or `"[Unparseable JSON]"` on error.

---

### ⏳ **Throttling** (throttle)

#### **`throttle(fn: function, delay: number, options?: {leading: boolean, trailing: boolean}): function`**
Creates a throttled function.

**Example:**
```js
window.addEventListener('resize', throttle(updateLayout, 100));
```

---

### 📱 **Device Detection** (device)
Live device/browser information.

**Properties:**
```js
isTouch: boolean,
touchPoints: number,

isDarkMode: boolean,
isLightMode: boolean,

isOffline: boolean,
connection: object: {
    effectiveType: navigator.connection.effectiveType,
    saveData: navigator.connection.saveData,
    downlink: navigator.connection.downlink,
    rtt: navigator.connection.rtt
} | void,

isMobile: boolean,
isDesktop: boolean,

browser: {
    isChrome: boolean,
    isFirefox: boolean,
    isSafari: boolean,
    isEdge: boolean,
    isIE: boolean
},

os: {
    isWindows: boolean,
    isMac: boolean,
    isLinux: boolean,
    isiOS: boolean,
    isAndroid: boolean
},

screen: {
    width: number,
    height: number,
    orientation: string,
    pixelRatio: number
},

viewport: {
    width: number,
    height: number
},

battery: number,

hasGeolocation: boolean,
```

---

### ✏️ **DOM Creation** (tree)

#### **`tree(definition: Array | Array[], parent?: Element): Element[]`**
JSX-like DOM builder. Return will always be an array, so for single elements do `[0]`.

**Syntax:**
```js
["tag", {attr: "value"}, "text" | [childNodes]]
```

**Example:**
```js
const el = tree(
  ["div", {class: "card"}, [
    ["h1", {}, "Hello World"],
    ["p", {}, "Content here"]
  ]
)[0];
```

---

### 🎲 **State Management** (stores)

#### **`createStore(initialState: Object): Proxy`**
Creates an observable state container. Objects within will be turned into nested stores.

**Usage:**
```js
const store = createStore({count: 0, nest: {apple: 'taste good'}});

// Attach to base store
store.when("count").tell((value) => {
  console.log(`Count changed to ${value}`);
});

// Attach to nested store
store.nest.when("apple").tell((value, target) => {
  console.log(`Apples now ${value}`);
})

// Attach to all changes (including creation)
store.nest.when("*").tell((prop, value, target) => {
   console.log(`${prop} now ${value}`)
})

// that is equivalent to: store.when("nest.*").tell  

store.count = 5;  // Triggers callback

store.nest.apple = 'taste wonderful' //=> "Apples now taste wonderful"
store.nest.oranges = 'taste too sweet' //=> "oranges now taste too sweet"
```

---

### ⏳ Async/Await Utils
Collection of utilities for Promises and asynchronous code.

#### **`wait(ms: number): Promise`**  
Resolves in provided `ms`. Uses `setTimeout()` so browser-based restrictions exist.

#### **`waitUntil(targetTime: Date | number): Promise`**
`targetTime` can be a Date or a JS Unix Timestamp.  
Resolves when the time is reached. Uses `wait()` internally.

#### **`waitFrame(): Promise`**
Waits 1 frame, using `setTimeout(,0)`. 

#### **`retry(action: Function, options?: object): Promise`**
Retries action with exponential backoff.
`options` can be:
```js
{
   retries: number | 3,          // Max retries
   delay: number | 1000,         // Delay in msfor 1st retry
   backoff: number | 2,          // Exponential delay increase for further retries.
                                 // (exponential backoff)
   shouldRetry: Function | 
                Function-> true  // Function that returns boolean. If false retry will be canceled.
}
```

#### **`parallel(tasks, options: object): Promise`**
Runs promises in parallel
`options` can be:
```js
{
   concurrency: number | 5   // Max promises running at once
}
```

#### **`sequence(tasks)`**
Runs promises in sequence.

---

### 🧭 **Routing Utilities** (`route`)

Lightweight hash-based router with pattern matching, route guards, and programmatic navigation.

Provides simple SPA-style routing using `location.hash`. Supports route parameters, wildcard captures, guard functions, and error handling. Routes can be registered, removed, and triggered manually.


#### **Initialization**

##### `route.init(startUrl = location.hash.slice(1))`

Initializes the router. Should be called once during app setup.

* `startUrl` (*string*, optional) — Fallback route if `location.hash` is empty.

**Example:**

```js
route.init('/home');
```

**Behavior:**

* Sets up `hashchange` listener.
* Navigates to current location or `startUrl`.
* Triggers matching routes immediately.

#### `route.when(url, callback)`

Registers a callback for a specific route pattern.

* `url` (*string*) — Route pattern (supports parameters and wildcards).
* `callback` (*function*) — Called when route matches. Receives extracted params.

**Example:**

```js
route.when('/profile/:id', (params) => {
  console.log('Profile ID:', params.id);
});

route.when('/search/*', (params) => {
  console.log('Wildcard:', params._wildcard);
});
```

#### `route.remove(url, callback='*')`

Removes a specific callback or all callbacks for a route.

* `url` (*string*) — Route pattern to remove.
* `callback` (*function* | `'*'`) — Specific callback or `'*'` to remove all.

**Example:**

```js
route.remove('/profile/:id');  // Removes all callbacks for /profile/:id
```

#### `route.guard(callback)`

Registers a guard function to control route transitions.

* `callback` (*function*) — Receives `(to, from, cancel, shortcut)`:

  * `to`: Target route.
  * `from`: Previous route.
  * `cancel()`: Aborts navigation and returns to previous route.
  * `shortcut(newUrl)`: Redirects immediately to `newUrl`.

**Example:**

```js
route.guard((to, from, cancel, shortcut) => {
  if (to.startsWith('/admin') && !user.isAdmin) {
    cancel();
  }
});
```

#### `route.unguard(callback?: function = "*")`

Removes guard function. Use `*` to remove all guards.

#### `route.go(url)`

Programmatically navigates to a new route. Supports relative segments (`.`, `..`).

* `url` (*string*) — Target route.

**Example:**

```js
route.go('/dashboard');
route.go('..');  // Go up one level
```

#### `route.back()`

Navigates to the previous route using browser history.

#### `route.forward()`

Navigates forward in browser history.

#### Utilities

* `route.normalizeUrl(url)` — Cleans and standardizes route paths.
* `route.getLocation()` — Returns current route (without `#`).
* `route.setLocation(url)` — Updates `location.hash`.
* `route.testUrl(tested, against)` — Compares route patterns, extracts params.
* `route.checkTrigger(url)` — Manually checks and triggers matching routes.
* `route.urlToArr(url)` — Splits normalized URL into array segments.

#### Internal

* `route.registeredRoutes` — Object mapping route patterns to callbacks.
* `route.notFoundPage` — Fallback route for unmatched paths (default: `'404'`).
* `route.guardFunc` — Currently registered guard function (if any).
* `route._initialized` — Tracks if router has been initialized.
* `route._lastUrl` — Stores the previous route for comparison.

**Events:**

* `"routechange"` — Fired on successful navigation.
* `"routererror"` — Fired when no matching route is found.

**Example:**

```js
window.addEventListener('routechange', (e) => {
  console.log('Navigated from', e.detail.from, 'to', e.detail.to);
});
```

**Note:** This router is hash-based (`location.hash`) and ideal for SPA-like apps without requiring server-side route handling.

