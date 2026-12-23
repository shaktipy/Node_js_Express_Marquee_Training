# Express.js Notes

## What is Express.js?

Express.js is a minimal, flexible web framework for Node.js. It provides tools for handling HTTP requests and responses, defining routes, and composing middleware.

Express is commonly used to build web applications, REST APIs, and server-side services. It works with databases and template engines, but does not require a particular database or front-end framework.

## Why use Express?

- **Routing:** Map HTTP methods and URL paths to handlers.
- **Middleware:** Add reusable request processing such as logging, parsing, and authentication.
- **Flexible structure:** Organize an application to suit its size and needs.
- **Node.js ecosystem:** Use Node.js packages and integrate with databases, template engines, or front-end applications.

## A minimal Express server

Install Express in a Node.js project:

```bash
npm install express
```

Create `server.js`:

```js
const express = require('express');

const app = express();
const PORT = 3000;

app.get('/', (req, res) => {
  res.send('Hello, Express!');
});

app.listen(PORT, () => {
  console.log(`Server is listening at http://localhost:${PORT}`);
});
```

Start the server:

```bash
node server.js
```

Visit `http://localhost:3000` to see the response.

## The request-response cycle

An Express application handles a request in roughly this order:

1. A client sends an HTTP request to the server.
2. Express runs applicable middleware in the order it was registered.
3. Express checks the request's HTTP method and path against registered routes.
4. A route handler processes the request and sends a response.
5. If processing fails, Express passes the error to error-handling middleware.

Middleware or route handlers can pass control to the next matching handler with `next()`. If a handler neither sends a response nor passes control onward, the request may remain open.

## Routing

Routes match an HTTP method and a path. Common methods include `get`, `post`, `put`, and `delete`.

```js
app.get('/', (req, res) => {
  res.send('Home page');
});

app.post('/messages', (req, res) => {
  res.status(201).send('Message created');
});
```

The route handler receives the request (`req`) and response (`res`) objects. Use the response object to send a body, set a status code, or return other response data.

## Middleware

Middleware is a function that runs during the request-response cycle. It can read or modify the request and response, end the response, or pass control to the next middleware or route handler.

```js
app.use((req, res, next) => {
  console.log(`${req.method} ${req.url}`);
  next();
});
```

Register middleware before the routes that should use it. If middleware does not end the response, it must call `next()` to continue processing.

## Error handling

Error-handling middleware has four parameters: `(err, req, res, next)`. Register it after routes and other middleware.

```js
app.use((err, req, res, next) => {
  console.error(err.stack);
  res.status(500).send('Something went wrong!');
});
```

Call `next(err)` to pass an error to error-handling middleware. In Express 5, rejected promises from async route handlers are forwarded to error handling automatically.

## Common uses

- **Web applications:** Serve pages and application data.
- **REST APIs:** Handle requests for creating, reading, updating, and deleting resources.
- **Middleware-based services:** Add logging, validation, or authentication to request flows.
- **Microservices and gateways:** Build small HTTP services or route traffic between services.
- **Server-side rendering:** Render templates with engines such as EJS, Pug, or Handlebars.
- **Prototyping:** Quickly build and test server-side features.
