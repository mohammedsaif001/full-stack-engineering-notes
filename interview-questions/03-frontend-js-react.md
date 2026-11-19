# Frontend, JavaScript & React — Interview Questions & Notes

> Consolidated from `scratchpad/Interview-Prep/03_Frontend_JavaScript_React/` and technical Instagram carousels.

---

## 1. JavaScript "Concepts and Questions" (Teams note, 16 Dec 2025)
Resources:
- LeetCode 30 Days of JS (VIMP): https://leetcode.com/studyplan/30-days-of-javascript/
- Roadside Coder playlist (polyfills & questions): https://www.youtube.com/watch?v=oUWRxJ19gfE&list=PLKhlp2qtUcSaCVJEt4ogEFs6I41pNnMU5
- Namaste JavaScript: https://www.youtube.com/watch?v=pN6jk0uUrD8&list=PLlasXeu85E9cQ32gLCvAvr9vNaUccPVNP
- Documentation & fundamentals: https://javascript.info
- React questions repo: https://github.com/sudheerj/reactjs-interview-questions

### Core JS Concepts
- Scope in JS (Global, functional, block) & Scope chaining
- Primitive vs non-primitive in JS
- `var`, `let`, and `const` & Temporal Dead Zone (TDZ)
- Hoisting & Variable shadowing
- Prototypes in JS, Prototype object, Prototype chaining
- Closures & Lexical environment
- Pass by reference vs pass by value
- Currying in JS & Infinite currying problem
- Memoization in JS
- Rest parameter & Spread operators
- How many ways you can create an object in JS
- Generator functions in JS
- JavaScript single-threaded language, Execution context, Call stack, Garbage collection
- Callbacks (why we need), Callback hell
- Event loop, Callback queue, Microtask queue
- If a microtask has a function which continuously puts its return function in the microtask queue infinitely, how to handle this?
- Promises, `async`/`await`, `.then`/`.catch`
- Event propagation, Event bubbling, Event capturing, `stopPropagation`, Event delegation
- Type coercion vs conversion in JS & Equality (`===` vs `==`)
- Throttle & Debounce
- How JavaScript parses and compiles your code, step by step
- First-class functions, Higher-order functions, IIFE (Immediately Invoked Function Expressions)
- Function declaration, expression, anonymous functions, arrow functions
- `call`, `apply`, and `bind` — why do we use them & `this` concept in JS
- `Maplimit`
- What does `static` mean in a JavaScript class?
- `undefined` vs `not-defined` vs `null` in JS
- `async` vs `defer`
- Strict mode

### Polyfills to Implement
- `map`, `reduce`, `filter`, `forEach`, `find`
- `call`, `apply`, `bind`
- `Promise`, `Promise.all()`, `Promise.any()`, `Promise.allSettled()`, `Promise.race()`, `Promise.prototype.finally`
- `Maplimit` / Parallel limit function
- `Debounce` & `Throttle`
- `EventEmitter`
- `setInterval` polyfill
- Deep vs shallow copy
- Flatten deeply nested object
- Memoization / caching
- `retry`

---

## 2. LinkedIn: Frontend Interview — Persistent Systems (25+ LPA, 4+ yrs, via referral — Utpal Mahata)
Link: https://lnkd.in/p/gyMDBr9S (saved 25 Oct 2026) · Author's full frontend guide: https://lnkd.in/gP9BHyPn

- **Round 1 Technical:** event loop and async execution in JS · custom React hook that debounces input · reusable dropdown with search + multi-select · optimizing React rendering for 10k+ row lists · controlled vs uncontrolled components.
- **Round 2 Advanced/Design:** scalable React app for a 100+ page dashboard · code splitting & lazy loading · handling API rate limits gracefully on the frontend · hydration in Next.js and when it causes mismatches · building a component library for multiple teams · CSR vs SSR vs SSG · frontend architecture for 1M+ daily users.
- **Round 3 Managerial/Behavioral:** a critical production UI bug and how you handled it · tech debt vs new features · conflicts with designers/backend · explaining technical decisions to non-technical stakeholders.
