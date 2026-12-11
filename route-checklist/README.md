<h1>
  <span class="headline">MEN Stack Debugging</span>
  <span class="subhead">Fruits Route Checklist</span>
</h1>


[Regular errors](../README.md) · [Home](../../README.md)

Compare your app with one row at a time. `:fruitId` means a real document ID in the browser URL.

| Purpose | Express route | Browser trigger | Database operation | Response |
| --- | --- | --- | --- | --- |
| New form | `GET /fruits/new` | Link or address bar | None | Render `fruits/new.ejs` |
| Create | `POST /fruits` | New form | `Fruit.create(req.body)` | Redirect to `/fruits` |
| Index | `GET /fruits` | Link or address bar | `Fruit.find({})` | Render `fruits/index.ejs` with `fruits` |
| Show | `GET /fruits/:fruitId` | Fruit link | `Fruit.findById(req.params.fruitId)` | Render `fruits/show.ejs` with `fruit` |
| Delete | `DELETE /fruits/:fruitId` | POST form with `?_method=DELETE` | `Fruit.findByIdAndDelete(req.params.fruitId)` | Redirect to `/fruits` |
| Edit form | `GET /fruits/:fruitId/edit` | Edit link | `Fruit.findById(req.params.fruitId)` | Render `fruits/edit.ejs` with `fruit` |
| Update | `PUT /fruits/:fruitId` | POST form with `?_method=PUT` | `Fruit.findByIdAndUpdate(req.params.fruitId, req.body)` | Redirect to that fruit's Show page |

The operations column shows the method to use. **Await each database operation inside an async handler.** Convert the checkbox before Create and Update.

## Order check

| In `server.js` | Check |
| --- | --- |
| Environment setup | Load `.env` before using its values |
| Imports | Import packages and the Fruit model before using them |
| Middleware | Body parser, method override and static files are above routes |
| New and Show | `/fruits/new` is above `/fruits/:fruitId` |
| Startup | One `app.listen()` starts this app |

## Value check

| Item | Names that must match |
| --- | --- |
| Fruit ID | `:fruitId` and `req.params.fruitId` |
| Fruit name | Schema `name`, input `name="name"`, body `req.body.name` |
| Image | Schema `image`, input `name="image"`, view `fruit.image` |
| Readiness | Schema `isReadyToEat`, form and body with that same name |
| Index data | Render key `fruits`, view variable `fruits` |
| Show/Edit data | Render key `fruit`, view variable `fruit` |

**Check a full journey:** Create a test fruit, open Show, edit it, reopen Show, then delete it. Confirm its database record changes at each step.
