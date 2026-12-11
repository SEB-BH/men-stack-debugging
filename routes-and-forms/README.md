<h1>
  <span class="headline">MEN Stack Debugging</span>
  <span class="subhead">Routes and Forms</span>
</h1>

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

![cannot-get](./assets/cannot-get.png)
![cannot-post](./assets/cannot-post.png)

| | Details |
| --- | --- |
| **What it means** | The server received the request, but no matching route sent a response. |
| **Fix 1** | In `server.js` check for `/` at the beginning of the route. |
| **Fix 2** | In `server.js` check for plural `fruits`, and whether you saved the route. |
| **Fix 3** | Match both the **method** and the **path** in your `<a href>` tags and `<form action="">` to the correct path in your route in `server.js` (see table below) |


| Request | Matching route | Matching HTML |
| --- | --- | --- |
| `GET /fruits/new` | `app.get('/fruits/new', ...)` | `<a href="/fruits/new">Add a Fruit</a>` |
| `POST /fruits` | `app.post('/fruits', ...)` | `<form action="/fruits" method="POST">` |

Typing a URL into the address bar sends **GET**. It cannot test a POST route.

**Confirm:** Add `console.log('Create route reached')` inside the intended route. Submit the form and check the terminal.

---

<a id="r07"></a>

## R07 — `req.body` is undefined or empty

![undefined](./assets/undefined.png)
![undefined](./assets/undefined-req-body.png)


| | Details |
| --- | --- |
| **Likely cause:** | The form parser is missing, appears below the route, or the form is sending GET. |
| **Fix 1** | Check that the form uses `method="POST"`.|
| **Fix 2** | Put the parser **before** your routes `app.use(express.urlencoded({ extended: false }))` |


If the body is an object but one field is missing, use [R08](#r08). If all fields are missing, check their `name` attributes too.

---

<a id="r08"></a>

## R08 — One form field is missing or undefined

![missing-info](./assets/missing-info.png)
![empty-req-body](./assets/empty-req-body.png)

| | Details |
| --- | --- |
| **Likely cause:** | Its `name` is missing or different from the property your route reads. |
| **Fix 1** | Check that you are using a name attribute `<input type="url" name="image">`|
| **Fix 2** | Check that your name attribute is spelled the same as your model `image: String,`|

---

<a id="r09"></a>

## R09 — `req.params.fruitId` is undefined

| | Details |
| --- | --- |
| **Likely cause:** | The route parameter and the property name do not match. |
| **Fix** | Make sure you are spelling your variable the same inside the route `/fruits/:fruitId` and inside your function|

```js
app.get('/fruits/:fruitId', (req, res) => {
  console.log(req.params.fruitId)
})
```

---

<a id="r10"></a>

## R10 — `Cast to ObjectId failed` with the value `new`

![cast-to-object](./assets/cast-to-object.png)

| | Details |
| --- | --- |
| **Likely cause:** | Express reached `/fruits/:fruitId` before `/fruits/new`. It treated `new` as an ID.|
| **Fix** | Put the New route **above** the Show route|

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
