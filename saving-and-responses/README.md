<h1>
  <span class="headline">MEN Stack Debugging</span>
  <span class="subhead">Saving and Responses</span>
</h1>

[Back to regular errors](../README.md) · [Home](../../README.md)

Use this page when the correct route runs, but the request never finishes or the saved result looks wrong.

| Find your problem | Go to |
| --- | --- |
| The page loads forever, or a database change is unfinished | [R26](#r26) |
| `Cannot set headers after they are sent` | [R27](#r27) |
| I changed the code or data, but nothing changed on the page | [R28](#r28) |

---

<a id="r26"></a>

## R26 — The page loads forever, or a database change is unfinished

**Check:** Add a log at the start of the route. If it never appears, check the method and URL first.

**Fix:** Wait for the database operation and send one response afterward:

```js
app.post('/fruits', async (req, res) => {
  if (req.body.isReadyToEat === 'on') {
    req.body.isReadyToEat = true
  } else {
    req.body.isReadyToEat = false
  }

  await Fruit.create(req.body)
  res.redirect('/fruits')
})
```

Replace the existing Create route with this pattern. A `console.log()` alone does not send a response.

If you use `await`, the route callback must be `async`. For update and delete queries, forgetting `await` can also mean the query is never executed.

If an error appears before the response, fix that error first. If the database operation waits and times out, use [R21](../mongodb-and-mongoose/README.md#r21).

**Confirm:** Submit once. The browser should navigate to Index and the database should contain one new fruit.

---

<a id="r27"></a>

## R27 — `Cannot set headers after they are sent`

**What it means:** Your code tried to respond to the same request more than once.

**Check:** Search the route for `res.send`, `res.render` and `res.redirect`.

**Fix:** Remove temporary responses such as `res.send(req.body)` when you restore the final redirect. Stop after an early response:

```js
if (!fruit) {
  return res.status(404).send('Fruit not found')
}

res.render('fruits/show.ejs', { fruit: fruit })
```

This snippet belongs after the fruit query inside the route. `return` stops the function. Without it, JavaScript can continue to the render call.

Use `console.log()` for debugging data when the route already has a response.

**Confirm:** Test both a found fruit and a missing fruit. Each request should receive exactly one response.

---

<a id="r28"></a>

## R28 — I changed the code or data, but nothing changed on the page

**Check and fix one item at a time:**

| Check | What to do |
| --- | --- |
| Unsaved file | Save it; wait for nodemon to restart |
| Wrong app or port | Check `pwd`, terminal startup message and browser URL |
| Duplicate route | Search the method and path; edit the route Express reaches first |
| Old temporary array | Confirm Index reads `await Fruit.find({})`, not the earlier `fruits` array |
| Wrong database | Compare the database name in the app and Compass |
| Update call | Check `await Fruit.findByIdAndUpdate(req.params.fruitId, req.body)` |
| Old response | Remove a temporary `res.send()` that ends the request early |
| CSS cache | Open the stylesheet URL and refresh it |

Add a temporary route log:

```js
console.log('Update route reached:', req.params.fruitId)
```

For a PUT route, check both the ID and the submitted fruit fields. Do not use this logging approach for passwords.

**Confirm:** Change a test fruit's name to something easy to identify, such as `Mango - updated`. Check the database first, then reopen Show.

[Back to regular errors](../README.md)
