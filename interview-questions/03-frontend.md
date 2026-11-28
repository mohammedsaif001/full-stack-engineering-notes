# Frontend, JavaScript & React — Easy-to-Hard Interview Study Guide

A complete, structured guide covering JavaScript fundamentals, core polyfills, React/Next.js internals, frontend system design at scale, and engineering leadership scenarios.

---

## Table of Contents

- [🟢 Level 1: Easy — Fundamentals](#-level-1-easy--fundamentals)
  - [1. Primitive vs. Non-Primitive Types & Pass-by-Value vs. Reference](#1-primitive-vs-non-primitive-types--pass-by-value-vs-reference)
  - [2. `undefined` vs. `not-defined` vs. `null`](#2-undefined-vs-not-defined-vs-null)
  - [3. Type Coercion vs. Conversion & Equality (`==` vs. `===`)](#3-type-coercion-vs-conversion--equality--vs-)
  - [4. Scope in JavaScript & Scope Chaining](#4-scope-in-javascript--scope-chaining)
  - [5. `var`, `let`, `const`, Hoisting, TDZ & Variable Shadowing](#5-var-let-const-hoisting-tdz--variable-shadowing)
  - [6. Strict Mode (`"use strict"`)](#6-strict-mode-use-strict)
  - [7. Function Declarations, Expressions, Anonymous, Arrow Functions & IIFE](#7-function-declarations-expressions-anonymous-arrow-functions--iife)
  - [8. First-Class Functions & Higher-Order Functions](#8-first-class-functions--higher-order-functions)
  - [9. Rest Parameters vs. Spread Operator](#9-rest-parameters-vs-spread-operator)
  - [10. Ways to Create an Object in JavaScript](#10-ways-to-create-an-object-in-javascript)
  - [11. `static` Keyword in JavaScript Classes](#11-static-keyword-in-javascript-classes)
  - [12. `async` vs. `defer` Script Loading](#12-async-vs-defer-script-loading)
  - [13. Callbacks & Callback Hell](#13-callbacks--callback-hell)
  - [14. Promises, `.then`/`.catch` & `async`/`await`](#14-promises-thencatch--asyncawait)
  - [15. Controlled vs. Uncontrolled Components in React](#15-controlled-vs-uncontrolled-components-in-react)
- [🟡 Level 2: Medium — Applied & Trade-offs](#-level-2-medium--applied--trade-offs)
  - [16. JS Parsing, Compilation, Execution Context, Call Stack & Garbage Collection](#16-js-parsing-compilation-execution-context-call-stack--garbage-collection)
  - [17. Closures & Lexical Environment](#17-closures--lexical-environment)
  - [18. Prototypes, Prototype Object & Prototype Chaining](#18-prototypes-prototype-object--prototype-chaining)
  - [19. `this` Keyword & `call`, `apply`, `bind`](#19-this-keyword--call-apply-bind)
  - [20. Event Loop, Callback Queue & Microtask Queue](#20-event-loop-callback-queue--microtask-queue)
  - [21. Event Propagation, Bubbling, Capturing, `stopPropagation` & Delegation](#21-event-propagation-bubbling-capturing-stoppropagation--delegation)
  - [22. Currying & Infinite Currying](#22-currying--infinite-currying)
  - [23. Generator Functions (`function*` & `yield`)](#23-generator-functions-function--yield)
  - [24. Debouncing vs. Throttling](#24-debouncing-vs-throttling)
  - [25. Memoization & Caching in JavaScript](#25-memoization--caching-in-javascript)
  - [26. Shallow Copy vs. Deep Copy (`deepClone` Polyfill)](#26-shallow-copy-vs-deep-copy-deepclone-polyfill)
  - [27. Polyfills: `map`, `filter`, `reduce`, `forEach`, `find`](#27-polyfills-map-filter-reduce-foreach-find)
  - [28. Polyfills: `call`, `apply`, `bind`](#28-polyfills-call-apply-bind)
  - [29. Polyfills: `debounce` & `throttle`](#29-polyfills-debounce--throttle)
  - [30. Polyfill: `flattenObject` (Deeply Nested Object)](#30-polyfill-flattenobject-deeply-nested-object)
  - [31. Polyfills: `memoize` & `retry`](#31-polyfills-memoize--retry)
  - [32. Custom React Hook: `useDebounce` for Input](#32-custom-react-hook-usedebounce-for-input)
  - [33. Reusable React Component: Searchable Multi-Select Dropdown](#33-reusable-react-component-searchable-multi-select-dropdown)
  - [34. CSR vs. SSR vs. SSG (and ISR)](#34-csr-vs-ssr-vs-ssg-and-isr)
  - [35. Code Splitting & Lazy Loading](#35-code-splitting--lazy-loading)
- [🔴 Level 3: Hard — System Design, Scale & Production](#-level-3-hard--system-design-scale--production)
  - [36. Infinite Microtask Starvation & How to Handle It](#36-infinite-microtask-starvation--how-to-handle-it)
  - [37. Polyfill: Core `Promise` Implementation](#37-polyfill-core-promise-implementation)
  - [38. Polyfills: `Promise.all`, `Promise.any`, `Promise.allSettled`, `Promise.race`, `Promise.prototype.finally`](#38-polyfills-promiseall-promiseany-promiseallsettled-promiserace-promiseprototypefinally)
  - [39. Polyfill: `mapLimit` (Bounded Concurrency)](#39-polyfill-maplimit-bounded-concurrency)
  - [40. Polyfills: `EventEmitter` & `setInterval`](#40-polyfills-eventemitter--setinterval)
  - [41. Optimizing React Rendering for 10k+ Row Lists (Virtualization)](#41-optimizing-react-rendering-for-10k-row-lists-virtualization)
  - [42. Hydration in Next.js & Resolving Hydration Mismatches](#42-hydration-in-nextjs--resolving-hydration-mismatches)
  - [43. Handling API Rate Limits Gracefully on the Frontend](#43-handling-api-rate-limits-gracefully-on-the-frontend)
  - [44. Scalable React App Architecture for a 100+ Page Dashboard](#44-scalable-react-app-architecture-for-a-100-page-dashboard)
  - [45. Building a Shared Component Library for Multiple Teams](#45-building-a-shared-component-library-for-multiple-teams)
  - [46. Frontend Architecture for 1M+ Daily Active Users (DAU)](#46-frontend-architecture-for-1m-daily-active-users-dau)
  - [47. Behavioral: Handling a Critical Production UI Bug](#47-behavioral-handling-a-critical-production-ui-bug)
  - [48. Behavioral: Balancing Tech Debt vs. New Features](#48-behavioral-balancing-tech-debt-vs-new-features)
  - [49. Behavioral: Resolving Conflicts with Designers & Backend Engineers](#49-behavioral-resolving-conflicts-with-designers--backend-engineers)
  - [50. Behavioral: Explaining Technical Decisions to Non-Technical Stakeholders](#50-behavioral-explaining-technical-decisions-to-non-technical-stakeholders)

---

## 🟢 Level 1: Easy — Fundamentals

### 1. Primitive vs. Non-Primitive Types & Pass-by-Value vs. Reference

- **Simple explanation:** Primitives are immutable single values stored directly by value, whereas non-primitives (objects, arrays, functions) are mutable collections stored in the heap and accessed via references. In JavaScript, everything is technically passed by value—for objects, that value is the memory reference itself.
- **Key details / Trade-offs:**
  - **7 Primitives:** `string`, `number`, `bigint`, `boolean`, `undefined`, `symbol`, `null`. Comparing two primitives compares their values (`5 === 5` is `true`).
  - **Non-Primitives (Objects):** `Object`, `Array`, `Function`, `Date`, `Map`, `Set`. Comparing two objects compares their memory addresses (`{} === {}` is `false`).
  - **Mutation inside functions:** Mutating a property (`obj.name = "A"`) affects the caller's object because both point to the same heap object; reassigning the parameter (`obj = { name: "B" }`) only changes the local reference.
- **Interview tip:** Clarify the common misconception—JS is strictly pass-by-value, where object arguments pass a *copy of the reference* (often called "pass-by-sharing").

### 2. `undefined` vs. `not-defined` vs. `null`

- **Simple explanation:** `undefined` means a variable has been declared but not yet assigned a value; `not-defined` throws a `ReferenceError` because the variable was never declared in any accessible scope; `null` is an explicit assignment representing "no value."
- **Key details / Trade-offs:**
  - `typeof undefined` returns `"undefined"`; `typeof null` returns `"object"` (a historic JS bug).
  - `null == undefined` is `true` (loose equality), while `null === undefined` is `false`.
  - Default function parameters (`fn(x = 10)`) trigger when `x` is `undefined`, **not** when `x` is `null`.
- **Interview tip:** Mention that `typeof undeclaredVar` safely returns `"undefined"` without throwing, which is why feature-detection checks historically used `typeof`.

### 3. Type Coercion vs. Conversion & Equality (`==` vs. `===`)

- **Simple explanation:** Type conversion is explicitly changing a value's type (e.g., `Number("42")`), while type coercion is JavaScript implicitly converting types during operations (e.g., `"5" - 2 === 3`). `===` checks both value and type without coercion, whereas `==` coerces operands to a common type before comparing.
- **Key details / Trade-offs:**
  - **Implicit coercion gotchas:** `"5" + 2` becomes `"52"` (string concatenation), whereas `"5" - 2` becomes `3` (numeric subtraction).
  - **Falsy values (only 8):** `false`, `0`, `-0`, `0n`, `""`, `null`, `undefined`, `NaN`. Everything else (including `[]` and `{}`) is truthy.
  - **`Object.is(a, b)`:** Like `===`, except `Object.is(NaN, NaN)` is `true` and `Object.is(+0, -0)` is `false`.
- **Interview tip:** Always recommend `===` by default, noting the one common intentional exception: `val == null` to check for both `null` and `undefined`.

### 4. Scope in JavaScript & Scope Chaining

- **Simple explanation:** Scope determines where variables and functions are accessible in your code. Scope chaining is the mechanism by which JavaScript looks up a variable in the current lexical scope and walks outward through parent scopes until it finds it or reaches the global scope.
- **Key details / Trade-offs:**
  - **Global Scope:** Accessible everywhere; attaches to `window` (browser) or `global` (Node) if declared with `var` at top level.
  - **Function Scope:** Created per function invocation (`var`, `let`, `const` are all scoped to the function).
  - **Block Scope:** Created by `{ ... }` (`if`, `for`, `while`); applies only to `let` and `const`, **not** `var`.
  - **Lexical (Static) Scope:** Scope is determined by where functions are *written* in source code, not where they are *called*.
- **Interview tip:** Emphasize that scope chains are fixed at parse/definition time (lexical scoping), which is the foundation for closures.

### 5. `var`, `let`, `const`, Hoisting, TDZ & Variable Shadowing

- **Simple explanation:** Hoisting moves declarations to the top of their scope during the compilation/creation phase. `var` is hoisted and initialized to `undefined` (function-scoped), whereas `let` and `const` are hoisted but remain uninitialized in the Temporal Dead Zone (TDZ) until their declaration line runs.
- **Key details / Trade-offs:**
  - **TDZ:** Accessing a `let`/`const` variable between the start of its block and its declaration throws `ReferenceError: Cannot access '...' before initialization`.
  - **Re-declaration & Reassignment:** `var` allows both; `let` allows reassignment only; `const` prevents reassignment (though object properties can still be mutated).
  - **Variable Shadowing:** An inner scope variable with the same name hides the outer one. Shadowing `let` with `var` in the same/inner block is an **illegal shadowing** `SyntaxError` because `var` leaks out to the function scope.
- **Interview tip:** Never say "`let` and `const` are not hoisted"—they *are* hoisted (which is why shadowing works and why the TDZ exists instead of falling back to an outer variable).

### 6. Strict Mode (`"use strict"`)

- **Simple explanation:** Strict mode is an opt-in restricted variant of JavaScript that turns silent errors into thrown exceptions and eliminates unsafe language quirks. ES6 modules (`import`/`export`) and `class` bodies enable strict mode automatically.
- **Key details / Trade-offs:**
  - Prevents accidental global variables (assigning to an undeclared variable throws `ReferenceError`).
  - Makes `this` inside standalone functions `undefined` instead of defaulting to `window`/`global`.
  - Disallows duplicate parameter names, deleting undeletable properties (`TypeError`), and `with` statements.
- **Interview tip:** Note that you rarely need to write `"use strict"` manually in modern codebases because bundlers, ES modules, and TypeScript emit strict code by default.

### 7. Function Declarations, Expressions, Anonymous, Arrow Functions & IIFE

- **Simple explanation:** Function declarations are named and hoisted with their body, while function expressions assign a function to a variable and are not callable before assignment. Arrow functions offer concise syntax and lexical `this`, and IIFEs execute immediately to create an isolated scope.
- **Key details / Trade-offs:**
  - **Declaration:** `function add(a, b) {}` — fully hoisted.
  - **Expression:** `const add = function(a, b) {};` — only the variable is hoisted (TDZ for `const`/`let`).
  - **Arrow Function:** `const add = (a, b) => a + b;` — no own `this`, no `arguments` object, cannot be used with `new`, no `prototype`.
  - **IIFE:** `(function() { /* private scope */ })();` — historically used before ES6 modules and `let`/`const` block scope to avoid polluting the global namespace.
- **Interview tip:** When comparing arrow vs. regular functions, highlight that arrow functions cannot be rebound with `.call()`, `.apply()`, or `.bind()`.

### 8. First-Class Functions & Higher-Order Functions

- **Simple explanation:** JavaScript has first-class functions because functions are treated like any other value—they can be stored in variables, passed as arguments, and returned from other functions. A Higher-Order Function (HOF) is any function that takes a function as an argument or returns a function.
- **Key details / Trade-offs:**
  - Built-in HOFs: `Array.prototype.map`, `filter`, `reduce`, `setTimeout`.
  - Enables functional patterns like composition, currying, middleware, and React Higher-Order Components (HOCs).
  - Under the hood, functions in JS are callable `Object` instances, so they can even have properties attached to them.
- **Interview tip:** Give a concrete example you've written (like a `withAuth` wrapper or `debounce` HOF) rather than just reciting the textbook definition.

### 9. Rest Parameters vs. Spread Operator

- **Simple explanation:** Both use `...`, but they do opposite things: rest *collects* multiple remaining elements into an array, while spread *expands* an iterable or object into individual elements or properties.
- **Key details / Trade-offs:**
  - **Rest (`function sum(first, ...rest)`):** Must be the last parameter in a function signature or destructuring pattern (`const [a, ...tail] = arr`). Replaces the legacy `arguments` object with a real `Array`.
  - **Spread (`[...arr1, ...arr2]`, `{ ...obj, a: 1 }`):** Works on iterables (arrays, strings, Sets) and plain objects (shallow copy only).
  - **Gotcha:** Object spread only copies own enumerable properties and performs a *shallow* copy.
- **Interview tip:** Point out that `...rest` is a real array (supporting `.map`/`.reduce`), whereas `arguments` in regular functions is only array-like.

### 10. Ways to Create an Object in JavaScript

- **Simple explanation:** JavaScript offers several ways to create objects depending on whether you need a one-off structure, shared prototype methods, or full control over property descriptors.
- **Key details / Trade-offs:**
  1. **Object Literal:** `const user = { name: "Ada" };` — fastest, cleanest for singletons/data.
  2. **`Object.create(proto)`:** Creates an object with a specified prototype (pass `null` for a pure dictionary with no `Object.prototype` keys).
  3. **ES6 `class`:** `class User { constructor(name) { this.name = name; } }` — syntactic sugar over prototypes, clean inheritance via `extends`.
  4. **Constructor Function:** `function User(name) { this.name = name; }` called with `new`.
  5. **Factory Function:** `const createUser = (name) => ({ name });` — avoids `new` and `this` binding issues; great for closures/privacy.
  6. **`new Object()`:** Equivalent to `{}` but verbose and rarely used.
- **Interview tip:** Mention `Object.create(null)` as a security/correctness trick when building hash maps from untrusted keys (avoids `__proto__` or `toString` collisions).

### 11. `static` Keyword in JavaScript Classes

- **Simple explanation:** A `static` method or property belongs to the class itself rather than to instances created from that class. You call it as `ClassName.method()`, not `instance.method()`.
- **Key details / Trade-offs:**
  - Common use cases: utility helpers (`Math.max`, `Array.isArray`), factory methods (`User.fromJSON(data)`), and class-level caches/counters.
  - Static methods are inherited by subclasses (`SubClass.staticMethod()` works via prototype chaining between constructors).
  - Inside a static method, `this` refers to the class constructor, not an instance.
- **Interview tip:** Highlight factory methods like `User.createGuest()` as the cleanest real-world use of `static` in frontend models.

### 12. `async` vs. `defer` Script Loading

- **Simple explanation:** Both `async` and `defer` download `<script>` files in parallel without blocking HTML parsing, but they differ in *when* the script executes. `async` executes immediately as soon as it finishes downloading (pausing HTML parsing), while `defer` waits until HTML parsing is complete and executes in document order.
- **Key details / Trade-offs:**
  - **Normal `<script>`:** Stops HTML parsing -> fetches -> executes -> resumes parsing (render-blocking).
  - **`<script async>`:** Parallel fetch -> executes ASAP (order not guaranteed). Best for independent third-party scripts (analytics, ads).
  - **`<script defer>`:** Parallel fetch -> executes after HTML parsed, before `DOMContentLoaded`, in source order. Best for app bundles and DOM-dependent scripts.
  - **ES Modules (`type="module"`):** Behave like `defer` by default.
- **Interview tip:** Draw a quick timeline if asked: `async` = "download parallel, run ASAP, unordered"; `defer` = "download parallel, run after parse, ordered."

### 13. Callbacks & Callback Hell

- **Simple explanation:** A callback is a function passed into another function to be executed later (synchronously like `arr.map` or asynchronously like `setTimeout`). Callback hell occurs when multiple dependent async operations are nested inside each other, creating deeply indented, hard-to-read, and error-prone code.
- **Key details / Trade-offs:**
  - **Problems with callback hell:** Poor readability ("pyramid of doom"), fragmented error handling at every level, and **inversion of control** (you trust a third-party function to call your callback once, on time, and not swallow errors).
  - **Solutions:** Promises (`.then` chaining), `async`/`await`, or modularizing named handler functions.
- **Interview tip:** Mention "inversion of control" as the deeper architectural flaw of callbacks—Promises fix this by returning a standardized object *you* control.

### 14. Promises, `.then`/`.catch` & `async`/`await`

- **Simple explanation:** A `Promise` is an object representing the eventual completion or failure of an asynchronous operation, transitioning once from `pending` to either `fulfilled` or `rejected`. `async`/`await` is syntactic sugar over Promises that lets you write async code in a synchronous-looking `try/catch` style.
- **Key details / Trade-offs:**
  - **Promise States:** `pending` -> `fulfilled` (immutable value) or `rejected` (immutable reason). Once settled, state never changes.
  - **Chaining:** `.then()` always returns a new Promise; returning a value resolves it, throwing rejects it. `.catch()` handles any rejection upstream in the chain.
  - **`async`/`await` pitfalls:** Sequential `await a(); await b();` when `a` and `b` are independent wastes time—use `Promise.all([a(), b()])` for parallelism.
- **Interview tip:** Always point out that `await` pauses only the *current `async` function*, not the JavaScript main thread.

### 15. Controlled vs. Uncontrolled Components in React

- **Simple explanation:** A controlled component's form value is driven by React state (`value` + `onChange`), making React the single source of truth. An uncontrolled component stores its own state inside the DOM, which you read on demand using a `ref`.
- **Key details / Trade-offs:**
  - **Controlled:** Instant validation, conditional disabling, input masking, and synchronized multi-field forms; trade-off is a re-render on every keystroke.
  - **Uncontrolled:** Less boilerplate, great for `<input type="file">`, integrating non-React DOM libraries, or huge forms where performance matters (`react-hook-form` uses uncontrolled refs under the hood).
  - **Pitfall:** Switching an input from `undefined` to a string triggers React's warning about changing from uncontrolled to controlled.
- **Interview tip:** Say: "I default to controlled for simple/interactive inputs, and uncontrolled (or `react-hook-form`) for large, performance-sensitive forms."

---

## 🟡 Level 2: Medium — Applied & Trade-offs

### 16. JS Parsing, Compilation, Execution Context, Call Stack & Garbage Collection

- **Simple explanation:** JavaScript is a single-threaded, JIT-compiled language: the engine parses code into an AST, compiles hot paths to machine code, and executes code inside Execution Contexts pushed onto a single Call Stack. Unused heap memory is automatically reclaimed by Garbage Collection (Mark-and-Sweep).
- **Key details / Trade-offs:**
  - **Step-by-Step Pipeline (e.g., V8):**
    1. **Tokenizing & Parsing:** Source -> Tokens -> Abstract Syntax Tree (AST).
    2. **Ignition (Interpreter):** Converts AST to bytecode and starts executing immediately.
    3. **TurboFan (JIT Optimizing Compiler):** Profiles hot functions and compiles them to optimized machine code (de-optimizes if types change).
  - **Execution Context (2 phases):**
    1. *Creation Phase:* Creates Lexical/Variable Environment, hoists `var` (`undefined`), functions (full body), and `let`/`const` (TDZ), and sets `this`.
    2. *Execution Phase:* Assigns values and executes code line by line on the **Call Stack** (LIFO).
  - **Garbage Collection (Mark-and-Sweep):** Starts from GC roots (`window`, call stack), marks all reachable objects, and sweeps unreachable ones. Common leaks: forgotten timers, detached DOM nodes, and uncleaned event listeners/closures.
- **Interview tip:** Distinguish between the **Call Stack** (primitives, references, execution frames) and the **Memory Heap** (objects, closures, functions).

### 17. Closures & Lexical Environment

- **Simple explanation:** A closure is formed when a function remembers and continues to access variables from its outer lexical scope even after the outer function has finished executing.
- **Key details / Trade-offs:**
  - **How it works:** When an inner function is returned or passed as a callback, it keeps a hidden `[[Environment]]` reference to its parent Lexical Environment, preventing those referenced variables from being garbage-collected.
  - **Use cases:** Data privacy / encapsulation (module pattern), function factories, `debounce`/`throttle`, `memoize`, React hooks (`useState` / stale closure bugs).
  - **Classic Pitfall (Stale Closure / `var` in loops):** `for (var i = 0; i < 3; i++) setTimeout(() => console.log(i), 0)` logs `3, 3, 3` because `var` shares one function-scoped binding; `let` creates a fresh binding per iteration (`0, 1, 2`).
- **Interview tip:** If asked about React + closures, mention the **stale closure bug** in `useEffect`/`setInterval` when state isn't in the dependency array (fixed via functional updates `setCount(c => c + 1)` or `useRef`).

### 18. Prototypes, Prototype Object & Prototype Chaining

- **Simple explanation:** Every JavaScript object has an internal `[[Prototype]]` link (accessible via `Object.getPrototypeOf(obj)`) pointing to another object from which it inherits properties and methods. When a property isn't found on the object itself, JS walks up this **prototype chain** until it finds it or hits `null`.
- **Key details / Trade-offs:**
  - **`prototype` vs. `__proto__`:** Functions/constructors have a `.prototype` property (the blueprint object assigned to instances created with `new`); instances have `[[Prototype]]` (`__proto__`) pointing to `Constructor.prototype`.
  - **Chain end:** `instance -> Constructor.prototype -> Object.prototype -> null`.
  - **Shadowing & `hasOwnProperty`:** Assigning `obj.x = 1` sets an own property on `obj` without modifying the prototype. Use `Object.hasOwn(obj, "x")` (modern) to check own properties only.
- **Interview tip:** Avoid mutating `Object.prototype` or `Array.prototype` in production code (prototype pollution / naming collisions across libraries).

### 19. `this` Keyword & `call`, `apply`, `bind`

- **Simple explanation:** `this` is a dynamic keyword determined by *how* a function is called (the call-site), except in arrow functions where `this` is lexically inherited from the enclosing scope. `call`, `apply`, and `bind` let you explicitly set what `this` points to.
- **Key details / Trade-offs:**
  - **4 Binding Rules (in order of precedence):**
    1. **`new` binding:** `new Fn()` -> `this` is the newly created object.
    2. **Explicit binding:** `fn.call(ctx, a, b)`, `fn.apply(ctx, [a, b])`, `fn.bind(ctx, a)` (returns a new bound function).
    3. **Implicit binding:** `obj.fn()` -> `this` is `obj` (the object left of the dot).
    4. **Default binding:** `fn()` -> `undefined` in strict mode, `window`/`global` in sloppy mode.
  - **Arrow functions:** Ignore all 4 rules above; `this` is permanently captured from the surrounding lexical scope.
- **Interview tip:** Remember the mnemonic: **`c`all = `c`omma-separated args, `a`pply = `a`rray of args, `b`ind = returns a `b`ound function**.

### 20. Event Loop, Callback Queue & Microtask Queue

- **Simple explanation:** Because JS has a single Call Stack, async operations are offloaded to browser/Node APIs and their callbacks are queued. The Event Loop continuously checks: if the Call Stack is empty, it drains the **entire Microtask Queue** first, then takes **one** task from the Callback (Macrotask) Queue, renders if needed, and repeats.
- **Key details / Trade-offs:**
  - **Microtask Queue (high priority):** `Promise.then/catch/finally`, `queueMicrotask`, `MutationObserver`, `process.nextTick` (Node, runs even before Promise microtasks).
  - **Macrotask / Callback Queue:** `setTimeout`, `setInterval`, `setImmediate` (Node), I/O, UI events (`click`, `scroll`).
  - **Execution Order Example:**
    ```js
    console.log("1");
    setTimeout(() => console.log("2"), 0);
    Promise.resolve().then(() => console.log("3"));
    console.log("4");
    // Output: 1 -> 4 -> 3 -> 2
    ```
- **Interview tip:** Emphasize that microtasks *created during* microtask execution are also drained in the same tick before any macrotask or browser paint runs.

### 21. Event Propagation, Bubbling, Capturing, `stopPropagation` & Delegation

- **Simple explanation:** When a DOM event fires, it travels in three phases: **Capturing** (top `window` down to target), **Target**, and **Bubbling** (target back up to `window`). Event delegation leverages bubbling by attaching a single listener to a parent container to handle events for many child elements.
- **Key details / Trade-offs:**
  - **Capturing:** `el.addEventListener("click", fn, { capture: true })` runs on the way down.
  - **Bubbling (default):** Runs on the way up. Note: `focus`, `blur`, and `scroll` do not bubble (use `focusin`/`focusout` instead).
  - **`e.stopPropagation()` vs. `e.stopImmediatePropagation()`:** `stopPropagation` stops further bubbling/capturing; `stopImmediatePropagation` also prevents other listeners on the *same* element from firing. (`e.preventDefault()` only cancels default browser behavior like form submit).
  - **Event Delegation:** Saves memory on large lists/tables and automatically handles dynamically added children; check `e.target.closest("[data-action]")`.
- **Interview tip:** Always distinguish `e.target` (the actual element clicked) from `e.currentTarget` (the element the listener is attached to).

### 22. Currying & Infinite Currying

- **Simple explanation:** Currying transforms a function taking multiple arguments `f(a, b, c)` into a sequence of unary functions `f(a)(b)(c)`. It is useful for partial application, creating reusable specialized functions, and function composition.
- **Key details / Trade-offs:**
  - **Standard `curry` helper:**
    ```js
    function curry(fn) {
      return function curried(...args) {
        if (args.length >= fn.length) return fn.apply(this, args);
        return (...next) => curried.apply(this, [...args, ...next]);
      };
    }
    ```
  - **Infinite Currying (`sum(1)(2)(3)()`):**
    ```js
    function sum(a) {
      return function (b) {
        if (b === undefined) return a;
        return sum(a + b);
      };
    }
    // sum(1)(2)(3)() === 6
    ```
- **Interview tip:** For infinite currying, mention that if the interviewer wants `sum(1)(2)(3)` without trailing `()`, you can override `toString`/`valueOf` on the returned function, though an explicit terminator `()` is cleaner in production.

### 23. Generator Functions (`function*` & `yield`)

- **Simple explanation:** A generator is a special function (`function*`) whose execution can be paused at `yield` expressions and resumed later via `.next()`, returning `{ value, done }` on each step.
- **Key details / Trade-offs:**
  - **Lazy Evaluation:** Generates values on demand, allowing infinite sequences (e.g., ID generators, Fibonacci) without allocating huge arrays.
  - **Two-way communication:** You can pass a value *into* a paused generator via `gen.next(arg)`.
  - **Async control flow:** Before `async`/`await` existed, libraries like `co` and `redux-saga` used generators to manage complex async workflows and cancellation.
- **Interview tip:** Mention `redux-saga` or custom iterators (`[Symbol.iterator]()`) as real-world places where generators shine.

### 24. Debouncing vs. Throttling

- **Simple explanation:** **Debouncing** delays execution until a quiet period has passed with no new calls (great for search inputs). **Throttling** ensures a function executes at most once every `N` milliseconds regardless of how often it is triggered (great for scroll/resize handlers).
- **Key details / Trade-offs:**
  - **Debounce:** Resets the timer on every call. Use cases: autocomplete search, window resize end, form auto-save.
  - **Throttle:** Fires immediately (leading) or at fixed intervals (trailing). Use cases: infinite scroll position checks, button spam prevention, mousemove tracking.
- **Interview tip:** Always clarify whether the caller needs **leading** execution (fire immediately on first event) or **trailing** execution (fire after the wait).

### 25. Memoization & Caching in JavaScript

- **Simple explanation:** Memoization is an optimization technique that caches the return value of a pure function keyed by its arguments so repeated calls with identical inputs return instantly without recomputation.
- **Key details / Trade-offs:**
  - **Works best for:** Pure functions (same input -> same output, no side effects) with expensive computation (e.g., recursive DP, heavy data transforms).
  - **Cache key pitfalls:** `JSON.stringify(args)` fails on functions, `Map`/`Set`, circular refs, and property-order differences (`{a:1, b:2}` vs `{b:2, a:1}`). For object keys, consider nested `Map` / `WeakMap` tries.
  - **Memory risk:** Unbounded caches leak memory—use an **LRU cache** or `WeakMap` in long-lived apps.
- **Interview tip:** Mention cache eviction (LRU / max size) so the interviewer knows you think about memory limits in production.

### 26. Shallow Copy vs. Deep Copy (`deepClone` Polyfill)

- **Simple explanation:** A shallow copy duplicates only top-level properties (nested objects still share references), whereas a deep copy recursively clones all nested structures so mutations never leak to the original.
- **Key details / Trade-offs:**
  - **Shallow Copy:** `{ ...obj }`, `Object.assign({}, obj)`, `[...arr]`, `arr.slice()`.
  - **Built-in Deep Copy:** `structuredClone(obj)` (handles circular refs, `Date`, `Map`, `Set`, `RegExp`, but throws on functions/DOM nodes). `JSON.parse(JSON.stringify(obj))` drops `undefined`, functions, `Symbol`, `Date` (becomes string), and crashes on circular references.
  - **`deepClone` Polyfill (handles circular refs via `WeakMap`):**
    ```js
    function deepClone(value, seen = new WeakMap()) {
      if (value === null || typeof value !== "object") return value;
      if (seen.has(value)) return seen.get(value);
      if (value instanceof Date) return new Date(value);
      if (value instanceof RegExp) return new RegExp(value);

      const clone = Array.isArray(value) ? [] : {};
      seen.set(value, clone);

      for (const key of Reflect.ownKeys(value)) {
        clone[key] = deepClone(value[key], seen);
      }
      return clone;
    }
    ```
- **Interview tip:** Adding `seen = new WeakMap()` to handle circular references immediately separates a senior answer from a basic recursive one.

### 27. Polyfills: `map`, `filter`, `reduce`, `forEach`, `find`

- **Simple explanation:** Array higher-order methods iterate over array indices (skipping sparse holes), invoke a callback with `(element, index, array)` and optional `thisArg`, and return a new value or array without mutating the original.
- **Key details / Trade-offs:**
  ```js
  Array.prototype.myForEach = function (cb, thisArg) {
    for (let i = 0; i < this.length; i++) {
      if (i in this) cb.call(thisArg, this[i], i, this);
    }
  };

  Array.prototype.myMap = function (cb, thisArg) {
    const res = new Array(this.length);
    for (let i = 0; i < this.length; i++) {
      if (i in this) res[i] = cb.call(thisArg, this[i], i, this);
    }
    return res;
  };

  Array.prototype.myFilter = function (cb, thisArg) {
    const res = [];
    for (let i = 0; i < this.length; i++) {
      if (i in this && cb.call(thisArg, this[i], i, this)) res.push(this[i]);
    }
    return res;
  };

  Array.prototype.myFind = function (cb, thisArg) {
    for (let i = 0; i < this.length; i++) {
      if (i in this && cb.call(thisArg, this[i], i, this)) return this[i];
    }
    return undefined;
  };

  Array.prototype.myReduce = function (cb, initialValue) {
    let hasInit = arguments.length >= 2;
    let acc = initialValue;
    let start = 0;
    if (!hasInit) {
      while (start < this.length && !(start in this)) start++;
      if (start >= this.length) throw new TypeError("Reduce of empty array with no initial value");
      acc = this[start++];
    }
    for (let i = start; i < this.length; i++) {
      if (i in this) acc = cb(acc, this[i], i, this);
    }
    return acc;
  };
  ```
- **Interview tip:** Checking `if (i in this)` (for sparse arrays) and throwing `TypeError` on empty `reduce` with no `initialValue` are the two edge cases interviewers love to see.

### 28. Polyfills: `call`, `apply`, `bind`

- **Simple explanation:** `call` and `apply` temporarily attach the function as a unique `Symbol` property on the target context object, invoke it, and clean up; `bind` returns a wrapper that merges bound and call-time arguments and supports `new`.
- **Key details / Trade-offs:**
  ```js
  Function.prototype.myCall = function (context, ...args) {
    const ctx = context == null ? globalThis : Object(context);
    const fnKey = Symbol();
    ctx[fnKey] = this;
    const res = ctx[fnKey](...args);
    delete ctx[fnKey];
    return res;
  };

  Function.prototype.myApply = function (context, args = []) {
    const ctx = context == null ? globalThis : Object(context);
    const fnKey = Symbol();
    ctx[fnKey] = this;
    const res = ctx[fnKey](...args);
    delete ctx[fnKey];
    return res;
  };

  Function.prototype.myBind = function (context, ...boundArgs) {
    const fn = this;
    function bound(...callArgs) {
      const isNew = this instanceof bound;
      return fn.apply(isNew ? this : context, [...boundArgs, ...callArgs]);
    }
    bound.prototype = Object.create(fn.prototype);
    return bound;
  };
  ```
- **Interview tip:** Using `Symbol()` instead of a string key prevents accidentally overwriting an existing property on `context`, and `this instanceof bound` ensures `new` still works on bound constructors.

### 29. Polyfills: `debounce` & `throttle`

- **Simple explanation:** `debounce` clears and resets a timer on every invocation; `throttle` tracks a cooldown/timer so the callback runs at most once per `limit` ms.
- **Key details / Trade-offs:**
  ```js
  function debounce(fn, delay) {
    let timerId;
    return function (...args) {
      clearTimeout(timerId);
      timerId = setTimeout(() => fn.apply(this, args), delay);
    };
  }

  function throttle(fn, limit) {
    let inThrottle = false;
    return function (...args) {
      if (!inThrottle) {
        fn.apply(this, args);
        inThrottle = true;
        setTimeout(() => (inThrottle = false), limit);
      }
    };
  }
  ```
- **Interview tip:** Preserve `this` and `args` using `fn.apply(this, args)` (never a bare `fn(...args)`), and mention adding a `.cancel()` method for cleanup on unmount.

### 30. Polyfill: `flattenObject` (Deeply Nested Object)

- **Simple explanation:** Recursively traverses an object's keys, concatenating nested paths with a delimiter (e.g., `"user.address.city"`) until reaching primitive values or non-plain objects.
- **Key details / Trade-offs:**
  ```js
  function flattenObject(obj, parentKey = "", res = {}) {
    for (const key of Object.keys(obj)) {
      const fullKey = parentKey ? `${parentKey}.${key}` : key;
      const val = obj[key];
      if (val !== null && typeof val === "object" && !Array.isArray(val)) {
        flattenObject(val, fullKey, res);
      } else {
        res[fullKey] = val;
      }
    }
    return res;
  }
  ```
- **Interview tip:** Ask the interviewer upfront whether arrays should also be flattened (e.g., `items.0.name`) or kept intact as leaf values.

### 31. Polyfills: `memoize` & `retry`

- **Simple explanation:** `memoize` wraps a function with a `Map` cache; `retry` executes an async function up to `retries` times with an optional delay/backoff before rejecting.
- **Key details / Trade-offs:**
  ```js
  function memoize(fn, keyResolver = (...args) => JSON.stringify(args)) {
    const cache = new Map();
    return function (...args) {
      const key = keyResolver(...args);
      if (cache.has(key)) return cache.get(key);
      const result = fn.apply(this, args);
      cache.set(key, result);
      return result;
    };
  }

  async function retry(fn, retries = 3, delay = 500) {
    for (let attempt = 0; attempt <= retries; attempt++) {
      try {
        return await fn();
      } catch (err) {
        if (attempt === retries) throw err;
        await new Promise((r) => setTimeout(r, delay * 2 ** attempt)); // exponential backoff
      }
    }
  }
  ```
- **Interview tip:** In `retry`, adding exponential backoff (`delay * 2 ** attempt`) plus optional jitter shows production awareness against thundering herds.

### 32. Custom React Hook: `useDebounce` for Input

- **Simple explanation:** `useDebounce(value, delay)` returns a debounced copy of a rapidly changing value (like a search query) that only updates after `delay` ms of inactivity, preventing excessive API calls.
- **Key details / Trade-offs:**
  ```tsx
  import { useState, useEffect } from "react";

  export function useDebounce<T>(value: T, delay = 300): T {
    const [debounced, setDebounced] = useState(value);

    useEffect(() => {
      const timer = setTimeout(() => setDebounced(value), delay);
      return () => clearTimeout(timer); // cleanup cancels previous timer
    }, [value, delay]);

    return debounced;
  }
  ```
- **Interview tip:** Also mention pairing `useDebounce` with `AbortController` in the fetch `useEffect` so stale in-flight responses never overwrite newer ones (race condition protection).

### 33. Reusable React Component: Searchable Multi-Select Dropdown

- **Simple explanation:** A production-ready multi-select dropdown separates state management (selected IDs, search query, open/closed) from rendering, supports keyboard navigation, and closes on outside clicks.
- **Key details / Trade-offs:**
  - **Core API:** `options`, `value` (controlled array), `onChange`, `placeholder`, optional `renderOption` prop.
  - **Accessibility (a11y):** Use `role="combobox"`, `aria-expanded`, `aria-multiselectable="true"`, `ArrowUp`/`ArrowDown`/`Enter`/`Escape` keyboard support.
  - **UX Details:** Display selected items as removable chips/tags, filter options via `useMemo`, close on `mousedown` outside (`useRef` + `contains`), and portal the menu if parent has `overflow: hidden`.
- **Interview tip:** Mentioning keyboard navigation (`Escape`, `ArrowDown`) and `AbortController`/async search support immediately elevates your answer from junior to senior.

### 34. CSR vs. SSR vs. SSG (and ISR)

- **Simple explanation:** **CSR** renders HTML in the browser via JS; **SSR** renders HTML on the server per request; **SSG** pre-renders HTML once at build time; **ISR** (Incremental Static Regeneration) updates static pages in the background after a `revalidate` window.
- **Key details / Trade-offs:**
  - **CSR:** Great for authenticated dashboards; weak initial FCP/SEO on slow devices.
  - **SSR:** Fast First Contentful Paint (FCP) and fresh per-user SEO data; higher server compute cost and TTFB.
  - **SSG:** Ultra-fast CDN delivery, near-zero server cost; stale until next build (fixed by ISR).
- **Interview tip:** Frame it as a per-route decision in Next.js App Router rather than an all-or-nothing app choice.

### 35. Code Splitting & Lazy Loading

- **Simple explanation:** Code splitting breaks a large JS bundle into smaller chunks loaded on demand, reducing initial download and parse time so the app becomes interactive faster.
- **Key details / Trade-offs:**
  - **Route-based splitting:** `const Settings = React.lazy(() => import("./Settings"))` wrapped in `<Suspense fallback={<Spinner />}>`.
  - **Component/library-based splitting:** Dynamically import heavy modals, charts, or rich-text editors only when opened (`next/dynamic`).
  - **Prefetching:** Preload likely next routes on hover/viewport (`<Link prefetch>`) so lazy loading feels instant.
- **Interview tip:** Warn against over-splitting tiny components—too many small network requests can hurt performance more than one medium chunk.

---

## 🔴 Level 3: Hard — System Design, Scale & Production

### 36. Infinite Microtask Starvation & How to Handle It

- **Simple explanation:** Because the Event Loop drains the *entire* Microtask Queue before moving to macrotasks or browser rendering, a recursive microtask (`Promise.resolve().then(loop)` or `queueMicrotask(loop)`) starves the UI thread, freezing clicks, timers, and paints indefinitely.
- **Key details / Trade-offs:**
  - **Why it happens:** Each microtask enqueues another microtask in the same tick, so the queue never empties and `requestAnimationFrame` / `setTimeout` / DOM events never run.
  - **How to handle / prevent it:**
    1. **Yield to the Macrotask Queue:** Periodically break chains with `setTimeout(fn, 0)` or `scheduler.yield()` so rendering and user input can interleave.
    2. **Time-Slicing / Chunking:** Process work in batches (e.g., check `performance.now() - start > 16` and yield).
    3. **Recursion Guards & Offloading:** Add max-iteration limits/circuit breakers, or move heavy loops to a **Web Worker**.
- **Interview tip:** Explicitly contrast `Promise.then(loop)` (freezes the tab) with `setTimeout(loop, 0)` (allows paints and user events between iterations).

### 37. Polyfill: Core `Promise` Implementation

- **Simple explanation:** A `Promise` wraps a state machine (`pending` -> `fulfilled` | `rejected`), stores `.then` handler queues when async, and schedules callbacks as microtasks (`queueMicrotask`) upon settlement.
- **Key details / Trade-offs:**
  ```js
  class MyPromise {
    constructor(executor) {
      this.state = "pending";
      this.value = undefined;
      this.onFulfilledCbs = [];
      this.onRejectedCbs = [];

      const resolve = (val) => {
        if (this.state !== "pending") return;
        this.state = "fulfilled";
        this.value = val;
        this.onFulfilledCbs.forEach((cb) => cb());
      };

      const reject = (err) => {
        if (this.state !== "pending") return;
        this.state = "rejected";
        this.value = err;
        this.onRejectedCbs.forEach((cb) => cb());
      };

      try { executor(resolve, reject); } catch (e) { reject(e); }
    }

    then(onFulfilled, onRejected) {
      return new MyPromise((resolve, reject) => {
        const handle = (fn, fallback) => () => {
          queueMicrotask(() => {
            try {
              if (typeof fn !== "function") return fallback(this.value);
              const res = fn(this.value);
              res instanceof MyPromise ? res.then(resolve, reject) : resolve(res);
            } catch (err) {
              reject(err);
            }
          });
        };

        if (this.state === "fulfilled") handle(onFulfilled, resolve)();
        else if (this.state === "rejected") handle(onRejected, reject)();
        else {
          this.onFulfilledCbs.push(handle(onFulfilled, resolve));
          this.onRejectedCbs.push(handle(onRejected, reject));
        }
      });
    }

    catch(onRejected) {
      return this.then(undefined, onRejected);
    }
  }
  ```
- **Interview tip:** Wrapping callbacks in `queueMicrotask` and supporting chaining by returning a `new MyPromise` are the two critical details interviewers check.

### 38. Polyfills: `Promise.all`, `Promise.any`, `Promise.allSettled`, `Promise.race`, `Promise.prototype.finally`

- **Simple explanation:** These combinators coordinate multiple promises with different short-circuiting rules: `all` fails fast on first rejection; `any` succeeds fast on first fulfillment; `allSettled` waits for all; `race` settles with the very first settled promise; `finally` runs cleanup regardless of outcome.
- **Key details / Trade-offs:**
  ```js
  Promise.myAll = (promises) =>
    new Promise((resolve, reject) => {
      const arr = Array.from(promises);
      if (arr.length === 0) return resolve([]);
      const results = new Array(arr.length);
      let completed = 0;
      arr.forEach((p, i) => {
        Promise.resolve(p).then((val) => {
          results[i] = val;
          if (++completed === arr.length) resolve(results);
        }, reject);
      });
    });

  Promise.myRace = (promises) =>
    new Promise((resolve, reject) => {
      for (const p of promises) Promise.resolve(p).then(resolve, reject);
    });

  Promise.myAllSettled = (promises) =>
    Promise.myAll(
      Array.from(promises).map((p) =>
        Promise.resolve(p).then(
          (value) => ({ status: "fulfilled", value }),
          (reason) => ({ status: "rejected", reason })
        )
      )
    );

  Promise.myAny = (promises) =>
    new Promise((resolve, reject) => {
      const arr = Array.from(promises);
      if (arr.length === 0) return reject(new AggregateError([], "All promises were rejected"));
      const errors = new Array(arr.length);
      let rejected = 0;
      arr.forEach((p, i) => {
        Promise.resolve(p).then(resolve, (err) => {
          errors[i] = err;
          if (++rejected === arr.length) reject(new AggregateError(errors, "All promises were rejected"));
        });
      });
    });

  Promise.prototype.myFinally = function (cb) {
    return this.then(
      (val) => Promise.resolve(cb()).then(() => val),
      (err) => Promise.resolve(cb()).then(() => { throw err; })
    );
  };
  ```
- **Interview tip:** Always wrap inputs in `Promise.resolve(p)` (in case non-promise primitives are passed) and preserve index order (`results[i] = val`) instead of `.push()`.

### 39. Polyfill: `mapLimit` (Bounded Concurrency)

- **Simple explanation:** `mapLimit(items, limit, asyncFn)` processes an array of async tasks with at most `limit` tasks running concurrently, preserving output order and avoiding overwhelming APIs or browser connection pools.
- **Key details / Trade-offs:**
  ```js
  async function mapLimit(items, limit, asyncFn) {
    const results = new Array(items.length);
    let nextIndex = 0;

    async function worker() {
      while (nextIndex < items.length) {
        const current = nextIndex++;
        results[current] = await asyncFn(items[current], current);
      }
    }

    const workers = Array.from({ length: Math.min(limit, items.length) }, worker);
    await Promise.all(workers);
    return results;
  }
  ```
- **Interview tip:** The worker-pool pattern (`Math.min(limit, items.length)` workers pulling from a shared `nextIndex`) is much cleaner and faster than batching with `Promise.all` chunks because fast tasks don't wait for slow ones in a batch.

### 40. Polyfills: `EventEmitter` & `setInterval`

- **Simple explanation:** `EventEmitter` implements the pub/sub pattern (`on`, `off`, `once`, `emit`). `setInterval` can be polyfilled with recursive `setTimeout` so the next tick is scheduled only after the previous callback finishes (preventing overlapping executions).
- **Key details / Trade-offs:**
  ```js
  class EventEmitter {
    constructor() { this.events = new Map(); }
    on(event, fn) {
      if (!this.events.has(event)) this.events.set(event, new Set());
      this.events.get(event).add(fn);
      return () => this.off(event, fn);
    }
    off(event, fn) { this.events.get(event)?.delete(fn); }
    once(event, fn) {
      const wrapper = (...args) => { this.off(event, wrapper); fn(...args); };
      return this.on(event, wrapper);
    }
    emit(event, ...args) {
      this.events.get(event)?.forEach((fn) => fn(...args));
    }
  }

  function mySetInterval(fn, delay, ...args) {
    let active = true;
    let timerId;
    function tick() {
      if (!active) return;
      timerId = setTimeout(() => {
        fn(...args);
        tick();
      }, delay);
    }
    tick();
    return () => { active = false; clearTimeout(timerId); };
  }
  ```
- **Interview tip:** Using `Set` in `EventEmitter` gives $O(1)$ `off()` removal and automatically avoids duplicate listener registrations.

### 41. Optimizing React Rendering for 10k+ Row Lists (Virtualization)

- **Simple explanation:** Rendering 10,000 DOM nodes stalls layout, paint, and memory. **Virtualization (windowing)** renders only the ~20–30 rows visible in the viewport (plus a small overscan buffer) and positions them inside a spacer container matching the total scroll height.
- **Key details / Trade-offs:**
  - **Libraries:** `@tanstack/react-virtual` (headless, supports dynamic row heights) or `react-window`.
  - **Additional Optimizations:**
    - Memoize row components (`React.memo`) with stable callbacks (`useCallback`) and primitive props.
    - Offload client-side sorting/filtering of 10k rows to a **Web Worker** or use server-side pagination/cursoring.
    - Use `content-visibility: auto` in CSS for simpler non-virtualized sections.
- **Interview tip:** Mention the trade-off of virtualization: native browser `Ctrl+F` find-in-page won't match off-screen rows unless you build a custom search-and-scroll-to-index handler.

### 42. Hydration in Next.js & Resolving Hydration Mismatches

- **Simple explanation:** Hydration is the process where React attaches event listeners and reconciles its virtual DOM against the HTML already rendered by the server. A **hydration mismatch** occurs when the client's first render produces a different DOM tree than the server's HTML.
- **Key details / Trade-offs:**
  - **Common Causes:**
    - Reading browser-only globals (`window`, `localStorage`, `matchMedia`) during render.
    - Non-deterministic values (`Date.now()`, `Math.random()`, locale-dependent date formatting) differing between server and client.
    - Invalid HTML nesting (e.g., `<p>` inside `<p>`, `<div>` inside `<p>`) that the browser auto-corrects before React hydrates.
  - **Fixes:**
    - Defer client-only UI to `useEffect` (e.g., `const [mounted, setMounted] = useState(false)`).
    - Use `suppressHydrationWarning` strictly for intentional leaf differences like timestamps.
    - Dynamic import with `{ ssr: false }` (`next/dynamic`) for browser-only widgets.
- **Interview tip:** Point out that `suppressHydrationWarning` only silences one level deep—it is not a fix for structural mismatches.

### 43. Handling API Rate Limits Gracefully on the Frontend

- **Simple explanation:** Gracefully handling rate limits (`429 Too Many Requests`) requires both *preventing* unnecessary requests on the client and *recovering* cleanly when limits are hit.
- **Key details / Trade-offs:**
  - **Prevention:** Debounce search/filter inputs, deduplicate in-flight requests (React Query / SWR), cache responses with `staleTime`, and batch/aggregate calls where possible.
  - **Recovery on `429`:**
    - Respect the `Retry-After` response header; otherwise use **exponential backoff with jitter**.
    - Cap concurrent requests using a client-side queue (`mapLimit` / token bucket).
    - Pause background polling/refetches (`refetchOnWindowFocus: false` when throttled) and show a non-blocking banner/toast ("High traffic—retrying in 5s") rather than a hard crash.
- **Interview tip:** Mention **jitter** alongside exponential backoff so thousands of tabs don't retry at the exact same millisecond after a server outage.

### 44. Scalable React App Architecture for a 100+ Page Dashboard

- **Simple explanation:** A 100+ page dashboard stays maintainable by organizing code by **feature/domain** rather than file type, enforcing strict boundaries between server state, UI state, and shared design primitives, and lazy-loading routes.
- **Key details / Trade-offs:**
  - **Folder Structure (Feature-Sliced / Domain-Driven):** `src/features/<domain>/{api, components, hooks, routes}` + `src/shared/{ui, lib, utils}`.
  - **State Separation:** Server state in **TanStack Query** (caching, deduplication, invalidation); URL state in search params (filters, pagination, tabs); minimal global client state (auth, theme) in Zustand/Context.
  - **Performance & DX:** Route-based code splitting, typed API contracts (OpenAPI/tRPC/Zod), Role-Based Access Control (RBAC) route guards, and error boundaries per widget/route so one failing chart doesn't crash the page.
- **Interview tip:** Emphasize keeping filter/pagination state in the **URL**—in enterprise dashboards, users constantly bookmark and share filtered views.

### 45. Building a Shared Component Library for Multiple Teams

- **Simple explanation:** A multi-team component library succeeds when it balances strict consistency (design tokens, accessibility, versioning) with flexibility (headless primitives, composition over prop explosion).
- **Key details / Trade-offs:**
  - **Architecture:** Monorepo (Turborepo/Nx) with a `tokens` package (CSS variables for colors/spacing/themes) + `ui` package (built on accessible headless primitives like Radix UI / React Aria).
  - **API Design:** Prefer **compound components** (`<Select><Select.Trigger /><Select.List /></Select>`) over 30 boolean props.
  - **Governance & Release:** Semantic versioning (Changesets), Storybook + visual regression testing (Chromatic/Playwright), strict TypeScript types, tree-shakeable ESM builds, and clear deprecation/codemod guides.
- **Interview tip:** Mention **accessibility and keyboard support** as non-negotiable reasons to build on headless primitives rather than hand-rolling focus traps and ARIA attributes.

### 46. Frontend Architecture for 1M+ Daily Active Users (DAU)

- **Simple explanation:** Serving 1M+ DAU requires pushing as much work as possible to the edge/CDN, keeping Core Web Vitals (LCP, INP, CLS) fast on low-end devices, and building strong observability and safe rollout pipelines.
- **Key details / Trade-offs:**
  - **Delivery & Caching:** Multi-region CDN with immutable hashed static assets (`Cache-Control: max-age=31536000, immutable`), SSR/ISR at the edge, Brotli compression, and image optimization (AVIF/WebP + responsive `srcset`).
  - **Performance Budgets:** Strict JS bundle budgets enforced in CI, code splitting, prefetching, and Web Workers for heavy client compute.
  - **Reliability & Observability:** Real User Monitoring (RUM) tracking Web Vitals, Sentry for JS errors + source maps, feature flags for gradual rollouts/instant kill switches, and graceful degradation (skeletons, offline/retry states).
- **Interview tip:** Tie architectural choices directly to **Core Web Vitals** (LCP < 2.5s, INP < 200ms, CLS < 0.1) and mention RUM—1M DAU means you will have users on slow 3G Android devices.

### 47. Behavioral: Handling a Critical Production UI Bug

- **Simple explanation:** Interviewers look for calm triage, fast mitigation to protect users, root-cause analysis, and systemic prevention (not blame).
- **Key details / Trade-offs (STAR Framework):**
  - **Mitigate First:** Reproduce, check Sentry/RUM blast radius, and roll back the deployment or flip a feature flag within minutes—don't debug live while users are blocked.
  - **Fix & Verify:** Isolate the root cause, ship a targeted fix with a regression test (unit/Playwright), and monitor error rates post-deploy.
  - **Prevent:** Run a blameless postmortem and add guardrails (e.g., CI check, schema validation, error boundary).
- **Interview tip:** Quantify the impact and recovery time (e.g., "Rolled back in 4 minutes, impacted <2% of checkout sessions, added E2E test to block recurrence").

### 48. Behavioral: Balancing Tech Debt vs. New Features

- **Simple explanation:** Tech debt should be framed in business terms—velocity, bug rate, and onboarding cost—rather than "clean code for its own sake."
- **Key details / Trade-offs:**
  - **Categorize Debt:** Separate *high-interest debt* (blocking current features or causing outages) from *low-interest debt* (cosmetic refactors in stable code).
  - **Execution Strategy:** Use the Boy Scout Rule for small cleanups inside feature PRs, and negotiate dedicated capacity (e.g., 15–20% per sprint or a hardening week) for larger migrations using concrete metrics (build times, bundle size, bug count).
- **Interview tip:** Show that you sometimes *intentionally* take on scoped tech debt to hit a critical launch, with a tracked ticket and plan to pay it down.

### 49. Behavioral: Resolving Conflicts with Designers & Backend Engineers

- **Simple explanation:** Treat cross-functional disagreements as shared problem-solving around user outcomes and constraints, backed by prototypes and data.
- **Key details / Trade-offs:**
  - **With Designers:** If a custom animation/layout hurts performance or accessibility, build a quick prototype or show Lighthouse/a11y data and propose a middle-ground alternative that preserves the visual intent.
  - **With Backend Engineers:** When API shapes cause N+1 waterfalls or over-fetching, document the exact UI latency impact and propose a pragmatic contract (BFF, pagination, or field projection) that works for both sides.
- **Interview tip:** Never frame it as "frontend vs. backend"—frame it as "optimizing the end-to-end user experience within our delivery timeline."

### 50. Behavioral: Explaining Technical Decisions to Non-Technical Stakeholders

- **Simple explanation:** Translate technical choices (caching, refactoring, SSR, bundle size) into business outcomes: conversion, revenue, reliability, and time-to-market.
- **Key details / Trade-offs:**
  - **Avoid Jargon:** Instead of "we need to eliminate hydration mismatches and reduce TBT," say "fixing how pages load will stop buttons from feeling frozen on mobile, which directly improves checkout completion."
  - **Present Options:** Give 2–3 clear options with cost, timeline, and risk trade-offs, plus your recommendation.
- **Interview tip:** End with a clear recommendation and a measurable success metric so stakeholders can make an informed decision quickly.


---

## 📚 Frontend & React Deep-Dive Reference Links

| Resource | Description | Link |
|---|---|---|
| **ReactJS Interview Questions (500 Q&As)** | Core React, Router, Redux, Hooks, Testing, Coding Exercises & Projects | [sudheerj/reactjs-interview-questions](https://github.com/sudheerj/reactjs-interview-questions) |
| **JavaScript Interview Questions** | Core JS Q&A companion repo | [sudheerj/javascript-interview-questions](https://github.com/sudheerj/javascript-interview-questions) |
| **LeetCode 30 Days of JavaScript** | Hands-on JS closures, promises, debounce & array coding problems | [LeetCode Study Plan](https://leetcode.com/studyplan/30-days-of-javascript/) |
| **Roadside Coder — JS Polyfills & Questions** | Video walkthroughs for JS polyfills and frontend interview problems | [YouTube Playlist](https://www.youtube.com/watch?v=oUWRxJ19gfE&list=PLKhlp2qtUcSaCVJEt4ogEFs6I41pNnMU5) |
| **Namaste JavaScript** | Deep-dive on execution context, hoisting, closures & event loop | [YouTube Playlist](https://www.youtube.com/watch?v=pN6jk0uUrD8&list=PLlasXeu85E9cQ32gLCvAvr9vNaUccPVNP) |
| **javascript.info** | Modern JavaScript fundamentals, data types & browser DOM reference | [javascript.info](https://javascript.info/) |
