# Node.js Interview Questions and Answers

Interview preparation for backend developers with approximately four years of experience.

> Questions 1–18 are reconstructed study notes. Questions 19–30 retain the original interview-answer paragraphs in plain Markdown, with consolidated examples and tips.

## Contents

1. [What is Node.js?](#question-1)
2. [What does cross-platform mean?](#question-2)
3. [How does Node.js handle concurrency?](#question-3)
4. [What is libuv?](#question-4)
5. [What is the event loop?](#question-5)
6. [What are the different phases of the event loop?](#question-6)
7. [What is the difference between process.nextTick() and setImmediate()?](#question-7)
8. [What is the difference between microtask and callback queues?](#question-8)
9. [Is Node.js single-threaded or multithreaded?](#question-9)
10. [Can synchronous code block the event loop?](#question-10)
11. [Difference between process.nextTick(), setImmediate(), and setTimeout()?](#question-11)
12. [How does Node.js handle I/O operations?](#question-12)
13. [What are the main Node.js core modules?](#question-13)
14. [How is Node.js different from browser JavaScript?](#question-14)
15. [What are the advantages of Node.js?](#question-15)
16. [Difference between Node.js and Express or NestJS?](#question-16)
17. [What is process.env?](#question-17)
18. [What is the role of package.json?](#question-18)
19. [What is the role of Node Package Manager (npm)?](#question-19)
20. [What is the difference between npm and Yarn?](#question-20)
21. [How do CommonJS and ES Modules differ in Node.js?](#question-21)
22. [Explain require(), module.exports, and exports.](#question-22)
23. [What is the difference between require() and import?](#question-23)
24. [How do you implement circular dependencies in Node.js?](#question-24)
25. [How do you import only specific functions from a module?](#question-25)
26. [How does Node.js resolve module paths?](#question-26)
27. [What is the difference between local and global modules?](#question-27)
28. [How do you cache modules in Node.js?](#question-28)
29. [How do you clear the module cache in Node.js?](#question-29)
30. [What is the difference between core modules and user-defined modules?](#question-30)

<a id="question-1"></a>

## 1. What is Node.js?

### Interview answer

Node.js is a cross-platform JavaScript runtime built on V8. It uses an event-driven architecture and non-blocking I/O to support concurrent network applications. Unlike traditional thread-per-request architectures, JavaScript normally executes on one main thread while asynchronous operations are handled through operating system facilities and libuv.

### Practical example

```javascript
console.log(process.version);
```

### Important interview tip

Node.js is a runtime, not a programming language or framework.


---

<a id="question-2"></a>

## 2. What does cross-platform mean?

### Interview answer

Cross-platform means an application can run on multiple operating systems, including Windows, Linux, and macOS. Node.js provides consistent APIs across these environments, although native dependencies and operating system differences may require adjustments.

### Practical example

```javascript
const os = require('node:os');
console.log(os.platform());
```

### Important interview tip

Use node:path instead of hardcoded path separators.


---

<a id="question-3"></a>

## 3. How does Node.js handle concurrency?

### Interview answer

Node.js handles concurrency through an event loop and non-blocking I/O. Network operations typically use operating system facilities, while selected filesystem, DNS, and cryptographic operations use the libuv thread pool. JavaScript callbacks execute on the main thread.

### Practical example

```javascript
const fs = require('node:fs/promises');
Promise.all([fs.readFile('a.txt'), fs.readFile('b.txt')]).then(console.log).catch(console.error);
```

### Important interview tip

Concurrency does not necessarily mean parallel JavaScript execution.


---

<a id="question-4"></a>

## 4. What is libuv?

### Interview answer

libuv is a cross-platform C library that provides Node.js with its event loop, asynchronous I/O abstractions, and thread pool. V8 executes JavaScript, while libuv helps coordinate asynchronous operations.

### Practical example

```javascript
const fs = require('node:fs');
fs.readFile('file.txt', (err, data) => { if (err) return console.error(err); console.log(data.toString()); });
```

### Important interview tip

Network I/O generally does not require a thread pool worker.


---

<a id="question-5"></a>

## 5. What is the event loop?

### Interview answer

The event loop coordinates asynchronous callbacks and allows Node.js to handle concurrent operations without blocking the main JavaScript thread while waiting for I/O. It processes callbacks through multiple phases, with nextTick and microtask queues processed at appropriate checkpoints.

### Practical example

```javascript
console.log('Start');
setTimeout(() => console.log('Timer'), 0);
Promise.resolve().then(() => console.log('Promise'));
console.log('End');
```

### Important interview tip

Output: Start, End, Promise, Timer.


---

<a id="question-6"></a>

## 6. What are the different phases of the event loop?

### Interview answer

The event loop includes timers, pending callbacks, idle/prepare, poll, check, and close callbacks. Timers execute eligible timer callbacks, poll handles I/O, check executes setImmediate callbacks, and close callbacks handle selected resource closure events.

### Practical example

```javascript
setImmediate(() => console.log('Check'));
setTimeout(() => console.log('Timer'), 0);
```

### Important interview tip

Top-level timer versus immediate ordering is not guaranteed. Microtasks are not event loop phases.


---

<a id="question-7"></a>

## 7. What is the difference between process.nextTick() and setImmediate()?

### Interview answer

process.nextTick schedules a callback after the current JavaScript operation before the event loop proceeds. setImmediate schedules a callback for the check phase. Excessive recursive nextTick scheduling can starve I/O.

### Practical example

```javascript
// CommonJS
setImmediate(() => console.log('Immediate'));
process.nextTick(() => console.log('Next tick'));
```

### Important interview tip

Output: Next tick, Immediate.


---

<a id="question-8"></a>

## 8. What is the difference between microtask and callback queues?

### Interview answer

Promise reactions and queueMicrotask callbacks use the microtask queue. Node.js also maintains a separate nextTick queue. Timer and I/O callbacks are processed through event loop phases. Microtasks are processed at checkpoints before proceeding to other callbacks.

### Practical example

```javascript
// CommonJS
setTimeout(() => console.log('Timer'), 0);
Promise.resolve().then(() => console.log('Promise'));
process.nextTick(() => console.log('Next tick'));
```

### Important interview tip

CommonJS output: Next tick, Promise, Timer. ES module evaluation can change nextTick ordering.


---

<a id="question-9"></a>

## 9. Is Node.js single-threaded or multithreaded?

### Interview answer

JavaScript normally runs on one main thread in Node.js. However, Node.js uses background threads for selected operations and supports worker_threads for parallel JavaScript execution. Its event-driven architecture enables concurrent I/O without assigning one JavaScript thread per request.

### Practical example

```javascript
const { isMainThread } = require('node:worker_threads');
console.log(isMainThread);
```

### Important interview tip

Use worker threads for CPU-intensive JavaScript.


---

<a id="question-10"></a>

## 10. Can synchronous code block the event loop?

### Interview answer

Yes. Synchronous filesystem operations and CPU-intensive JavaScript block the main thread until they complete. During that time, other callbacks cannot execute. Prefer asynchronous I/O and offload expensive computations when appropriate.

### Practical example

```javascript
const fs = require('node:fs');
const data = fs.readFileSync('file.txt');
console.log(data.toString());
```

### Important interview tip

Avoid synchronous file reads in frequently executed request handlers.


---

<a id="question-11"></a>

## 11. Difference between process.nextTick(), setImmediate(), and setTimeout()?

### Interview answer

process.nextTick runs after the current operation before the event loop continues. setImmediate runs in the check phase. setTimeout runs when its delay threshold has elapsed and the event loop can execute its callback.

### Practical example

```javascript
process.nextTick(() => console.log('Tick'));
setImmediate(() => console.log('Immediate'));
setTimeout(() => console.log('Timer'), 0);
```

### Important interview tip

The timer delay is a minimum threshold, not an exact execution time.


---

<a id="question-12"></a>

## 12. How does Node.js handle I/O operations?

### Interview answer

Node.js delegates asynchronous I/O to operating system mechanisms or the libuv thread pool, depending on the operation. When the operation completes, its callback or promise continuation becomes eligible to execute. This allows the main thread to process other work while waiting.

### Practical example

```javascript
const { readFile } = require('node:fs/promises');
readFile('file.txt', 'utf8').then(console.log).catch(console.error);
```

### Important interview tip

Database network requests generally use asynchronous sockets rather than the filesystem thread pool.


---

<a id="question-13"></a>

## 13. What are the main Node.js core modules?

### Interview answer

Node.js includes built-in modules such as fs, http, path, os, events, crypto, stream, url, util, and worker_threads. These provide filesystem operations, networking, cryptography, event handling, and other essential capabilities without installing external packages.

### Practical example

```javascript
const path = require('node:path');
console.log(path.join('src', 'index.js'));
```

### Important interview tip

Use the node: prefix to explicitly identify built-in modules.


---

<a id="question-14"></a>

## 14. How is Node.js different from browser JavaScript?

### Interview answer

Both execute JavaScript, but their runtime APIs differ. Browsers provide DOM and window APIs, while Node.js provides filesystem, process, networking, and server-side APIs. Both support globalThis, although their available global properties differ.

### Practical example

```javascript
console.log(typeof globalThis);
console.log(typeof process);
```

### Important interview tip

Node.js does not provide a browser DOM by default.


---

<a id="question-15"></a>

## 15. What are the advantages of Node.js?

### Interview answer

Node.js offers non-blocking I/O, an extensive package ecosystem, JavaScript across frontend and backend, and support for streaming and real-time applications. It is particularly useful for I/O-heavy services, but CPU-intensive workloads may require worker threads or separate services.

### Practical example

```javascript
const http = require('node:http');
http.createServer((req, res) => res.end('Hello')).listen(3000);
```

### Important interview tip

Node.js is not universally faster than other runtimes.


---

<a id="question-16"></a>

## 16. Difference between Node.js and Express or NestJS?

### Interview answer

Node.js is a JavaScript runtime. Express is a minimal web framework for routing and middleware. NestJS is a structured framework providing modules, controllers, dependency injection, and other architectural conventions, commonly using Express or Fastify underneath.

### Practical example

```javascript
const express = require('express');
const app = express();
app.get('/', (req, res) => res.send('Hello'));
app.listen(3000);
```

### Important interview tip

Express and NestJS run on Node.js; they do not replace the runtime.


---

<a id="question-17"></a>

## 17. What is process.env?

### Interview answer

process.env exposes environment variables to Node.js applications. It is commonly used for configuration such as ports, database URLs, and deployment settings. Values are strings or undefined when absent. Secrets should be supplied through secure deployment configuration rather than committed to source control.

### Practical example

```javascript
const port = Number(process.env.PORT ?? 3000);
console.log(port);
```

### Important interview tip

Use --env-file on supported Node.js versions or dotenv to load a local environment file.
Additional topic — uncaught exceptions: log the fatal error, exit nonzero, and let a supervisor restart the process. Do not continue normal operation.

---

<a id="question-18"></a>

## 18. What is the role of package.json?

### Interview answer

package.json defines a Node.js project's metadata, scripts, dependencies, development dependencies, and module configuration. It can specify the package entry point, supported Node.js versions, and commands for development or production. npm uses this file to manage dependencies, while package-lock.json records the exact resolved dependency tree.

### Practical example

```json
{
  "name": "node-interview",
  "version": "1.0.0",
  "type": "commonjs",
  "scripts": { "start": "node index.js" },
  "dependencies": { "express": "^5.0.0" }
}
```

### Important interview tip

dependencies are needed at runtime; devDependencies are generally for development. Commit the lockfile for reproducible installations.


---

<a id="question-19"></a>

## 19. What is the role of Node Package Manager (npm)?

### Interview answer

npm (Node Package Manager) is the default package manager for Node.js. It helps developers install, update, remove, and manage third-party packages and project dependencies. It also provides commands to run scripts, manage package versions, and publish reusable packages. Dependencies are defined in package.json and tracked through package-lock.json.

### Practical example

```bash
npm install express
npm install nodemon --save-dev
npm install
npm run dev
npm install -g typescript
```

### Important interview tip

npm install can update the lockfile; npm ci installs from the lockfile and fails if it disagrees with package.json.


---

<a id="question-20"></a>

## 20. What is the difference between npm and Yarn?

### Interview answer

npm and Yarn are JavaScript package managers used to install and manage project dependencies. npm comes bundled with Node.js, while Yarn is a separate tool. Both support lockfiles, dependency management, scripts, and workspaces. Yarn traditionally focused on faster, deterministic installations, while modern npm provides comparable performance and functionality.

### Practical example

```bash
npm install express
yarn add express
npm install nodemon --save-dev
yarn add nodemon --dev
```

### Important interview tip

npm uses package-lock.json; Yarn uses yarn.lock. Use one package manager consistently.


---

<a id="question-21"></a>

## 21. How do CommonJS and ES Modules differ in Node.js?

### Interview answer

CommonJS (CJS) and ES Modules (ESM) are two module systems in Node.js. CommonJS uses require() and module.exports, while ES Modules use import and export. CommonJS loads modules synchronously, whereas ES Modules support static imports and asynchronous module loading. ESM also supports top-level await natively.

### Practical example

```javascript
// math.cjs
module.exports = { add: (a, b) => a + b };
// app.cjs
const { add } = require('./math.cjs');
console.log(add(10, 20)); // 30
// math.mjs
export const add = (a, b) => a + b;
// app.mjs
import { add } from './math.mjs';
console.log(add(10, 20)); // 30
```

### Important interview tip

Use .mjs or type: module in package.json for ESM; .cjs explicitly selects CommonJS.


---

<a id="question-22"></a>

## 22. Explain require(), module.exports, and exports.

### Interview answer

require(), module.exports, and exports are part of the CommonJS module system in Node.js. require() imports modules, while module.exports defines what a module exposes to other files. exports is initially a reference to module.exports, allowing developers to export multiple properties or functions without directly assigning the entire exported object.

### Practical example

```javascript
// math.cjs
exports.add = (a, b) => a + b;
exports.subtract = (a, b) => a - b;
// app.cjs
const { add, subtract } = require('./math.cjs');
console.log(add(10, 20)); // 30
console.log(subtract(20, 10)); // 10
```

### Important interview tip

Assigning exports = {} breaks its reference to module.exports. Assign module.exports directly to replace the exported value.


---

<a id="question-23"></a>

## 23. What is the difference between require() and import?

### Interview answer

require() belongs to the CommonJS module system, while import belongs to the ES Module system. require() loads modules synchronously and can be called conditionally. Static import declarations are resolved before module execution, enabling static analysis and tree shaking. ES Modules also support asynchronous dynamic imports and top-level await in Node.js.

### Practical example

```javascript
// CommonJS
const fs = require('node:fs');
// ES Modules
import fs from 'node:fs';
// Dynamic import in ESM
if (true) { const fs = await import('node:fs'); }
```

### Important interview tip

Dynamic import returns a Promise. Tree shaking is generally performed by bundlers, not automatically by Node.js.


---

<a id="question-24"></a>

## 24. How do you implement circular dependencies in Node.js?

### Interview answer

Circular dependencies occur when two or more modules depend on each other directly or indirectly. Node.js CommonJS handles circular dependencies by returning partially initialized exports to prevent infinite loading. However, this can cause undefined values and unexpected behavior. Circular dependencies should generally be avoided through refactoring, dependency injection, or shared modules.

### Practical example

```javascript
// a.cjs
exports.name = 'Module A';
const b = require('./b.cjs');
console.log(b.name);
// b.cjs
const a = require('./a.cjs');
exports.name = 'Module B';
console.log(a.name);
```

### Important interview tip

Run node a.cjs. Output: Module A, Module B. Move shared functionality into a separate module.


---

<a id="question-25"></a>

## 25. How do you import only specific functions from a module?

### Interview answer

In Node.js, specific functions can be imported using destructuring with CommonJS or named imports with ES Modules. CommonJS uses require() to load a module and extract required properties. ES Modules use named import syntax, which supports static analysis and allows bundlers to eliminate unused exports when performing tree shaking optimizations.

### Practical example

```javascript
// CommonJS
const { readFile, writeFile } = require('node:fs/promises');
// ES Modules
import { readFile, writeFile } from 'node:fs/promises';
```

### Important interview tip

Selecting specific functions does not mean Node.js evaluates only those functions.


---

<a id="question-26"></a>

## 26. How does Node.js resolve module paths?

### Interview answer

Node.js resolves module paths based on the module specifier and module system. It recognizes built-in modules, resolves relative and absolute paths, and searches ancestor node_modules directories for packages. Package entry points are determined using package.json fields such as exports and main. CommonJS and ES Modules follow different file resolution rules.

### Practical example

```javascript
const fs = require('node:fs');
const user = require('./user');
const config = require('../config');
const express = require('express');
console.log(require.resolve('express'));
```

### Important interview tip

Relative paths resolve from the importing file. ESM relative file imports require explicit extensions; CommonJS supports extension searching.


---

<a id="question-27"></a>

## 27. What is the difference between local and global modules?

### Interview answer

Local modules are installed within a specific project's node_modules directory and are generally accessible to that project. Global modules are installed in a system or user level npm directory and are commonly used as command-line tools. Local dependencies are preferred for applications because they provide better version control and reproducibility.

### Practical example

```bash
npm install express
npm install -g nodemon
npm list --depth=0
npm list -g --depth=0
npm root -g
npm install --save-dev nodemon
```

### Important interview tip

Global installation does not make a package directly importable by default. Prefer local dev dependencies and npm scripts.


---

<a id="question-28"></a>

## 28. How do you cache modules in Node.js?

### Interview answer

Node.js automatically caches CommonJS modules after their first successful load using require.cache. Subsequent calls to require() return the cached exports instead of executing the module again. This improves performance and preserves shared module state. Developers can inspect or remove cached modules using require.cache and require.resolve() when reloading modules is necessary.

### Practical example

```javascript
// user.cjs
console.log('Module loaded');
module.exports = { name: 'John' };
// app.cjs
const user1 = require('./user.cjs');
const user2 = require('./user.cjs');
console.log(user1 === user2); // true
console.log(require.cache[require.resolve('./user.cjs')]);
```

### Important interview tip

Module loaded prints once. ESM also caches modules, but has no equivalent public cache API. Module caching differs from Redis data caching.


---

<a id="question-29"></a>

## 29. How do you clear the module cache in Node.js?

### Interview answer

Node.js allows developers to clear the CommonJS module cache by deleting a module's entry from require.cache using its resolved filename. The require.resolve() method identifies the correct cache key. After deletion, subsequent require() calls reload and execute the module again. This is useful for testing, debugging, and controlled module reloading scenarios.

### Practical example

```javascript
// user.cjs
console.log('Module loaded');
module.exports = { name: 'John' };
// app.cjs
require('./user.cjs');
require('./user.cjs');
delete require.cache[require.resolve('./user.cjs')];
require('./user.cjs');
```

### Important interview tip

Output: Module loaded twice. Existing references, dependent modules, connections, and timers are not automatically cleared. Restarting the process is generally safer in production.


---

<a id="question-30"></a>

## 30. What is the difference between core modules and user-defined modules?

### Interview answer

Core modules are built into Node.js and provide essential functionality such as file handling, networking, cryptography, and event management without requiring external installation. User-defined modules are custom modules created by developers to organize application logic, improve code reusability, and maintain separation of concerns. Both support CommonJS and ES Module syntax.

### Practical example

```javascript
const fs = require('node:fs');
const http = require('node:http');
// math.cjs
module.exports = { add: (a, b) => a + b };
// app.cjs
const { add } = require('./math.cjs');
console.log(add(10, 20)); // 30
```

### Important interview tip

Core: fs, http, crypto. User-defined: user.service.js, auth.js. Third-party: Express, Mongoose, Axios.


---
