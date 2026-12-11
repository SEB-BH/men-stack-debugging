<h1>
  <span class="headline">MEN Stack Debugging</span>
  <span class="subhead">Starting the Server</span>
</h1>

[Back to regular errors](../README.md) · [Home](../../README.md)

Use this page when the app will not start, or the browser cannot reach it.

| Find your problem | Go to |
| --- | --- |
| `Cannot find module 'express'`| [R01](#r01) |
| `Cannot find module 'morgan'` | [R02](#r02) |
| `clean exit` or `EADDRINUSE: address already in use` | [R03](#r03) |
| `SyntaxError`, `ReferenceError` or `app crashed` | [R04](#r04) |

<!-- | `require is not defined in ES module scope` | [R05](#r05) | -->
---

<a id="r01"></a>

## R01 — `Cannot find module 'express'`

![cannot-find-express](./assets/cannot-find-module-express.png)

**What it means:** Node cannot find a package or local file. You may also be in the wrong folder.

| Missing item | Fix |
| --- | --- |
| `express`, which is not listed yet | Run `npm install express` |

Check your `package.json` to confirm the package was installed:

![package-json](./assets/package-json.png)

---

<a id="r02"></a>

— `Cannot find module 'morgan'` or npm cannot find `package.json`

![cannot-find-morgan](./assets/cannot-find-module-morgan.png)

**What it means:** Node cannot find a package or local file. You may also be in the wrong folder.

| Missing item | Fix |
| --- | --- |
| `morgan`, which is not listed yet | Run `npm install morgan` |

Check your `package.json` to confirm the package was installed:

![package-json](./assets/package-json.png)

---

<a id="r03"></a>

## R03 — `clean exit` or `EADDRINUSE: address already in use`

![clean-exit](./assets/clean-exit.png)

**What it means:** Another process is already using your app's port.

**Fix:** Check your open terminal tabs. Stop the previous server with **Ctrl+C**.  You can also use this command to close previous labs/lectures running on port 3000: `npx kill-port 3000`

If you need both apps running, change one app's port:

```js
app.listen(3001, () => {
  console.log('Listening on port 3001')
})
```

Open the matching address: `http://localhost:3001` in this example.

---

<a id="r04"></a>

## R04 — `SyntaxError`, `ReferenceError` or `app crashed`

![syntax-error](./assets/syntax-error.png)

**What it means:** `app crashed` is the result. Read the error **above it** to find the cause.

| Message | First check |
| --- | --- |
| `Unexpected token` | A missing comma, quote, parenthesis or brace; also check the line above |
| `Unexpected end of input` | A closing brace or parenthesis is missing |
| `Fruit is not defined` | Import the model before the routes that use it |
| `Cannot access ... before initialization` | A `const` or `let` is used before it is declared |
| `Identifier ... has already been declared` | The same `const` was used twice |

**Fix:** Read the first error and the first file location that belongs to your app. Match the variable's spelling and capital letters.

<!-- ---

<a id="r05"></a>

## R05 — `require is not defined in ES module scope`

**What it means:** Node is treating the file as an ES module, but our lesson uses CommonJS: `require()` and `module.exports`.

**Fix:** In this course app, check `package.json`. If it contains `"type": "module"`, change that value to `"commonjs"`. Keep the rest of the file.

Also use the filename `server.js`, not `server.mjs`.

**Confirm:** Restart with `npx nodemon server.js`. Your existing `require()` lines should run.

[Back to regular errors](../README.md) -->
