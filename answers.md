3.  save dev
    save optional
    no optional
    update
    no-save
4.  semantic versioning

8.In JavaScript, a pool is a design pattern that pre-allocates and recycles a fixed set of reusable resources—such as objects, worker threads, or database connections—instead of creating and destroying them on the fly

11. to profile a node js application you run the application with the --prof command and you all so use the ab tester to test a specific endpoint to get data for the profiler node --prof-process isolate-0xnnnnnnnnnnnn-v8.log > processed.txt then run the above command to translate the profile logs to a human readable format
12. the slowloris attack is an attack in which the attacker sends http requests slowly and fragmented and if enough current connections are sent like this it can turn into a denial of service attack you beat it by using a reverse proxy, configuring appropriate connection timeouts
13. https://nodejs.org/learn/getting-started/security-best-practices

22. Global variables in JavaScript should be minimized and isolated using ES modules, block-scoped declarations, or a single namespace object. Overusing true globals leads to naming collisions, unexpected overwrites from third-party scripts, and hard-to-trace bugs.
23. A Promise in JavaScript is an object that represents the eventual completion or failure of an asynchronous operation and its resulting value.
24. Pending: The initial state, where the asynchronous operation is still running.
    Fulfilled: The operation completed successfully, and the Promise is now resolved with a value.
    Rejected: The operation failed, and the Promise is settled with a reason (usually an error).
25.
26.
27. async and await is a way to handle asynchronous code in javascript in a way that looks synchronous
28. you can use top level await in ecma script modules
29. the difference between promise.all and promise.allsettled is that if a single promise fails in promise .all the entire promise fails while in promise.all settled even if promises fail it returns the value of the failed and successful promises and promise.all just returns the values while allsettled returns an object that contains the state of the promise and the resolved or rejected values
30. promise.any takes in an array of promises and returns the first one that resolves promise.try takes a normal or async function and wraps the result in a promise

32. it runs once the synchronous code finishes running this is due to the way the event loop works
33. set timeout runs some logic once a set amount of time has passed and set interval runs the same logic at intervals set in the code
34. with the clear interval method
35. The event loop is what allows Node.js to perform non-blocking I/O operations — despite the fact that a single JavaScript thread is used by default — by offloading operations to the system kernel whenever possible.
36. 
   ┌───────────────────────────┐
   │           timers          │
   └─────────────┬─────────────┘
                 │
                 v
   ┌───────────────────────────┐
┌─>│     pending callbacks     │
│  └─────────────┬─────────────┘
│  ┌─────────────┴─────────────┐
│  │       idle, prepare       │
│  └─────────────┬─────────────┘      ┌───────────────┐
│  ┌─────────────┴─────────────┐      │   incoming:   │
│  │           poll            │<─────┤  connections, │
│  └─────────────┬─────────────┘      │   data, etc.  │
│  ┌─────────────┴─────────────┐      └───────────────┘
│  │           check           │
│  └─────────────┬─────────────┘
│  ┌─────────────┴─────────────┐
│  │      close callbacks      │
│  └─────────────┬─────────────┘
│  ┌─────────────┴─────────────┐
└──┤           timers          │
   └───────────────────────────┘

37. pending callbacks: executes I/O callbacks deferred to the next loop iteration.
idle, prepare: only used internally.
poll: retrieve new I/O events; execute I/O related callbacks (almost all with the exception of close callbacks, the ones scheduled by timers, and setImmediate()); node will block here when appropriate.
check: setImmediate() callbacks are invoked here.
close callbacks: some close callbacks, e.g. socket.on('close', ...)
timers: this phase executes callbacks scheduled by setTimeout() and setInterval(). Additionally, these callbacks can execute before entering the event loop. This sometimes happens for setTimeout(() => { ... }, 0) outside the I/O loop.
https://nodejs.org/learn/asynchronous-work/event-loop-timers-and-nexttick#phases-in-detail

38. set immediate runs code immediately after the poll phase of the event loop
39. process.next tick runs the code in it immediately after the current code in the event loop regardless of which stage in the event loop it is 
41. A Node.js worker (from the node:worker_threads module) is a separate JavaScript execution thread that runs alongside your main Node.js process. 
42. 
Metric.      	                 Healthy / Light Task	 Heavy / Blocking Task
Sync Execution Time	             < 5–10 ms	             > 50 ms (noticeable API latency)
Event Loop Lag (max / p99)	     < 10–20 ms	             > 50–100 ms (stalls incoming requests)
Event Loop Utilization (ELU)	 < 0.70 (70%)	         > 0.85–1.0 (CPU bottleneck)

43. Node.js's default worker pool is called the libuv thread pool (often simply referred to as the Worker Pool in Node.js docs), and it defaults to 4 threads. Unlike node:worker_threads which you create manually to run your own JavaScript code, the libuv thread pool runs low-level C++ operations automatically behind the scenes so your main Event Loop isn't blocked.

Tasks That Run on the libuv Thread Pool

Node.js offloads specific asynchronous operations to this pool whenever the operating system does not provide a native non-blocking API for them:
• File System (fs) operations. All asynchronous fs.* methods (like fs.readFile or fs.writeFile) run on the thread pool because OS file system APIs vary across platforms. The only exceptions are fs.FSWatcher and synchronous fs.*Sync methods.
• DNS lookups (dns.lookup). dns.lookup() uses the OS's synchronous getaddrinfo function under the hood, so Node runs it on the thread pool. Other DNS methods like dns.resolve() make direct network calls and do not use the pool.
• CPU-intensive crypto methods. Asynchronous cryptographic functions such as crypto.pbkdf2(), crypto.scrypt(), and crypto.randomFill() (or async randomBytes) run on the pool to avoid stalling JavaScript execution.
• Compression (zlib). All asynchronous zlib compression and decompression methods (like zlib.gzip and zlib.deflate) execute on the thread pool.
• Custom C++ Addons. Native Node.js addons written in C++ can schedule background work onto the libuv thread pool using uv_queue_work.

45. 
Metric.      	                 Healthy / Light Task	 Heavy / Blocking Task
Sync Execution Time	             < 5–10 ms	             > 50 ms (noticeable API latency)
Event Loop Lag (max / p99)	     < 10–20 ms	             > 50–100 ms (stalls incoming requests)
Event Loop Utilization (ELU)	 < 0.70 (70%)	         > 0.85–1.0 (CPU bottleneck)

48. try as much as possible to have constant time callback if the operations can't be performed in constant time for all people consider bounding the input
49. A vulnerable regular expression is one on which your regular expression engine might take exponential time meaning a small increase in the input to the regular expression causes an big increase in the time the regular expression takes to work
52. synchronous compression encryption files system and childprocess api's
53. partitioning and offloading
54. partitioning is useful for simple yet cpu intensive calculations while offloading is more useful complex calculations the downsides for offloading is that we incur overhead in form of communication costs between the worker and the application
55. 
                    Runs	            Memory	    Talks via	            Best for
child_process	    Separate process    Isolated	stdio, or IPC (fork())	Running external programs
worker_threads	    Separate thread	    Shareable	postMessage()	        CPU-bound JS work
cluster	            Multiple processes	Isolated	IPC	                    Scaling a server across cores
66. a continuous flow of data that can be read from or written to sequentially, piece by piece, rather than all at once
69. on('data'): This event is triggered whenever data is available from the stream. It is very fast, as the stream pushes
    data as quickly as it can handle, making it suitable for high-throughput scenarios.
    on('end'): Emitted when there is no more data to read from the stream. It signifies the completion of data delivery. This event is only fired when all the data from the stream has been consumed.
    on('readable'): This event is triggered when there is data available to read from the stream or when the end of the stream has been reached. It allows for more controlled data reading when needed.
    on('close'): This event is emitted when the stream and its underlying resources have been closed and indicates that no more events will be emitted.
    on('error'): This event can be emitted at any point, signaling that there was an error processing. A handler for this event can be used to avoid uncaught exceptions.
https://nodejs.org/learn/modules/how-to-use-streams
82. cork pauses the write stream so you can write multiple values at once
83. The Node.js version and operating system
    The observed symptoms and when they occur
    The steps needed to reproduce the problem
    Recent changes to the application or its environment
84. Symptoms
    The user observes continuously increasing memory usage (can be fast or slow, over days or even weeks) then sees the process crashing and restarting by the process manager. The process is maybe running slower than before and the restarts cause some requests to fail (load balancer responds with 502).

85. Side Effects
    Process restarts due to the memory exhaustion and requests are dropped on the floor
    Increased GC activity leads to higher CPU usage and slower response time
    GC blocking the Event Loop causing slowness
    Increased memory swapping slows down the process (GC activity)
    May not have enough available memory to get a Heap Snapshot

86. My process utilizes memory inefficiently
    Symptoms
    The application uses an unexpected amount of memory and/or we observe elevated garbage collector activity.

    Side Effects
    An elevated number of page faults
    Higher GC activity and CPU usage
87. A page fault is an interrupt triggered when a program tries to access a block of virtual memory (a "page") that is not 
    currently mapped in physical RAM, forcing the operating system to pause the program and load or map that memory
    before execution can continue.

88. V8's memory management is based on the generational hypothesis, the idea that most objects die young. Therefore, it separates the heap into generations to optimize garbage collection:

    New Space: This is where new, short-lived objects are allocated. Objects here are expected to "die young", so garbage collection occurs frequently, allowing memory to be reclaimed quickly.

    For example, let's say you have an API that receives 1,000 requests per second. Each request generates a temporary object like { name: 'John', age: 30 }, which is discarded once the request is processed. If you leave the New Space size at the default, V8 will frequently perform minor garbage collections to clear these small objects, ensuring that memory usage remains manageable.

    Old Space: Objects that survive multiple garbage collection cycles in the New Space are promoted to the Old Space. These are usually long-lived objects, such as user sessions, cache data, or persistent state. Because these objects tend to last longer, garbage collection in this space occurs less often but is more resource-intensive.

    Let's say you are running an application that tracks user sessions. Each session might store data like { userId: 'abc123', timestamp: '2025-04-10T12:00:00', sessionData: {...} }, which needs to persist in memory as long as the user is active. As the number of concurrent users grows, the Old Space could fill up, causing out-of-memory errors or slower response times due to inefficient garbage collection cycles.
91. https://nodejs.org/learn/diagnostics/memory/understanding-and-tuning-memory#--max-old-space-size


93. What is a heap profiler used for?
    A heap profiler records memory allocation over time, showing which functions and constructors allocate the most memory, how objects are retained in memory, and where memory leaks or excessive allocations occur.
94. How can you find a memory leak with a heap snapshot?
    1. Take an initial baseline heap snapshot (e.g., via Chrome DevTools connected to --inspect or v8.writeHeapSnapshot()).
    2. Trigger the suspected leaky operation multiple times and force/wait for garbage collection.
    3. Take a second (and third) snapshot.
    4. Use the Comparison view in DevTools, sort by Size Delta or # Delta, and inspect objects whose counts keep growing (+) along with their Retainers tree to see what is holding references to them.
95. What flag is needed to see the traces of garbage collection in the console?
    Run Node.js with --trace-gc (or --trace-gc-verbose for more detailed output).
96. Explain Scavenge and Mark-Sweep.
    • Scavenge (Minor GC): Cleans the New Space (Young Generation) where newly allocated, short-lived objects live. It uses a fast copying algorithm (Cheney's algorithm) that copies surviving objects between two semi-spaces (From-Space and To-Space), promoting objects that survive multiple cycles into Old Space.
    • Mark-Sweep / Mark-Compact (Major GC): Cleans the Old Space where long-lived objects reside. It traverses the object graph from GC roots to mark reachable objects, sweeps away unmarked dead memory, and optionally compacts fragmented memory pages.
97. Explain how to get the context of bad allocations.
    Use the Allocation Sampling or Allocation Instrumentation on Timeline profiler in Chrome DevTools (--inspect), or --heapsnapshot-near-heap-limit / v8 profiling APIs. These capture the exact call stacks responsible for allocating memory so you can trace back to the specific function and line of code creating the objects.
98. How do you assert whether too many garbage collections are causing an overhead?
    Measure the percentage of total CPU/wall time spent in GC using --trace-gc, perf_hooks (PerformanceObserver observing 'gc'), or a CPU flame graph:
    • Check the frequency and total duration of GC pauses relative to total execution time.
    • If GC accounts for a high share of CPU time (e.g., >10–15% continuously) or causes frequent latency spikes, excessive GC overhead is confirmed.


100. What is a flame graph used for?
    A flame graph visualizes sampled CPU call stacks to pinpoint CPU bottlenecks and hot code paths. The x-axis represents the proportion of time spent in a function (wider = more CPU time), and the y-axis represents call stack depth.
101. What is the tool for generating flame graphs locally?
    0x (npx 0x app.js) or Clinic.js Flame (npx clinic flame -- node app.js), as well as Chrome DevTools Performance tab or perf + flamegraph.pl.

102. What does concurrency: true mean in Node tests?
    In node:test (describe('suite', { concurrency: true }, ...) or test(..., { concurrency: true })), it runs subtests concurrently in parallel (up to the number of available CPU cores/workers or specified limit) rather than sequentially one after another.
103. Explain the dangers of conducting service worker / global tests and how they should be conducted.
    • Dangers: Mutating global state (such as globalThis, process.env, timers, singletons, or shared worker caches) causes test pollution and race conditions, where one test's side effects break unrelated tests—especially when tests run concurrently.
    • How they should be conducted: Isolate tests in separate worker threads/processes (node --test), restore any mocked globals/timers in afterEach() (mock.restoreAll() / mock.reset()), and avoid sharing mutable state across test files.
104. What are the three components to be mocked?
    1. Timers / Time (e.g., setTimeout, setInterval, Date)
    2. External APIs / Network & I/O (e.g., HTTP requests via fetch, database calls, filesystem operations)
    3. Modules & Functions / Units (e.g., imported dependencies, class methods, callbacks)
105. When and when not should you mock?
    • When to mock: External network/API calls, databases, non-deterministic inputs (Date.now(), Math.random()), slow I/O, or error states that are hard to trigger reliably.
    • When NOT to mock: Pure functions, simple internal data transformations, core language/framework behavior, or integration/E2E tests whose specific purpose is verifying real interactions between components.
107. What is code coverage, and what is the flag for getting test coverage?
    • Code coverage measures the percentage of your source code (lines, branches, and functions) executed while running your test suite.
    • Flag: Run tests with node --test --experimental-test-coverage (or node --test --test-coverage in newer Node.js versions).
