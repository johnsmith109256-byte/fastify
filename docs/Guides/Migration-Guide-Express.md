# Migration Guide: Express to Fastify

This guide helps developers migrate an existing Express application to
Fastify. It covers common patterns side by side, highlighting the
differences and providing equivalent Fastify code for each.

Fastify is designed around a plugin-based architecture, built-in
validation and serialization, and a powerful hook system. While many
Express concepts have direct counterparts in Fastify, some patterns
require a different approach.

## Table of Contents

- [Installing Fastify](#installing-fastify)
- [Basic Server Setup](#basic-server-setup)
- [Routing](#routing)
  - [Route Methods](#route-methods)
  - [Route Parameters](#route-parameters)
  - [Wildcard Routes](#wildcard-routes)
- [Request and Reply](#request-and-reply)
  - [Accessing Request Data](#accessing-request-data)
  - [Sending Responses](#sending-responses)
  - [Status Codes and Headers](#status-codes-and-headers)
  - [Redirects](#redirects)
- [Middleware vs Hooks and Plugins](#middleware-vs-hooks-and-plugins)
  - [Application-Level Middleware](#application-level-middleware)
  - [Route-Level Middleware](#route-level-middleware)
  - [Using Existing Express Middleware](#using-existing-express-middleware)
- [Error Handling](#error-handling)
- [Route Organization](#route-organization)
  - [Express Router to Fastify Plugins](#express-router-to-fastify-plugins)
  - [Route Prefixing](#route-prefixing)
- [Request Validation](#request-validation)
- [Serving Static Files](#serving-static-files)
- [Template Rendering](#template-rendering)
- [Parsing Request Bodies](#parsing-request-bodies)
- [CORS](#cors)
- [Logging](#logging)
- [Testing](#testing)
- [TypeScript](#typescript)
- [Common Gotchas](#common-gotchas)

## Installing Fastify

Remove Express and install Fastify:

```sh
npm remove express
npm i fastify
```

## Basic Server Setup

**Express:**

```js
const express = require('express')
const app = express()

app.get('/', (req, res) => {
  res.json({ hello: 'world' })
})

app.listen(3000, () => {
  console.log('Server listening on port 3000')
})
```

**Fastify:**

```js
const fastify = require('fastify')({ logger: true })

fastify.get('/', async (request, reply) => {
  return { hello: 'world' }
})

fastify.listen({ port: 3000 }, (err) => {
  if (err) {
    fastify.log.error(err)
    process.exit(1)
  }
})
```

Key differences:
- Fastify has a built-in logger (powered by
  [Pino](https://github.com/pinojs/pino)), enabled by passing
  `{ logger: true }` at instantiation.
- Route handlers can return values directly instead of calling
  `reply.send()`. Fastify automatically serializes the return value.
- The `listen` method accepts an options object with `port` and
  optional `host`.

## Routing

### Route Methods

Express and Fastify support the same HTTP method shorthands:

**Express:**

```js
app.get('/path', handler)
app.post('/path', handler)
app.put('/path', handler)
app.delete('/path', handler)
app.patch('/path', handler)
```

**Fastify:**

```js
fastify.get('/path', handler)
fastify.post('/path', handler)
fastify.put('/path', handler)
fastify.delete('/path', handler)
fastify.patch('/path', handler)
```

Fastify also supports the full route declaration for advanced options:

```js
fastify.route({
  method: 'GET',
  url: '/path',
  schema: {
    response: {
      200: {
        type: 'object',
        properties: {
          message: { type: 'string' }
        }
      }
    }
  },
  handler: async (request, reply) => {
    return { message: 'hello' }
  }
})
```

### Route Parameters

**Express:**

```js
app.get('/users/:id', (req, res) => {
  res.json({ userId: req.params.id })
})
```

**Fastify:**

```js
fastify.get('/users/:id', async (request, reply) => {
  return { userId: request.params.id }
})
```

### Wildcard Routes

**Express:**

```js
app.get('/pages/*', (req, res) => {
  res.send('Wildcard route')
})
```

**Fastify:**

```js
fastify.get('/pages/*', async (request, reply) => {
  return 'Wildcard route'
})
```

## Request and Reply

In Express, the handler receives `(req, res)`. In Fastify, the handler
receives `(request, reply)`, which wrap the native Node.js objects
with additional functionality.

### Accessing Request Data

| Express           | Fastify              |
|:------------------|:---------------------|
| `req.params`      | `request.params`     |
| `req.query`       | `request.query`      |
| `req.body`        | `request.body`       |
| `req.headers`     | `request.headers`    |
| `req.ip`          | `request.ip`         |
| `req.hostname`    | `request.hostname`   |
| `req.method`      | `request.method`     |
| `req.url`         | `request.url`        |

To access the raw Node.js `IncomingMessage`, use `request.raw`.

### Sending Responses

**Express:**

```js
res.json({ key: 'value' })
res.send('text response')
res.status(201).json({ created: true })
```

**Fastify:**

```js
// Return a value directly (recommended)
return { key: 'value' }
return 'text response'

// Or use reply methods
reply.code(201).send({ created: true })
```

In Fastify, returning a value from an `async` handler is equivalent
to calling `reply.send()`. Do not do both — this results in
`FST_ERR_REP_ALREADY_SENT`.

### Status Codes and Headers

**Express:**

```js
res.status(201)
res.set('X-Custom-Header', 'value')
res.type('text/html')
```

**Fastify:**

```js
reply.code(201)
reply.header('X-Custom-Header', 'value')
reply.type('text/html')
```

These methods are chainable:

```js
reply.code(201).header('X-Custom-Header', 'value').send(data)
```

### Redirects

**Express:**

```js
res.redirect('/new-location')
res.redirect(301, '/permanent-location')
```

**Fastify:**

```js
reply.redirect('/new-location')
reply.redirect('/permanent-location', 301)
```

> ℹ️ Note:
> In Fastify, the status code is the second argument to `redirect()`,
> not the first.

## Middleware vs Hooks and Plugins

Express relies heavily on middleware. Fastify uses
[hooks](../Reference/Hooks.md) and
[plugins](../Reference/Plugins.md) instead.

### Application-Level Middleware

**Express** — logging every request:

```js
app.use((req, res, next) => {
  console.log(`${req.method} ${req.url}`)
  next()
})
```

**Fastify** — using the `onRequest` hook:

```js
fastify.addHook('onRequest', async (request, reply) => {
  request.log.info(
    { url: request.url, method: request.method },
    'incoming request'
  )
})
```

Fastify provides hooks at different lifecycle stages. Choose the hook
that matches when you need to run your logic:

| Express Middleware Purpose | Fastify Hook                         |
|:---------------------------|:-------------------------------------|
| Before any processing      | `onRequest`                          |
| Before body parsing        | `preParsing`                         |
| After parsing, pre-handler | `preValidation` or `preHandler`      |
| Modify response before send| `onSend` or `preSerialization`       |
| After response is sent     | `onResponse`                         |

For more details, see the [Hooks](../Reference/Hooks.md) and
[Lifecycle](../Reference/Lifecycle.md) reference documentation.

### Route-Level Middleware

**Express:**

```js
const authenticate = (req, res, next) => {
  if (!req.headers.authorization) {
    return res.status(401).json({ error: 'Unauthorized' })
  }
  next()
}

app.get('/protected', authenticate, (req, res) => {
  res.json({ data: 'secret' })
})
```

**Fastify** — using a route-level `preHandler` hook:

```js
const authenticate = async (request, reply) => {
  if (!request.headers.authorization) {
    reply.code(401).send({ error: 'Unauthorized' })
  }
}

fastify.get('/protected', {
  preHandler: authenticate
}, async (request, reply) => {
  return { data: 'secret' }
})
```

### Using Existing Express Middleware

To reuse existing Express middleware during migration, register
[`@fastify/express`](https://github.com/fastify/fastify-express) or
[`@fastify/middie`](https://github.com/fastify/middie):

```sh
npm i @fastify/express
```

```js
await fastify.register(require('@fastify/express'))
fastify.use(require('cors')())
fastify.use(require('helmet')())
```

This approach is useful for incremental migration. Over time, replace
Express middleware with native Fastify alternatives for better
performance. See the [Middleware](../Reference/Middleware.md) reference
for more details.

## Error Handling

**Express:**

```js
// Error-handling middleware (four arguments)
app.use((err, req, res, next) => {
  console.error(err.stack)
  res.status(500).json({ error: 'Internal Server Error' })
})
```

**Fastify:**

```js
fastify.setErrorHandler((error, request, reply) => {
  request.log.error(error)
  reply.code(500).send({ error: 'Internal Server Error' })
})
```

To throw errors in route handlers:

**Express:**

```js
app.get('/item/:id', (req, res, next) => {
  const item = findItem(req.params.id)
  if (!item) {
    const err = new Error('Not Found')
    err.status = 404
    return next(err)
  }
  res.json(item)
})
```

**Fastify:**

```js
fastify.get('/item/:id', async (request, reply) => {
  const item = findItem(request.params.id)
  if (!item) {
    reply.code(404)
    throw new Error('Not Found')
  }
  return item
})
```

In Fastify, throwing an error in an `async` handler automatically
invokes the error handler. There is no need for a `next` callback.

For more details, see the [Errors](../Reference/Errors.md) reference.

## Route Organization

### Express Router to Fastify Plugins

In Express, `Router` organizes routes into modules. In Fastify, use
[plugins](../Reference/Plugins.md) instead.

**Express:**

```js
// routes/users.js
const router = require('express').Router()

router.get('/', (req, res) => {
  res.json([{ name: 'Alice' }])
})

router.get('/:id', (req, res) => {
  res.json({ name: 'Alice' })
})

module.exports = router

// app.js
app.use('/users', require('./routes/users'))
```

**Fastify:**

```js
// routes/users.js
async function userRoutes(fastify, options) {
  fastify.get('/', async (request, reply) => {
    return [{ name: 'Alice' }]
  })

  fastify.get('/:id', async (request, reply) => {
    return { name: 'Alice' }
  })
}

module.exports = userRoutes

// app.js
fastify.register(require('./routes/users'), {
  prefix: '/users'
})
```

Each plugin receives its own encapsulated Fastify instance. This means
decorators and hooks registered inside a plugin do not leak to
sibling plugins or the parent scope. See the
[Encapsulation](../Reference/Encapsulation.md) reference for details.

### Route Prefixing

**Express:**

```js
app.use('/api/v1', require('./routes/v1'))
```

**Fastify:**

```js
fastify.register(require('./routes/v1'), {
  prefix: '/api/v1'
})
```

## Request Validation

Express typically relies on third-party libraries for validation.
Fastify has built-in schema-based validation using
[JSON Schema](https://json-schema.org/).

**Express** (using a validation library):

```js
const { body, validationResult } = require('express-validator')

app.post('/users',
  body('name').isString().notEmpty(),
  body('email').isEmail(),
  (req, res) => {
    const errors = validationResult(req)
    if (!errors.isEmpty()) {
      return res.status(400).json({
        errors: errors.array()
      })
    }
    res.json({ success: true })
  }
)
```

**Fastify** (using built-in JSON Schema validation):

```js
fastify.post('/users', {
  schema: {
    body: {
      type: 'object',
      required: ['name', 'email'],
      properties: {
        name: { type: 'string', minLength: 1 },
        email: { type: 'string', format: 'email' }
      }
    }
  }
}, async (request, reply) => {
  return { success: true }
})
```

When validation fails, Fastify automatically returns a `400` response
with details about the validation error. No additional code is needed.

Adding a response schema also improves performance — Fastify uses
[`fast-json-stringify`](https://github.com/fastify/fast-json-stringify)
to serialize responses up to 2-3x faster than `JSON.stringify`.

For more details, see the
[Validation and Serialization](../Reference/Validation-and-Serialization.md)
reference.

## Serving Static Files

**Express:**

```js
const path = require('node:path')
app.use(express.static(path.join(__dirname, 'public')))
```

**Fastify** (using
[`@fastify/static`](https://github.com/fastify/fastify-static)):

```sh
npm i @fastify/static
```

```js
const path = require('node:path')

fastify.register(require('@fastify/static'), {
  root: path.join(__dirname, 'public')
})
```

## Template Rendering

**Express:**

```js
app.set('view engine', 'ejs')
app.set('views', './views')

app.get('/', (req, res) => {
  res.render('index', { title: 'Home' })
})
```

**Fastify** (using
[`@fastify/view`](https://github.com/fastify/point-of-view)):

```sh
npm i @fastify/view ejs
```

```js
fastify.register(require('@fastify/view'), {
  engine: { ejs: require('ejs') },
  root: './views'
})

fastify.get('/', async (request, reply) => {
  return reply.view('index.ejs', { title: 'Home' })
})
```

## Parsing Request Bodies

Express requires `express.json()` and `express.urlencoded()`
middleware. Fastify parses JSON and plain text request bodies by
default.

**Express:**

```js
app.use(express.json())
app.use(express.urlencoded({ extended: true }))
```

**Fastify:**

```js
// JSON parsing is built in — no configuration needed.

// For URL-encoded bodies, install @fastify/formbody:
// npm i @fastify/formbody
fastify.register(require('@fastify/formbody'))
```

## CORS

**Express** (using the `cors` package):

```js
const cors = require('cors')
app.use(cors({ origin: 'https://example.com' }))
```

**Fastify** (using
[`@fastify/cors`](https://github.com/fastify/fastify-cors)):

```sh
npm i @fastify/cors
```

```js
fastify.register(require('@fastify/cors'), {
  origin: 'https://example.com'
})
```

## Logging

Express does not include a logger. Fastify includes
[Pino](https://github.com/pinojs/pino), a fast, low-overhead JSON
logger.

**Express** (using morgan):

```js
const morgan = require('morgan')
app.use(morgan('combined'))
```

**Fastify:**

```js
// Enable the built-in logger at instantiation
const fastify = require('fastify')({
  logger: true
})

// Use the logger in route handlers
fastify.get('/', async (request, reply) => {
  request.log.info('Processing request')
  return { hello: 'world' }
})
```

The logger supports configurable log levels and custom serializers.
See the [Logging](../Reference/Logging.md) reference for details.

## Testing

Express typically requires starting the server and making HTTP
requests. Fastify provides a built-in `inject` method for testing
without binding to a port.

**Express** (using supertest):

```js
const request = require('supertest')
const app = require('./app')

describe('GET /', () => {
  it('responds with json', async () => {
    const response = await request(app)
      .get('/')
      .expect(200)
    assert.deepStrictEqual(
      response.body,
      { hello: 'world' }
    )
  })
})
```

**Fastify** (using `fastify.inject()`):

```js
const build = require('./app')

describe('GET /', () => {
  it('responds with json', async () => {
    const app = build()
    const response = await app.inject({
      method: 'GET',
      url: '/'
    })
    assert.strictEqual(response.statusCode, 200)
    assert.deepStrictEqual(
      JSON.parse(response.payload),
      { hello: 'world' }
    )
  })
})
```

There is no need to install a test-specific HTTP library. The `inject`
method simulates HTTP requests internally. See the
[Testing](./Testing.md) guide for more details.

## TypeScript

Express TypeScript support requires `@types/express`. Fastify ships
with built-in TypeScript declarations.

**Express:**

```ts
import express, {
  Request,
  Response
} from 'express'

const app = express()

app.get('/', (req: Request, res: Response) => {
  res.json({ hello: 'world' })
})
```

**Fastify:**

```ts
import Fastify from 'fastify'

const fastify = Fastify({ logger: true })

fastify.get('/', async (request, reply) => {
  return { hello: 'world' }
})
```

Fastify also supports
[Type Providers](../Reference/Type-Providers.md) for automatic type
inference from your validation schemas. This eliminates the need for
manual type annotations on request properties. See the
[TypeScript](../Reference/TypeScript.md) reference for details.

## Common Gotchas

1. **Do not mix `return` and `reply.send()`** in async handlers.
   Use one or the other. Using both causes
   `FST_ERR_REP_ALREADY_SENT`.

2. **Fastify is not middleware-based.** Instead of chaining middleware,
   use hooks (`onRequest`, `preHandler`, etc.) or encapsulate logic
   in plugins.

3. **`reply.send()` does not end handler execution.** Unlike
   `res.end()` in Express, calling `reply.send()` does not stop the
   handler from running. Use `return` after `reply.send()` to exit
   the handler.

4. **Plugins are encapsulated by default.** Decorators and hooks
   registered inside a plugin do not affect sibling or parent scopes.
   To share a plugin globally, wrap it with
   [`fastify-plugin`](https://github.com/fastify/fastify-plugin).

5. **JSON Schema is required for `body`, `querystring`, `params`,
   and `response` schemas.** In Fastify v5, you must provide a
   complete JSON Schema object with the `type` property. Shorthand
   schemas are not supported.

6. **`request.body` is available by default for JSON.** Unlike
   Express, you do not need to register a body parser for JSON. For
   other content types, register the appropriate parser plugin
   (for example,
   [`@fastify/formbody`](https://github.com/fastify/formbody)
   for URL-encoded bodies).
