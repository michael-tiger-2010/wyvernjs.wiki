A lightweight logging and timing utility for JavaScript. Provides configurable logging levels, performance benchmarking, and log management.  

### ⚠️ **Severity Levels**
| Level   | Label  | Description              |
|---------|--------|--------------------------|
| 🟣 Debug | `debug` | General debug info + benchmarks |
| ⚠️ Warn  | `warn`  | Warnings and recoverable issues |
| ⭕ Error | `error` | Errors needing attention |
| ‼️ Dire  | `dire`  | Critical, likely-breaking errors |

---

#### 📕 **Logging Functions**  
Log messages with severity levels. All logs are stored internally and output to the console.  

1. 🟣 **`sh.debug(statement: any, context?: any): void`**  
   Logs a debug message.  
   - `statement`: Message to log (any type).  
   - `context`: Additional data (optional, defaults to `'none'`).  

2. 🟩 **`sh.log(statement: any, context?: any): void`**  
   Alias for `sh.debug()`.  

3. ⚠️ **`sh.warn(statement: any, context?: any): void`**  
   Logs a warning message.  

4. ⭕ **`sh.error(statement: any, context?: any): void`**  
   Logs an error message.  

5. ‼️ **`sh.dire(statement: any, context?: any): void`**  
   Logs a critical message (highest severity).  

**Note:** Context can be any type, but if serialized it will be converted using `JSON.stringify()`.

---

#### ⌚ **Benchmarking (`time`)**  
Measures code performance. Each benchmark is identified by a unique label.  

1. 🟢 **`sh.time.<label>.start(): void`**  
   Starts a benchmark timer for `label`.  
   - Throws error if `label` is already in use.  

2. 🚩 **`sh.time.<label>.step(flag: number): void`**  
   Records a timing step within the benchmark for `label`.  
   - `flag`: Numeric identifier for the step. Normally used to track progress in a loop.   
     **`flag` must be numeric. This is for performance reasons.**  
   - Throws error if benchmark doesn’t exist or exceeds 1000 steps, for memory reasons.  

3. 📘 **`sh.time.<label>.stop(): void`**  
   Stops the benchmark for `label`, logs results (with step details), and deletes the benchmark.  

4. 🔴 **`sh.time.<label>.cancel(): void`**  
   Cancels the benchmark for `label` without logging.  

---

#### 📕 **Log Management**  

1. **`sh.outputLogs(label?: string, serialize?: boolean, lastAmount?: number): Array`**  
   Returns filtered logs.  
   - `label`: Minimum severity level (`'debug'`, `'warn'`, etc.). Defaults to `'debug'`.  
   - `serialize`: If `true`, serializes `context` to a string. Defaults to `true`.  
   - `lastAmount`: Number of recent logs to return. Defaults to `Infinity`.  
   - Returns array of `{ msg: string, label: string, context: any }`.  

2. **`sh.outputElementLogs(label: string, lastAmount?: number): HTMLElement[]`**  
   Returns logs as styled HTML elements.  
   - `label`: Minimum severity level.  
   - `lastAmount`: Defaults to `100`.  
   - Elements have classes: `log` + `l0` (debug), `l1` (warn), `l2` (error), `l3` (dire).  

3. **`sh.createLogHolder(parent?: HTMLElement): void`**  
   Creates a fixed log container appended to `parent` (default: `document.body`).  

4. **`sh.setUpdateFn(fn: Function): void`**  
   Sets a callback triggered when new logs are added.  

5. **`sh.clear(): void`**  
   Clears all stored logs.  

---

### ✅ **Usage Example**  
```javascript
// Logging
sh.debug("User logged in", { id: 123 });
sh.error("Failed to fetch data", { url: "/api/data" });

// Benchmarking
sh.time.loadData.start();
sh.time.loadData.step(1); // Step 1
sh.time.loadData.step(2); // Step 2
sh.time.loadData.stop(); // Logs benchmark results

// Output logs
const logs = sh.outputLogs("debug", true, 20);
console.log(logs);

// Create log UI
sh.createLogHolder();
```

### 📃 **Sample `sh.outputLogs()` output**
**Note:** If `serialize` is true (default) the object will be serialized to a string. If not, the raw object will be passed back.
```json
[
    {"msg":"[debug] test","label":"debug","context":"\"none\""},
    {"msg":"[dire] test","label":"dire","context":"\"none\""},
    {"msg":"[benchmark] benchmark: test1\nStart: 285.7\nEnd: 286\nDiff: 0.30000000000001137\nSteps:\n1 f1: 0\n","label":"benchmark","context":"\"none\""}
]
```

### 🖌️ **Styling Log Elements**  
Use these classes for styling:  
```css
.log { 
  display: inline-block; 
  font-family: monospace; 
  border-bottom: 1px solid grey;
}
.l0 { background: rgba(120, 120, 0, 0.2); } /* debug/benchmark */
.l1 { background: rgba(200, 80, 0, 0.2); }   /* warn */
.l2 { background: rgba(255, 0, 0, 0.4); }    /* error */
.l3 { background: rgba(255, 0, 0, 0.6); }    /* dire */
```