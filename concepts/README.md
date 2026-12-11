<h1>
  <span class="headline">MEN Stack Debugging</span>
  <span class="subhead">Find the Cause</span>
</h1>


**Learning objective:** Use one error message and one small check to choose a likely fix.

Submitting a form involves several steps. The form sends a request, Express chooses a route, the route uses the database, and EJS builds the page. A problem at one step can appear at a later step.

## Start here

1. **Repeat the action once.** Note the page and button involved.
2. **Read the first relevant error.** Check the terminal as well as the browser.
3. **Find your file.** In the stack trace, look for the first location in your own code rather than `node_modules`.
4. **Make one small change.** Use the matching entry in this reference.
5. **Repeat the same action.** Check that the fix worked before making another change.

> 💡 `app crashed` tells us the app stopped. The useful error is usually above that line.

## Where to look

| What you see | Start with |
| --- | --- |
| Browser cannot connect | Terminal: did the server start, and is the port correct? |
| `Cannot GET` or `Cannot POST` | Route method and URL |
| Form values missing | Form names, parser and `req.body` |
| Database error | Terminal and the named schema field or connection |
| EJS error | The named view and the data passed by its route |
| Page looks wrong without an error | Saved values, view names and file URLs |

**Server logs** from `server.js` and controllers appear in the terminal. **Browser logs** from client-side scripts appear in the browser's developer console. EJS runs on the server in these apps.

## Use a small log

Inside the route you expect to run:

```js
console.log('Show route reached')
console.log('Fruit ID:', req.params.fruitId)
```

If the first message never appears, fix the request or route before changing the query.

For a Fruits form, temporarily log `req.body` to see the submitted fields. For authentication forms, inspect only the specific non-secret field you need. Never share passwords, cookies, session secrets or connection strings.

Remove temporary logs after confirming the fix.

## Read the message precisely

| Message | What it tells you |
| --- | --- |
| `fruit is not defined` | No variable named `fruit` is available here |
| `Cannot read properties of undefined` | A value was not provided or a property name is wrong |
| `Cannot read properties of null` | A value is explicitly empty; a single-document query may have found nothing |
| `... is not a function` | The value exists, but does not have the function you tried to call |
| `SyntaxError` | JavaScript or EJS could not understand the code |

Error wording varies by package version. Match the meaning as well as the exact text.

## Use snippets in their stated location

A snippet may be one line, a schema property, or a complete route. Read its file and placement instructions before pasting it. Replace the relevant code instead of adding a duplicate route or a second response.

[Home](../README.md)
