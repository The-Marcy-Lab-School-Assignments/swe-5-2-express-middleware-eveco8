# Short Response Questions

Answer each question below in your own words. Aim for 3–5 sentences per answer. Be specific — use the exact terms and concepts from the lesson.

Your responses will each be evaluated out of 6 points. You can earn 3 points for writing quality and 3 points for the accuracy and precision of the technical content per question.

---

## Question 1: Express vs `node:http`

Express is described as a framework that "wraps" `node:http`. What does that mean? Compare how you would handle a `GET /api/users` request in `node:http` versus in Express. What does Express do for you automatically that you had to write manually with `node:http`?

**Your answer here**:

By "wraps", it means that express takes the capabilities of `node:http` and shortens it so that it is quicker and more readable. For instance, you would handel a `GET /api/users` request in `node:http` by manually matching routes with `if/else` statements, setting the header on every response, calling `res.end()` on every code path, and parsing query strings manually. However, you can achieve this same outcome using Express which will automatically handel that boilerplate from `node:http`.

## Question 2: Endpoints, Controllers, and Middleware

What are **controllers** and **middleware** in Express? What are each responsible for and how do they work together to handle incoming requests?

**Your answer here**:

In Express, **Controllers** are callback functions that are invoked when a matching request arrives. It will read the request and send the response. **Middleware** is a function that runs between receiving a request and sending a response. When a request comes in, it will pass through middleware first which handles things like inspecting, modifying, and processing the request/response before passing it along to the controller. The controller then takes over and runs the specific code for that route.

## Question 3: Query Strings and Route Parameters

How are **query strings** and **route parameters** similar? How are they different? In your answer, provide an example of when you would use each.

**Your answer here**:

**query strings** and **route parameters** are similar because they both allow you to pass information through the URL. However they are different in that a route parameter is part of the URL itself, and is used to identify a specific part of the data. For example, in `/api/todos/1`, 1 would identify a specific todo. While query strings comes after the `?` in the URL and is used to filter or search through data. For example, `/api/todos/search?task=Node` would search through all todos containing Node. All in all, you would use route parameters when you know the exact item you want, and you would use query strings when you want to narrow down the data.

## Question 4: Same-Origin Requests

For API fetch calls from a client-side application, explain the difference between fetching from endpoints with relative paths like `/api/quotes` and fetching from endpoints with a full URL like `https://dog.ceo/api/breeds/image/random`. Why do we not send a fetch using a url like `http://localhost:8080/api/quotes`?

**Your answer here**:

For API fetch calls form a client-side application, fetching from endpoints with relative paths like `/api/quotes` means the request is sent to the same host and port that serves the webpage. While fetching from endpoints with a full URL like `https://dog.ceo/api/breeds/image/random` means the request is sent to an outside server with it's own domain. You do not send a fetch using a url like `http://localhost:8080/api/quotes` because that link is only meaningful to your own device. If the application is deployed to a real server, localhost would refer to that server and not your device anymore, which will cause the request to break. Instead, using relative paths like `api/quotes` works because it will always point to whatever server is currently serving the app.
