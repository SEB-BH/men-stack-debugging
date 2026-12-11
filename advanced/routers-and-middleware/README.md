<h1>
  <span class="headline">MEN Stack Debugging</span>
  <span class="subhead">Routers and Middleware</span>
</h1>

[Back to advanced errors](../README.md) · [Home](../../README.md)

These examples use Open House: `server.js` mounts the router exported by `controllers/listings.js`.

| Find your problem | Go to |
| --- | --- |
| Listing routes stopped working after moving them to a controller | [A01](#a01) |
| `Router.use() requires a middleware function` or `argument handler must be a function` | [A02](#a02) |
| Every request hangs after adding middleware | [A03](#a03) |

---

<a id="a01"></a>

## A01 — Listing routes stopped working after moving them to a controller

**Likely cause:** The mount path was repeated or left out.

**Fix:** In `server.js`:

```js
app.use('/listings', isSignedIn, listingsController)
```

Inside `controllers/listings.js`, the router paths start **after** `/listings`:

| Router path | Full URL |
| --- | --- |
| `router.get('/', ...)` | `GET /listings` |
| `router.get('/new', ...)` | `GET /listings/new` |
| `router.get('/:listingId', ...)` | `GET /listings/:listingId` |
| `router.put('/:listingId', ...)` | `PUT /listings/:listingId` |

`router.get('/listings', ...)` would produce `/listings/listings` with this mount.

Links, form actions and redirects still use the **full URL**, such as `/listings`. Keep `/new` above `/:listingId` in the controller.

**Confirm:** Sign in, then open Index, New and Show. Check a temporary log in each matching router handler.

---

<a id="a02"></a>

## A02 — `Router.use() requires a middleware function` or `argument handler must be a function`

**Likely cause:** An import is an object or `undefined` instead of a router or middleware function.

**Fix:** The course's controller exports the router itself:

```js
// controllers/listings.js — beginning of file
const express = require('express')
const router = express.Router()

// Routes go between these declarations and the export

// controllers/listings.js — end of file
module.exports = router
```

In `server.js`:

```js
const listingsController = require('./controllers/listings.js')
app.use('/listings', isSignedIn, listingsController)
```

Use `module.exports`, with the final `s`. Do not call `listingsController()` when mounting this router. Check the export of `isSignedIn` too.

**Confirm:** The server starts. A request to `/listings` reaches the router after sign-in.

---

<a id="a03"></a>

## A03 — Every request hangs after adding middleware

**Likely cause:** The middleware neither sends a response nor calls `next()`.

**Fix:** A path through middleware must do one of those things:

```js
const isSignedIn = (req, res, next) => {
  if (req.session.user) {
    return next()
  }

  res.redirect('/auth/sign-in')
}

module.exports = isSignedIn
```

`next()` passes control to the next handler. `return` prevents the signed-in request from also reaching the redirect.

Keep session middleware before this middleware. Middleware that sets `res.locals` also needs `next()` after setting its values.

**Confirm:** Signed-in users reach Listings. Signed-out users reach Sign In. Neither request stays loading.

[Back to advanced errors](../README.md)
