FireWyvern is a lightweight testing library with support for sections, assertions, mocks, and progress reporting. It runs tests asynchronously in a queue and outputs detailed results. It is made for fluent (`func().func()`) chaining.

### Functions
---
#### `fw.start()`  
Starts the test runner. Must be called before any tests.  
**Returns:** `fw` (for chaining)  
**Example:**  
```javascript
fw.start();
```

---

#### `fw.section(name: string)`  
Groups subsequent tests under a named section. Automatically flushes previous sections.  
- `name`: Section title (required).  
**Returns:** `fw`  
**Example:**  
```javascript
fw.section("Math Operations");
```

---

#### `fw.test(statement: string, testFunc: function | Promise)`  
Enqueues a test. Passes if `testFunc` returns/resolves to truthy; fails on throw/rejection.  
- `statement`: Test description (required).  
- `testFunc`: Test logic (function or Promise, required).  
**Returns:** `fw`  
**Example:**  
```javascript
fw.test("2+2=4", () => 2 + 2 === 4);
```

---

#### `fw.assert(statement: string, testValue: any)`  
Creates an assertion. **Returns an assertion object** (see [Assertions](#assertions) below.  
- `statement`: Assertion description (required).  
- `testValue`: Value/function to test (required).  
**Example:**  
```javascript
fw.assert("Absolute value", Math.abs(-5)).is(5);
```

---

#### `fw.mock(fn?: function)`  
Creates a mock function.  
- `fn`: Mock implementation (optional, defaults to `() => {}`).  
**Returns:** Object with `replace(obj, prop)` method:  
  - `replace(obj: object, prop: string)`: Replaces `obj.prop` with the mock.  
**Example:**  
```javascript
const mockFetch = fw.mock().replace(window, "fetch");
```

#### `fw.mock.restore(prop?: string)`  
Restores all props matching the given prop name, or if left out restores **all** mocked properties to their original values.  
**Example:**  
```javascript
fw.mock.restore("fetch");
fw.mock.restore();
```

---

#### `fw.end(verbose?: boolean)`  
Ends testing, flushes results, and resets state.  
- `verbose`: Show summary (default: `true`).  
**Returns:** `Promise` (resolves when tests complete).  
**Example:**  
```javascript
await fw.end();
```

---

### **Assertions**  
Used via `fw.assert(...).{method}`. All assertions enqueue a test and return `fw`.

#### Equality & Type Checks  
| Method | Description | Example |
|--------|-------------|---------|
| `.is(expected)` | Strict equality (`===`) | `fw.assert(...).is(42)` |
| `.closeTo(expected)` | Numeric equality (`==`) | `.closeTo(3.14)` |
| `.isTruthy()` | Truthy value | `.isTruthy()` |
| `.isFalsey()` | Falsey value | `.isFalsey()` |
| `.isNull()` | `null` check | `.isNull()` |
| `.isUndefined()` | `undefined` check | `.isUndefined()` |
| `.isDefined()` | Not `undefined` | `.isDefined()` |
| `.isNaN()` | `NaN` check | `.isNaN()` |
| `.isNumber()` | Number type | `.isNumber()` |
| `.isString()` | String type | `.isString()` |
| `.isBool()` | Boolean type | `.isBool()` |
| `.isArray()` | Array check | `.isArray()` |
| `.isObject()` | Non-null object (excludes arrays) | `.isObject()` |
| `.isFunction()` | Function type | `.isFunction()` |
| `.isDate()` | Date instance | `.isDate()` |
| `.isRegExp()` | RegExp instance | `.isRegExp()` |
| `.isSymbol()` | Symbol type | `.isSymbol()` |
| `.isPromise()` | Promise (has `.then`) | `.isPromise()` |
| `.isInteger()` | Integer check | `.isInteger()` |
| `.isFinite()` | Finite number | `.isFinite()` |

#### Comparisons  
| Method | Description | Example |
|--------|-------------|---------|
| `.greaterThan(n)` | `value > n` | `.greaterThan(10)` |
| `.greaterThanOrEqual(n)` | `value >= n` | `.greaterThanOrEqual(10)` |
| `.lessThan(n)` | `value < n` | `.lessThan(10)` |
| `.lessThanOrEqual(n)` | `value <= n` | `.lessThanOrEqual(10)` |
| `.between(min, max)` | `min <= value <= max` | `.between(1, 5)` |
| `.isEven()` | Even number | `.isEven()` |
| `.isOdd()` | Odd number | `.isOdd()` |
| `.isPositive()` | `value > 0` | `.isPositive()` |
| `.isNegative()` | `value < 0` | `.isNegative()` |

#### Structural Checks  
| Method | Description | Example |
|--------|-------------|---------|
| `.contains(expected)` | Value contains `expected` (uses `.includes()`) | `.contains("substr")` |
| `.hasProperty(prop)` | Object has property | `.hasProperty("id")` |
| `.hasLength(n)` | Value has `.length === n` | `.hasLength(3)` |
| `.matches(regex)` | String matches regex | `.matches(/[A-Z]/)` |
| `.isEmpty()` | Empty (array/object/string) | `.isEmpty()` |
| `.deepEquals(expected)` | Deep equality (via `JSON.stringify`) | `.deepEquals({a: 1})` |

#### Function/Promise Checks  
| Method | Description | Example |
|--------|-------------|---------|
| `.throws()` | Function throws | `fw.assert(() => {...}).throws()` |
| `.throwsWith(...args)` | Function throws with args | `.throwsWith(1, 2)` |
| `.resolvesTo(expected)` | Promise resolves to `expected` | `fw.assert(Promise.resolve(5)).resolvesTo(5)` |
| `.failsWith(ErrorType)` | Promise rejects with `ErrorType` | `.failsWith(TypeError)` |

---

### **Callbacks**

#### `fw.onprogress`  
Setter for progress callback. Receives messages during testing.  
**Example:**  
```javascript
fw.onprogress = (message) => console.log(message);
```

---

### **Usage Example**  
```javascript
// Sample module to test
const mathUtils = {
  add: (a, b) => a + b,
  square: n => n * n,
  isPrime: num => {
    for(let i = 2; i < num; i++) if(num % i === 0) return false;
    return num > 1;
  }
};

// Sample async function
const fetchData = async () => {
  const res = await fetch('/api/data');
  return res.json();
};

// Test runner
(async () => {
  // 1. Start the test runner
  fw.start();
  
  // Set progress reporter
  fw.onprogress = msg => console.log(`[PROGRESS] ${msg}`);
  
  // 2. Create test sections
  fw.section("Basic Math Operations")
    .test("Addition works", () => mathUtils.add(2, 3) === 5)
    .assert("Square function", mathUtils.square(4)).is(16)
    .assert("Negative addition", mathUtils.add(-1, -1)).is(-2);
  
  fw.section("Prime Validation")
    .test("7 is prime", () => mathUtils.isPrime(7))
    .test("1 is not prime", () => !mathUtils.isPrime(1))
    .assert("Prime check for 9", mathUtils.isPrime(9)).isFalsey();
  
  // 3. Mocking example
  fw.section("API Mocking")
    .test("Mock fetch requests", async () => {
      // Create mock
      const mockFetch = fw.mock(() => Promise.resolve({
        json: () => ({ data: "mocked" })
      })).replace(window, "fetch");
      
      // Test with mock
      const result = await fetchData();
      
      // Verify mock was called
      if (result.data !== "mocked") return false;
      
      // Restore SPECIFIC mock
      fw.mock.restore('fetch');
      return true;
    });
  
  // 4. Async tests
  fw.section("Async Operations")
    .test("Fetch returns object", async () => {
      const result = await fetchData();
      return typeof result === 'object';
    })
    .assert("Async prime check", 
      () => new Promise(res => setTimeout(() => res(mathUtils.isPrime(11)), 50))
    ).isTruthy();
  
  // 5. Complex assertions
  fw.section("Advanced Checks")
    .assert("Array operations", 
      () => [1, 2, 3].map(mathUtils.square)
    ).deepEquals([1, 4, 9])
    .assert("Error handling", 
      () => { throw new TypeError("Test error") }
    ).throwsWith()
    .assert("Promise rejection", 
      Promise.reject(new RangeError("Invalid"))
    ).failsWith(RangeError);
  
  // 6. End tests and show results
  await fw.end();
  // will wait for tests to end before continuing.
})();
```
