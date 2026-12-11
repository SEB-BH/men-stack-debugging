<h1>
  <span class="headline">MEN Stack Debugging</span>
  <span class="subhead">Views and Static Files</span>
</h1>

[Back to regular errors](../README.md) · [Home](../../README.md)

Use this page when a route runs, but the page, values, stylesheet or image look wrong.

| Find your problem | Go to |
| --- | --- |
| `Failed to lookup view` or `No default engine was specified` | [R13](#r13) |
| `fruit is not defined` or `fruits is not defined` in EJS | [R14](#r14) |
| `fruits.forEach is not a function` | [R15](#r15) |
| EJS values are blank, tags appear as text, or EJS reports a syntax error | [R16](#r16) |
| CSS or images do not load | [R17](#r17) |
| Edit inputs or a textarea do not show the saved values | [R18](#r18) |

---

<a id="r13"></a>

## R13 — `Failed to lookup view` or `No default engine was specified`

**Likely cause:** The render path, filename or extension is incorrect.

**Fix:** Match the file and the render call:

| File | Render call |
| --- | --- |
| `views/fruits/index.ejs` | `res.render('fruits/index.ejs', ...)` |
| `views/fruits/show.ejs` | `res.render('fruits/show.ejs', ...)` |

Do not put `views/` at the start of the render path. Use the `.ejs` extension, as in our examples. This works without setting a default view engine.

Check spelling and capital letters. A mismatch may work on one computer and fail on another. Start nodemon from the app folder containing `views`.

**Confirm:** Visit the route again. It should render the intended file.

---

<a id="r14"></a>

## R14 — `fruit is not defined` or `fruits is not defined` in EJS

**Likely cause:** The route did not pass the name that the view expects.

**Fix:** The key in the object passed to `res.render()` becomes the variable in EJS:

```js
const foundFruit = await Fruit.findById(req.params.fruitId)
res.render('fruits/show.ejs', { fruit: foundFruit })
```

```html
<h1><%= fruit.name %></h1>
```

The database variable is `foundFruit`; the view variable is `fruit`. They do not need the same name.

| Page | Key to pass | Expected value |
| --- | --- | --- |
| Index | `fruits` | An array |
| Show or Edit | `fruit` | One fruit document |

The JavaScript above goes inside your existing **async** Show route.

**Confirm:** Reopen the page. If it now says it cannot read a property of `null`, use [R23](../mongodb-and-mongoose/README.md#r23).

---

<a id="r15"></a>

## R15 — `fruits.forEach is not a function`

**Likely cause:** The view received one document or an unfinished query instead of an array.

**Fix:** In the existing async Index route:

```js
const fruits = await Fruit.find({})
console.log(Array.isArray(fruits))
res.render('fruits/index.ejs', { fruits: fruits })
```

| Method | Result after `await` |
| --- | --- |
| `Fruit.find({})` | An array, possibly empty |
| `Fruit.findById(id)` | One document, or `null` |
| `Fruit.findOne({ name: 'Mango' })` | One document, or `null` |

Do not use `forEach` on a single fruit. For Show, use `fruit.name` directly.

**Confirm:** The log says `true`. Index renders both an empty list and a list containing fruit.

---

<a id="r16"></a>

## R16 — EJS values are blank, tags appear as text, or EJS reports a syntax error

**Fix:** Choose the tag for the job:

| Job | Example |
| --- | --- |
| Display a value safely | `<%= fruit.name %>` |
| Run JavaScript without displaying its result | `<% if (fruit.isReadyToEat) { %>` |
| Insert the HTML from a trusted partial | `<%- include('../partials/nav.ejs') %>` |

A complete loop looks like this:

```html
<% fruits.forEach((fruit) => { %>
  <p><%= fruit.name %></p>
<% }) %>
```

Check every `%>`, closing brace and closing parenthesis. The problem may be above the reported line.

Include paths are relative to the current EJS file. From `views/fruits/show.ejs`, `../partials/nav.ejs` points to `views/partials/nav.ejs`. Match your actual partial filename.

If you see literal `<% ... %>` in the browser, load the route through Express and use `res.render()`. Do not open the EJS file directly or serve it as a static file.

**Confirm:** Values display, the nav contains clickable links, and no EJS tags appear on the page. Keep `<%=` for user-entered text.

---

<a id="r17"></a>

## R17 — CSS or images do not load

**Fix:** Check the file path and the URL separately.

In `server.js`, before the routes:

```js
app.use(express.static('public'))
```

In the view:

```html
<link rel="stylesheet" href="/style.css">
<img src="/images/mango.jpg" alt="Mango">
```

| File on your computer | URL in HTML |
| --- | --- |
| `public/style.css` | `/style.css` |
| `public/images/mango.jpg` | `/images/mango.jpg` |

Do not include `public` in these URLs. Start with `/` so the path still works on a Show page.

For a fruit's stored image URL:

```html
<img src="<%= fruit.image %>" alt="<%= fruit.name %>">
```

**Confirm:** Open `/style.css` or the image URL directly in the browser. A remote image URL should display the image itself. A photo's webpage URL is not the image URL. Check the exact capitalization, then refresh the app.

---

<a id="r18"></a>

## R18 — Edit inputs or a textarea do not show the saved values

**Fix:** Text inputs use `value`. A textarea puts its text between the tags.

```html
<label for="name">Fruit name:</label>
<input type="text" id="name" name="name" value="<%= fruit.name %>">

<label for="description">Description:</label>
<textarea id="description" name="description"><%= fruit.description %></textarea>
```

Use the description example only if you added that schema field. Avoid extra spaces or newlines inside the textarea unless you want them in its value.

Also check that the Edit route passes the correct `fruit`, and that the form submits to `/fruits/<%= fruit._id %>?_method=PUT`.

**Confirm:** Edit a test fruit's text, save it, and reopen Edit. The new text should be present.

[Back to regular errors](../README.md)
