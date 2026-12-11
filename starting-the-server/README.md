<h1>
  <span class="headline">MEN Stack Debugging</span>
  <span class="subhead">Starting the Server</span>
</h1>

[Back to regular errors](../README.md) · [Home](../../README.md)

Use this page when the app will not start, or the browser cannot reach it.

| Find your problem | Go to |
| --- | --- |
| `Cannot find module` or npm cannot find `package.json` | [R01](#r01) |
| `nodemon: command not found` | [R02](#r02) |
| `EADDRINUSE: address already in use` | [R03](#r03) |
| `SyntaxError`, `ReferenceError` or `app crashed` | [R04](#r04) |
| `require is not defined in ES module scope` | [R05](#r05) |

---

<a id="r01"></a>

## R01 — `Cannot find module` or npm cannot find `package.json`

**What it means:** Node cannot find a package or local file. You may also be in the wrong folder.

**Check and fix:** Run these commands in Git Bash or the macOS terminal:

```bash
pwd
ls
```

You should see your app's `server.js` and `package.json`. If you see a folder containing them, use `cd` to enter it.

| Missing item | Fix |
| --- | --- |
| A package already listed in `package.json` | Run `npm install` |
| `express`, which is not listed yet | Run `npm install express` |
| `./models/fruit.js` | Check the path, spelling and capital letters |
| `server.js` | Check the filename and current folder |

Local files need `./` or `../`. Packages do not:

```js
const express = require('express')
const Fruit = require('./models/fruit.js')
```

**Confirm:** Run `npx nodemon server.js`. The missing-module error should be gone.

---

<a id="r02"></a>

## R02 — `nodemon: command not found`

**What it means:** Your terminal cannot find a global nodemon command.

**Fix:** Install nodemon in your app, then run it through `npx`:

```bash
npm install --save-dev nodemon
npx nodemon server.js
```

Run these commands in your **app folder**, not in this reference repo.

If the terminal also cannot find `node` or `npm`, check the Node installation from setup and reopen the terminal.

**Confirm:** Save a change to `server.js`. Nodemon should restart the app.

---

<a id="r03"></a>

## R03 — `EADDRINUSE: address already in use`

**What it means:** Another process is already using your app's port.

**Fix:** Check your open terminal tabs. Stop the previous server with **Ctrl+C**, then start the app once:

```bash
npx nodemon server.js
```

Also search `server.js` for `app.listen`. Your app should only start listening once.

If you need both apps running, change one app's port:

```js
app.listen(3001, () => {
  console.log('Listening on port 3001')
})
```

**Confirm:** Open the matching address: `http://localhost:3001` in this example.

---

<a id="r04"></a>

## R04 — `SyntaxError`, `ReferenceError` or `app crashed`

**What it means:** `app crashed` is the result. Read the error **above it** to find the cause.

| Message | First check |
| --- | --- |
| `Unexpected token` | A missing comma, quote, parenthesis or brace; also check the line above |
| `Unexpected end of input` | A closing brace or parenthesis is missing |
| `Fruit is not defined` | Import the model before the routes that use it |
| `Cannot access ... before initialization` | A `const` or `let` is used before it is declared |
| `Identifier ... has already been declared` | The same `const` was pasted into the same scope twice |

**Fix:** Read the first error and the first file location that belongs to your app. Match the variable's spelling and capital letters.

```js
const Fruit = require('./models/fruit.js')
```

**Confirm:** Save the file. Wait for nodemon to restart successfully before refreshing the browser.

---

<a id="r05"></a>

## R05 — `require is not defined in ES module scope`

**What it means:** Node is treating the file as an ES module, but our lesson uses CommonJS: `require()` and `module.exports`.

**Fix:** In this course app, check `package.json`. If it contains `"type": "module"`, change that value to `"commonjs"`. Keep the rest of the file.

Also use the filename `server.js`, not `server.mjs`.

**Confirm:** Restart with `npx nodemon server.js`. Your existing `require()` lines should run.

[Back to regular errors](../README.md)
