# Node.js Interview Questions and Answers

Interview preparation for backend developers with approximately four years of experience.

> Questions 1–18 are reconstructed study notes. Questions 19–30 retain the original interview-answer paragraphs in plain Markdown, with expanded examples, explanations, tables and GitHub-compatible diagrams. Earlier answers are reconstructed; this is not a verbatim transcript.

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

31. [Explain __dirname and __filename in Node.js.](#question-31)
32. [How does Node.js handle module scope?](#question-32)

33. [How do you create a Node.js package?](#question-33)

34. [How do you publish a Node.js package to npm?](#question-34)

35. [What is the purpose of package-lock.json?](#question-35)

36. [What is a callback in Node.js?](#question-36)

37. [Explain callback hell and how to avoid it.](#question-37)

38. [What is a Promise in Node.js?](#question-38)
39. [How does async/await work in Node.js?](#question-39)
40. [What is the output of the following code?](#question-40)

41. [Difference between microtasks and macrotasks in Node.js.](#question-41)
42. [How do you handle errors in async functions?](#question-42)
43. [How do you perform multiple async operations in parallel?](#question-43)
44. [How do you perform sequential async operations?](#question-44)
45. [Difference between process.nextTick() and setImmediate()](#question-45)

46. [How do streams handle backpressure in Node.js?](#question-46)
47. [How do you implement event-driven architecture in Node.js?](#question-47)
48. [Explain EventEmitter and its use cases.](#question-48)
49. [How do you remove a listener from an EventEmitter?](#question-49)
50. [How do you promisify a callback-based function?](#question-50)

51. [What is the difference between fs.readFileSync and fs.readFile?](#question-51)
52. [What is the difference between synchronous and asynchronous fs operations?](#question-52)
53. [How do you handle unhandled promise rejections?](#question-53)
54. [How do you implement graceful shutdown with async tasks?](#question-54)
55. [How does Node.js handle long-running CPU-bound operations?](#question-55)

56. [How do you read and write files in Node.js?](#question-56)
57. [What is the difference between fs.readFile and fs.createReadStream?](#question-57)
58. [How do you watch a file or directory for changes?](#question-58)
59. [How do you create directories programmatically?](#question-59)
60. [How do you handle large files efficiently?](#question-60)

61. [What is the difference between streams and buffers?](#question-61)
62. [How do you pipe streams together?](#question-62)
63. [What is a readable stream, writable stream, duplex stream?](#question-63)
64. [How do you implement file upload in Node.js?](#question-64)
65. [What is the difference between Buffer and String?](#question-65)

66. [How do you convert a Buffer to a String and vice versa?](#question-66)
67. [How do you handle file permissions in Node.js?](#question-67)
68. [How do you delete files asynchronously?](#question-68)
69. [How do you read a JSON file asynchronously?](#question-69)
70. [How do you use fs.promises API?](#question-70)

71. [How do you create a basic HTTP server in Node.js?](#question-71)
72. [What is the difference between HTTP and HTTPS servers?](#question-72)
73. [How do you handle multiple requests in Node.js?](#question-73)
74. [How does Node.js handle keep-alive connections?](#question-74)
75. [What are HTTP/2 features supported by Node.js?](#question-75)

76. [How do you send a file as a response to a client?](#question-76)
77. [How do you implement routing without a framework?](#question-77)
78. [How do you parse request body manually in Node.js?](#question-78)
79. [How do you handle query parameters and URL params?](#question-79)
80. [How do you implement CORS in Node.js?](#question-80)

81. [How do you handle request timeouts?](#question-81)
82. [How do you implement rate limiting?](#question-82)
83. [What are the common status codes and their use?](#question-83)
84. [How do you handle cookies in Node.js?](#question-84)
85. [What is the difference between HTTP and WebSocket connections?](#question-85)

86. [How does Express.js integrate with Node.js?](#question-86)
87. [How do you create middleware in Express?](#question-87)
88. [Difference between application-level and router-level middleware.](#question-88)
89. [How do you handle errors in Express?](#question-89)
90. [How do you implement authentication in Express?](#question-90)

91. [How do you implement route parameters?](#question-91)
92. [How do you implement query parameters in Express?](#question-92)
93. [How do you use Express Router for modular routes?](#question-93)
94. [Difference between next() and res.send().](#question-94)
95. [How do you serve static files in Express?](#question-95)

96. [How do you implement file upload in Express?](#question-96)
97. [How do you implement request validation?](#question-97)
98. [How do you implement logging middleware?](#question-98)
99. [How do you implement security headers?](#question-99)
100. [How do you handle 404 and 500 errors in Express?](#question-100)

101. [What are Node.js streams?](#question-101)
102. [Difference between Readable and Writable streams.](#question-102)
103. [How do you implement pipe and chain streams?](#question-103)
104. [What is a Transform stream?](#question-104)
105. [How do you handle backpressure in streams?](#question-105)

106. [Difference between buffer and stream.](#question-106)
107. [How do you read a stream line by line?](#question-107)
108. [How do you compress and decompress streams using zlib?](#question-108)
109. [How do you implement streaming file uploads?](#question-109)
110. [How do you stream data from a database to HTTP response?](#question-110)

111. [What are the advantages of using streams over buffers?](#question-111)
112. [How do you implement real-time streaming APIs?](#question-112)
113. [How do you handle errors in streams?](#question-113)
114. [How do you pause and resume a stream?](#question-114)
115. [How do you convert a stream to a Promise?](#question-115)

116. [How do you prevent SQL injection in Node.js apps?](#question-116)
117. [How do you prevent XSS attacks in Node.js?](#question-117)
118. [How do you secure Express apps using helmet?](#question-118)
119. [How do you hash passwords in Node.js?](#question-119)
120. [Difference between JWT and session-based authentication.](#question-120)

121. [How do you implement HTTPS in Node.js?](#question-121)
122. [How do you manage secrets in Node.js applications?](#question-122)
123. [How do you prevent brute-force attacks?](#question-123)
124. [How do you validate user input securely?](#question-124)
125. [How do you sanitize data before database insertion?](#question-125)

126. [How do you scale Node.js applications horizontally?](#question-126)
127. [How do you handle clustering in Node.js?](#question-127)
128. [What is the cluster module?](#question-128)
129. [How do you handle CPU-bound tasks in Node.js?](#question-129)
130. [Difference between child_process and worker_threads.](#question-130)

131. [How do you monitor memory usage?](#question-131)
132. [How do you detect and prevent memory leaks?](#question-132)
133. [How do you profile Node.js applications?](#question-133)
134. [How do you optimize Node.js startup time?](#question-134)
135. [How do you implement caching in Node.js?](#question-135)

136. [How do you handle slow clients and avoid blocking?](#question-136)
137. [How do you handle large concurrent requests?](#question-137)
138. [What is PM2 and how does it help?](#question-138)
139. [How do you implement logging for performance monitoring?](#question-139)
140. [How do you use Node.js with a reverse proxy like Nginx?](#question-140)

141. [How do you debug Node.js applications?](#question-141)
142. [What is the Node.js debugger?](#question-142)
143. [How do you use console.time() and console.timeEnd() for profiling?](#question-143)
144. [How do you write unit tests for Node.js apps?](#question-144)
145. [What are Mocha/Chai/Jest, and how do you use them with Node.js?](#question-145)

146. [How do you mock modules in Node.js tests?](#question-146)
147. [How do you test asynchronous functions?](#question-147)
148. [How do you write integration tests for Express endpoints?](#question-148)
149. [How do you capture unhandled exceptions during tests?](#question-149)
150. [How do you implement continuous integration for Node.js apps?](#question-150)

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

### Detailed explanation and examples

Node.js runs JavaScript outside the browser. V8 executes JavaScript; Node provides server APIs and libuv coordinates asynchronous work.

```text
JavaScript → V8
JavaScript → Node APIs
Node APIs → libuv and OS
```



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

### Detailed explanation and examples

Use the same application source on different operating systems. Native binaries may need rebuilding.

```javascript
const path = require('node:path');
console.log(path.join('src', 'index.js'));
```

On Windows the separator is typically a backslash; on Linux it is a forward slash.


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

### Detailed explanation and examples

Imagine two HTTP requests arriving while a database query is pending. The event loop can start the second request without waiting for the first query.

```text
Requests → Main JS thread
Main JS thread → Async I/O
Async I/O → Ready callbacks
Ready callbacks → Main JS thread
```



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

### Detailed explanation and examples

| Component | Responsibility |
| --- | --- |
| V8 | Executes JavaScript |
| libuv | Event loop and thread pool |
| OS | Network readiness and completion |

The default libuv pool size is four; selected crypto, filesystem and DNS operations use it. Increasing the pool is not a universal performance fix.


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

### Detailed explanation and examples

First execute synchronous code, then process queued microtasks at checkpoints, then eligible event loop callbacks.

```text
Call stack → nextTick and microtasks
nextTick and microtasks → Event loop callbacks
Event loop callbacks → nextTick and microtasks
```

**Output:**

```text
Start
End
Promise
Timer
```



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

### Detailed explanation and examples

| Phase | Purpose |
| --- | --- |
| Timers | Eligible timeout and interval callbacks |
| Pending callbacks | Deferred system callbacks |
| Idle/prepare | Internal work |
| Poll | I/O events |
| Check | setImmediate callbacks |
| Close callbacks | Selected close events |

```text
Timers → Pending callbacks
Pending callbacks → Idle / prepare
Idle / prepare → Poll
Poll → Check
Check → Close callbacks
Close callbacks → Timers
```

This is a conceptual cycle; modern libuv timer scheduling changed in Node 20. nextTick and Promise queues are not phases.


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

### Detailed explanation and examples

| Feature | process.nextTick() | setImmediate() |
| --- | --- | --- |
| Execution | After current operation | Check phase |
| Risk | Recursive calls can starve I/O | Yields to event loop |

**Output:**

```text
Next tick
Immediate
```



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

### Detailed explanation and examples

Promise handlers and queueMicrotask use the V8 microtask queue. nextTick uses a separate Node queue. In ordinary CommonJS execution, nextTick is drained before Promise microtasks.

```text
Next tick
Promise
Timer
```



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

### Detailed explanation and examples

Node.js can perform work in parallel even though the main JavaScript thread executes one callback at a time.
| Mechanism | Use |
| --- | --- |
| Event loop | Concurrent I/O |
| libuv pool | Selected native operations |
| Worker threads | Parallel CPU-intensive JavaScript |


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

### Detailed explanation and examples

An expensive loop delays timers and HTTP callbacks. Compare synchronous file reading with asynchronous reading:

```javascript
const { readFile } = require('node:fs/promises');
readFile('file.txt', 'utf8').then(console.log).catch(console.error);
console.log('Other work');
```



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

### Detailed explanation and examples

| API | When it runs |
| --- | --- |
| process.nextTick | After current operation |
| setImmediate | Check phase |
| setTimeout | Eligible timer processing |

Inside an I/O callback, setImmediate normally runs before a newly scheduled zero-delay timer.

```javascript
require('node:fs').readFile(__filename, () => {
  setTimeout(() => console.log('Timer'), 0);
  setImmediate(() => console.log('Immediate'));
});
```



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

### Detailed explanation and examples

Network sockets generally use OS asynchronous facilities. Filesystem requests commonly use the libuv pool. Awaiting a database query suspends the async function, not the entire Node.js process.

```javascript
async function getUser(User, id) {
  return await User.findById(id);
}
```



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

### Detailed explanation and examples

| Module | Purpose |
| --- | --- |
| fs | File operations |
| http | HTTP servers |
| path | Paths |
| os | OS information |
| events | Event emitters |
| crypto | Cryptography |
| stream | Streaming |
| url | URLs |
| util | Utilities |
| worker_threads | Parallel JS |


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

### Detailed explanation and examples

| Feature | Node.js | Browser |
| --- | --- | --- |
| DOM | Not built in | Available in window contexts |
| Filesystem | Node APIs | Restricted browser APIs |
| Global object | globalThis | globalThis |
| Typical usage | Backend | Frontend |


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

### Detailed explanation and examples

Real-world use cases include REST APIs, WebSocket services, streaming uploads and database-backed applications. CPU-heavy tasks such as image processing can require separate workers.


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

### Detailed explanation and examples

| Technology | Role |
| --- | --- |
| Node.js | Runtime |
| Express | Minimal routing and middleware framework |
| NestJS | Structured framework with dependency injection |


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

### Detailed explanation and examples

Environment variables separate configuration from source code. Never commit real credentials.

```dotenv
PORT=3000
```

```bash
node --env-file=.env index.js
```

**Uncaught exceptions:** use normal try/catch for expected failures; for fatal uncaught errors, log synchronously and exit nonzero.

```javascript
process.on('uncaughtException', err => {
  require('node:fs').writeSync(2, `${err.stack}\n`);
  process.exit(1);
});
```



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

### Detailed explanation and examples

| Field | Purpose |
| --- | --- |
| name / version | Package metadata |
| scripts | Runnable commands |
| dependencies | Runtime packages |
| devDependencies | Development packages |
| type | Module format |
| engines | Supported runtime versions |

```bash
npm install
npm ci
npm start
```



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

### Detailed explanation and examples

Think of npm as a tool that helps you use existing libraries instead of writing everything from scratch. Installing Express adds it to dependencies; installing Nodemon with --save-dev adds it to devDependencies.
| File | Purpose |
| --- | --- |
| package.json | Stores project metadata, scripts and dependencies. |
| package-lock.json | Locks exact dependency versions for consistent installations. |
| node_modules/ | Contains installed packages. |

**Remember:** npm is the package manager; Node.js is the JavaScript runtime.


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

### Detailed explanation and examples

Both npm and Yarn solve the same problem: managing packages and dependencies in Node.js projects.

```bash
npm install
yarn install
```
| Feature | npm | Yarn |
| --- | --- | --- |
| Installation | Comes with Node.js | Installed separately |
| Lockfile | package-lock.json | yarn.lock |
| Add package | npm install | yarn add |
| Remove package | npm uninstall | yarn remove |
| Run scripts | npm run dev | yarn dev |
| Workspaces | Supported | Supported |

**Which one do you prefer?** I have mostly worked with npm because it comes with Node.js and provides everything required for dependency management. However, I'm also familiar with Yarn. Both are good choices, and the selection depends on the project's existing setup.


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

### Detailed explanation and examples

Both systems help us split code into multiple files and reuse functions, classes, and variables.
| Feature | CommonJS | ES Modules |
| --- | --- | --- |
| Import | require() | import |
| Export | module.exports | export |
| Loading | Synchronous require() | Static imports, asynchronous module loading |
| Top-level await | Not supported natively | Supported |
| File extension | .cjs | .mjs |
| Default format | Traditionally .js | With type: module |

**How to enable ES Modules?**

```json
{
  "type": "module"
}
```

Node.js treats .js files as ES Modules within that package scope.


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

### Detailed explanation and examples

**require():** imports built-in modules, third-party packages, or local modules.

```javascript
const fs = require('fs');
const express = require('express');
const math = require('./math');
```

**module.exports:** exposes functions, objects, classes, or values.

```javascript
// math.cjs
function add(a, b) { return a + b; }
module.exports = add;
```

```javascript
// app.cjs
const add = require('./math.cjs');
console.log(add(10, 20)); // 30
```

```text
module.exports → Same object
exports → Same object
```
| Feature | module.exports | exports |
| --- | --- | --- |
| Purpose | Defines exported value | Shorthand reference |
| Export functions | Yes | Yes, as properties |
| Direct reassignment | Supported | Does not change exported value |
| Returned by require() | Yes | Not directly |

**Incorrect:**
```javascript
exports = { name: 'Node.js' };
```

**Correct:**
```javascript
module.exports = { name: 'Node.js' };
```

Or:
```javascript
exports.name = 'Node.js';
```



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

### Detailed explanation and examples

Static imports must be declared at the module's top level. Dynamic import() returns a Promise.

```javascript
if (true) {
  const fs = require('fs');
}
```
| Feature | require() | import |
| --- | --- | --- |
| Module system | CommonJS | ES Modules |
| Loading | Synchronous | Supports asynchronous loading |
| Conditional loading | Supported | Through dynamic import() |
| Static analysis | Limited | Supported |
| Tree shaking | Limited | Better supported by bundlers |
| Top-level await | Not supported in CommonJS | Supported |

**Tree shaking:**
```javascript
// math.js
export const add = (a, b) => a + b;
export const subtract = (a, b) => a - b;
```

```javascript
// app.js
import { add } from './math.js';
console.log(add(10, 20));
```

A compatible bundler can remove unused subtract when safe.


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

### Detailed explanation and examples

When module A depends on module B, and module B also depends on module A:

```text
Module A → Module B
Module B → Module A
```

Node starts loading A, exports its name, loads B, and returns partially initialized A when B requests it. Both modules finish execution.

```text
Module A
Module B
```

Problems include undefined values, runtime errors and difficult debugging. Move common functionality into a shared module:

```text
Module A → Shared module C
Module B → Shared module C
```

Prefer dependency injection, shared utilities and separation of responsibilities.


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

### Detailed explanation and examples

**CommonJS:** use object destructuring.

```javascript
// math.cjs
exports.add = (a, b) => a + b;
exports.subtract = (a, b) => a - b;
exports.multiply = (a, b) => a * b;
```

```javascript
// app.cjs
const { add, multiply } = require('./math.cjs');
console.log(add(10, 20)); // 30
console.log(multiply(10, 20)); // 200
```

**ES Modules:** use named imports.

```javascript
// math.mjs
export const add = (a, b) => a + b;
export const subtract = (a, b) => a - b;
export const multiply = (a, b) => a * b;
```

```javascript
// app.mjs
import { add, multiply } from './math.mjs';
console.log(add(10, 20)); // 30
console.log(multiply(10, 20)); // 200
```
| CommonJS | ES Modules |
| --- | --- |
| Object destructuring | Named imports |
| Runtime property extraction | Statically analyzable imports |
| Limited tree shaking | Better tree shaking support |

Selecting functions does not automatically reduce runtime memory or loading time.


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

### Detailed explanation and examples

Built-in modules require no installation. Relative paths are resolved from the importing file; absolute paths identify a filesystem location.

```javascript
const config = require('/app/config.js');
```
| Symbol | Meaning |
| --- | --- |
| ./ | Current directory |
| ../ | Parent directory |
| ../../ | Two directories above |

For a file in /project/src/controllers, package lookup can proceed as follows:

```text
/project/src/controllers/node_modules → /project/src/node_modules
/project/src/node_modules → /project/node_modules
/project/node_modules → /node_modules
```
| CommonJS | ES Modules |
| --- | --- |
| require('./user') | import user from './user.js' |
| Extension searching | Explicit relative file extensions |
| Directory resolution | No default directory imports |
| require.resolve() | import.meta.resolve() |

```javascript
console.log(import.meta.resolve('express'));
```

require.resolve returns a path without executing the target module. Missing CommonJS modules throw MODULE_NOT_FOUND.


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

### Detailed explanation and examples

Local packages are installed in the project directory. Global packages are commonly command-line tools available through PATH.

```text
my-project/
  node_modules/
    express/
  package.json
  package-lock.json
  index.js
```

```javascript
const express = require('express');
```

```bash
nodemon index.js
```
| Feature | Local | Global |
| --- | --- | --- |
| Installation | npm install package | npm install -g package |
| Location | Project directory | Global npm directory |
| Scope | Project-specific | CLI tools across projects |
| package.json | Recorded by default | Not recorded |
| Direct import | Supported | Not supported by default |

**Best practice:** configure a local development dependency and script.

```json
{
  "scripts": { "dev": "nodemon index.js" }
}
```

```bash
npm run dev
```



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

### Detailed explanation and examples

Node loads and executes a module on the first require, then returns cached exports on subsequent calls.

```text
require module → Cached?
Cached? -- Yes --> Return cached exports
Cached? -- No --> Load and execute
Load and execute → Cache and return exports
```

```text
Module loaded
true
```

```javascript
console.log(require.cache);
delete require.cache[require.resolve('./user.cjs')];
const user = require('./user.cjs');
```
| Feature | CommonJS | ES Modules |
| --- | --- | --- |
| Automatic caching | Yes | Yes |
| Cache identification | Resolved filename | Resolved URL |
| Access cache | require.cache | No equivalent public API |
| Manually clear cache | Supported | No direct supported API |

Clearing cache does not update existing references or automatically clear dependent modules. Module caching avoids repeated execution and preserves shared state.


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

### Detailed explanation and examples

require.resolve identifies the cache key; delete removes the entry.

```javascript
delete require.cache[require.resolve('./user.cjs')];
```

```text
Module loaded
Module loaded
```

```text
First require: execute → Second require: cached
Second require: cached → Delete cache entry
Delete cache entry → Third require: execute again
```

**Can we clear the entire CommonJS cache?**

```javascript
for (const key of Object.keys(require.cache)) {
  delete require.cache[key];
}
```

Not recommended in production: duplicate initialization and resource leaks may result. ES Modules have no equivalent public cache clearing API.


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

### Detailed explanation and examples

Core modules are provided by Node.js itself and do not require npm installation. User-defined modules are custom files created by developers.
| Module | Purpose |
| --- | --- |
| fs | File system operations |
| http | HTTP servers |
| path | File paths |
| os | OS information |
| crypto | Cryptography |
| events | Event-driven programming |
| stream | Streaming |
| url | URL handling |
| util | Utilities || Feature | Core modules | User-defined modules |
| --- | --- | --- |
| Created by | Node.js | Developers |
| Installation | Not required | Not required for local files |
| Purpose | Built-in functionality | Custom application logic |
| Import | require('node:fs') | require('./math.cjs') |

```text
src/
  controllers/user.controller.js
  services/user.service.js
  middleware/auth.middleware.js
  utils/response.js
  index.js
```
| Module type | Examples |
| --- | --- |
| Core | fs, http, crypto |
| User-defined | user.service.js, auth.js |
| Third-party | Express, Mongoose, Axios |


---

<a id="question-31"></a>

## 31. Explain `__dirname` and `__filename` in Node.js.

### Interview answer

`__dirname` and `__filename` are module-specific variables provided by Node.js in CommonJS modules. `__dirname` returns the absolute directory path of the current module, while `__filename` returns its absolute file path. They are commonly used for resolving file paths, accessing configuration files, serving static assets, and performing filesystem operations reliably across environments.

### 1. What is `__dirname`?

It returns the absolute path of the directory containing the currently executing module.

```javascript
console.log(__dirname);
```

**Output:**

```text
/project/src
```

### 2. What is `__filename`?

It returns the absolute path of the current module, including its filename and extension.

```javascript
console.log(__filename);
```

**Output:**

```text
/project/src/index.cjs
```

### 3. Visual explanation

```text
project → src
src → index.cjs
src → __dirname: /project/src
index.cjs → __filename: /project/src/index.cjs
```

### 4. Difference between `__dirname` and `__filename`

| Feature | `__dirname` | `__filename` |
|---|---|---|
| Returns | Directory path | Complete file path |
| Absolute path | Yes | Yes |
| Includes filename | No | Yes |
| CommonJS support | Yes | Yes |
| ES Modules support | Not directly | Not directly |

### 5. Real-world example in Express.js

Suppose you want to serve static images, CSS, and JavaScript files.

```javascript
const express = require('express');
const path = require('node:path');

const app = express();

app.use(express.static(path.join(__dirname, 'public')));

app.listen(3000);
```

Here, `__dirname` ensures that the public directory is resolved relative to the current module, regardless of where the application was started.

### 6. How to use them in ES Modules?

Modern Node.js versions (21.2+ or 20.11+) support the following for local file modules:

```javascript
console.log(import.meta.dirname);
console.log(import.meta.filename);
```

For older versions, you can use:

```javascript
import { fileURLToPath } from 'node:url';
import { dirname } from 'node:path';

const __filename = fileURLToPath(import.meta.url);
const __dirname = dirname(__filename);

console.log(__dirname);
console.log(__filename);
```

### 7. Difference between `__dirname` and `process.cwd()`

This is an important interview follow-up.

| `__dirname` | `process.cwd()` |
|---|---|
| Current module's directory | Process's current working directory |
| Fixed for the module | Can change during execution |
| Module-specific | Process-specific |

**Example:**

```bash
cd /project
node src/index.cjs
```

```javascript
console.log(__dirname);
console.log(process.cwd());
```

**Output:**

```text
/project/src
/project
```

### Important interview tip

`__dirname` and `__filename` are not true global variables. Node.js provides them to each CommonJS module through its module wrapper.

**Remember:**

- `__dirname` → Current module's directory.
- `__filename` → Current module's complete file path.
- `process.cwd()` → Current working directory of the process.

---

<a id="question-32"></a>

## 32. How does Node.js handle module scope?

### Interview answer

Node.js provides module scope by treating each file as a separate module. Variables, functions, and classes declared within a module remain private unless explicitly exported. CommonJS achieves this through a module wrapper function, while ES Modules use native JavaScript module scoping. This prevents naming conflicts and improves encapsulation and maintainability.

### 1. What is module scope?

In Node.js, every module has its own scope. Variables declared in one module cannot be directly accessed from another module.

**user.cjs**

```javascript
const username = 'John';

function getUser() {
    return username;
}

module.exports = { getUser };
```

**app.cjs**

```javascript
const { getUser } = require('./user.cjs');

console.log(getUser());
console.log(typeof username);
```

**Output:**

```text
John
undefined
```

Here, `username` remains private, but `getUser()` is accessible because we explicitly exported it.

### 2. How does Node.js achieve module scope?

Before executing a CommonJS module, Node.js wraps its code inside a function.

This is called the **Module Wrapper Function**.

```javascript
(function (
    exports,
    require,
    module,
    __filename,
    __dirname
) {
    // Your module code executes here
});
```

This is why `require`, `module`, `exports`, `__dirname`, and `__filename` are available inside CommonJS modules.

### 3. Visual explanation

```text
user.cjs
  Private username → Exported getUser
                           ↓
app.cjs              getUser()
```


Only explicitly exported values are shared through the module interface. The private variable cannot be accessed directly.

### 4. Module scope vs global scope

| Feature | Module scope | Global scope |
|---|---|---|
| Accessibility | Within the module | Across modules in the same JS environment |
| Declaration | `var`, `let`, `const` at module level | `globalThis.property` |
| Encapsulation | Yes | No |
| Naming conflicts | Reduced | Possible |
| Recommended | Yes | Avoid unnecessary usage |

### 5. Module scope in ES Modules

ES Modules provide native module scope without using the CommonJS wrapper function.

**user.mjs**

```javascript
const username = 'John';

export function getUser() {
    return username;
}
```

**app.mjs**

```javascript
import { getUser } from './user.mjs';

console.log(getUser());
```

**Output:**

```text
John
```

The `username` variable remains private to `user.mjs`.

### 6. Real-world example

Suppose you have a payment service that calculates transaction fees internally.

**payment.service.cjs**

```javascript
function calculateFee(amount) {
    return amount * 0.02;
}

function getTotalAmount(amount) {
    return amount + calculateFee(amount);
}

module.exports = { getTotalAmount };
```

Other modules can access `getTotalAmount()`, but cannot directly access the internal `calculateFee()` function through the module's exports.

This provides encapsulation and keeps internal business logic separate from the public interface.

### Important interview tip

If the interviewer asks, **"Are top-level variables declared using `var` global in Node.js?"**

The answer is **No.** Inside a normal CommonJS or ES Module file, top-level variables are module-scoped, even when declared using `var`.

**Remember:** Module scope provides privacy, prevents naming conflicts, promotes code reusability and improves maintainability.

---

<a id="question-33"></a>

## 33. How do you create a Node.js package?

### Interview answer (exactly 50 words)

A Node.js package is created by initializing a project using `npm init`, which generates a `package.json` file containing package metadata, dependencies, and configuration. Developers implement reusable functionality, export required modules, and define an entry point. The package can be tested locally and optionally published to the npm registry for distribution.

### 1. Create a project directory

```bash
mkdir my-math-package
cd my-math-package
```

### 2. Initialize the package

```bash
npm init -y
```

This generates a `package.json` file with default configuration.

```json
{
    "name": "my-math-package",
    "version": "1.0.0",
    "description": "",
    "main": "index.js",
    "scripts": {
        "test": "node --test"
    },
    "license": "MIT",
    "type": "commonjs"
}
```

This is an example of the configuration after customization.

| Property | Purpose |
|---|---|
| `name` | Package name |
| `version` | Current package version |
| `description` | Package description |
| `main` | Package entry point |
| `scripts` | Executable commands |
| `license` | Package license |
| `type` | Module system |

### 3. Implement reusable functionality

**index.js**

```javascript
function add(a, b) {
    return a + b;
}

function subtract(a, b) {
    return a - b;
}

module.exports = { add, subtract };
```

Now your package exposes two reusable functions.

### 4. Package structure

```text
my-math-package/
├── index.js       # Package logic
├── package.json   # Configuration
├── index.test.js  # Unit tests
└── README.md      # Documentation
```

### 5. Test the package

**index.test.js**

```javascript
const { test } = require('node:test');
const assert = require('node:assert/strict');
const { add, subtract } = require('./index');

test('add two numbers', () => {
    assert.equal(add(10, 20), 30);
});

test('subtract two numbers', () => {
    assert.equal(subtract(20, 10), 10);
});
```

Run:

```bash
npm test
```

**Expected result:** Both tests pass.

### 6. Use the package locally

You can install your package into another Node.js project without publishing it to npm.

From another project directory:

```bash
npm install ../my-math-package
```

**app.cjs**

```javascript
const { add, subtract } = require('my-math-package');

console.log(add(10, 20));
console.log(subtract(20, 10));
```

**Output:**

```text
30
10
```

### 7. Publish the package to npm

First, ensure that your package name is available and your npm account meets publishing authentication requirements.

```bash
npm login
npm pack --dry-run
npm publish
```

| Command | Purpose |
|---|---|
| `npm login` | Authenticate your npm account |
| `npm pack --dry-run` | Preview package contents |
| `npm publish` | Publish the package |
| `npm install package-name` | Install a published package |

### 8. Package creation lifecycle

```text
Create project directory → Initialize package (npm init)
Initialize package (npm init) → Implement and export functions
Implement and export functions → Test the package
Test the package → Publish to npm (optional)
Publish to npm (optional) → Install and reuse package
```

### 9. How do you update a published package?

Node.js packages commonly follow **Semantic Versioning (SemVer)**.

| Version component | Example | Meaning |
|---|---|---|
| MAJOR | 1 | Breaking changes |
| MINOR | 2 | Backward-compatible features |
| PATCH | 3 | Backward-compatible bug fixes |

For example, starting from version `1.0.0`:

| Command | New version |
|---|---|
| `npm version patch` | `1.0.1` |
| `npm version minor` | `1.1.0` |
| `npm version major` | `2.0.0` |

Each row assumes the same starting version.

After updating the version, run `npm publish` to publish the new release.

### Important interview tip

If the interviewer asks, **"Is publishing to npm mandatory when creating a Node.js package?"**

The answer is **No.** You can create, test and reuse packages locally, through Git repositories, workspaces or private package registries without publishing them publicly.

In real-world microservice architectures, reusable packages are commonly created for shared utilities, authentication middleware, logging, validation and database configuration.

---

<a id="question-34"></a>

## 34. How do you publish a Node.js package to npm?

### Interview answer (exactly 50 words)

To publish a Node.js package to npm, developers configure the `package.json` file, ensure the package name is available, and test the package locally. After authenticating with an npm account using `npm login`, they execute `npm publish`. Subsequent releases require updating the package version according to semantic versioning before publishing again.

### 1. Create an npm account

Create an account at [npmjs.com](https://www.npmjs.com/) if you don't already have one.

### 2. Configure `package.json`

Make sure your package contains the required metadata and entry point.

```json
{
    "name": "@jpempire/math-utils",
    "version": "1.0.0",
    "description": "Reusable mathematical functions",
    "main": "index.js",
    "type": "commonjs",
    "license": "MIT",
    "files": ["index.js"],
    "scripts": {
        "test": "node --test"
    }
}
```

| Property | Purpose |
|---|---|
| `name` | Unique package name within its scope |
| `version` | Current package version |
| `main` | Package entry point |
| `description` | Package information |
| `files` | Files to include when publishing |
| `license` | Package license |

The `@jpempire` scope is an illustrative example. You must own or have permission to publish under the actual scope.

### 3. Implement the package

**index.js**

```javascript
function add(a, b) {
    return a + b;
}

function subtract(a, b) {
    return a - b;
}

module.exports = { add, subtract };
```

### 4. Test the package before publishing

```bash
npm test
```

Make sure you have created the relevant unit tests.

Preview which files will be published:

```bash
npm pack --dry-run
```

This helps prevent accidentally publishing sensitive or unnecessary files.

### 5. Authenticate with npm

```bash
npm login
```

Verify your authenticated account:

```bash
npm whoami
```

Complete any required authentication or two-factor authentication steps.

### 6. Publish the package

For an unscoped public package:

```bash
npm publish
```

For a scoped public package, like our example:

```bash
npm publish --access public
```

Once successfully published, other developers can install your package.

### 7. Install and use the published package

```bash
npm install @jpempire/math-utils
```

**app.cjs**

```javascript
const { add, subtract } = require('@jpempire/math-utils');

console.log(add(10, 20));
console.log(subtract(20, 10));
```

**Output:**

```text
30
10
```

This assumes you have successfully published the example package under that name.

### 8. npm publishing lifecycle

```text
Create Node.js package → Configure package.json
Configure package.json → Write and test code
Write and test code → Preview package contents
Preview package contents → Authenticate with npm
Authenticate with npm → Publish package
Publish package → npm registry
npm registry → Other developers install package
```

### 9. How do you publish an updated version?

You cannot publish the same package name and version combination again.

You must increase the version using **Semantic Versioning (SemVer)**.

Example version: **1.2.3**

| Component | Example | Meaning |
|---|---|---|
| MAJOR | 1 | Breaking changes |
| MINOR | 2 | New compatible features |
| PATCH | 3 | Compatible bug fixes |

Starting from version `1.0.0`:

| Command | New version | Purpose |
|---|---|---|
| `npm version patch` | `1.0.1` | Bug fixes |
| `npm version minor` | `1.1.0` | New compatible features |
| `npm version major` | `2.0.0` | Breaking changes |

For example, to publish a bug fix:

```bash
npm version patch
npm publish --access public
```

### 10. Important npm commands

| Command | Purpose |
|---|---|
| `npm login` | Authenticate account |
| `npm whoami` | Verify authenticated user |
| `npm pack --dry-run` | Preview package contents |
| `npm publish` | Publish package |
| `npm version` | Manage package versions |
| `npm view package-name` | View package information |
| `npm deprecate` | Mark a package version as deprecated |
| `npm logout` | Log out of npm |

### 11. How do you prevent accidental publishing?

Add the following property to `package.json`:

```json
{
    "private": true
}
```

This prevents npm from publishing the package.

You can also use the `files` property or `.npmignore` to control which files are included in a published package.

Never publish `.env` files, database credentials, API keys or authentication secrets.

### Important interview tip

If the interviewer asks, **"Can we publish the same package version twice?"**

The answer is **No.** Once a package name and version combination has been published, it cannot be reused, even if that version is subsequently unpublished.

**Real-world use case:** In microservice architectures, teams commonly publish reusable packages for JWT authentication, Redis configuration, logging, error handling and common utility functions.

---

<a id="question-35"></a>

## 35. What is the purpose of `package-lock.json`?

### Interview answer (exactly 50 words)

`package-lock.json` is automatically generated by npm to record the exact resolved versions of installed dependencies and their transitive dependencies. It ensures consistent and reproducible installations across development, testing, and production environments. It also stores package integrity hashes and dependency resolution information, preventing unexpected version changes when installing dependencies across systems.

### 1. Why do we need `package-lock.json`?

Suppose you install Express:

```bash
npm install express
```

Your `package.json` might contain:

```json
{
    "dependencies": {
        "express": "^4.18.2"
    }
}
```

The `^` symbol allows npm to install compatible newer versions below `5.0.0`.

Without a lockfile, different developers installing dependencies at different times could receive different versions.

The `package-lock.json` solves this problem by recording the exact resolved versions.

### 2. How does it work?

```text
package.json: ^4.18.2 → Without lockfile
package.json: ^4.18.2 → With lockfile
Without lockfile → Developer A: 4.18.2
Without lockfile → Developer B: 4.21.2
With lockfile → Developer A: 4.18.2
With lockfile → Developer B: 4.18.2
```

Without a lockfile, different versions are possible. With the same unchanged lockfile, versions are consistent. These versions are illustrative.

### 3. What does `package-lock.json` contain?

A simplified example:

```json
{
    "name": "my-project",
    "version": "1.0.0",
    "lockfileVersion": 3,
    "packages": {
        "node_modules/express": {
            "version": "4.18.2",
            "resolved": "https://registry.npmjs.org/express/-/express-4.18.2.tgz",
            "dependencies": {
                "body-parser": "1.20.1"
            }
        }
    }
}
```

This is an illustrative excerpt, not a complete generated lockfile.

| Property | Purpose |
|---|---|
| `version` | Exact installed package version |
| `resolved` | Package source location |
| `integrity` | Hash used to verify package contents |
| `dependencies` | Dependencies required by the package |
| `lockfileVersion` | Lockfile format version |
| `packages` | Resolved package tree information |

### 4. What are transitive dependencies?

Transitive dependencies are dependencies required by your direct dependencies.

For example, your application depends on Express, and Express depends on other packages.

```text
Your Node.js application → Express
Express → body-parser
Express → cookie
Express → debug
body-parser → raw-body
```

You only installed Express directly, but npm also installs its required dependencies.

`package-lock.json` records the resolved versions of both direct and transitive dependencies.

### 5. Difference between `package.json` and `package-lock.json`

| Feature | `package.json` | `package-lock.json` |
|---|---|---|
| Purpose | Project configuration | Dependency tree locking |
| Created by | Developer or npm | npm |
| Dependency versions | Version ranges or exact versions | Exact resolved versions |
| Transitive dependencies | Not normally listed | Recorded |
| Scripts | Yes | No |
| Integrity hashes | No | Yes |
| Manual editing | Supported | Generally avoided |
| Commit to Git | Yes | Yes |

### 6. Difference between `npm install` and `npm ci`

This is a very important interview follow-up.

| Feature | `npm install` | `npm ci` |
|---|---|---|
| Requires lockfile | No | Yes |
| Can update lockfile | Yes | No |
| Removes existing `node_modules` first | No | Yes |
| Lockfile mismatch | Can resolve and update | Fails |
| Common usage | Local development | CI/CD and automated deployments |

**Development environment:**

```bash
npm install
```

**Production build or CI/CD pipeline:**

```bash
npm ci
```

`npm ci` performs a clean installation using the existing lockfile without modifying it.

### 7. What happens if you delete `package-lock.json`?

If you delete the lockfile and perform a fresh installation without an existing `node_modules` directory, npm resolves dependencies again based on `package.json`.

Possible consequences include:

- Different dependency versions.
- Unexpected application behavior.
- Dependency compatibility issues.
- Inconsistent development and production environments.

Therefore, deleting the lockfile should not be a routine practice.

### 8. Should we commit `package-lock.json` to GitHub?

**Yes.** You should commit both files:

```text
my-project/
├── src/
├── package.json       ✓ Commit
├── package-lock.json  ✓ Commit
├── .gitignore         ✓ Commit
└── node_modules/      ✗ Ignore
```

**.gitignore**

```gitignore
node_modules/
.env
dist/
```

### 9. Real-world example

Suppose your backend development team has five developers working on a Node.js microservice.

Without a lockfile, developers and production servers could install different compatible dependency versions.

With a committed lockfile and `npm ci`, everyone installs the same locked dependency versions, subject to platform-specific dependencies and installation settings.

This helps avoid the common problem: **"It works on my machine, but not in production."**

### Important interview tip

If the interviewer asks, **"Does package-lock.json lock only direct dependencies?"**

The answer is **No.** It records the entire resolved dependency tree, including direct and transitive dependencies.

**Remember:**

- `package.json` → Defines what dependencies your project needs.
- `package-lock.json` → Records exactly which dependency versions were resolved.
- `npm ci` → Installs dependencies reproducibly using the lockfile.

---

<a id="question-36"></a>

## 36. What is a callback in Node.js?

### Interview answer (exactly 50 words)

A callback is a function passed as an argument to another function and executed when required, often after an asynchronous operation completes. Node.js uses callbacks extensively for handling file operations, network requests, and events. Error-first callbacks follow a convention where the first argument represents an error and subsequent arguments contain results.

### 1. What is a callback function?

In simple terms, a callback is a function that we pass to another function so that it can execute it when needed.

```javascript
function greet(name, callback) {
    console.log(`Hello, ${name}`);
    callback();
}

function complete() {
    console.log('Task completed');
}

greet('John', complete);
```

**Output:**

```text
Hello, John
Task completed
```

Here, `complete()` is a callback function passed to `greet()`.

### 2. Asynchronous callback in Node.js

Node.js commonly uses callbacks to handle asynchronous operations without blocking the main JavaScript thread.

```javascript
const fs = require('node:fs');

console.log('Start');

fs.readFile('file.txt', 'utf8', (err, data) => {
    if (err) {
        console.error(err);
        return;
    }

    console.log(data);
});

console.log('End');
```

Assume `file.txt` contains `Hello Node.js`.

**Output:**

```text
Start
End
Hello Node.js
```

### 3. How does an asynchronous callback work internally?

```text
Execute synchronous code → Call asynchronous readFile
Call asynchronous readFile → Delegate filesystem operation
Call asynchronous readFile → Continue executing JavaScript
Delegate filesystem operation → File operation completes
File operation completes → Callback becomes ready
Callback becomes ready → Event loop executes callback
```

**Step-by-step explanation:**

1. Node.js executes `console.log('Start')`.
2. `fs.readFile()` initiates an asynchronous filesystem operation.
3. Node.js continues executing other JavaScript code.
4. `console.log('End')` executes.
5. The filesystem operation completes.
6. The event loop executes the callback when the main thread is available.

### 4. What is an error-first callback?

Node.js traditionally follows an **error-first callback convention**.

```javascript
callback(error, result);
```

The first argument contains an error if the operation fails. If the operation succeeds, the first argument is typically `null`, and the second argument contains the result.

**Example:**

```javascript
function divide(a, b, callback) {
    if (b === 0) {
        return callback(new Error('Cannot divide by zero'));
    }

    callback(null, a / b);
}

divide(10, 2, (err, result) => {
    if (err) {
        console.error(err.message);
        return;
    }

    console.log(result);
});
```

**Output:**

```text
5
```

If you call `divide(10, 0, callback)`, the callback receives an error instead.

### 5. Synchronous vs asynchronous callbacks

Not all callbacks are asynchronous. This is an important interview concept.

**Synchronous callback:**

```javascript
console.log('Start');

[1, 2, 3].forEach((num) => {
    console.log(num);
});

console.log('End');
```

**Output:**

```text
Start
1
2
3
End
```

**Asynchronous callback:**

```javascript
console.log('Start');

setTimeout(() => {
    console.log('Callback executed');
}, 1000);

console.log('End');
```

**Output:**

```text
Start
End
Callback executed
```

| Feature | Synchronous callback | Asynchronous callback |
|---|---|---|
| Execution | During the function call | Later |
| Caller waits for callback | Yes | No |
| Event loop scheduling required | No | Typically yes |
| Examples | `map()`, `filter()`, `forEach()` | `fs.readFile()`, `setTimeout()` |

### 6. What is callback hell?

Callback hell occurs when multiple dependent asynchronous operations are nested inside each other, making the code difficult to read, maintain and debug.

```javascript
getUser(userId, (err, user) => {
    if (err) return handleError(err);

    getOrders(user.id, (err, orders) => {
        if (err) return handleError(err);

        getPayment(orders[0].id, (err, payment) => {
            if (err) return handleError(err);

            console.log(payment);
        });
    });
});
```

This illustrative example assumes the user has at least one order.

This nested structure is also known as the **Pyramid of Doom**.

### 7. How do you avoid callback hell?

In modern Node.js applications, we commonly use Promises and `async/await`.

Assuming the corresponding service methods return Promises:

```javascript
async function getPaymentDetails(userId) {
    const user = await getUser(userId);
    const orders = await getOrders(user.id);

    if (!orders.length) {
        return null;
    }

    return getPayment(orders[0].id);
}

getPaymentDetails(userId)
    .then(console.log)
    .catch(console.error);
```

This improves readability, maintainability and error handling.

### 8. Callback vs Promise vs async/await

| Feature | Callback | Promise | Async/await |
|---|---|---|---|
| Syntax | Function argument | `.then()` | `await` |
| Error handling | Error-first convention | `.catch()` | `try/catch` |
| Readability | Difficult with nesting | Better | Generally easier |
| Chaining | Nested callbacks | Promise chaining | Sequential-looking code |
| Modern usage | Events and legacy APIs | Asynchronous operations | Asynchronous business logic |

### Important interview tip

If the interviewer asks, **"Are all callbacks asynchronous in Node.js?"**

The answer is **No.** Callbacks can be synchronous or asynchronous depending on how the receiving function invokes them.

**Remember:**

- Callback → A function passed to another function.
- Error-first callback → `callback(err, result)`.
- Callback hell → Excessively nested callbacks.
- Async/await → Cleaner handling of Promise-based asynchronous operations.

---

<a id="question-37"></a>

## 37. Explain callback hell and how to avoid it.

### Interview answer (exactly 50 words)

Callback hell occurs when multiple asynchronous operations are nested inside callbacks, creating deeply indented code that becomes difficult to read, maintain, debug, and handle errors. It is commonly called the Pyramid of Doom. Developers can avoid callback hell using named functions, modularization, Promise chaining, and async/await for cleaner asynchronous workflows.

### 1. What is callback hell?

Callback hell occurs when one asynchronous operation depends on another operation, resulting in multiple nested callbacks.

For example, suppose we need to perform the following backend operations:

- Fetch user details.
- Fetch the user's orders.
- Fetch payment details for an order.
- Send a confirmation email.

Each operation depends on the result of the previous operation.

### 2. Callback hell example

```javascript
getUser(userId, (err, user) => {
    if (err) return handleError(err);

    getOrders(user.id, (err, orders) => {
        if (err) return handleError(err);

        if (!orders.length) return;

        getPayment(orders[0].id, (err, payment) => {
            if (err) return handleError(err);

            sendEmail(user.email, payment, (err) => {
                if (err) return handleError(err);

                console.log('Email sent successfully');
            });
        });
    });
});
```

This example assumes the service functions use error-first callbacks.

As the number of dependent operations increases, the nesting becomes deeper.

### 3. Why is it called the Pyramid of Doom?

```text
getUser()
    └── getOrders()
          └── getPayment()
                └── sendEmail()
                      └── Task completed
```

The indentation forms a pyramid-like structure, which is why callback hell is commonly known as the **Pyramid of Doom**.

### 4. Disadvantages of callback hell

| Problem | Explanation |
|---|---|
| Poor readability | Difficult to understand execution flow |
| Difficult debugging | Errors are harder to trace |
| Error handling | Repeated error checks |
| Maintainability | Difficult to modify existing logic |
| Code reusability | Nested logic is harder to reuse |

### 5. Solution 1: Using named functions

Instead of writing all callbacks inside each other, separate them into named functions.

```javascript
function handleUser(err, user) {
    if (err) return handleError(err);

    getOrders(user.id, handleOrders);
}

function handleOrders(err, orders) {
    if (err) return handleError(err);

    if (!orders.length) return;

    getPayment(orders[0].id, handlePayment);
}

function handlePayment(err, payment) {
    if (err) return handleError(err);

    console.log(payment);
}

getUser(userId, handleUser);
```

This reduces nesting and improves code reusability, although error handling still needs to be managed explicitly.

### 6. Solution 2: Using Promises

Assuming the service functions return Promises:

```javascript
getUser(userId)
    .then(user => getOrders(user.id))
    .then(orders => {
        if (!orders.length) return null;

        return getPayment(orders[0].id);
    })
    .then(payment => {
        console.log(payment);
    })
    .catch(error => {
        console.error(error);
    });
```

**Advantages:** Reduced nesting, centralized error handling and cleaner chaining.

### 7. Solution 3: Using async/await (recommended)

This is generally the preferred approach for modern Node.js backend business logic.

```javascript
async function processUserPayment(userId) {
    const user = await getUser(userId);
    const orders = await getOrders(user.id);

    if (!orders.length) {
        return null;
    }

    const payment = await getPayment(orders[0].id);

    await sendEmail(user.email, payment);

    return payment;
}

processUserPayment(userId)
    .then(console.log)
    .catch(console.error);
```

Here, asynchronous code looks similar to synchronous code, but waiting for a Promise does not block the main JavaScript thread.

### 8. Callback hell vs async/await

```text
Callback hell              Async/await
User                       User
  └── Orders                 ↓
       └── Payment         Orders
            └── Email         ↓
                           Payment
                              ↓
                           Email
```

| Feature | Callbacks | Promises | Async/await |
|---|---|---|---|
| Nesting | Can be deep | Reduced | Minimal |
| Readability | Lower with nesting | Good | Generally better |
| Error handling | Repeated error checks | `.catch()` | `try/catch` |
| Maintainability | Difficult with nesting | Good | Generally better |

### 9. How to convert callback-based functions into Promises?

Node.js provides a built-in utility called `util.promisify()`.

```javascript
const fs = require('node:fs');
const { promisify } = require('node:util');

const readFile = promisify(fs.readFile);

async function readData() {
    const data = await readFile('file.txt', 'utf8');
    console.log(data);
}

readData().catch(console.error);
```

`promisify()` converts compatible error-first callback functions into Promise-based functions.

For filesystem operations, Node.js already provides a native Promise API:

```javascript
const { readFile } = require('node:fs/promises');

async function readData() {
    const data = await readFile('file.txt', 'utf8');
    console.log(data);
}

readData().catch(console.error);
```

Prefer native Promise-based APIs when available.

### 10. Can we use `Promise.all()` to avoid unnecessary waiting?

Yes. When asynchronous operations are independent, we can execute them concurrently.

**Sequential execution:**

```javascript
const user = await getUser(userId);
const products = await getProducts();
```

**Concurrent execution:**

```javascript
const [user, products] = await Promise.all([
    getUser(userId),
    getProducts()
]);
```

```text
Sequential:
getUser      [2s]
getProducts      [2s]
Total: 4 seconds

Concurrent:
getUser      [2s]
getProducts  [2s]
Total: 2 seconds
```

Illustrative execution times, assuming independent operations.

Use `Promise.all()` only when operations do not depend on each other's results.

### Important interview tip

If the interviewer asks, **"Does async/await completely eliminate callbacks in Node.js?"**

The answer is **No.** Async/await simplifies Promise-based asynchronous programming, but callbacks are still commonly used in event listeners, streams, middleware and callback-based APIs.

**Remember:**

- Callback hell → Deeply nested callbacks.
- Promises → Cleaner asynchronous chaining.
- Async/await → Readable asynchronous business logic.
- `Promise.all()` → Concurrent execution of independent asynchronous operations.

---

<a id="question-38"></a>

## 38. What is a Promise in Node.js?

### Interview answer (exactly 50 words)

A Promise is a JavaScript object representing the eventual completion or failure of an asynchronous operation. It has three states: pending, fulfilled, and rejected. Promises provide cleaner asynchronous code through chaining, centralized error handling, and integration with async/await, helping developers avoid deeply nested callbacks and improve readability in Node.js applications.

### 1. Promise states

```text
Pending
  ├── Success → Fulfilled
  └── Failure → Rejected
```

### 2. Practical example

```javascript
const promise = new Promise((resolve, reject) => {
    const success = true;

    if (success) {
        resolve('Task completed');
    } else {
        reject(new Error('Task failed'));
    }
});

promise
    .then(result => console.log(result))
    .catch(error => console.error(error.message))
    .finally(() => console.log('Finished'));
```

**Output:**

```text
Task completed
Finished
```

### 3. Promise methods

| Method | Purpose |
|---|---|
| `.then()` | Handles successful results |
| `.catch()` | Handles rejected Promises |
| `.finally()` | Executes after fulfillment or rejection |

### 4. Real-world example

```javascript
User.findById(userId)
    .then(user => console.log(user))
    .catch(error => console.error(error));
```

Mongoose queries support Promise-style chaining.

### Important interview tip

Can a Promise change its state after being fulfilled or rejected? No. Once settled, its state cannot change.

---

<a id="question-39"></a>

## 39. How does async/await work in Node.js?

### Interview answer (exactly 50 words)

Async/await is a JavaScript feature built on top of Promises that simplifies asynchronous programming. The async keyword makes a function return a Promise, while await pauses the function's execution until a Promise settles without blocking the main thread. Errors can be handled using try/catch, making asynchronous code readable and maintainable.

### 1. How does it work?

- **async:** Always returns a Promise.
- **await:** Suspends execution of the surrounding async function until the awaited value settles.
- **try/catch:** Handles rejected Promises and synchronous errors within the block.

### 2. Practical example

```javascript
async function getData() {
    console.log('Fetching data');

    const result = await Promise.resolve('Data received');

    console.log(result);
}

console.log('Start');
getData();
console.log('End');
```

**Output:**

```text
Start
Fetching data
End
Data received
```

### 3. Execution flow

```text
Start
  ↓
getData() → Fetching data
  ↓
await → Suspend getData()
  ↓
End
  ↓
Resume → Data received
```

When the Promise settles, the continuation of the async function is scheduled through the microtask queue.

### 4. Real-world example with error handling

```javascript
async function getUser(userId) {
    try {
        const user = await User.findById(userId);
        return user;
    } catch (error) {
        console.error(error.message);
        throw error;
    }
}
```

### 5. Promises vs async/await

| Feature | Promises | Async/await |
|---|---|---|
| Syntax | `.then()` | `await` |
| Error handling | `.catch()` | `try/catch` |
| Readability | Good | Generally better |
| Return type | Promise (when chaining) | Promise (async function) |

### Important interview tip

Does await block the event loop? No. It suspends the surrounding async function, not the entire JavaScript thread. CPU-intensive synchronous code inside an async function can still block the event loop.

---

<a id="question-40"></a>

## 40. What is the output of the following code?

```javascript
console.log(1);
setTimeout(() => console.log(2), 0);
Promise.resolve().then(() => console.log(3));
console.log(4);
```

**Output:**

```text
1
4
3
2
```

### Interview answer (exactly 50 words)

JavaScript executes synchronous code first, printing 1 and 4. The Promise callback enters the microtask queue, while setTimeout schedules a callback for the timers phase. Once synchronous execution completes, microtasks execute before timer callbacks. Therefore, 3 prints before 2, even though the timer delay is explicitly set to zero milliseconds.

### 1. Step-by-step execution

| Code | Action | Output |
|---|---|---|
| `console.log(1)` | Executes immediately | 1 |
| `setTimeout()` | Schedules timer callback | — |
| `Promise.resolve().then()` | Queues microtask | — |
| `console.log(4)` | Executes immediately | 4 |
| Promise callback | Executes microtask | 3 |
| Timer callback | Executes when eligible | 2 |

### 2. Execution flow

```text
Synchronous code
    ├── console.log(1)
    └── console.log(4)
            ↓
Microtask Queue
    └── console.log(3)
            ↓
Timer Callback
    └── console.log(2)
```

### Important interview tip

`setTimeout(fn, 0)` does not mean immediate execution. The callback must wait until it becomes eligible and the event loop can execute it.

Synchronous code → Promise microtasks → Timer callbacks.

---

<a id="question-41"></a>

## 41. Difference between microtasks and macrotasks in Node.js.

### Interview answer (exactly 50 words)

Microtasks are high priority asynchronous callbacks processed after the current JavaScript operation completes and before the event loop proceeds to other callbacks. Macrotasks are callbacks scheduled through event loop phases, such as timers and I/O. Promise handlers and queueMicrotask schedule microtasks, while setTimeout and setImmediate schedule callbacks in different phases.

| Feature | Microtasks | Macrotasks |
|---|---|---|
| Priority | Higher | Lower |
| Execution | Before the next event loop callback | During event loop phases |
| Examples | .then(), queueMicrotask() | setTimeout(), setImmediate() |
| Queue | Microtask queue | Phase-specific queues |

### Practical example

```javascript
console.log('Start');
setTimeout(() => console.log('Timer'), 0);
Promise.resolve().then(() => console.log('Promise'));
queueMicrotask(() => console.log('Microtask'));
console.log('End');
```

**Output:**

```text
Start
End
Promise
Microtask
Timer
```

### Execution priority (ordinary top-level CommonJS)

```text
Synchronous code
    ↓
process.nextTick()
    ↓
Promise / queueMicrotask()
    ↓
Event loop phases (timers / I/O / check)
```

**Interview tip:** nextTick uses a separate queue. Ordering can differ in ES modules. Excessive microtasks or nextTick callbacks can starve timers and I/O.

---

<a id="question-42"></a>

## 42. How do you handle errors in async functions?

### Interview answer (exactly 50 words)

Errors in async functions can be handled using try/catch blocks or by attaching a catch handler to the returned Promise. When an awaited Promise rejects, JavaScript throws the rejection inside the async function. Centralized error handling middleware in Express helps manage asynchronous errors consistently, improving application reliability and simplifying debugging.

### Using try/catch

```javascript
async function getData() {
    try {
        const result = await Promise.reject(
            new Error('Database connection failed')
        );
        console.log(result);
    } catch (error) {
        console.error(error.message);
    }
}
getData();
```

**Output:** Database connection failed

### Using .catch()

```javascript
async function getData() {
    throw new Error('Something went wrong');
}
getData().catch(error => console.error(error.message));
```

**Output:** Something went wrong

### Centralized error handling in Express

```javascript
app.get('/users', async (req, res, next) => {
    try {
        const users = await User.find();
        res.json(users);
    } catch (error) {
        next(error);
    }
});
app.use((err, req, res, next) => {
    if (res.headersSent) return next(err);
    console.error(err);
    res.status(500).json({
        success: false,
        message: 'Internal server error'
    });
});
```

| Method | Use case |
|---|---|
| try/catch | Handle errors inside async functions |
| .catch() | Handle returned Promise rejections |
| next(error) | Forward errors to Express middleware |
| finally | Cleanup regardless of success or failure |

**Interview tip:** Express 4 requires explicit forwarding or a wrapper; Express 5 automatically forwards rejected route handler Promises.

---

<a id="question-43"></a>

## 43. How do you perform multiple async operations in parallel?

### Interview answer (exactly 50 words)

Multiple asynchronous operations can be executed concurrently using Promise.all(), which waits for all operations to fulfill or rejects when any operation fails. Promise.allSettled() collects every operation's outcome regardless of success or failure. These methods improve performance by avoiding unnecessary sequential waiting when asynchronous operations are independent of each other's results.

### Sequential vs concurrent execution

```javascript
const users = await getUsers();
const orders = await getOrders();
const products = await getProducts();
```

```javascript
const [users, orders, products] = await Promise.all([
    getUsers(),
    getOrders(),
    getProducts()
]);
```

```text
Sequential:
Users     [2s]
Orders        [2s]
Products          [2s]
Total: 6s

Concurrent:
Users     [2s]
Orders    [2s]
Products  [2s]
Total: 2s
```

Illustrative timings assuming independent operations and sufficient resources.

| Method | Behaviour |
|---|---|
| Promise.all() | All must fulfill; rejects on first rejection |
| Promise.allSettled() | Waits for every outcome |
| Promise.race() | First settled outcome |
| Promise.any() | First fulfilled result |

**Interview tip:** Promise.all() does not cancel remaining operations upon rejection. It provides concurrency, not necessarily CPU-level parallelism. Use worker_threads for CPU-intensive parallel execution.

---

<a id="question-44"></a>

## 44. How do you perform sequential async operations?

### Interview answer (exactly 50 words)

Sequential asynchronous operations execute one after another, where each operation waits for the previous operation to complete. In Node.js, this can be achieved using async/await, Promise chaining, or a for...of loop with await. Sequential execution is useful when operations depend on previous results or require controlled ordering and resource usage.

### Using async/await

```javascript
async function processOrder(userId) {
    const user = await getUser(userId);
    const order = await createOrder(user.id);
    const payment = await processPayment(order.id);
    return payment;
}
```

```text
getUser()
    ↓ await
createOrder()
    ↓ await
processPayment()
```

### Using for...of

```javascript
async function processUsers() {
    const userIds = [1, 2, 3];
    for (const id of userIds) {
        await Promise.resolve();
        console.log(`Processed user ${id}`);
    }
}
processUsers().catch(console.error);
```

**Output:**

```text
Processed user 1
Processed user 2
Processed user 3
```

| Feature | Sequential | Concurrent |
|---|---|---|
| Execution | One after another | Overlapping operations |
| Method | await, for...of | Promise.all() |
| Time (three 2s tasks) | Approximately 6s | Approximately 2s |
| Use case | Dependent operations | Independent operations |

**Interview tip:** forEach() does not wait for async callbacks. Use for...of with await for sequential execution.

---

<a id="question-45"></a>

## 45. Difference between process.nextTick() and setImmediate()

### Interview answer (exactly 50 words)

The process.nextTick() method schedules callbacks in a separate queue that runs before the event loop continues to its next phase. The setImmediate() method schedules callbacks during the check phase. Excessive recursive nextTick callbacks can starve the event loop, while setImmediate allows other event loop operations to progress between callback executions.

| Feature | process.nextTick() | setImmediate() |
|---|---|---|
| Queue | Next tick queue | Check phase queue |
| Priority | Higher | Lower |
| Execution | Before the event loop continues | During check phase |
| I/O starvation | Possible with recursive calls | Generally avoids this issue |
| Use case | Immediate deferred callbacks | Yielding to event loop |

### Practical example

```javascript
console.log('Start');
setImmediate(() => {
    console.log('setImmediate');
});
process.nextTick(() => {
    console.log('nextTick');
});
console.log('End');
```

**Output:**

```text
Start
End
nextTick
setImmediate
```

### Execution flow

```text
Synchronous code
    ├── Start
    └── End
         ↓
Next Tick Queue
    └── nextTick
         ↓
Event Loop (Check Phase)
    └── setImmediate
```

**Interview tip:** Recursive nextTick callbacks can cause event loop starvation.

```javascript
function repeat() {
    process.nextTick(repeat);
}
repeat();
```

Do not run this example in a production process. Prefer setImmediate() to yield control back to the event loop.

---

<a id="question-46"></a>

## 46. How do streams handle backpressure in Node.js?

### Interview answer (exactly 50 words)

Backpressure occurs when a readable stream produces data faster than a writable stream can consume it. Node.js manages backpressure using internal buffers, highWaterMark, and drain events. When write() returns false, producers should pause until the drain event occurs. The pipe() and pipeline() methods automatically manage backpressure, preventing excessive memory consumption.

### Flow control

```text
Readable (100 MB/s) → Buffer → Writable (20 MB/s)
write() returns false → Pause
drain event → Resume
```

```javascript
readable.on('data', chunk => {
    if (!writable.write(chunk)) readable.pause();
});
writable.on('drain', () => readable.resume());
readable.on('end', () => writable.end());
```

This demonstrates flow control only; production code needs error handling.

### Recommended approach

```javascript
const fs = require('node:fs');
const { pipeline } = require('node:stream/promises');

async function copyFile() {
    await pipeline(
        fs.createReadStream('input.txt'),
        fs.createWriteStream('output.txt')
    );
    console.log('File copied successfully');
}
copyFile().catch(console.error);
```

| Concept | Purpose |
|---|---|
| highWaterMark | Buffering threshold |
| write() returns false | Stop writing temporarily |
| pause() | Pauses readable data flow |
| drain | Signals writing can resume |
| pipeline() | Manages backpressure and error cleanup |

**Interview tip:** highWaterMark is not a strict memory limit.

---

<a id="question-47"></a>

## 47. How do you implement event-driven architecture in Node.js?

### Interview answer (exactly 50 words)

Event-driven architecture is a design pattern where components communicate by producing and consuming events. Node.js provides the EventEmitter class to register listeners and emit events. For distributed applications, message brokers like Kafka or RabbitMQ enable communication between services, improving scalability, loose coupling, maintainability, and asynchronous processing across different application components.

### Architecture

```text
Order Created
      ↓
EventEmitter
      ├── Send Email
      ├── Update Inventory
      └── Send Notification
```

```javascript
const EventEmitter = require('node:events');
const emitter = new EventEmitter();
emitter.on('order.created', order => {
    console.log(`Email sent: ${order.id}`);
});
emitter.on('order.created', order => {
    console.log(`Inventory updated: ${order.id}`);
});
emitter.emit('order.created', { id: 101 });
```

**Output:**

```text
Email sent: 101
Inventory updated: 101
```

| Tool | Purpose |
|---|---|
| EventEmitter | Internal application events |
| Redis Pub/Sub | Real-time messaging |
| Kafka | Distributed event streaming |
| RabbitMQ | Message queuing |
| BullMQ | Background job processing |

**Interview tip:** EventEmitter invokes listeners synchronously in registration order. Use suitable brokers for cross-process communication, persistence and retries.

---

<a id="question-48"></a>

## 48. Explain EventEmitter and its use cases.

### Interview answer (exactly 50 words)

EventEmitter is a built-in Node.js class that enables communication between components through events. It allows developers to register listeners using on() or once() and trigger events using emit(). EventEmitter is commonly used in streams, notifications, custom events, connection management, and event-driven applications, helping developers build modular and loosely coupled systems.

### Execution flow

```text
Producer → emit('event') → EventEmitter
                              ├── Listener 1
                              ├── Listener 2
                              └── Listener 3
```

```javascript
const EventEmitter = require('node:events');
const emitter = new EventEmitter();
emitter.on('user.registered', user => {
    console.log(`Welcome ${user.name}`);
});
emitter.emit('user.registered', { name: 'Jenil' });
```

**Output:** Welcome Jenil

| Method | Purpose |
|---|---|
| on() | Registers listener |
| once() | Registers one-time listener |
| emit() | Triggers event |
| off() | Removes listener |
| listenerCount() | Counts listeners |

Use cases: stream data/end/error events, registration notifications, order events, database connections and background job completion.

**Interview tip:** An unhandled error event throws and may terminate the process if uncaught.

```javascript
emitter.on('error', error => console.error(error.message));
emitter.emit('error', new Error('Something failed'));
```

---

<a id="question-49"></a>

## 49. How do you remove a listener from an EventEmitter?

### Interview answer (exactly 50 words)

In Node.js, listeners can be removed from an EventEmitter using removeListener() or its alias off(). Both methods require the event name and the original listener function reference. The removeAllListeners() method removes multiple listeners. Removing unnecessary listeners helps prevent memory leaks, duplicate executions, and unexpected behavior while managing application resources effectively.

### Practical example

```javascript
const EventEmitter = require('node:events');
const emitter = new EventEmitter();
function greet() {
    console.log('Hello World');
}
emitter.on('greet', greet);
emitter.emit('greet');
emitter.off('greet', greet);
emitter.emit('greet');
```

**Output:** Hello World

The second emit() produces no output.

| Method | Purpose |
|---|---|
| on() | Registers listener |
| once() | Registers one-time listener |
| off() | Removes specific listener |
| removeListener() | Same as off() |
| removeAllListeners('greet') | Removes listeners for one event |
| removeAllListeners() | Removes all listeners |

**Interview tip:** Different anonymous functions have different references.

```javascript
emitter.on('test', () => console.log('Hello'));
// Does not remove original listener
emitter.off('test', () => console.log('Hello'));
```

Use the original function reference. Avoid removing listeners owned by other modules.

---

<a id="question-50"></a>

## 50. How do you promisify a callback-based function?

### Interview answer (exactly 50 words)

Promisification converts callback-based functions into functions that return Promises. Node.js provides the built-in util.promisify() method, which works with standard error-first callbacks. It allows developers to use async/await instead of nested callbacks, simplifying asynchronous operations, improving readability, and providing centralized error handling. Custom promisification is also possible using the Promise constructor.

### Using util.promisify()

```javascript
const { promisify } = require('node:util');
function add(a, b, callback) {
    callback(null, a + b);
}
const addAsync = promisify(add);
async function main() {
    const result = await addAsync(10, 20);
    console.log(result);
}
main().catch(console.error);
```

**Output:** 30

```text
Callback function → promisify() → Promise
                                    ├── resolve(result)
                                    └── reject(error)
                                           ↓
                                       async/await
```

### Manual promisification

```javascript
function addAsync(a, b) {
    return new Promise((resolve, reject) => {
        add(a, b, (err, result) => {
            if (err) return reject(err);
            resolve(result);
        });
    });
}
```

Replace the previous addAsync declaration with this alternative, using the original add function.

### Real-world example

```javascript
const fs = require('node:fs');
const { promisify } = require('node:util');
const readFile = promisify(fs.readFile);
readFile('file.txt', 'utf8')
    .then(console.log)
    .catch(console.error);
```

Prefer node:fs/promises when available.

**Interview tip:** promisify expects a final error-first callback argument by default: callback(error, result). For nonstandard callbacks, use a custom Promise wrapper or util.promisify.custom.

---

<a id="question-51"></a>

## 51. What is the difference between fs.readFileSync and fs.readFile?

### Interview answer (exactly 50 words)

The fs.readFileSync() method reads files synchronously, blocking the main JavaScript thread until completion. The fs.readFile() method reads files asynchronously, allowing other operations to continue while reading occurs. Synchronous reading is suitable for startup configurations or scripts, whereas asynchronous reading is preferred for production servers to improve responsiveness and request concurrency.

### Synchronous reading

```javascript
const fs = require('node:fs');
console.log('Start');
const data = fs.readFileSync('file.txt', 'utf8');
console.log(data);
console.log('End');
```

### Asynchronous reading

```javascript
const fs = require('node:fs');
console.log('Start');
fs.readFile('file.txt', 'utf8', (err, data) => {
    if (err) return console.error(err);
    console.log(data);
});
console.log('End');
```

Assuming file.txt contains Hello World:

```text
Synchronous       Asynchronous
Start             Start
Hello World       End
End               Hello World
```

| Feature | readFileSync() | readFile() |
|---|---|---|
| Blocking | Yes | No |
| Result | Direct return | Callback |
| Errors | try/catch | Error-first callback |
| Use case | Startup scripts | Production APIs |

### Promise-based alternative

```javascript
const { readFile } = require('node:fs/promises');
async function main() {
    console.log(await readFile('file.txt', 'utf8'));
}
main().catch(console.error);
```

**Interview tip:** Both read methods load the entire file into memory. Prefer createReadStream() for large files.

---

<a id="question-52"></a>

## 52. What is the difference between synchronous and asynchronous fs operations?

### Interview answer (exactly 50 words)

Synchronous filesystem operations block the main JavaScript thread until the operation completes, whereas asynchronous operations allow other tasks to execute concurrently. Node.js provides synchronous, callback-based, and Promise-based filesystem APIs. Asynchronous operations generally use the libuv thread pool, making them suitable for scalable applications that handle multiple concurrent requests without blocking.

### Synchronous example

```javascript
const fs = require('node:fs');
console.log('Start');
fs.writeFileSync('file.txt', 'Hello World');
console.log('File written');
console.log('End');
```

### Asynchronous example

```javascript
const fs = require('node:fs');
console.log('Start');
fs.writeFile('file.txt', 'Hello World', err => {
    if (err) return console.error(err);
    console.log('File written');
});
console.log('End');
```

**Expected output on success:**

```text
Synchronous       Asynchronous
Start             Start
File written      End
End               File written
```

| Operation | Synchronous | Asynchronous |
|---|---|---|
| Read | readFileSync() | readFile() |
| Write | writeFileSync() | writeFile() |
| Delete | unlinkSync() | unlink() |
| Directory | mkdirSync() | mkdir() |
| Rename | renameSync() | rename() |
| Metadata | statSync() | stat() |

### Promise-based example

```javascript
const fs = require('node:fs/promises');
async function main() {
    await fs.writeFile('file.txt', 'Hello World');
    console.log('File written');
}
main().catch(console.error);
```

**Interview tip:** await suspends the current async function, not the main thread.

---

<a id="question-53"></a>

## 53. How do you handle unhandled promise rejections?

### Interview answer (exactly 50 words)

An unhandled promise rejection occurs when a Promise rejects without an attached rejection handler. Node.js provides the unhandledRejection process event to detect such failures globally. Developers should handle rejections using catch() or try/catch with async/await, log unexpected errors, and perform graceful shutdown when necessary to maintain application stability and reliability.

### Unhandled rejection

```javascript
Promise.reject(new Error('Database connection failed'));
```

Modern Node.js can terminate the process under its default rejection behavior.

### Local handling

```javascript
Promise.reject(new Error('Database connection failed'))
    .catch(error => console.error(error.message));
```

```javascript
async function connectDatabase() {
    try {
        await Promise.reject(new Error('Connection failed'));
    } catch (error) {
        console.error(error.message);
    }
}
connectDatabase();
```

### Global handling

```javascript
process.on('unhandledRejection', reason => {
    console.error('Unhandled rejection:', reason);
    process.exit(1);
});
```

This is a simplified fatal-error example. Production applications should perform bounded graceful shutdown before exiting.

```text
Promise rejected
    ├── Handler attached → Handle locally
    └── No handler → Global rejection handling
                         → Log / controlled shutdown
```

| Method | Purpose |
|---|---|
| catch() | Handles rejection |
| try/catch | Handles awaited rejection |
| unhandledRejection | Detects unhandled rejections |
| uncaughtException | Detects uncaught exceptions |

**Interview tip:** Global handlers are a last resort, not a replacement for local error handling.

---

<a id="question-54"></a>

## 54. How do you implement graceful shutdown with async tasks?

### Interview answer (exactly 50 words)

Graceful shutdown ensures an application stops accepting new requests while allowing ongoing asynchronous tasks to complete. In Node.js, developers listen for SIGTERM and SIGINT signals, close HTTP servers, finish pending operations, disconnect databases, and release resources. A shutdown timeout prevents indefinite waiting, ensuring safe termination and minimizing potential data loss.

### Shutdown flow

```text
SIGTERM / SIGINT
    → Stop accepting new requests
    → Finish pending tasks
    → Close database and other resources
    → Exit safely (timeout fallback)
```

### Practical example

Assume server is a running HTTP server and db is a database connection with an asynchronous close method.

```javascript
let isShuttingDown = false;
async function shutdown(signal) {
    if (isShuttingDown) return;
    isShuttingDown = true;
    console.log(`Received ${signal}`);

    const timeout = setTimeout(() => {
        console.error('Shutdown timed out');
        process.exit(1);
    }, 10000);
    timeout.unref();

    try {
        await new Promise((resolve, reject) => {
            server.close(err => {
                if (err) return reject(err);
                resolve();
            });
        });
        await db.close();
        console.log('Shutdown completed');
        process.exitCode = 0;
    } catch (error) {
        console.error('Shutdown failed:', error);
        process.exitCode = 1;
    }
}
process.on('SIGTERM', () => shutdown('SIGTERM'));
process.on('SIGINT', () => shutdown('SIGINT'));
```

**Expected output:** Received SIGTERM, then Shutdown completed.

| Signal | Purpose |
|---|---|
| SIGINT | Ctrl+C |
| SIGTERM | Termination request |
| SIGKILL | Cannot be handled |

Independent jobs, Redis connections and WebSockets require their own shutdown logic. Stop accepting new jobs and drain active work before closing dependencies.

**Interview tip:** process.exit() terminates immediately; prefer process.exitCode after cleanup, with a forced timeout fallback.

---

<a id="question-55"></a>

## 55. How does Node.js handle long-running CPU-bound operations?

### Interview answer (exactly 50 words)

Node.js executes JavaScript on a single main thread, so long-running CPU-bound operations can block the event loop and delay incoming requests. To handle computationally intensive tasks efficiently, developers can use worker threads, child processes, or external background workers. These approaches enable parallel processing while maintaining application responsiveness, scalability, and performance.

### Blocking example

```javascript
console.log('Start');
let sum = 0;
for (let i = 0; i < 1e9; i++) {
    sum += i % 10;
}
console.log(sum);
console.log('End');
```

### Worker thread solution

```text
Incoming requests → Main thread
                        ├── Handle other requests
                        └── Worker thread → Heavy computation
```

**worker.js (CommonJS)**

```javascript
const { parentPort } = require('node:worker_threads');
let sum = 0;
for (let i = 0; i < 1e9; i++) {
    sum += i % 10;
}
parentPort.postMessage(sum);
```

**main.js (CommonJS)**

```javascript
const { Worker } = require('node:worker_threads');
const path = require('node:path');
const worker = new Worker(path.join(__dirname, 'worker.js'));
worker.on('message', result => console.log('Result:', result));
worker.on('error', console.error);
console.log('Main thread is free');
```

**Output:**

```text
Main thread is free
Result: 4500000000
```

| Approach | Use case |
|---|---|
| Worker threads | Heavy JavaScript computation |
| Child processes | Separate processes and external programs |
| BullMQ workers | Background jobs with isolated CPU-heavy processing |
| Cluster | Distributing HTTP traffic across processes |

**Interview tip:** async/await does not offload CPU-bound JavaScript. Prefer a bounded worker pool for repeated computations.

---

<a id="question-56"></a>

## 56. How do you read and write files in Node.js?

### Interview answer (exactly 50 words)

Node.js provides the built-in fs module for reading and writing files. Developers can use readFile() and writeFile() for asynchronous operations, or readFileSync() and writeFileSync() for synchronous operations. The fs/promises module supports async/await, improving code readability. Streams are preferred when processing large files because they reduce memory consumption through chunked processing.

### Callback examples

```javascript
const fs = require('node:fs');
fs.readFile('file.txt', 'utf8', (err, data) => {
    if (err) return console.error(err);
    console.log(data);
});
```

```javascript
const fs = require('node:fs');
fs.writeFile('file.txt', 'Hello Node.js', err => {
    if (err) return console.error(err);
    console.log('File written successfully');
});
```

### Promise-based approach

```javascript
const fs = require('node:fs/promises');
async function manageFile() {
    await fs.writeFile('file.txt', 'Hello Node.js');
    console.log(await fs.readFile('file.txt', 'utf8'));
}
manageFile().catch(console.error);
```

**Output:** Hello Node.js

| Method | Purpose |
|---|---|
| readFile() | Read file |
| writeFile() | Create or overwrite |
| appendFile() | Append content |
| unlink() | Delete file |
| createReadStream() | Read incrementally |
| createWriteStream() | Write incrementally |

**Interview tip:** writeFile() overwrites by default; appendFile() preserves existing content.

---

<a id="question-57"></a>

## 57. What is the difference between fs.readFile and fs.createReadStream?

### Interview answer (exactly 50 words)

The fs.readFile() method reads the entire file into memory before returning its contents. The fs.createReadStream() method processes data incrementally in chunks, reducing memory consumption. Streams support backpressure and are suitable for large files, video streaming, and file transfers, while readFile() is simpler for handling small files and loading configuration data.

### Examples

```javascript
const fs = require('node:fs');
fs.readFile('file.txt', 'utf8', (err, data) => {
    if (err) return console.error(err);
    console.log(data);
});
```

```javascript
const fs = require('node:fs');
const stream = fs.createReadStream('file.txt', { encoding: 'utf8' });
stream.on('data', chunk => console.log(chunk));
stream.on('end', () => console.log('Reading completed'));
stream.on('error', console.error);
```

```text
readFile:         File → Entire file in memory → Process
createReadStream: File → Buffered chunks → Process incrementally
```

| Feature | readFile() | createReadStream() |
|---|---|---|
| Reading | Entire file | Chunks |
| Memory | Higher | Lower with bounded processing |
| Execution | Asynchronous | Asynchronous |
| Availability | After reading | During reading |
| Backpressure | Not exposed | Supported |
| Use case | Small files | Large files |

**Interview tip:** The default highWaterMark is 64 KiB, not a guaranteed chunk size or strict memory limit. Customize it with highWaterMark: 128 * 1024.

---

<a id="question-58"></a>

## 58. How do you watch a file or directory for changes?

### Interview answer (exactly 50 words)

Node.js provides fs.watch() and fs.watchFile() to monitor filesystem changes. The fs.watch() method uses operating system notifications, making it generally more efficient, while fs.watchFile() uses polling to detect changes in file metadata. These methods are useful for automatic application reloading, configuration monitoring, file synchronization, and triggering actions when filesystem changes occur.

### OS notifications

```javascript
const fs = require('node:fs');
const watcher = fs.watch('file.txt', (eventType, filename) => {
    console.log(eventType, filename);
});
watcher.on('error', console.error);
```

Possible output: change file.txt. Events are change or rename; behavior varies by platform.

### Polling

```javascript
const fs = require('node:fs');
fs.watchFile('file.txt', { interval: 1000 }, (curr, prev) => {
    if (curr.mtimeMs !== prev.mtimeMs) {
        console.log('File modified');
    }
});
```

### Directory watching

```javascript
const fs = require('node:fs');
const watcher = fs.watch('./uploads', (event, filename) => {
    console.log(event, filename);
});
watcher.on('error', console.error);
```

Examples assume watched paths exist.

| Feature | fs.watch() | fs.watchFile() |
|---|---|---|
| Mechanism | OS notifications | Polling |
| Resource usage | Generally lower | Generally higher |
| Directory contents | Supported | Not directly supported |
| Stop | watcher.close() | fs.unwatchFile() |

**Interview tip:** Notifications may be duplicated or omit filenames. Consider Chokidar for consistent cross-platform behavior and close unused watchers.

---

<a id="question-59"></a>

## 59. How do you create directories programmatically?

### Interview answer (exactly 50 words)

Node.js provides mkdir() and mkdirSync() methods through the fs module to create directories asynchronously and synchronously. The recursive option allows creating nested directories automatically, including missing parent directories. Developers can also use the Promise-based filesystem API with async/await for cleaner syntax, efficient error handling, and non-blocking directory creation in applications.

### Asynchronous

```javascript
const fs = require('node:fs');
fs.mkdir('uploads', err => {
    if (err) return console.error(err);
    console.log('Directory created');
});
```

### Synchronous

```javascript
const fs = require('node:fs');
fs.mkdirSync('uploads');
console.log('Directory created');
```

Run independently, assuming uploads does not exist.

### Nested directories

```javascript
const fs = require('node:fs/promises');
async function createDirectory() {
    await fs.mkdir('uploads/images/profile', { recursive: true });
    console.log('Directories created successfully');
}
createDirectory().catch(console.error);
```

```text
Project/
└── uploads/
    └── images/
        └── profile/
```

| Method | Purpose |
|---|---|
| mkdir() | Asynchronous creation |
| mkdirSync() | Synchronous creation |
| fs.promises.mkdir() | Promise-based creation |
| recursive: true | Creates missing parents |

**Interview tip:** recursive: true succeeds if the target already exists as a directory, avoiding unnecessary existence checks. Other errors still need handling.

---

<a id="question-60"></a>

## 60. How do you handle large files efficiently?

### Interview answer (exactly 50 words)

Node.js handles large files efficiently using streams, which process data in smaller chunks instead of loading entire files into memory. Developers can use createReadStream(), createWriteStream(), and pipeline() to transfer or transform data. Streams support backpressure, reduce memory consumption, improve scalability, and prevent excessive resource usage during large file processing operations.

### Avoid buffering entire large files

```javascript
const fs = require('node:fs');
fs.readFile('large-file.csv', (err, data) => {
    if (err) return console.error(err);
    console.log(data.length);
});
```

### Stream data incrementally

```text
Large file → Buffered chunks → Incremental processing
```

```javascript
const fs = require('node:fs');
const stream = fs.createReadStream('large-file.csv');
stream.on('data', chunk => console.log('Bytes received:', chunk.length));
stream.on('end', () => console.log('Reading completed'));
stream.on('error', console.error);
```

### Recommended: pipeline()

```javascript
const fs = require('node:fs');
const { pipeline } = require('node:stream/promises');
async function copyFile() {
    await pipeline(
        fs.createReadStream('large-file.csv'),
        fs.createWriteStream('backup.csv')
    );
    console.log('File copied successfully');
}
copyFile().catch(console.error);
```

**Output on success:** File copied successfully

| Technique | Purpose |
|---|---|
| Readable stream | Incremental reading |
| Writable stream | Incremental writing |
| Transform stream | Modify or compress |
| Backpressure | Control data flow |
| pipeline() | Error handling and cleanup |
| highWaterMark | Buffering threshold |

**Interview tip:** For a 10 GB CSV with 2 GB RAM, use a streaming CSV parser, bounded batches and database writes that respect backpressure. A stream chunk is not necessarily a complete CSV record.

---

<a id="question-61"></a>

## 61. What is the difference between streams and buffers?

### Interview answer (exactly 50 words)

A Buffer represents a fixed-length sequence of bytes stored in memory, whereas a Stream processes data incrementally over time. Buffers are useful for handling binary data directly, while streams are suitable for large files and continuous data transfers. Streams often use buffers internally to temporarily store chunks during data processing.

### Buffer
```javascript
const buffer = Buffer.from('Hello Node.js');
console.log(buffer);
console.log(buffer.toString());
```
Output:
```text
<Buffer 48 65 6c 6c 6f 20 4e 6f 64 65 2e 6a 73>
Hello Node.js
```

### Stream
```javascript
const fs = require('node:fs');
const stream = fs.createReadStream('file.txt');
stream.on('data', chunk => {
    console.log(Buffer.isBuffer(chunk));
    console.log(chunk.toString());
});
stream.on('error', console.error);
```
For a file containing Hello in one chunk, output is true followed by Hello.

| Feature | Buffer | Stream |
|---|---|---|
| Purpose | Store bytes | Transfer or process data |
| Size | Fixed length | Potentially unlimited flow |
| Memory | Allocated size | Depends on buffering |
| Backpressure | Not directly supported | Supported |

**Interview tip:** Binary streams commonly use buffers internally. Buffer is storage; stream is flow.

---

<a id="question-62"></a>

## 62. How do you pipe streams together?

### Interview answer (exactly 50 words)

Node.js provides the pipe() method to connect readable streams with writable streams, allowing data to flow automatically between them. It manages backpressure and reduces manual data handling. The pipeline() method is preferred for production applications because it additionally handles error propagation, stream cleanup, and completion notification across multiple connected streams.

### pipe()
```javascript
const fs = require('node:fs');
const readable = fs.createReadStream('input.txt');
const writable = fs.createWriteStream('output.txt');
readable.on('error', err => writable.destroy(err));
writable.on('error', err => {
    readable.destroy();
    console.error(err);
});
readable.pipe(writable);
```

### pipeline()
```javascript
const fs = require('node:fs');
const { pipeline } = require('node:stream/promises');
async function copyFile() {
    await pipeline(
        fs.createReadStream('input.txt'),
        fs.createWriteStream('output.txt')
    );
    console.log('File copied successfully');
}
copyFile().catch(console.error);
```
Output on success: File copied successfully.

### Compression
```javascript
const fs = require('node:fs');
const { createGzip } = require('node:zlib');
const { pipeline } = require('node:stream/promises');
pipeline(
    fs.createReadStream('input.txt'),
    createGzip(),
    fs.createWriteStream('input.txt.gz')
).catch(console.error);
```
```text
Readable → Transform → Writable
File     → Compress  → GZIP file
```

| Feature | pipe() | pipeline() |
|---|---|---|
| Backpressure | Automatic | Automatic |
| Error handling | Manual | Automatic propagation |
| Cleanup on failure | Manual | Automatic |
| Promise API | No | stream/promises |

**Interview tip:** Prefer pipeline() for connected stream cleanup and error handling.

---

<a id="question-63"></a>

## 63. What is a readable stream, writable stream, duplex stream?

### Interview answer (exactly 50 words)

Node.js provides different stream types for handling data incrementally. Readable streams produce data, writable streams consume data, and duplex streams support both reading and writing independently. Transform streams are specialized duplex streams that modify data during transmission. These streams enable efficient file processing, network communication, compression, and memory management operations.

### Readable
```javascript
const fs = require('node:fs');
const readable = fs.createReadStream('file.txt');
readable.on('data', chunk => console.log(chunk));
readable.on('error', console.error);
```

### Writable
```javascript
const fs = require('node:fs');
const writable = fs.createWriteStream('output.txt');
writable.on('error', console.error);
writable.end('Hello Node.js');
```
File content on success: Hello Node.js.

### Duplex
```javascript
const net = require('node:net');
const server = net.createServer(socket => {
    socket.on('error', console.error);
    socket.on('data', data => {
        console.log('Received:', data.toString());
    });
    socket.write('Welcome!');
});
server.on('error', console.error);
server.listen(3000);
```

| Stream | Read | Write | Example |
|---|---|---|---|
| Readable | Yes | No | createReadStream() |
| Writable | No | Yes | createWriteStream() |
| Duplex | Yes | Yes | TCP socket |
| Transform | Yes | Yes | createGzip() |

**Interview tip:** Transform output is derived from input, whereas duplex reading and writing can be independent. Every transform is duplex, not vice versa.

---

<a id="question-64"></a>

## 64. How do you implement file upload in Node.js?

### Interview answer (exactly 50 words)

File uploads in Node.js are commonly implemented using middleware like Multer, which processes multipart/form-data requests. Uploaded files can be stored locally or in cloud storage services such as Amazon S3. Developers should validate file types, enforce size limits, handle errors, and use streaming for efficient processing of large uploaded files.

### Install
```bash
npm install express multer
```

### Basic local upload
```javascript
const express = require('express');
const multer = require('multer');
const fs = require('node:fs');
const app = express();
fs.mkdirSync('uploads', { recursive: true });
const upload = multer({
    dest: 'uploads/',
    limits: { fileSize: 5 * 1024 * 1024, files: 1, parts: 1 }
});
app.post('/upload', upload.single('file'), (req, res) => {
    if (!req.file) {
        return res.status(400).json({ message: 'File is required' });
    }
    res.status(201).json({
        message: 'File uploaded successfully',
        filename: req.file.filename
    });
});
app.use((err, req, res, next) => {
    if (res.headersSent) return next(err);
    if (err.code === 'LIMIT_FILE_SIZE') {
        return res.status(413).json({ message: 'File exceeds 5 MB limit' });
    }
    if (err instanceof multer.MulterError) {
        return res.status(400).json({ message: 'Invalid upload' });
    }
    res.status(500).json({ message: 'Upload failed' });
});
app.listen(3000);
```
Postman: POST /upload, Body → form-data, key file, type File.

```text
Client → Express → Multer → Storage
```

| Method | Purpose |
|---|---|
| upload.single() | One file |
| upload.array() | Multiple files |
| upload.fields() | Different file fields |
| diskStorage() | Local disk |
| memoryStorage() | Memory |

This is a basic example. Add authentication, rate limiting, actual content validation, rejected-file cleanup and storage quotas before production.

**Interview tip:** For a 5 GB video, use presigned S3 multipart upload URLs so the client uploads directly to cloud storage.

---

<a id="question-65"></a>

## 65. What is the difference between Buffer and String?

### Interview answer (exactly 50 words)

A Buffer represents raw binary data as a fixed-length sequence of bytes, while a String represents textual data using Unicode characters. Buffers are mutable, whereas strings are immutable. Buffers are commonly used for file operations, networking, and binary processing, while strings are primarily used for text manipulation and human-readable information.

### Buffer
```javascript
const buffer = Buffer.from('Hello');
buffer[0] = 74;
console.log(buffer.toString()); // Jello
```

### String
```javascript
let str = 'Hello';
str[0] = 'J';
console.log(str); // Hello in non-strict mode
```
Strict mode throws TypeError for the assignment.

```text
String: H  e  l  l  o
Buffer: 48 65 6c 6c 6f (hexadecimal UTF-8 bytes)
```

| Feature | Buffer | String |
|---|---|---|
| Data | Binary | Text |
| Mutability | Mutable | Immutable |
| Length | Bytes | UTF-16 code units |
| Use | Files, networking | Text, JSON |

### Interview tip
```javascript
const str = '😀';
console.log(str.length); // 2
console.log(Buffer.from(str).length); // 4
```
String length measures UTF-16 code units; Buffer length measures bytes.

---

<a id="question-66"></a>

## 66. How do you convert a Buffer to a String and vice versa?

### Interview answer (exactly 50 words)

Node.js provides Buffer.from() to convert strings into Buffer objects and the toString() method to convert buffers back into strings. Both methods support encodings such as UTF-8, Base64, and hexadecimal. Choosing the correct encoding ensures accurate data conversion, especially when handling binary files, network communication, encryption, and text processing operations efficiently.

### Example
```javascript
const buffer = Buffer.from('Hello', 'utf8');
console.log(buffer);
console.log(buffer.toString('utf8'));
console.log(buffer.toString('hex'));
console.log(buffer.toString('base64'));
```
```text
<Buffer 48 65 6c 6c 6f>
Hello
48656c6c6f
SGVsbG8=
```
**Interview tip:** Base64 is encoding, not encryption.
```javascript
const encoded = Buffer.from('Hello').toString('base64');
console.log(Buffer.from(encoded, 'base64').toString('utf8')); // Hello
```

---

<a id="question-67"></a>

## 67. How do you handle file permissions in Node.js?

### Interview answer (exactly 50 words)

Node.js provides filesystem methods such as chmod(), chown(), access(), and stat() to manage file permissions and ownership. Developers can assign read, write, and execute permissions using octal values. Proper permission management prevents unauthorized access, protects sensitive files, and ensures applications have appropriate privileges while performing filesystem operations securely and efficiently.

Read = 4, write = 2, execute = 1.

| Mode | Owner | Group | Others |
|---|---|---|---|
| 0o777 | rwx | rwx | rwx |
| 0o755 | rwx | r-x | r-x |
| 0o644 | rw- | r-- | r-- |
| 0o600 | rw- | --- | --- |
| 0o400 | r-- | --- | --- |

### Change permissions
```javascript
const fs = require('node:fs/promises');
async function changePermission() {
    await fs.chmod('file.txt', 0o644);
    console.log('Permissions updated');
}
changePermission().catch(console.error);
```
Output on success: Permissions updated.

### Check accessibility
```javascript
const fs = require('node:fs/promises');
const { constants } = require('node:fs');
async function checkPermission() {
    await fs.access('file.txt', constants.R_OK | constants.W_OK);
    console.log('File is readable and writable');
}
checkPermission().catch(console.error);
```
chmod changes mode, chown changes ownership, access checks accessibility, stat retrieves metadata.

**Interview tip:** Avoid access() as a precheck before reading or writing; handle operation errors directly to avoid TOCTOU races. POSIX permissions assume Linux/macOS; Windows support differs.

---

<a id="question-68"></a>

## 68. How do you delete files asynchronously?

### Interview answer (exactly 50 words)

Node.js provides the unlink() method to delete files asynchronously without blocking the event loop. Developers can use callback-based or Promise-based filesystem APIs to handle deletion operations. The rm() method also supports removing files and directories. Proper error handling is essential when files do not exist or permissions prevent successful deletion.

### Callback
```javascript
const fs = require('node:fs');
fs.unlink('file.txt', err => {
    if (err) return console.error(err);
    console.log('File deleted successfully');
});
```
### Async/await
```javascript
const fs = require('node:fs/promises');
async function deleteFile(filePath) {
    try {
        await fs.unlink(filePath);
        console.log('File deleted successfully');
    } catch (err) {
        if (err.code === 'ENOENT') {
            console.log('File does not exist');
            return;
        }
        throw err;
    }
}
deleteFile('file.txt').catch(console.error);
```
### rm()
```javascript
const fs = require('node:fs/promises');
fs.rm('file.txt', { force: true }).catch(console.error);
```
force ignores missing targets, not permission errors.

| Method | Execution | Purpose |
|---|---|---|
| unlink() | Async | Delete file |
| unlinkSync() | Sync | Delete file |
| rm() | Async | Remove files or directories |
| rmSync() | Sync | Remove files or directories |

Common errors: ENOENT, EACCES, EPERM, EISDIR (platform dependent).

**Interview tip:** Avoid existence prechecks; handle ENOENT directly. Run examples independently on disposable files.

---

<a id="question-69"></a>

## 69. How do you read a JSON file asynchronously?

### Interview answer (exactly 50 words)

Node.js provides the readFile() method through the filesystem module to read JSON files asynchronously. After reading the file using UTF-8 encoding, developers can convert its contents into JavaScript values using JSON.parse(). The Promise-based filesystem API supports async/await, enabling cleaner syntax, non-blocking file operations, and handling of filesystem and parsing errors.

### users.json
```json
{"name":"Jenil","age":25,"role":"Backend Developer"}
```
### Callback
```javascript
const fs = require('node:fs');
fs.readFile('users.json', 'utf8', (err, data) => {
    if (err) return console.error(err);
    try {
        console.log(JSON.parse(data));
    } catch (err) {
        console.error('Invalid JSON:', err.message);
    }
});
```
### Async/await
```javascript
const fs = require('node:fs/promises');
async function readJSON(filePath) {
    const data = await fs.readFile(filePath, 'utf8');
    return JSON.parse(data);
}
readJSON('users.json').then(console.log).catch(console.error);
```
```text
{ name: 'Jenil', age: 25, role: 'Backend Developer' }
```
| Feature | require() | readFile() |
|---|---|---|
| Execution | Sync | Async I/O |
| Parsing | Automatic | Manual |
| Module caching | Yes | No |

**Interview tip:** JSON.parse() is synchronous. For very large JSON files, consider a streaming parser or worker threads. JSON.parse() can return any valid JSON value, not only objects.

---

<a id="question-70"></a>

## 70. How do you use fs.promises API?

### Interview answer (exactly 50 words)

The fs.promises API provides Promise-based filesystem methods in Node.js, allowing developers to perform asynchronous file operations using async/await instead of callbacks. It supports reading, writing, deleting, and managing files and directories. This API improves readability, simplifies error handling, avoids callback nesting, and enables efficient non-blocking filesystem operations in backend applications.

### Import
```javascript
const fs = require('node:fs/promises');
```
ES modules alternative:
```javascript
import * as fs from 'node:fs/promises';
```
### Async/await
```javascript
const fs = require('node:fs/promises');
async function manageFile() {
    await fs.writeFile('file.txt', 'Hello Node.js');
    const data = await fs.readFile('file.txt', 'utf8');
    console.log(data);
    await fs.appendFile('file.txt', '\nWelcome');
    await fs.unlink('file.txt');
    console.log('File deleted successfully');
}
manageFile().catch(console.error);
```
```text
Hello Node.js
File deleted successfully
```
Run in a scratch directory: the example overwrites and deletes file.txt.

```text
Application → fs.promises → libuv thread pool → Promise settlement
```
| Method | Purpose |
|---|---|
| readFile() | Read |
| writeFile() | Create or overwrite |
| appendFile() | Append |
| unlink() | Delete |
| mkdir() | Create directory |
| readdir() | List directory |
| stat() | Metadata |
| rename() | Rename or move |
| copyFile() | Copy |

### Concurrent independent operations
```javascript
const fs = require('node:fs/promises');
async function readFiles() {
    const [file1, file2] = await Promise.all([
        fs.readFile('file1.txt', 'utf8'),
        fs.readFile('file2.txt', 'utf8')
    ]);
    console.log(file1, file2);
}
readFiles().catch(console.error);
```
**Interview tip:** await pauses the async function, not the event loop. Avoid uncoordinated concurrent writes to the same file.

---

<a id="question-71"></a>

## 71. How do you create a basic HTTP server in Node.js?

### Interview answer (exactly 50 words)

Node.js provides the built-in http module to create HTTP servers without external frameworks. The createServer() method accepts a callback that handles incoming requests and sends responses. The listen() method starts the server on a specified port. Developers can implement routing, status codes, headers, and response handling using this native module.

### Basic server
```javascript
const http = require('node:http');
const server = http.createServer((req, res) => {
    res.writeHead(200, { 'Content-Type': 'text/plain' });
    res.end('Hello Node.js');
});
server.on('error', console.error);
server.listen(3000, () => console.log('Server running on port 3000'));
```
Run node server.js and visit http://localhost:3000. Response: Hello Node.js.

### Basic routing
```javascript
const http = require('node:http');
const server = http.createServer((req, res) => {
    res.setHeader('Content-Type', 'application/json');
    if (req.method === 'GET' && req.url === '/users') {
        res.statusCode = 200;
        return res.end(JSON.stringify({ name: 'Jenil', role: 'Backend Developer' }));
    }
    res.statusCode = 404;
    res.end(JSON.stringify({ message: 'Route not found' }));
});
server.on('error', console.error);
server.listen(3000);
```
Run independently. GET /users returns 200; GET /products returns 404. Exact URL matching does not handle query strings.

| API | Purpose |
|---|---|
| createServer() | Create server |
| listen() | Start listening |
| req.method / req.url | Request information |
| res.setHeader() | Set header |
| res.write() | Write response data |
| res.end() | Complete response |

Express adds routing, middleware and body parsing.

**Interview tip:** req is readable; res is writable. res.write() sends data without ending the response; res.end() completes it.

---

<a id="question-72"></a>

## 72. What is the difference between HTTP and HTTPS servers?

### Interview answer (exactly 50 words)

HTTP servers transmit data without encryption, whereas HTTPS servers use TLS to encrypt communication between clients and servers. HTTPS provides confidentiality, data integrity, and server authentication through digital certificates. Node.js offers built-in http and https modules for creating respective servers. HTTPS is preferred for production applications to protect sensitive information.

### HTTP
```javascript
const http = require('node:http');
http.createServer((req, res) => {
    res.end('HTTP Server');
}).listen(3000);
```
### HTTPS
```javascript
const https = require('node:https');
const fs = require('node:fs');
const options = {
    key: fs.readFileSync('private-key.pem'),
    cert: fs.readFileSync('certificate.pem')
};
https.createServer(options, (req, res) => {
    res.end('HTTPS Server');
}).listen(3443);
```
Requires existing key and certificate trusted by the client and matching the hostname.

| Feature | HTTP | HTTPS |
|---|---|---|
| Default port | 80 | 443 |
| Encryption | No | TLS |
| Integrity protection | No | Yes |
| Server authentication | No | Certificate validation |
| Module | node:http | node:https |

```text
Client --HTTPS--> Reverse proxy --HTTP--> Node.js
```
Internal HTTP assumes a trusted private network; upstream TLS is also possible.

**Interview tip:** A reverse proxy such as Nginx can terminate TLS, so Node.js need not implement HTTPS directly. SSL is obsolete; use TLS.

---

<a id="question-73"></a>

## 73. How do you handle multiple requests in Node.js?

### Interview answer (exactly 50 words)

Node.js handles concurrent requests using its event-driven architecture, non-blocking I/O, and event loop. Incoming requests initiate asynchronous operations without blocking subsequent requests. The operating system and libuv thread pool handle supported I/O tasks, while callbacks execute upon completion. This architecture enables efficient concurrency and scalability using a single JavaScript thread.

### Example
```javascript
const http = require('node:http');
const server = http.createServer((req, res) => {
    console.log('Request received:', req.url);
    setTimeout(() => {
        res.end('Response for ' + req.url);
    }, 3000);
});
server.listen(3000);
```
```bash
curl localhost:3000/user1 &
curl localhost:3000/user2 &
curl localhost:3000/user3 &
wait
```
Three concurrent requests complete in approximately three seconds, assuming negligible overhead. Order is not guaranteed.

```text
Requests → Event loop → Async I/O → Event loop → Responses
```

| Component | Role |
|---|---|
| V8 | Execute JavaScript |
| Event loop | Coordinate callbacks |
| libuv | Async I/O infrastructure |
| Thread pool | Filesystem and certain crypto tasks |
| OS | Network I/O notifications |
| Worker threads | Parallel CPU-intensive JavaScript |

Use asynchronous queries, connection pooling, caching, bounded concurrency and load balancing.

**Interview tip:** 1,000 requests do not require 1,000 JavaScript threads. Synchronous CPU-heavy work can still block other requests.

---

<a id="question-74"></a>

## 74. How does Node.js handle keep-alive connections?

### Interview answer (exactly 50 words)

Node.js supports HTTP keep-alive connections, allowing multiple requests and responses over the same TCP connection. This reduces connection establishment overhead, improves response times, and optimizes resource utilization. Developers can configure server keepAliveTimeout and use HTTP agents with keepAlive enabled to manage persistent connections efficiently between clients and servers across requests.

### Server
```javascript
const http = require('node:http');
const server = http.createServer((req, res) => {
    res.end('Hello Node.js');
});
server.keepAliveTimeout = 10000;
server.headersTimeout = 15000;
server.listen(3000);
```
### Client
```javascript
const http = require('node:http');
const agent = new http.Agent({
    keepAlive: true,
    maxSockets: 10,
    maxFreeSockets: 5
});
function makeRequest() {
    return new Promise((resolve, reject) => {
        http.get('http://localhost:3000', { agent }, res => {
            res.on('error', reject);
            res.on('end', resolve);
            res.resume();
        }).on('error', reject);
    });
}
async function main() {
    try {
        await makeRequest();
        await makeRequest();
        await makeRequest();
    } finally {
        agent.destroy();
    }
}
main().catch(console.error);
```
Run the server and client separately. Sequential requests can reuse a connection if it remains open.

| Option | Purpose |
|---|---|
| keepAlive | Reuse idle sockets |
| keepAliveTimeout | Server idle timeout after response |
| headersTimeout | Limit header reception time |
| maxSockets | Maximum sockets per origin |
| maxFreeSockets | Maximum idle sockets per origin |

**Interview tip:** HTTP/1.1 defaults to persistent connections; Node.js global HTTP agent enables keep-alive since v19. HTTP connection reuse differs from TCP keepalive probes.

---

<a id="question-75"></a>

## 75. What are HTTP/2 features supported by Node.js?

### Interview answer (exactly 50 words)

Node.js supports HTTP/2 through its built-in http2 module, providing multiplexing, header compression, binary framing, server push, and stream-level flow control. These features allow multiple concurrent requests over a single connection, reduce network overhead, and improve performance. Node.js supports both encrypted HTTP/2 connections using TLS and unencrypted connections for compatible clients.

### Features
| Feature | Purpose |
|---|---|
| Multiplexing | Concurrent streams over one connection |
| HPACK | Header compression |
| Binary framing | Binary protocol frames |
| Server push | Server-initiated streams |
| Flow control | Stream and connection data limits |
| TLS | Encrypted communication |

### Secure HTTP/2 server
```javascript
const http2 = require('node:http2');
const fs = require('node:fs');
const server = http2.createSecureServer({
    key: fs.readFileSync('private-key.pem'),
    cert: fs.readFileSync('certificate.pem'),
    allowHTTP1: true
});
server.on('request', (req, res) => {
    res.writeHead(200, { 'content-type': 'text/plain' });
    res.end('Hello HTTP/2');
});
server.on('error', console.error);
server.listen(3443, () => console.log('Server running on port 3443'));
```
Visit https://localhost:3443. Response: Hello HTTP/2. Requires a trusted matching certificate and private key. allowHTTP1 permits HTTP/1.1 fallback.

| Feature | HTTP/1.1 | HTTP/2 |
|---|---|---|
| Framing | Text-based | Binary |
| Multiplexing | No | Yes |
| HPACK | No | Yes |
| Server push | No | Protocol support |

Major browsers have removed or disabled server push; do not rely on it for modern websites. Cleartext HTTP/2 is supported through http2.createServer() for compatible clients.

**Interview tip:** HTTP/2 reduces HTTP-level head-of-line blocking but TCP packet loss can still block streams. HTTP/3 uses QUIC over UDP with independent streams.

---

<a id="question-76"></a>

## 76. How do you send a file as a response to a client?

### Interview answer (exactly 50 words)

Node.js allows developers to send files to clients using filesystem streams and HTTP responses. The createReadStream() method reads files in chunks, while pipe() transfers data efficiently to the response. Express.js simplifies file delivery using sendFile() and download() methods. Proper headers and error handling ensure file transmission without excessive memory consumption.

### Express
```javascript
const express = require('express');
const path = require('node:path');
const app = express();
app.get('/file', (req, res) => res.sendFile(path.join(__dirname, 'report.pdf')));
app.get('/download', (req, res) => res.download(path.join(__dirname, 'report.pdf')));
app.listen(3000);
```
Requires Express and an existing PDF. sendFile serves the file; download requests an attachment. Native Node.js can stream with createReadStream and pipeline. Handle open errors before headers and terminate failed streams. Validate dynamic paths and authorization.

---

<a id="question-77"></a>

## 77. How do you implement routing without a framework?

### Interview answer (exactly 50 words)

Node.js allows developers to implement routing manually using the built-in HTTP module by inspecting request methods and URL paths. Conditional statements or route maps determine which handler executes for each request. Developers can use the URL API to parse paths and query parameters while returning appropriate responses and status codes.

### Route map
```javascript
const http = require('node:http');
const routes = new Map([
    ['GET /users', (req, res) => res.end('Get all users')]
]);
http.createServer((req, res) => {
    const { pathname } = new URL(req.url, 'http://localhost');
    const handler = routes.get(req.method + ' ' + pathname);
    if (handler) return handler(req, res);
    res.statusCode = 404;
    res.end('Route not found');
}).listen(3000);
```
GET /users returns 200; unknown routes return 404. pathname excludes query strings. Dynamic parameters and 405 handling require additional logic.

---

<a id="question-78"></a>

## 78. How do you parse request body manually in Node.js?

### Interview answer (exactly 50 words)

Node.js represents incoming HTTP requests as readable streams. Developers parse request bodies by collecting chunks through the data event and processing content after the end event. JSON.parse() converts JSON payloads into JavaScript values. Proper error handling, content type validation, and request size limits prevent malformed input and excessive memory usage.

### JSON parser
```javascript
const http = require('node:http');
http.createServer((req, res) => {
    res.setHeader('Content-Type', 'application/json');
    if (req.method !== 'POST') {
        res.statusCode = 405;
        res.setHeader('Allow', 'POST');
        return res.end('{"error":"Method not allowed"}');
    }
    if (req.headers['content-type']?.split(';')[0].trim().toLowerCase() !== 'application/json') {
        res.statusCode = 415;
        return res.end('{"error":"Unsupported media type"}');
    }
    const chunks = [];
    let size = 0;
    let rejected = false;
    req.on('data', chunk => {
        if (rejected) return;
        size += chunk.length;
        if (size > 1024 * 1024) {
            rejected = true;
            chunks.length = 0;
            res.statusCode = 413;
            res.setHeader('Connection', 'close');
            return res.end('{"error":"Payload too large"}');
        }
        chunks.push(chunk);
    });
    req.on('end', () => {
        if (rejected) return;
        try {
            const data = JSON.parse(Buffer.concat(chunks).toString('utf8'));
            res.end(JSON.stringify({ message: 'Data received', data }));
        } catch {
            res.statusCode = 400;
            res.end('{"error":"Invalid JSON"}');
        }
    });
    req.on('error', () => res.destroy());
}).listen(3000);
```
POST valid JSON returns 200; malformed JSON returns 400. Express provides express.json({ limit: '1mb' }). Validate parsed data against a schema.

---

<a id="question-79"></a>

## 79. How do you handle query parameters and URL params?

### Interview answer (exactly 50 words)

Node.js handles query parameters using the URL API and its searchParams property, while route parameters require manual path extraction or routing logic. Express.js simplifies access through req.query and req.params. Query parameters support filtering, sorting, and pagination, whereas route parameters identify specific resources, such as users, products, or orders within applications.

### Example
```javascript
const url = new URL('/users/101?page=1&limit=10', 'http://localhost');
console.log(url.pathname.match(/^\/users\/(\d+)$/)?.[1]);
console.log(url.searchParams.get('page'));
console.log(url.searchParams.get('limit'));
```
Output: 101, 1, 10 (strings).
```javascript
app.get('/users/:id', (req, res) => {
    res.json({ id: req.params.id, page: req.query.page, limit: req.query.limit });
});
```
Validate parameter types before database queries.

---

<a id="question-80"></a>

## 80. How do you implement CORS in Node.js?

### Interview answer (exactly 50 words)

Cross-Origin Resource Sharing allows servers to specify which origins can access their resources through browsers. Node.js implements CORS by setting appropriate HTTP response headers and handling preflight OPTIONS requests. Express.js simplifies configuration using cors middleware, allowing developers to control permitted origins, methods, headers, and credentials for secure cross-origin browser communication.

### Express
Install cors with npm install cors.
```javascript
const cors = require('cors');
app.use(cors({
    origin: 'http://localhost:5173',
    methods: ['GET', 'POST', 'PUT', 'DELETE'],
    allowedHeaders: ['Content-Type', 'Authorization'],
    credentials: true
}));
```
Native Node.js sets Access-Control-Allow-Origin, Access-Control-Allow-Methods, Access-Control-Allow-Headers and Vary: Origin, and handles OPTIONS preflight. Credentialed requests cannot use wildcard allowed origins. CORS is not authentication or authorization.

---

<a id="question-81"></a>

## 81. How do you handle request timeouts?

### Interview answer (exactly 50 words)

Node.js handles request timeouts by configuring HTTP server timeout properties and using AbortController for cancellable asynchronous operations. Developers can limit request duration, header reception, and socket inactivity. Proper timeout management prevents resource exhaustion, improves application reliability, and ensures slow clients or external services do not indefinitely occupy valuable server resources.

### Server
```javascript
server.requestTimeout = 30000;
server.headersTimeout = 10000;
server.keepAliveTimeout = 5000;
server.setTimeout(30000, socket => socket.destroy());
```
### External request
```javascript
async function fetchData() {
    const response = await fetch('https://api.example.com/users', {
        signal: AbortSignal.timeout(5000)
    });
    if (!response.ok) throw new Error('HTTP ' + response.status);
    return response.json();
}
fetchData().catch(console.error);
```
URL is illustrative. requestTimeout limits request reception, not business logic execution. Configure separate database and upstream timeouts.

---

<a id="question-82"></a>

## 82. How do you implement rate limiting?

### Interview answer (exactly 50 words)

Rate limiting restricts the number of requests a client can make within a specified time window. Node.js applications implement rate limiting using middleware, in-memory counters, or distributed storage like Redis. Common algorithms include fixed window, sliding window, and token bucket. Exceeding limits returns HTTP status code 429 Too Many Requests.

### Express
Install express-rate-limit.
```javascript
const express = require('express');
const { rateLimit } = require('express-rate-limit');
const app = express();
app.use('/api', rateLimit({
    windowMs: 60000,
    limit: 100,
    standardHeaders: 'draft-8',
    legacyHeaders: false,
    message: { error: 'Too many requests' }
}));
app.get('/api/users', (req, res) => res.json({ message: 'Success' }));
app.listen(3000);
```
Exceeding the limit returns 429. Fixed window counts within intervals; sliding window uses moving intervals; token bucket replenishes tokens; leaky bucket controls processing rate. Use Redis atomic operations for distributed limits and configure trusted proxies correctly.

---

<a id="question-83"></a>

## 83. What are the common status codes and their use?

### Interview answer (exactly 50 words)

HTTP status codes communicate the outcome of client requests. They are grouped into informational, successful, redirection, client error, and server error categories. Common codes include 200 for success, 201 for creation, 400 for invalid requests, 401 for authentication failures, 404 for missing resources, and 500 for unexpected internal server errors.

| Code | Meaning |
|---|---|
| 200 | OK |
| 201 | Created |
| 202 | Accepted |
| 204 | No Content |
| 301 | Permanent redirect |
| 304 | Not Modified |
| 400 | Bad Request |
| 401 | Authentication required |
| 403 | Forbidden |
| 404 | Not Found |
| 405 | Method Not Allowed |
| 408 | Request Timeout |
| 409 | Conflict |
| 413 | Content Too Large |
| 415 | Unsupported Media Type |
| 422 | Unprocessable Content |
| 429 | Too Many Requests |
| 500 | Internal Server Error |
| 502 | Bad Gateway |
| 503 | Service Unavailable |
| 504 | Gateway Timeout |

```javascript
app.get('/admin', (req, res) => {
    if (!req.user) return res.status(401).json({ message: 'Authentication required' });
    if (req.user.role !== 'ADMIN') return res.status(403).json({ message: 'Access denied' });
    res.status(200).json({ message: 'Welcome Admin' });
});
```
Assumes authentication middleware. 401 indicates missing or invalid credentials; 403 indicates refused access.

---

<a id="question-84"></a>

## 84. How do you handle cookies in Node.js?

### Interview answer (exactly 50 words)

Cookies are small pieces of data stored by browsers and transmitted with applicable HTTP requests. Node.js manages cookies through Cookie and Set-Cookie headers. Express.js simplifies cookie handling using cookie-parser middleware and res.cookie(). Security attributes such as HttpOnly, Secure, and SameSite help protect authentication cookies against unauthorized access and cross-site attacks.

### Express
Install cookie-parser.
```javascript
const cookieParser = require('cookie-parser');
app.use(cookieParser());
const options = { httpOnly: true, secure: true, sameSite: 'lax', path: '/' };
app.get('/set-cookie', (req, res) => {
    res.cookie('theme', 'dark', { ...options, maxAge: 3600000 });
    res.json({ message: 'Cookie set' });
});
app.get('/get-cookie', (req, res) => res.json({ theme: req.cookies.theme }));
app.post('/clear-cookie', (req, res) => {
    res.clearCookie('theme', options);
    res.json({ message: 'Cookie removed' });
});
```
Native Node.js uses Set-Cookie response headers and req.headers.cookie. HttpOnly prevents script access, Secure restricts transmission, SameSite controls cross-site sending. Use HTTPS and appropriate CSRF protection.

---

<a id="question-85"></a>

## 85. What is the difference between HTTP and WebSocket connections?

### Interview answer (exactly 50 words)

HTTP follows a request-response communication model where clients initiate requests and servers return responses. WebSocket establishes a persistent, full-duplex connection, enabling both clients and servers to exchange messages. HTTP suits REST APIs and resource retrieval, while WebSocket is ideal for real-time applications such as chat, notifications, gaming, and live dashboards.

### WebSocket server
Install ws.
```javascript
const { WebSocketServer, WebSocket } = require('ws');
const wss = new WebSocketServer({ port: 8080, maxPayload: 1024 * 1024 });
wss.on('connection', socket => {
    socket.on('error', console.error);
    socket.send('Connected successfully');
    socket.on('message', message => {
        for (const client of wss.clients) {
            if (client.readyState === WebSocket.OPEN) client.send(message.toString());
        }
    });
});
```
### Browser
```javascript
const socket = new WebSocket('ws://localhost:8080');
socket.onopen = () => socket.send('Hello everyone');
socket.onmessage = event => console.log(event.data);
```
Output: Connected successfully, Hello everyone.

HTTP keep-alive reuses connections but preserves request-response semantics. WebSocket permits independent messages in both directions. Production requires authentication, origin validation, heartbeat, backpressure and wss.

---

<a id="question-86"></a>

## 86. How does Express.js integrate with Node.js?

### Interview answer (exactly 50 words)

Express.js is a lightweight web framework built on top of Node.js HTTP functionality. It simplifies server development by providing routing, middleware, request parsing, and response handling capabilities. Express uses Node.js asynchronous architecture and event loop, allowing developers to build scalable REST APIs and web applications with less boilerplate code efficiently.

### Example

```javascript
const express = require('express');
const app = express();
app.use(express.json());
app.get('/users', (req, res) => res.json({ message: 'Get all users' }));
app.listen(3000);
```

**Interview tip:** Express uses Node.js HTTP functionality; it does not replace the runtime.

---

<a id="question-87"></a>

## 87. How do you create middleware in Express?

### Interview answer (exactly 50 words)

Middleware in Express.js is a function that receives request, response, and next arguments. It executes during the request-response lifecycle and performs operations such as authentication, logging, validation, or request modification. Middleware can terminate the response or invoke next() to pass control to the subsequent middleware or route handler for processing.

### Example

```javascript
app.use((req, res, next) => {
    console.log(req.method, req.path);
    next();
});
```

**Interview tip:** GET /users logs GET /users. Middleware must forward control or complete the response.

---

<a id="question-88"></a>

## 88. Difference between application-level and router-level middleware.

### Interview answer (exactly 50 words)

Application-level middleware is registered on an Express application using app.use() or application routing methods. Router-level middleware is registered on an Express Router instance and applies within its routing scope. Both follow the same middleware execution mechanism, but router-level middleware improves modularity by isolating functionality for specific groups of related routes.

### Example

```javascript
app.use((req, res, next) => { console.log('Application'); next(); });
const router = express.Router();
router.use((req, res, next) => { console.log('Router'); next(); });
router.get('/', (req, res) => res.send('All users'));
app.use('/users', router);
```

**Interview tip:** Application middleware can also be mounted on specific paths. Router middleware is scoped to the router.

---

<a id="question-89"></a>

## 89. How do you handle errors in Express?

### Interview answer (exactly 50 words)

Express.js handles errors using centralized error-handling middleware that accepts four arguments: err, req, res, and next. Synchronous errors are automatically caught, while asynchronous errors require proper propagation depending on the Express version. Centralized handling improves consistency, simplifies debugging, prevents duplicate responses, and returns appropriate HTTP status codes to clients securely.

### Example

```javascript
app.get('/users', async (req, res) => { throw new Error('Database failure'); });
app.use((err, req, res, next) => {
    if (res.headersSent) return next(err);
    console.error(err);
    res.status(500).json({ message: 'Internal server error' });
});
```

**Interview tip:** Express 5 automatically forwards rejected route promises; Express 4 requires next(err) or a wrapper. Detached callbacks require explicit handling in both.

---

<a id="question-90"></a>

## 90. How do you implement authentication in Express?

### Interview answer (exactly 50 words)

Authentication in Express.js verifies user identity using credentials, sessions, or tokens. After successful login, applications can generate JWT access tokens and validate them through authentication middleware. Protected routes verify token authenticity, expiration, and relevant claims before granting access. Secure password hashing and proper token management strengthen overall application authentication security.

### Example

```javascript
const jwt = require('jsonwebtoken');
const secret = process.env.JWT_SECRET;
if (!secret) throw new Error('JWT_SECRET is required');
function authenticate(req, res, next) {
    const match = req.headers.authorization?.match(/^Bearer (\S+)$/i);
    if (!match) return res.status(401).json({ message: 'Token required' });
    try {
        const payload = jwt.verify(match[1], secret, { algorithms: ['HS256'], issuer: 'my-api', audience: 'my-app' });
        if (typeof payload.sub !== 'string') throw new Error('Invalid subject');
        req.user = payload;
    } catch { return res.status(401).json({ message: 'Invalid token' }); }
    next();
}
app.get('/profile', authenticate, (req, res) => res.json({ userId: req.user.sub }));
```

**Interview tip:** Install jsonwebtoken. Issue matching tokens after verifying credentials, with expiration, issuer, audience and subject. jwt.decode() does not verify signatures. Use a high-entropy secret.

---

<a id="question-91"></a>

## 91. How do you implement route parameters?

### Interview answer (exactly 50 words)

Express.js implements route parameters by defining dynamic URL segments using a colon followed by a parameter name. These values are accessible through req.params inside route handlers. Route parameters identify specific resources and support dynamic endpoints. Developers should validate parameter values before performing database operations to prevent invalid queries and errors.

### Example

```javascript
app.get('/users/:id', (req, res) => res.json({ userId: req.params.id }));
```

**Interview tip:** GET /users/101 returns {"userId":"101"}. Parameters are strings; app.param() supports reusable processing.

---

<a id="question-92"></a>

## 92. How do you implement query parameters in Express?

### Interview answer (exactly 50 words)

Express.js provides the req.query object to access query parameters supplied after the question mark in URLs. These parameters commonly support filtering, searching, sorting, and pagination. Developers should validate query values, apply appropriate defaults, and convert data types when necessary because query parameters originate from untrusted client input and may vary.

### Example

```javascript
app.get('/users', (req, res) => {
    const { page = '1', limit = '10' } = req.query;
    if (typeof page !== 'string' || typeof limit !== 'string' || !/^\d+$/.test(page) || !/^\d+$/.test(limit)) return res.sendStatus(400);
    const p = Number(page), l = Number(limit);
    if (!Number.isSafeInteger(p) || p < 1 || l < 1 || l > 100) return res.sendStatus(400);
    res.json({ page: p, limit: l });
});
```

**Interview tip:** GET /users?page=2&limit=20 returns numeric page 2 and limit 20. Query values can be arrays or other structures.

---

<a id="question-93"></a>

## 93. How do you use Express Router for modular routes?

### Interview answer (exactly 50 words)

Express Router creates modular, mountable routing instances that organize related endpoints independently from the main application. Developers define routes and middleware within separate router files and mount them using app.use(). This approach improves code organization, maintainability, reusability, and scalability by separating application features into manageable modules with their own routing.

### Example

```javascript
const router = express.Router();
router.get('/', (req, res) => res.send('All users'));
router.get('/:id', (req, res) => res.json({ id: req.params.id }));
app.use('/api/users', router);
```

**Interview tip:** Export routers from separate files and mount them in app.js. Use mergeParams: true when parent route parameters are needed.

---

<a id="question-94"></a>

## 94. Difference between next() and res.send().

### Interview answer (exactly 50 words)

The next() function passes control to subsequent middleware or route handlers without completing the HTTP response. The res.send() method sends a response body and ends the request-response cycle. Middleware uses next() for continued processing, while handlers use res.send() to return results. Calling both incorrectly can cause duplicate response errors unexpectedly.

### Example

```javascript
app.use((req, res, next) => { console.log('Middleware'); next(); });
app.get('/users', (req, res) => res.send('All users'));
```

**Interview tip:** Do not call next() after sending a response unless intentionally continuing processing without another response. return res.send() exits the current function.

---

<a id="question-95"></a>

## 95. How do you serve static files in Express?

### Interview answer (exactly 50 words)

Express.js serves static files using the built-in express.static() middleware. Developers specify a directory containing images, stylesheets, JavaScript files, or documents, and Express automatically maps incoming requests to corresponding files. Static middleware supports caching, content types, and conditional requests, making file delivery efficient without requiring individual route handlers for every file.

### Example

```javascript
const path = require('node:path');
app.use('/static', express.static(path.join(__dirname, 'public'), { maxAge: '1d', dotfiles: 'deny' }));
```

**Interview tip:** GET /static/logo.png serves public/logo.png if present. Never expose private files or the entire project directory.

---

<a id="question-96"></a>

## 96. How do you implement file upload in Express?

### Interview answer (exactly 50 words)

Express.js handles file uploads using middleware such as Multer, which processes multipart form data. Developers configure storage destinations, file naming, size limits, and filtering rules. Uploaded files become accessible through req.file or req.files. Proper validation, secure storage, and error handling prevent unauthorized uploads, excessive resource consumption, and malicious file processing.

### Example

```javascript
const multer = require('multer');
const path = require('node:path');
const { randomUUID } = require('node:crypto');
const storage = multer.diskStorage({ destination: path.join(__dirname, 'uploads'), filename: (req, file, cb) => cb(null, randomUUID()) });
const upload = multer({ storage, limits: { fileSize: 5 * 1024 * 1024, files: 1 } });
app.post('/upload', upload.single('file'), (req, res) => {
    if (!req.file) return res.status(400).json({ message: 'File required' });
    res.status(201).json({ filename: req.file.filename });
});
```

**Interview tip:** Install multer. Send multipart/form-data with field file. This is a storage demonstration; production requires authentication, actual content validation, cleanup and Multer error handling.

---

<a id="question-97"></a>

## 97. How do you implement request validation?

### Interview answer (exactly 50 words)

Request validation ensures incoming client data matches expected formats, types, and business constraints before processing. Express.js applications commonly use validation libraries such as Zod, Joi, or express-validator. Validation middleware checks request bodies, query parameters, and route parameters, returning appropriate client errors when invalid input is detected before executing business logic.

### Example

```javascript
const { z } = require('zod');
const schema = z.object({ name: z.string().trim().min(2).max(100), email: z.string().email(), age: z.number().int().min(18) }).strict();
app.use(express.json());
app.post('/users', (req, res) => {
    const result = schema.safeParse(req.body);
    if (!result.success) return res.status(400).json({ errors: result.error.issues });
    res.json(result.data);
});
```

**Interview tip:** Install zod. Use parsed data, not raw input. Database uniqueness requires a database constraint.

---

<a id="question-98"></a>

## 98. How do you implement logging middleware?

### Interview answer (exactly 50 words)

Logging middleware records information about incoming requests and outgoing responses, including HTTP methods, URLs, status codes, and execution duration. Express.js supports custom logging middleware and libraries such as Morgan or Pino. Structured logging improves debugging, monitoring, performance analysis, and incident investigation while avoiding exposure of sensitive information in application logs.

### Example

```javascript
app.use((req, res, next) => {
    const start = process.hrtime.bigint();
    res.on('finish', () => console.log(JSON.stringify({ method: req.method, path: req.path, status: res.statusCode, durationMs: Number(process.hrtime.bigint() - start) / 1e6 })));
    next();
});
```

**Interview tip:** Use Pino or Morgan for production logging. Redact secrets and sensitive URL data. Monitor close events for aborted responses.

---

<a id="question-99"></a>

## 99. How do you implement security headers?

### Interview answer (exactly 50 words)

Express.js implements security headers using Helmet middleware or manually configured HTTP response headers. These headers help mitigate attacks such as cross-site scripting, clickjacking, and MIME sniffing. Common protections include Content Security Policy, Strict Transport Security, and X-Content-Type-Options. Proper configuration strengthens browser security and reduces exposure to common web application vulnerabilities.

### Example

```javascript
const helmet = require('helmet');
app.use(helmet());
```

**Interview tip:** Install helmet. CSP restricts content sources, HSTS enforces HTTPS in supporting browsers, X-Frame-Options limits framing and X-Content-Type-Options prevents MIME sniffing. Configure for deployment needs.

---

<a id="question-100"></a>

## 100. How do you handle 404 and 500 errors in Express?

### Interview answer (exactly 50 words)

Express.js handles 404 errors by registering fallback middleware after all application routes. Internal server errors are handled using centralized error middleware with four parameters. Developers return appropriate status codes and consistent response structures while logging unexpected failures internally. Correct middleware ordering ensures unmatched routes and runtime errors are handled properly.

### Example

```javascript
app.get('/users', (req, res) => res.json({ message: 'All users' }));
app.get('/error', () => { throw new Error('Unexpected failure'); });
app.use((req, res) => res.status(404).json({ message: 'Route not found' }));
app.use((err, req, res, next) => {
    if (res.headersSent) return next(err);
    console.error(err);
    res.status(500).json({ message: 'Internal server error' });
});
```

**Interview tip:** GET /users returns 200, /missing returns 404, /error returns 500. Preserve recognized client error statuses in production. Unmatched routes do not automatically trigger error middleware.

---

<a id="question-101"></a>

## 101. What are Node.js streams?

### Interview answer (exactly 50 words)

Streams in Node.js are abstractions for processing data incrementally rather than loading everything into memory. They handle continuous data flow efficiently through readable, writable, duplex, and transform interfaces. Streams are commonly used for file operations, network communication, compression, and large datasets, improving memory efficiency, scalability, and application performance under load.

### Example

```javascript
const fs = require('node:fs');
const stream = fs.createReadStream('data.txt', { encoding: 'utf8' });
stream.on('data', console.log);
stream.on('end', () => console.log('Reading completed'));
stream.on('error', console.error);
```

**Interview tip:** Readable produces data, Writable consumes data, Duplex supports both, Transform modifies data. HTTP requests are readable and responses writable.

---

<a id="question-102"></a>

## 102. Difference between Readable and Writable streams.

### Interview answer (exactly 50 words)

Readable streams provide data from sources such as files, sockets, or HTTP requests, while writable streams consume data and send it to destinations. Readable streams expose methods like read() and pipe(), whereas writable streams provide write() and end(). Both support event-driven processing and backpressure mechanisms for efficient asynchronous data transfer.

### Example

```javascript
const fs = require('node:fs');
const readable = fs.createReadStream('input.txt');
readable.on('data', chunk => console.log(chunk.toString()));
readable.on('error', console.error);
const writable = fs.createWriteStream('output.txt');
writable.on('error', console.error);
writable.on('finish', () => console.log('Writing completed'));
writable.write('Hello ');
writable.end('Node.js');
```

**Interview tip:** Readable completion is end; writable completion is finish. Output file contains Hello Node.js.

---

<a id="question-103"></a>

## 103. How do you implement pipe and chain streams?

### Interview answer (exactly 50 words)

Node.js connects readable streams to writable streams using pipe(), which automatically transfers data and manages backpressure. Multiple streams can be chained by connecting readable, transform, and writable streams sequentially. The pipeline() utility provides improved error propagation, cleanup, and completion handling, making it preferable for reliable stream processing in production applications.

### Example

```javascript
const fs = require('node:fs');
const zlib = require('node:zlib');
const { pipeline } = require('node:stream/promises');
pipeline(fs.createReadStream('input.txt'), zlib.createGzip(), fs.createWriteStream('input.txt.gz')).then(() => console.log('Compression completed')).catch(console.error);
```

**Interview tip:** pipe() handles backpressure but does not coordinate all errors. Prefer pipeline() for cleanup and completion.

---

<a id="question-104"></a>

## 104. What is a Transform stream?

### Interview answer (exactly 50 words)

A Transform stream is a Duplex stream that modifies data while passing it from input to output. It implements transformation logic through the _transform() method or transform option. Common use cases include compression, encryption, data formatting, and parsing. Transform streams process data incrementally while maintaining automatic backpressure between connected streams.

### Example

```javascript
const { Transform, Readable } = require('node:stream');
const { pipeline } = require('node:stream/promises');
const upper = new Transform({ decodeStrings: false, transform(chunk, enc, cb) { cb(null, chunk.toString().toUpperCase()); } });
pipeline(Readable.from(['hello ', 'node.js']), upper, process.stdout, { end: false }).catch(console.error);
```

**Interview tip:** Output: HELLO NODE.JS. Every Transform is Duplex. Use a decoder for arbitrary UTF-8 byte boundaries.

---

<a id="question-105"></a>

## 105. How do you handle backpressure in streams?

### Interview answer (exactly 50 words)

Backpressure occurs when a readable stream produces data faster than a writable stream can consume it. Node.js manages this through internal buffering, highWaterMark thresholds, and drain events. Developers can pause writing when write() returns false and resume after drain, or use pipeline() to coordinate data flow and prevent excessive buffering.

### Example

```javascript
const fs = require('node:fs');
const { pipeline } = require('node:stream/promises');
pipeline(fs.createReadStream('large.txt'), fs.createWriteStream('output.txt')).catch(console.error);
```

**Interview tip:** Manual handling: pause readable when write() returns false, resume on drain. highWaterMark is a threshold, not a hard memory limit.

---

<a id="question-106"></a>

## 106. Difference between buffer and stream.

### Interview answer (exactly 50 words)

A Buffer represents a fixed-length sequence of bytes stored in memory, whereas a stream processes data incrementally over time. Buffers are suitable for small binary payloads requiring immediate access, while streams handle large files and continuous data. Streams reduce peak memory consumption and support backpressure, improving scalability during concurrent operations.

### Example

```javascript
const fs = require('node:fs');
const data = fs.readFileSync('input.txt');
console.log(data.toString());
const stream = fs.createReadStream('input.txt');
stream.on('data', chunk => console.log(chunk.toString()));
stream.on('error', console.error);
```

**Interview tip:** Streams often use Buffers as chunks. Avoid synchronous file reads on request paths.

---

<a id="question-107"></a>

## 107. How do you read a stream line by line?

### Interview answer (exactly 50 words)

Node.js provides the readline module to process readable streams line by line without loading entire files into memory. Developers create an interface using createInterface() and consume lines through events or asynchronous iteration. This approach handles large text files, logs, and sequential records while maintaining manageable memory consumption during file processing.

### Example

```javascript
const fs = require('node:fs');
const readline = require('node:readline');
async function main() {
    const input = fs.createReadStream('users.txt');
    const lines = readline.createInterface({ input, crlfDelay: Infinity });
    try { for await (const line of lines) console.log(line); }
    finally { lines.close(); input.destroy(); }
}
main().catch(console.error);
```

**Interview tip:** Use a proper CSV parser for quoted multiline CSV records. Memory depends on line length.

---

<a id="question-108"></a>

## 108. How do you compress and decompress streams using zlib?

### Interview answer (exactly 50 words)

Node.js provides the built-in zlib module for streaming compression and decompression using algorithms such as Gzip, Deflate, and Brotli. Developers connect readable streams to compression or decompression transforms and writable destinations using pipeline(). This approach processes data incrementally, reduces storage or network requirements, and avoids buffering entire files in memory.

### Example

```javascript
const fs = require('node:fs');
const zlib = require('node:zlib');
const { pipeline } = require('node:stream/promises');
async function main() {
    await pipeline(fs.createReadStream('data.txt'), zlib.createGzip(), fs.createWriteStream('data.txt.gz'));
    await pipeline(fs.createReadStream('data.txt.gz'), zlib.createGunzip(), fs.createWriteStream('restored.txt'));
}
main().catch(console.error);
```

**Interview tip:** Asynchronous zlib uses the libuv thread pool. Limit decompressed output for untrusted inputs.

---

<a id="question-109"></a>

## 109. How do you implement streaming file uploads?

### Interview answer (exactly 50 words)

Streaming file uploads process incoming file data incrementally instead of buffering uploads in memory. Node.js uses readable HTTP request streams, writable storage streams, and pipeline() for efficient transfer. Multipart uploads can use Busboy or Multer, while size limits, content validation, error handling, and cleanup ensure reliable and secure upload processing.

### Example

```javascript
const fs = require('node:fs');
const fsp = require('node:fs/promises');
const { randomUUID } = require('node:crypto');
const { Transform } = require('node:stream');
const { pipeline } = require('node:stream/promises');
fs.mkdirSync('uploads', { recursive: true });
app.post('/upload', async (req, res) => {
    const file = 'uploads/' + randomUUID();
    let size = 0;
    const limit = new Transform({ transform(chunk, enc, cb) {
        size += chunk.length;
        if (size > 10 * 1024 * 1024) return cb(new Error('File too large'));
        cb(null, chunk);
    } });
    try {
        await pipeline(req, limit, fs.createWriteStream(file, { flags: 'wx' }));
        res.status(201).send('Upload completed');
    } catch (err) {
        await fsp.rm(file, { force: true }).catch(console.error);
        if (!res.destroyed && !res.headersSent) res.sendStatus(size > 10 * 1024 * 1024 ? 413 : 500);
    }
});
```

**Interview tip:** Raw bytes only; register before body parsers that consume the stream. Pipeline may close the connection on failure before 413 can be delivered. Add authentication and content validation.

---

<a id="question-110"></a>

## 110. How do you stream data from a database to HTTP response?

### Interview answer (exactly 50 words)

Database streaming retrieves records incrementally using cursors or query streams and transfers them directly to HTTP responses. Node.js can transform records into formats such as NDJSON or CSV before sending them through pipeline(). This approach reduces memory consumption, supports backpressure, and handles large exports without loading entire query results simultaneously.

### Example

```javascript
const { Transform } = require('node:stream');
const { pipeline } = require('node:stream/promises');
app.get('/users/export', async (req, res, next) => {
    const cursor = User.find({}).select('_id name email').lean().cursor({ batchSize: 500 });
    const ndjson = new Transform({ writableObjectMode: true, transform(user, enc, cb) {
        try { cb(null, JSON.stringify(user) + '\n'); } catch (err) { cb(err); }
    } });
    res.setHeader('Content-Type', 'application/x-ndjson');
    try { await pipeline(cursor, ndjson, res); }
    catch (err) { if (!res.destroyed && !res.headersSent) return next(err); console.error(err); }
});
```

**Interview tip:** Requires existing Mongoose model and Express app. Apply authorization and tenant filters before exporting.

---

<a id="question-111"></a>

## 111. What are the advantages of using streams over buffers?

### Interview answer (exactly 50 words)

Streams offer advantages over buffering entire datasets by processing data incrementally, reducing peak memory consumption, and enabling earlier output delivery. They support backpressure, composability, and asynchronous processing, making them suitable for large files, network communication, and database exports. These characteristics improve resource utilization and scalability when handling multiple concurrent requests.

### Example

```javascript
const fs = require('node:fs');
const { pipeline } = require('node:stream/promises');
pipeline(fs.createReadStream('large.txt'), fs.createWriteStream('copy.txt')).catch(console.error);
```

**Interview tip:** Streams reduce peak memory and enable earlier output; not necessarily faster for small files.

---

<a id="question-112"></a>

## 112. How do you implement real-time streaming APIs?

### Interview answer (exactly 50 words)

Real-time streaming APIs continuously deliver updates without requiring repeated client polling. Node.js implements them using Server-Sent Events, WebSockets, or streaming HTTP responses. Server-Sent Events support unidirectional updates, while WebSockets enable bidirectional communication. Proper connection management, heartbeats, backpressure handling, and cleanup help maintain reliable streaming connections for scalable real-time application architectures.

### Example

```javascript
app.get('/events', (req, res) => {
    res.setHeader('Content-Type', 'text/event-stream');
    res.setHeader('Cache-Control', 'no-cache, no-transform');
    res.setHeader('X-Accel-Buffering', 'no');
    res.flushHeaders();
    const timer = setInterval(() => {
        if (res.destroyed || res.writableEnded) return clearInterval(timer);
        if (!res.writableNeedDrain) res.write('data: ' + JSON.stringify({ time: new Date().toISOString() }) + '\n\n');
    }, 1000);
    res.on('close', () => clearInterval(timer));
    res.on('error', () => { clearInterval(timer); res.destroy(); });
});
```

**Interview tip:** Browser: new EventSource('/events'). Disable proxy buffering. This example skips updates under backpressure.

---

<a id="question-113"></a>

## 113. How do you handle errors in streams?

### Interview answer (exactly 50 words)

Node.js streams emit error events when operations fail, such as missing files, network interruptions, or invalid transformations. Developers handle these events using error listeners or the pipeline() utility, which propagates failures and destroys connected streams. Cleanup, rejection handling, and resource management prevent unhandled exceptions, memory leaks, and incomplete stream operations.

### Example

```javascript
const fs = require('node:fs');
const { pipeline } = require('node:stream/promises');
async function copy() {
    try { await pipeline(fs.createReadStream('input.txt'), fs.createWriteStream('output.txt')); }
    catch (err) { console.error('Stream failed:', err.message); }
}
copy();
```

**Interview tip:** Failed pipelines can leave partial files. Clean up or use temporary files. Creation-time try/catch alone cannot catch asynchronous errors.

---

<a id="question-114"></a>

## 114. How do you pause and resume a stream?

### Interview answer (exactly 50 words)

Readable streams in Node.js can switch between flowing and paused modes using pause() and resume(). The pause() method temporarily stops data event emission, while resume() restarts consumption. These methods help coordinate processing speeds and manage backpressure manually. Writable streams instead signal available capacity through write() return values and drain events.

### Example

```javascript
const fs = require('node:fs');
const stream = fs.createReadStream('input.txt', { highWaterMark: 4 });
stream.on('data', chunk => { console.log(chunk.toString()); stream.pause(); setTimeout(() => stream.resume(), 1000); });
stream.on('end', () => console.log('Reading completed'));
stream.on('error', console.error);
```

**Interview tip:** Pause stops flowing data events, not necessarily underlying source activity.

---

<a id="question-115"></a>

## 115. How do you convert a stream to a Promise?

### Interview answer (exactly 50 words)

Node.js converts stream completion into Promises using utilities from the stream/promises module, including pipeline() and finished(). The pipeline() function resolves after successful data transfer and rejects on stream failures. Developers can also use asynchronous iteration to consume readable streams, simplifying asynchronous control flow, error handling, and integration with async/await syntax.

### Example

```javascript
const fs = require('node:fs');
const { finished } = require('node:stream/promises');
async function main() {
    const stream = fs.createWriteStream('output.txt');
    const completion = finished(stream, { cleanup: true });
    stream.end('Hello Node.js');
    await completion;
    console.log('Writing completed');
}
main().catch(console.error);
```

**Interview tip:** pipeline transfers data; finished observes completion. stream/consumers text and buffer collect entire contents.

---

<a id="question-116"></a>

## 116. How do you prevent SQL injection in Node.js apps?

### Interview answer (exactly 50 words)

SQL injection occurs when untrusted user input changes the intended structure of database queries. Node.js applications prevent SQL injection using parameterized queries, prepared statements, and secure ORM methods. Input validation, restricted database permissions, and avoiding dynamic query concatenation provide additional protection against unauthorized database access, modification, and sensitive data exposure.

### Example

```javascript
const [users] = await pool.execute('SELECT id, email FROM users WHERE email = ?', [email]);
```

**Interview tip:** MySQL placeholders separate SQL from data. PostgreSQL uses $1. Allowlist dynamic identifiers and sorting directions.

---

<a id="question-117"></a>

## 117. How do you prevent XSS attacks in Node.js?

### Interview answer (exactly 50 words)

Cross-site scripting occurs when malicious scripts execute within a user's browser through unsafe application content. Node.js applications prevent XSS using context-aware output encoding, HTML sanitization, secure template rendering, and Content Security Policy. Input validation and secure cookie attributes provide protection, reducing risks associated with script execution and unauthorized data access.

### Example

```javascript
const sanitizeHtml = require('sanitize-html');
const clean = sanitizeHtml(userInput, { allowedTags: ['p', 'b', 'strong', 'i'], allowedAttributes: {} });
```

**Interview tip:** Use context-aware output encoding and safe DOM sinks such as textContent. CSP is defense in depth; HttpOnly does not prevent XSS.

---

<a id="question-118"></a>

## 118. How do you secure Express apps using helmet?

### Interview answer (exactly 50 words)

Helmet is Express.js middleware that configures HTTP response headers to improve application security. It provides protections through Content Security Policy, Strict Transport Security, frame restrictions, and MIME sniffing prevention. Developers can customize headers according to application requirements. Helmet reduces browser-related security risks but complements rather than replaces other security mechanisms.

### Example

```javascript
const helmet = require('helmet');
app.use(helmet());
```

**Interview tip:** Install helmet. Configure CSP, HSTS and framing restrictions for deployment needs. Helmet does not replace authentication or validation.

---

<a id="question-119"></a>

## 119. How do you hash passwords in Node.js?

### Interview answer (exactly 50 words)

Password hashing converts plaintext passwords into irreversible representations using algorithms designed for password storage. Node.js applications use Argon2id, bcrypt, or scrypt with unique salts and configurable computational costs. During authentication, submitted passwords are verified against stored hashes. Secure hashing protects credentials even when attackers obtain access to compromised password databases.

### Example

```javascript
const argon2 = require('argon2');
async function hashPassword(password) {
    return argon2.hash(password, { type: argon2.argon2id, memoryCost: 19456, timeCost: 2, parallelism: 1 });
}
async function verifyPassword(password, hash) {
    return argon2.verify(hash, password);
}
```

**Interview tip:** Install argon2. Benchmark cost settings. Avoid MD5 and plain SHA-256. Bcrypt has a 72-byte input limit.

---

<a id="question-120"></a>

## 120. Difference between JWT and session-based authentication.

### Interview answer (exactly 50 words)

JWT authentication uses signed tokens containing claims that servers can verify without maintaining session records. Session-based authentication stores authentication state on the server and identifies clients through session identifiers. JWT simplifies distributed verification, while sessions provide straightforward revocation. Both require secure transmission, expiration management, and appropriate protection against credential theft.

### Example

```javascript
const jwt = require('jsonwebtoken');
const secret = process.env.JWT_SECRET;
if (!secret) throw new Error('JWT_SECRET is required');
const token = jwt.sign({ sub: '101' }, secret, { algorithm: 'HS256', expiresIn: '15m' });
console.log(jwt.verify(token, secret, { algorithms: ['HS256'] }).sub);
```

**Interview tip:** Output: 101. Use a high-entropy secret and validate issuer and audience in production. Sessions support server-side revocation; JWT revocation needs additional design. JWTs can use cookies.

---

<a id="question-121"></a>

## 121. How do you implement HTTPS in Node.js?

### Interview answer (exactly 50 words)

Node.js implements HTTPS using its built-in https module, which establishes encrypted communication through TLS certificates and private keys. Developers configure secure servers to protect data confidentiality, integrity, and server identity. Production applications terminate TLS at reverse proxies or load balancers, simplifying certificate management and enabling secure communication across distributed infrastructure.

### Example

```javascript
const https = require('node:https');
const fs = require('node:fs');
https.createServer({ key: fs.readFileSync('private-key.pem'), cert: fs.readFileSync('certificate.pem'), minVersion: 'TLSv1.2' }, (req, res) => res.end('Secure HTTPS server')).listen(3443);
```

**Interview tip:** Requires a valid certificate and matching key. Reverse proxies can terminate TLS; configure proxy trust and protect upstream traffic.

---

<a id="question-122"></a>

## 122. How do you manage secrets in Node.js applications?

### Interview answer (exactly 50 words)

Secrets management protects configuration such as database credentials, API keys, and signing keys from unauthorized exposure. Node.js applications access secrets through environment variables or dedicated secret management services. Developers should avoid hardcoding credentials, restrict access, rotate secrets regularly, validate required configuration, and prevent sensitive values from appearing in application logs.

### Example

```javascript
for (const key of ['DATABASE_URL', 'JWT_SECRET', 'STRIPE_SECRET_KEY']) {
    if (!process.env[key]) throw new Error('Missing configuration: ' + key);
}
```

**Interview tip:** Use environment variables or a secret manager. Exclude .env files from Git. Rotate exposed credentials; gitignore does not remove existing history.

---

<a id="question-123"></a>

## 123. How do you prevent brute-force attacks?

### Interview answer (exactly 50 words)

Brute-force attacks repeatedly attempt authentication using guessed credentials. Node.js applications mitigate these attacks through rate limiting, progressive delays, temporary account restrictions, and multifactor authentication. Monitoring failed login attempts and using generic authentication errors provide protection. Distributed rate limiters backed by Redis maintain consistent restrictions across multiple application instances and servers.

### Example

```javascript
const { rateLimit } = require('express-rate-limit');
const loginLimiter = rateLimit({ windowMs: 15 * 60 * 1000, limit: 5, standardHeaders: 'draft-8', legacyHeaders: false, skipSuccessfulRequests: true, message: { error: 'Too many login attempts' } });
app.post('/login', loginLimiter, loginController);
```

**Interview tip:** Assumes failed logins return unsuccessful HTTP statuses. Combine IP and account limits, MFA and shared Redis counters. Configure trusted proxies correctly.

---

<a id="question-124"></a>

## 124. How do you validate user input securely?

### Interview answer (exactly 50 words)

Secure input validation ensures data conforms to expected types, formats, lengths, ranges, and business rules. Node.js applications use schema validation libraries such as Zod, Joi, or ArkType to validate requests before processing. Allowlist validation, rejection of unexpected fields, and database constraints reduce malformed data, injection vulnerabilities, and unauthorized field modifications.

### Example

```javascript
const { z } = require('zod');
const schema = z.object({ name: z.string().trim().min(2).max(100), email: z.string().trim().email().max(254), age: z.number().int().min(18).max(120) }).strict();
app.use(express.json({ limit: '100kb' }));
app.post('/users', (req, res) => {
    const result = schema.safeParse(req.body);
    if (!result.success) return res.status(400).json({ message: 'Invalid input' });
    res.json(result.data);
});
```

**Interview tip:** Validate body, params, query and files. Use parsed allowlisted fields, not raw req.body. Database constraints enforce uniqueness.

---

<a id="question-125"></a>

## 125. How do you sanitize data before database insertion?

### Interview answer (exactly 50 words)

Data sanitization transforms input into an representation before storage or processing. Node.js applications normalize strings, remove unwanted content when necessary, and explicitly select permitted fields. Parameterized database queries prevent SQL injection, while schema validation ensures data correctness. Sanitization must remain context-specific to avoid corrupting legitimate input or weakening security protections.

### Example

```javascript
const { z } = require('zod');
const schema = z.object({ name: z.string().trim().min(2).max(100), email: z.string().trim().email().max(254) }).strict();
app.post('/users', async (req, res, next) => {
    const result = schema.safeParse(req.body);
    if (!result.success) return res.status(400).json({ message: 'Invalid input' });
    try {
        await pool.execute('INSERT INTO users (name, email) VALUES (?, ?)', [result.data.name, result.data.email]);
        res.status(201).json({ message: 'User created' });
    } catch (err) { next(err); }
});
```

**Interview tip:** Assumes MySQL pool and JSON middleware. Preserve legitimate punctuation and passwords. Validate MongoDB scalar query values; use context-aware output encoding for XSS.

---

<a id="question-126"></a>

## 126. How do you scale Node.js applications horizontally?

### Interview answer (exactly 50 words)

Horizontal scaling involves running multiple Node.js application instances across processes, containers, or servers to distribute incoming traffic. Load balancers route requests among healthy instances, while shared databases, Redis caches, and session stores maintain consistent application state. Stateless architecture enables independent scaling, improves availability, and increases application capacity under growing workloads.

### Example

```bash
pm2 start app.js -i max
```

**Interview tip:** PM2 scales locally; use container replicas or servers behind a load balancer for multiple hosts. Share session state.

---

<a id="question-127"></a>

## 127. How do you handle clustering in Node.js?

### Interview answer (exactly 50 words)

Clustering allows Node.js applications to utilize multiple CPU cores by creating independent worker processes that share a server port. The primary process manages workers and distributes connections. Developers can restart failed workers, monitor process health, and implement graceful shutdown to improve application availability, resource utilization, and concurrent request handling capacity.

### Example

```bash
pm2 start app.js -i 4
pm2 monit
pm2 reload app
```

**Interview tip:** Each worker has independent memory and an event loop.

---

<a id="question-128"></a>

## 128. What is the cluster module?

### Interview answer (exactly 50 words)

The cluster module is a built-in Node.js module that creates multiple worker processes using child processes. Workers can share server ports while maintaining memory spaces and event loops. The primary process manages worker lifecycle and connection distribution, allowing applications to utilize multiple CPU cores and improve concurrent network request throughput.

### Example

```javascript
const cluster = require('node:cluster');
const http = require('node:http');
const os = require('node:os');
if (cluster.isPrimary) {
    for (let i = 0; i < os.availableParallelism(); i++) cluster.fork();
    cluster.on('exit', worker => console.log(worker.process.pid, 'exited'));
} else {
    http.createServer((req, res) => res.end(String(process.pid))).listen(3000);
}
```

**Interview tip:** Use IPC or external storage for shared state. Production restart policies need crash-loop protection.

---

<a id="question-129"></a>

## 129. How do you handle CPU-bound tasks in Node.js?

### Interview answer (exactly 50 words)

CPU-bound tasks perform intensive computations that can block the Node.js event loop and delay requests. Developers handle these workloads using worker threads, child processes, background job queues, or dedicated services. Offloading computation preserves event loop responsiveness, enables parallel execution, and improves application performance when processing expensive operations alongside network requests.

### Example

```javascript
const { Worker } = require('node:worker_threads');
const worker = new Worker(`const { parentPort } = require('node:worker_threads'); let sum = 0; for (let i = 1; i <= 1000000; i++) sum += i; parentPort.postMessage(sum);`, { eval: true });
worker.on('message', console.log);
worker.on('error', console.error);
```

**Interview tip:** Output: 500000500000. Inline worker source is fixed, never user input. Use bounded worker pools in production.

---

<a id="question-130"></a>

## 130. Difference between child_process and worker_threads.

### Interview answer (exactly 50 words)

The child_process module creates separate operating system processes with memory, while worker_threads creates threads within the same process using separate JavaScript execution environments. Child processes provide stronger isolation and execute external programs. Worker threads support shared memory and efficient communication, making them suitable for parallel CPU-intensive JavaScript workloads in applications.

### Example

```javascript
const { execFile } = require('node:child_process');
execFile(process.execPath, ['--version'], (err, stdout) => {
    if (err) return console.error(err);
    console.log(stdout.trim());
});
```

**Interview tip:** Use worker_threads for parallel JavaScript computation, child_process for external programs or process isolation. Avoid shell concatenation.

---

<a id="question-131"></a>

## 131. How do you monitor memory usage?

### Interview answer (exactly 50 words)

Node.js provides process.memoryUsage() to monitor memory consumption, including resident set size, heap allocation, heap usage, external memory, and ArrayBuffer allocations. Developers track these metrics using monitoring tools, periodic measurements, and production observability platforms. Analyzing memory trends helps identify memory leaks, allocations, garbage collection pressure, and potential application stability issues early.

### Example

```javascript
for (const [key, value] of Object.entries(process.memoryUsage())) {
    console.log(key, (value / 1024 / 1024).toFixed(2), 'MiB');
}
```

**Interview tip:** RSS, heapTotal, heapUsed, external and arrayBuffers overlap. Rising RSS alone does not establish a leak.

---

<a id="question-132"></a>

## 132. How do you detect and prevent memory leaks?

### Interview answer (exactly 50 words)

Memory leaks occur when applications retain references to objects that are no longer needed, preventing garbage collection. Developers detect leaks using heap snapshots, memory profiling, and monitoring memory trends. Preventing leaks involves removing unused listeners, clearing timers, limiting caches, releasing resources, and avoiding unnecessary global references that retain objects indefinitely.

### Example

```javascript
const v8 = require('node:v8');
console.log(v8.writeHeapSnapshot());
```

**Interview tip:** Compare snapshots and post-GC heap baselines. Snapshots block execution, consume memory and may contain secrets.

---

<a id="question-133"></a>

## 133. How do you profile Node.js applications?

### Interview answer (exactly 50 words)

Profiling Node.js applications identifies performance bottlenecks by measuring CPU usage, memory allocations, event loop delays, and function execution time. Developers use built-in V8 profiling, Chrome DevTools, diagnostic reports, and application monitoring tools. Profiling helps locate operations, inefficient algorithms, memory leaks, and blocking code, enabling targeted optimization based on measured behavior.

### Example

```bash
node --cpu-prof app.js
# Alternatively, allocation profiling:
node --heap-prof app.js
```

**Interview tip:** Inspect profiles in Chrome DevTools. Use perf_hooks monitorEventLoopDelay for event loop latency.

---

<a id="question-134"></a>

## 134. How do you optimize Node.js startup time?

### Interview answer (exactly 50 words)

Node.js startup optimization reduces the time required for applications to become ready to serve requests. Developers minimize unnecessary dependencies, defer nonessential initialization, avoid synchronous startup operations, and use efficient module loading. Parallelizing initialization tasks, optimizing configuration loading, and measuring startup performance improve deployment responsiveness, container scaling, and serverless cold starts.

### Example

```javascript
async function start() {
    await Promise.all([connectDatabase(), connectRedis()]);
    app.listen(3000);
}
start().catch(err => { console.error(err); process.exit(1); });
```

**Interview tip:** Assumes existing app and independent connection functions. Do not report readiness before critical dependencies are ready.

---

<a id="question-135"></a>

## 135. How do you implement caching in Node.js?

### Interview answer (exactly 50 words)

Caching stores accessed data in faster storage to reduce database queries and improve response times. Node.js applications use in-memory caches or distributed systems such as Redis. Common strategies include cache-aside, write-through, and write-behind. Proper expiration, invalidation, and key management maintain data consistency while improving application scalability and reducing backend load.

### Example

```javascript
async function getUser(id) {
    const key = `user:${id}`;
    const cached = await redis.get(key);
    if (cached !== null) return JSON.parse(cached);
    const user = await User.findById(id).select('_id name email').lean();
    if (user) await redis.set(key, JSON.stringify(user), { EX: 300 });
    return user;
}
```

**Interview tip:** Requires connected Redis and Mongoose. Invalidate after writes; consider stale refill races, stampedes, outages and tenant-scoped keys.

---

<a id="question-136"></a>

## 136. How do you handle slow clients and avoid blocking?

### Interview answer (exactly 50 words)

Slow clients can consume connections and memory by reading responses or sending requests gradually. Node.js handles them using nonblocking I/O, stream backpressure, request timeouts, connection limits, and controlled buffering. Developers should avoid synchronous operations, configure reverse proxies, monitor event loop latency, and terminate inactive connections to maintain responsiveness under workloads.

### Example

```javascript
const http = require('node:http');
const server = http.createServer({ requestTimeout: 30000, headersTimeout: 10000, keepAliveTimeout: 5000, connectionsCheckingInterval: 1000 }, (req, res) => res.end('Success'));
server.setTimeout(30000, socket => socket.destroy());
server.listen(3000);
```

**Interview tip:** Use pipeline for slow consumers. Socket inactivity timeouts are not business deadlines.

---

<a id="question-137"></a>

## 137. How do you handle large concurrent requests?

### Interview answer (exactly 50 words)

Node.js handles concurrent requests using an event-driven architecture, nonblocking I/O, and asynchronous operations. Developers improve concurrency through connection pooling, caching, horizontal scaling, load balancing, and background job queues. Rate limiting, backpressure, and worker threads prevent resource exhaustion while maintaining application responsiveness and stability under heavy traffic and sustained production workloads.

### Example

```javascript
const mysql = require('mysql2/promise');
const pool = mysql.createPool({ host: process.env.DB_HOST, user: process.env.DB_USER, password: process.env.DB_PASSWORD, database: process.env.DB_NAME, connectionLimit: 20, waitForConnections: true, queueLimit: 100 });
app.get('/users', async (req, res, next) => {
    try { const [users] = await pool.execute('SELECT id, name FROM users LIMIT 100'); res.json(users); }
    catch (err) { next(err); }
});
```

**Interview tip:** Bound concurrency and queues. Pool limits apply per process; tune against total database capacity. Load-test realistic workloads.

---

<a id="question-138"></a>

## 138. What is PM2 and how does it help?

### Interview answer (exactly 50 words)

PM2 is a production process manager for Node.js applications that simplifies deployment, monitoring, and process management. It supports automatic restarts, cluster mode, centralized logs, graceful reloads, and startup persistence. PM2 improves application availability by managing worker processes, recovering from crashes, and utilizing multiple CPU cores efficiently during production application execution.

### Example

```javascript
module.exports = { apps: [{ name: 'backend-api', script: './app.js', instances: 'max', exec_mode: 'cluster', autorestart: true, restart_delay: 1000, max_memory_restart: '500M', env: { NODE_ENV: 'production' } }] };
```

**Interview tip:** Save as ecosystem.config.js in a CommonJS project, run pm2 start ecosystem.config.js. Graceful reload requires shutdown handling.

---

<a id="question-139"></a>

## 139. How do you implement logging for performance monitoring?

### Interview answer (exactly 50 words)

Performance logging records request duration, response status, errors, resource usage, and application events to identify operational bottlenecks. Node.js applications use structured logging libraries such as Pino or Winston with monitoring platforms. Request identifiers, latency measurements, log levels, and centralized aggregation help developers troubleshoot failures, analyze performance, and maintain production reliability.

### Example

```javascript
const pinoHttp = require('pino-http');
const { randomUUID } = require('node:crypto');
app.use(pinoHttp({ genReqId: () => randomUUID(), redact: ['req.headers.authorization', 'req.headers.cookie', 'res.headers["set-cookie"]'], serializers: { req: req => ({ id: req.id, method: req.method }) } }));
```

**Interview tip:** Install pino-http. Track p95/p99 latency and error rates; avoid sensitive URLs and request bodies.

---

<a id="question-140"></a>

## 140. How do you use Node.js with a reverse proxy like Nginx?

### Interview answer (exactly 50 words)

Nginx acts as a reverse proxy between clients and Node.js application servers, forwarding incoming requests to backend instances. It provides load balancing, TLS termination, static file serving, request buffering, and connection management. This architecture improves scalability, security, and performance while allowing Node.js applications to focus on business logic and processing.

### Example

```nginx
upstream node_backend {
    least_conn;
    server 127.0.0.1:3000;
    server 127.0.0.1:3001;
}
server {
    listen 80;
    server_name api.example.com;
    location / {
        proxy_pass http://node_backend;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_connect_timeout 5s;
        proxy_read_timeout 60s;
    }
}
```

**Interview tip:** HTTP example only. Configure TLS in production, bind backend to loopback, set Express trust proxy to loopback for this topology, and run nginx -t.

---

<a id="question-141"></a>

## 141. How do you debug Node.js applications?

### Interview answer (exactly 50 words)

Debugging Node.js applications involves identifying and resolving runtime errors, unexpected behavior, and performance issues. Developers use console logging, the built-in Node.js Inspector, Chrome DevTools, and VS Code debugging tools. Breakpoints, stack traces, variable inspection, and structured logs help isolate problems and understand application execution during development and production troubleshooting sessions.

### Example

```bash
node --inspect-brk app.js
```

**Interview tip:** Connect using chrome://inspect. Never expose the Inspector publicly.

---

<a id="question-142"></a>

## 142. What is the Node.js debugger?

### Interview answer (exactly 50 words)

The Node.js debugger is a built-in debugging facility that allows developers to pause application execution, inspect variables, evaluate expressions, and navigate code using breakpoints. It supports command-line debugging and graphical interfaces through the Inspector protocol. Developers use it to investigate application behavior, identify logical errors, and understand execution flow interactively.

### Example

```bash
node inspect app.js
```

**Interview tip:** Commands: cont, next, step, out, repl, backtrace. --inspect-brk pauses at startup.

---

<a id="question-143"></a>

## 143. How do you use console.time() and console.timeEnd() for profiling?

### Interview answer (exactly 50 words)

Node.js provides console.time() and console.timeEnd() to measure elapsed execution time between two points using matching labels. These methods help developers identify slow functions, database queries, and asynchronous operations. They are useful for basic performance measurements, while dedicated profiling tools provide deeper insights into CPU usage, memory allocation, and execution bottlenecks.

### Example

```javascript
async function main() {
    console.time('fetchData');
    await new Promise(resolve => setTimeout(resolve, 1000));
    console.timeEnd('fetchData');
}
main().catch(console.error);
```

**Interview tip:** Expected approximately one second. Use request-local performance.now() for concurrent measurements.

---

<a id="question-144"></a>

## 144. How do you write unit tests for Node.js apps?

### Interview answer (exactly 50 words)

Unit testing verifies functions or components independently from external dependencies. Node.js supports unit testing through its built-in test runner and frameworks such as Jest or Mocha. Developers define expected behavior, execute functions with controlled inputs, and assert results. Mocking dependencies ensures tests remain isolated, deterministic, fast, and maintainable over time.

### Example

```javascript
const test = require('node:test');
const assert = require('node:assert/strict');
const add = (a, b) => a + b;
test('adds numbers', () => assert.equal(add(10, 20), 30));
```

**Interview tip:** Save as math.test.js and run node --test math.test.js. Arrange, Act, Assert.

---

<a id="question-145"></a>

## 145. What are Mocha/Chai/Jest, and how do you use them with Node.js?

### Interview answer (exactly 50 words)

Mocha is a JavaScript testing framework, Chai provides assertion utilities, and Jest offers an integrated testing framework with assertions, mocking, and coverage reporting. Node.js developers use these tools to write unit and integration tests. They support asynchronous testing, test organization, and automated verification of application functionality throughout the development lifecycle.

### Example

```javascript
// Jest example: npm install --save-dev jest
test('multiplies numbers', () => expect(5 * 4).toBe(20));
```

**Interview tip:** Run npx jest. Mocha runs tests, Chai supplies assertions, Jest integrates both plus mocking and coverage.

---

<a id="question-146"></a>

## 146. How do you mock modules in Node.js tests?

### Interview answer (exactly 50 words)

Mocking replaces real modules or dependencies with controlled implementations during testing. Node.js developers use Jest mocks, Sinon, or built-in mocking utilities to simulate databases, APIs, and services. Mocking isolates business logic, avoids network calls, enables predictable responses, and allows developers to verify dependency interactions and failure scenarios without external infrastructure.

### Example

```javascript
jest.mock('./userModel', () => ({ findById: jest.fn() }));
const User = require('./userModel');
const { getUser } = require('./userService');
afterEach(() => jest.resetAllMocks());
test('returns user', async () => {
    User.findById.mockResolvedValue({ id: 1, name: 'Jenil' });
    expect(await getUser(1)).toEqual({ id: 1, name: 'Jenil' });
    expect(User.findById).toHaveBeenCalledWith(1);
});
```

**Interview tip:** Assumes CommonJS userService exports getUser(id) delegating to userModel.findById(id). Mock external dependencies, not the logic under test.

---

<a id="question-147"></a>

## 147. How do you test asynchronous functions?

### Interview answer (exactly 50 words)

Asynchronous functions are tested by awaiting their results, returning Promises, or using callback completion mechanisms supported by testing frameworks. Developers verify successful responses and rejected Promises using appropriate assertions. Mocking external dependencies and controlling asynchronous behavior ensure tests complete reliably, avoid race conditions, and correctly detect failures in asynchronous logic.

### Example

```javascript
async function getUser(id) {
    if (!id) throw new Error('Invalid user ID');
    return { id, name: 'Jenil' };
}
test('success', async () => expect(await getUser(1)).toEqual({ id: 1, name: 'Jenil' }));
test('failure', async () => { await expect(getUser(null)).rejects.toThrow('Invalid user ID'); });
```

**Interview tip:** Await or return every asynchronous assertion.

---

<a id="question-148"></a>

## 148. How do you write integration tests for Express endpoints?

### Interview answer (exactly 50 words)

Integration testing verifies interactions between application components, including Express routes, middleware, services, and databases. Developers commonly use Supertest with Jest or Node.js testing frameworks to simulate HTTP requests and assert responses. Integration tests validate status codes, response bodies, authentication, validation, and application behavior across connected components under application execution conditions.

### Example

```javascript
const express = require('express');
const request = require('supertest');
const app = express();
app.get('/users', (req, res) => res.json([{ id: 1 }]));
test('GET /users', async () => {
    const res = await request(app).get('/users').expect(200);
    expect(res.body).toEqual([{ id: 1 }]);
});
```

**Interview tip:** Install express, supertest and jest. Export app separately from listen; use an isolated test database for real database integration.

---

<a id="question-149"></a>

## 149. How do you capture unhandled exceptions during tests?

### Interview answer (exactly 50 words)

Unhandled exceptions and Promise rejections during tests should be detected as test failures rather than silently ignored. Node.js testing frameworks capture many asynchronous errors when tests await operations. Developers use rejection assertions, exception assertions, and isolated child processes to verify unexpected failures while preventing global error handlers from masking defects.

### Example

```javascript
const test = require('node:test');
const assert = require('node:assert/strict');
const { spawnSync } = require('node:child_process');
test('uncaught exception exits', () => {
    const result = spawnSync(process.execPath, ['-e', 'throw new Error("Unexpected failure")'], { encoding: 'utf8', timeout: 5000 });
    assert.ifError(result.error);
    assert.equal(result.status, 1);
    assert.match(result.stderr, /Unexpected failure/);
});
```

**Interview tip:** Use toThrow for synchronous errors and rejects.toThrow for awaited rejections. Test fatal process behavior in isolation.

---

<a id="question-150"></a>

## 150. How do you implement continuous integration for Node.js apps?

### Interview answer (exactly 50 words)

Continuous integration automatically validates code changes by running builds, linting, tests, and other quality checks whenever developers push commits or create pull requests. Node.js applications use platforms such as GitHub Actions, GitLab CI, or Jenkins. Automated pipelines detect regressions early, enforce consistent development standards, and improve code reliability before deployment.

### Example

```yaml
name: Node.js CI
on:
  push:
    branches: [main]
  pull_request:
    branches: [main]
permissions:
  contents: read
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '24'
          cache: npm
      - run: npm ci
      - run: npm run lint --if-present
      - run: npm test
      - run: npm run build --if-present
```

**Interview tip:** Example .github/workflows/ci.yml; requires package-lock.json and test script. Configure required checks. This is documentation, not an activated workflow.

---
