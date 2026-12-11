<h1>
  <span class="headline">MEN Stack Debugging</span>
  <span class="subhead">Sessions and Sign In</span>
</h1>

[Back to advanced errors](../README.md) · [Home](../../README.md)

Check middleware order before changing authentication logic. Keep passwords, session secrets and full cookies out of debug logs.

| Find your problem | Go to |
| --- | --- |
| `req.session` or `req.session.user` is undefined | [A04](#a04) |
| `user is not defined` in the navbar, or `user.username` crashes | [A05](#a05) |
| Sign-in loops, `secret option required`, or login disappears after restart | [A06](#a06) |
| `MongoStore.create is not a function` | [A07](#a07) |
| Sign-in or sign-out only takes effect after another refresh | [A08](#a08) |
| A correct password is rejected, or bcrypt reports missing arguments | [A09](#a09) |

---

<a id="a04"></a>

## A04 — `req.session` or `req.session.user` is undefined

**Check:** These are different problems:

| Missing value | Likely cause |
| --- | --- |
| `req.session` | Session middleware did not run before this route |
| `req.session.user` | The request is signed out, or sign-in did not store the user |
| `req.session.user._id` | The session user object does not include `_id` |

**Fix:** In `server.js`, keep this order:

1. `express.urlencoded()` and method override.
2. Your existing `app.use(session(...))` configuration, including its store.
3. `app.use(passUserToView)`.
4. Public authentication routes.
5. Protected resource routes.

```js
app.use('/auth', authController)
app.use('/listings', isSignedIn, listingsController)
```

After a successful password check, store the expected fields:

```js
req.session.user = {
  _id: userInDatabase._id,
  username: userInDatabase.username
}
```

**Confirm:** Sign out and back in to replace an old session. Check the signed-in user's ID without logging their password or full session.

---

<a id="a05"></a>

## A05 — `user is not defined` in the navbar, or `user.username` crashes

**Likely cause:** The view did not receive `user`, or the visitor is signed out.

**Fix:** In `middleware/pass-user-to-view.js`:

```js
const passUserToView = (req, res, next) => {
  res.locals.user = null

  if (req.session.user) {
    res.locals.user = req.session.user
  }

  next()
}

module.exports = passUserToView
```

Register it after session middleware and before routes that render views. In the navbar:

```html
<% if (user) { %>
  <p>Welcome, <%= user.username %></p>
<% } else { %>
  <a href="/auth/sign-in">Sign In</a>
<% } %>
```

**Confirm:** Visit the homepage signed in and signed out. Both should render. A signed-out visitor should never need a `user.username` value.

---

<a id="a06"></a>

## A06 — Sign-in loops, `secret option required`, or login disappears after restart

**Check and fix:**

| Symptom | Check |
| --- | --- |
| `secret option required` | Load `.env` before the session configuration; match `SESSION_SECRET` exactly |
| Immediately sent back to Sign In | Ensure `/auth` is public; only mount `isSignedIn` on protected routes |
| Session lost on server restart | Keep the lesson's MongoDB session store and a stable secret |
| Cookie missing during local testing | Do not use `cookie.secure: true` for the class app running over plain local HTTP |
| Works on one address only | Use the same hostname throughout; `localhost` and `127.0.0.1` do not share host cookies |

Keep the secret private. Use the same configured value across restarts, rather than generating a new one each time.

Check the terminal for session-store connection errors too. If your app uses HTTPS in deployment, keep the cookie settings appropriate to that environment.

**Confirm:** Sign in, refresh, and visit a protected page. With MongoDB session storage working, restart nodemon and repeat before the session expires.

---

<a id="a07"></a>

## A07 — `MongoStore.create is not a function`

**Likely cause:** The import style does not match your installed `connect-mongo` version.

**Check:** In your app folder:

```bash
npm ls connect-mongo
```

**Fix:** Choose the import for that major version:

| Installed version | CommonJS import |
| --- | --- |
| `6.x` | `const { MongoStore } = require('connect-mongo')` |
| `5.x` | `const MongoStore = require('connect-mongo')` |

For a different major version, check its matching [documentation](https://github.com/jdesboeufs/connect-mongo). Do not paste both imports.

Inside your existing session options, the store entry is:

```js
store: MongoStore.create({
  mongoUrl: process.env.MONGODB_URI
})
```

Keep the existing secret, `resave` and `saveUninitialized` options.

**Confirm:** The server starts and a successful sign-in creates a session in MongoDB. Do not remove the store just to hide the import error.

---

<a id="a08"></a>

## A08 — Sign-in or sign-out only takes effect after another refresh

**Likely cause:** The redirect happens before a session-store operation finishes. Check [A04](#a04) and [A06](#a06) first.

**Fix:** After setting `req.session.user`, replace the immediate redirect with:

```js
req.session.save((error) => {
  if (error) {
    console.log('Session save failed:', error.message)
    return res.status(500).send('Could not sign in. Please try again.')
  }

  res.redirect('/listings')
})
```

In the existing Sign Out handler, replace the destroy-and-redirect lines with:

```js
req.session.destroy((error) => {
  if (error) {
    console.log('Session removal failed:', error.message)
    return res.status(500).send('Could not sign out. Please try again.')
  }

  res.redirect('/')
})
```

These methods use callbacks. Adding `await` to them does not replace their callbacks.

**Confirm:** Sign in and sign out several times. The next page should immediately show the correct state.

---

<a id="a09"></a>

## A09 — A correct password is rejected, or bcrypt reports missing arguments

**Likely cause:** The input name, stored password, or comparison is incorrect.

**Fix:** After finding the user, check that the user exists before reading the stored password. In the lesson's sign-in handler:

```js
if (!userInDatabase) {
  return res.send('Login failed. Please try again.')
}

const validPassword = bcrypt.compareSync(
  req.body.password,
  userInDatabase.password
)

if (!validPassword) {
  return res.send('Login failed. Please try again.')
}
```

The first argument is the submitted password. The second is the saved hash. Do not hash the submitted password again and compare the two hashes with `===`.

Check `name="password"` and body-parser order. If an old test account was saved incorrectly, create a new test account through the corrected sign-up form.

**Confirm:** The new account signs in with the correct password and rejects an incorrect one. Do not print either password value.

[Back to advanced errors](../README.md)
