# callback:
* a callback can passed as a argument to another function.
* The outer function executes asynchronously, and once it's done, the callback function is called.
* Use Case: Callbacks are commonly used in situations where you need to perform an action after a specific task is completed, 
such as reading a file, making a network request, or waiting for a timer to finish.
* Limitations: Callbacks can lead to "callback hell" when multiple asynchronous tasks depend on each other, resulting in nested callbacks and making the code harder to read and maintain.

# promises:
* In JavaScript, a Promise is an object that represents the eventual
 completion or failure of an asynchronous operation and its resulting value.
 Promises provide a cleaner way to work with asynchronous code compared to traditional callback patterns, 
making it easier to handle complex sequences of asynchronous tasks.
* drawbacks:
* Chaining Complexity: With many asynchronous operations, the .then() chains can get long and hard to follow.
* Error Handling: Errors have to be handled at every stage, or they’ll be caught only by the final .catch(), which may not provide as much context.
* Solution: Use Async/Await to write asynchronous code that looks and behaves more like synchronous code, making it easier to follow.

.* Chaining Promises:
One powerful feature of Promises is the ability to chain them together using the .then() method, allowing for more complex asynchronous workflows.

* 2.Promise.all():
The Promise.all() method is used when you have multiple promises and you want to wait for all of them to complete.

* Promise.race() is a method that takes an array of promises and returns a new promise that is settled (either resolved or rejected) as soon as the first promise in the array is settled. It doesn't wait for all promises to be resolved or rejected; 
it resolves or rejects as soon as any of the promises in the array settles.


# async/await:
* With async/await, we avoid chaining and can handle errors more flexibly.

* Problem: This is simple enough, but as you add more .then() calls, the chain grows longer and harder to manage.
Solution: Using async/await can make the code more readable, flattening the structure and making it easier to follow.

* Benefits
* Readability: The code is easier to read and reason about because it looks sequential.
* Error Handling: We can handle errors with a single try/catch block instead of chaining .catch() calls.
* Drawback
* Sequential Execution: If tasks don’t depend on each other and you need them to run in parallel, await might slow things down by waiting for each task to finish one by one.
* Solution for Parallel Execution: Use Promise.all() to run independent async tasks concurrently.

* Promise: The code after a promise continues immediately, while .then() runs later when the promise resolves.
* Async/Await: The await keyword pauses execution within an async function until the promise resolves, which makes it feel more synchronous within the function.






















