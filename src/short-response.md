# Short Response Questions

## Question 1: Promise States

What are the three states of a Promise? For each state, explain what it represents and which Promise method (`.then()` or `.catch()`) is used to handle it.

**Your Answer:**

The three states of a **Promise** are **pending**, **resolved** and **rejected**. The pending states means that the promise is yet to be resolved or rejected. If the promised is resolved this means that it was a success and we got the value that we wanted, if the promise is rejected this means we got back an error. The promise method `then()` is used to handle resolved promises, and the `catch()` method is used to handle rejected promises.

## Question 2: Callback Hell vs. Promise Chaining

Explain why deeply nested callbacks (callback hell) are problematic, and describe how Promise chaining with `.then()` solves this problem.

**Your Answer:**

**Callback hell** is very problematic because code that is indented a lot becomes very unclear, hard to read and hard to debug, **Promise chaining** using `.then()` is much more readable, easy to understand and it's a lot easier to debug.

## Question 3: Error Handling with `.catch()`

If you have a chain of three `.then()` calls followed by a single `.catch()`, and the second `.then()` throws an error, what happens? Why is this behavior useful?

**Your Answer:**

If this happened, our **promise** would stop executing and skip the third `.then()` and the `.catch()` would be executed, making our promise **rejected**. This is useful because we avoid having to handle errors more than once, when we expect 1 error to mess with our chain of functions.
