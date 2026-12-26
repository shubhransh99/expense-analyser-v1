# Expense Analyser

A Node.js CLI script that reads `expenses.txt` synchronously and asynchronously, calculates totals and category summaries using higher-order functions, and tracks a running budget using closures.

## Questions & Answers

### 1. What did you predict for `Warmup.js`, and what did it print? Explain the first line and the error from Part B.
`Warmup.js` printed `undefined`, `99 1`, `3`, and `false true`. The first line (`console.log(a)`) printed `undefined` because `var a` is hoisted to the top of its scope and initialized with `undefined` before assignment. In Part B, uncommenting `console.log(b)` throws `ReferenceError: Cannot access 'b' before initialization` because `let b` is hoisted into the Temporal Dead Zone (TDZ) and cannot be accessed until its declaration line is reached.

### 2. Why did `Loop finished` print before `Async read finished`? Who did the reading while your loop was running?
`fs.readFile` is non-blocking, so Node.js offloaded the file-reading task to `libuv`'s thread pool (which coordinates with the OS kernel) and immediately continued executing the synchronous `for` loop on the main JavaScript thread. Once the loop finished and the call stack was empty, the Event Loop picked up the completed read callback and printed `Async read finished`.

### 3. How does `tracker` remember `spent` after `createBudgetTracker` has returned?
`tracker` is a closure—the inner `spend` function retains a reference to its lexical environment from `createBudgetTracker`. Even after `createBudgetTracker` finishes executing and pops off the call stack, the `spent` variable stays alive in memory for `tracker` to read and update across calls.

### 4. What does the `^` in front of the `lodash` version in `package.json` mean, and why is `package-lock.json` created?
The caret (`^`) in `"lodash": "^4.18.1"` allows npm to install compatible newer minor or patch updates (such as `4.19.x` or `4.18.2`) without upgrading to a breaking major version (`5.0.0`). `package-lock.json` records the exact resolved version tree and integrity hashes of all installed packages so that every environment installs the exact same dependency versions.
