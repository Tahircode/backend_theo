![alt text](public/js.png)

## Process

When a JavaScript program starts, the engine creates the Global Execution Context (GEC) and pushes it onto the call stack, where all synchronous code (like variable declarations, function definitions, and console.log) is executed line by line. If the engine encounters asynchronous operations such as setTimeout, setInterval, fetch, or event listeners, it delegates them to the browser’s Web APIs, allowing the call stack to remain non-blocking. Once these async tasks complete, their callback functions are placed into queues — Promises and async/await callbacks go into the Microtask Queue (high priority), while timers and event callbacks go into the Task (Callback) Queue. The event loop continuously checks whether the call stack is empty, and when it is, it first pushes all microtasks onto the stack and executes them completely before moving to the task queue. This priority system ensures that promise-based operations run before timer-based callbacks, maintaining efficient and predictable asynchronous execution in JavaScript.

## JS Starvation

Starvation in JavaScript occurs when lower-priority tasks (like callbacks in the task queue) are indefinitely delayed because higher-priority tasks (like microtasks) keep executing continuously.

It can also happen due to infinite loop calls:
- like : Infinite .then() loop
