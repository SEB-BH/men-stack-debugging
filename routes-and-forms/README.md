<h1>
  <span class="headline">MEN Stack Debugging</span>
  <span class="subhead">Routes and Forms</span>
</h1>

[Back to regular errors](../README.md) · [Home](../../README.md)

Compare the request method, URL and form field names before changing the database code.

| Find your problem | Go to |
| --- | --- |
| `Cannot GET /...` or `Cannot POST /...` | [R06](#r06) |
| `req.body` is undefined or empty | [R07](#r07) |
| One form field is missing or undefined | [R08](#r08) |
| `req.params.fruitId` is undefined | [R09](#r09) |
| `Cast to ObjectId failed` with the value `new` | [R10](#r10) |
| Edit or Delete sends POST, or does nothing | [R11](#r11) |
| Checkbox fails to save, stays true or is always checked | [R12](#r12) |

---

<a id="r06"></a>

## R06 — `Cannot GET /...` or `Cannot POST /...`

**What it means:** The server received the request, but no matching route sent a response.

**Fix:** Match both the **method** and the **path**:

| Browser action | Request | Matching route |
| --- | --- | --- |
| Open the New page | `GET /fruits/new` | `app.get('/fruits/new', ...)` |
| Submit the New form | `POST /fruits` | `app.post('/fruits', ...)` |

```html
<form action="/fruits" method="POST">
  <label for="name">Fruit name:</label>
  <input type="text" id="name" name="name">
  <button type="submit">Add Fruit</button>
</form>
```

Typing a URL into the address bar sends **GET**. It cannot test a POST route.

Check the leading `/`, plural `fruits`, and whether you saved the route. For Update and Delete, see [R11](#r11).

**Confirm:** Add `console.log('Create route reached')` inside the intended route. Submit the form and check the terminal.

---

<a id="r07"></a>

## R07 — `req.body` is undefined or empty

**Likely cause:** The form parser is missing, appears below the route, or the form is sending GET.

**Fix:** Put the parser **before** your routes:

```js
app.use(express.urlencoded({ extended: false }))
```

Check that the form uses `method="POST"`. Add this temporary log inside the receiving route:

```js
console.log('Submitted form:', req.body)
```

If the body is an object but one field is missing, use [R08](#r08). If all fields are missing, check their `name` attributes too.

`express.urlencoded()` handles our normal HTML forms. `express.json()` alone does not parse them.

**Confirm:** Submit a fruit form. The terminal should show its field names and values.

---

<a id="r08"></a>

## R08 — One form field is missing or undefined

**Likely cause:** Its `name` is missing or different from the property your route reads.

**Fix:** Match these names exactly:

```html
<label for="name">Fruit name:</label>
<input type="text" id="name" name="name">
```

```js
console.log(req.body.name)
```

`id` connects the label to the input. **`name` becomes the key in `req.body`.**

Also check that the input is inside the submitted form and is not `disabled`. Disabled inputs are not submitted. An unchecked checkbox is normally omitted too; see [R12](#r12).

**Confirm:** Enter `Mango`, submit, and check that `req.body.name` is `Mango`.

---

<a id="r09"></a>

## R09 — `req.params.fruitId` is undefined

**Likely cause:** The route parameter and the property name do not match.

**Fix:** Use the same name in both places:

```js
app.get('/fruits/:fruitId', (req, res) => {
  console.log(req.params.fruitId)
  res.send(req.params.fruitId)
})
```

This is a **temporary replacement** for the Show route. Do not add a second Show route below the first one.

| Value | Read it from |
| --- | --- |
| ID in `/fruits/:fruitId` | `req.params.fruitId` |
| Search text in `/fruits?search=mango` | `req.query.search` |
| Submitted input named `name` | `req.body.name` |

**Confirm:** Click a fruit's Show link. The displayed ID should match the URL. Restore the database version of the route afterward.

---

<a id="r10"></a>

## R10 — `Cast to ObjectId failed` with the value `new`

**Likely cause:** Express reached `/fruits/:fruitId` before `/fruits/new`. It treated `new` as an ID.

**Fix:** Put the New route **above** the Show route:

```js
app.get('/fruits/new', (req, res) => {
  res.render('fruits/new.ejs')
})

app.get('/fruits/:fruitId', async (req, res) => {
  const fruit = await Fruit.findById(req.params.fruitId)
  res.render('fruits/show.ejs', { fruit: fruit })
})
```

These are the two existing routes, in the correct order. Replace or move them; do not duplicate them.

**Confirm:** `/fruits/new` opens the form. A fruit's Show link still opens that fruit. Other invalid IDs are covered in [R22](../mongodb-and-mongoose/README.md#r22).

---

<a id="r11"></a>

## R11 — Edit or Delete sends POST, or does nothing

**Likely cause:** Method override is missing or the form and route disagree.

**Fix:** In `server.js`, import the package and register it before the routes:

```js
const methodOverride = require('method-override')

app.use(methodOverride('_method'))
```

The Delete form in `views/fruits/show.ejs` should be:

```html
<form action="/fruits/<%= fruit._id %>?_method=DELETE" method="POST">
  <button type="submit">Delete Fruit</button>
</form>
```

| Operation | Form method | Action suffix | Express route |
| --- | --- | --- | --- |
| Update | `POST` | `?_method=PUT` | `app.put('/fruits/:fruitId', ...)` |
| Delete | `POST` | `?_method=DELETE` | `app.delete('/fruits/:fruitId', ...)` |

Do not use `method="DELETE"` in an HTML form. Keep the Delete form separate from the Edit form; forms cannot be nested.

The browser's Network tab still shows POST. Method override changes how **Express** handles it.

**Confirm:** Log inside the PUT or DELETE route. Use a test fruit, then check that exactly that fruit changes or disappears.

---

<a id="r12"></a>

## R12 — Checkbox fails to save, stays true or is always checked

**What happens:** Our checkbox sends `'on'` when checked and sends no field when unchecked.

**Fix:** Convert it **before saving**, in both the Create and Update routes:

```js
if (req.body.isReadyToEat === 'on') {
  req.body.isReadyToEat = true
} else {
  req.body.isReadyToEat = false
}
```

This assumes the form has no custom `value` on the checkbox. Keep its name consistent:

```html
<input type="checkbox" id="isReadyToEat" name="isReadyToEat">
```

On the Edit page, output the `checked` attribute only when the value is true:

```html
<input type="checkbox" id="isReadyToEat" name="isReadyToEat"
  <% if (fruit.isReadyToEat) { %>checked<% } %>>
```

`checked="false"` still means checked because the attribute is present.

**Confirm:** Save a checked fruit. Edit it, uncheck it, and save again. Reopen Edit and check the stored value.

[Back to regular errors](../README.md)
