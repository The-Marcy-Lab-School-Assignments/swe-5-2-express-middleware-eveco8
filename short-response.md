# Short Response Questions

Answer each question below in your own words. Aim for 3–5 sentences per answer. Be specific — use the exact terms and concepts from the lesson.

Your responses will each be evaluated out of 6 points. You can earn 3 points for writing quality and 3 points for the accuracy and precision of the technical content per question.

---

## Question 1: Express vs `node:http`

Express is described as a framework that "wraps" `node:http`. What does that mean? Compare how you would handle a `GET /api/users` request in `node:http` versus in Express. What does Express do for you automatically that you had to write manually with `node:http`?

**Your answer here**:

By "wraps", it means that express takes the capabilities of `node:http` and shortens it so that it is quicker and more readable. For instance, you would handel a `GET /api/users` request in `node:http` by manually matching routes with `if/else` statements, setting the header on every response, calling `res.end()`. on every code path and parsing query strings manually. However, you can achieve this same outcome using Express which will automatically handel all of that boilerplate from `node:http`.

## Question 2: Endpoints, Controllers, and Middleware

What are **controllers** and **middleware** in Express? What are each responsible for and how do they work together to handle incoming requests?

**Your answer here**:

In Express, **Controllers** are callback functions that are invoked when a matching request arrives. It will read the request and send the response. **Middleware** is a function that runs between receiving a request and sending a response. When a request comes in, it ill pass through middleware first which handles things like inspecting, modifying, and processing the request/response before passing it along to the controller. The controller then takes over and runs the specific code for that route.

## Question 3: Query Strings and Route Parameters

How are **query strings** and **route parameters** similar? How are they different? In your answer, provide an example of when you would use each.

**Your answer here**:

---

## Question 4: Same-Origin Requests

For API fetch calls from a client-side application, explain the difference between fetching from endpoints with relative paths like `/api/quotes` and fetching from endpoints with a full URL like `https://dog.ceo/api/breeds/image/random`. Why do we not send a fetch using a url like `http://localhost:8080/api/quotes`?

**Your answer here**:
