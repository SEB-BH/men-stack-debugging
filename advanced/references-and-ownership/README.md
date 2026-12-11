<h1>
  <span class="headline">MEN Stack Debugging</span>
  <span class="subhead">References and Ownership</span>
</h1>

[Back to advanced errors](../README.md) · [Home](../../README.md)

These examples use `owner`, `ref: 'User'` and `req.session.user._id`, as in Open House. Database snippets belong inside existing async route handlers.

| Find your problem | Go to |
| --- | --- |
| `listing.owner.username` is blank, or populate reports a schema error | [A10](#a10) |
| `Cannot read properties of null` for a populated owner | [A11](#a11) |
| Two matching IDs fail an ownership check with `===` | [A12](#a12) |
| Another user can edit or delete a listing | [A13](#a13) |

---

<a id="a10"></a>

## A10 — `listing.owner.username` is blank, or populate reports a schema error

**Likely cause:** The owner was not populated, or the schema's `ref` does not match the registered model.

**Fix:** In the listing schema:

```js
owner: {
  type: mongoose.Schema.Types.ObjectId,
  ref: 'User'
}
```

`'User'` matches `mongoose.model('User', userSchema)`. It is not the collection name `'users'`.

In the existing Show query:

```js
const listing = await Listing.findById(req.params.listingId)
  .populate('owner')
```

Use `.populate('owner')` on the Index query too if Index displays owner details. Check the spelling of the schema path. Ensure the User model file has been loaded before population runs.

**Confirm:** A listing with an existing owner displays that user's username. If the populated owner is `null`, use [A11](#a11).

---

<a id="a11"></a>

## A11 — `Cannot read properties of null` for a populated owner

**What it means:** The referenced user was not found. The listing itself may still exist.

**Check:** Inspect that listing's stored `owner` ID and compare it with the intended user's `_id`. Old listings may have no owner.

**Fix new listings:** In the protected Create handler, assign ownership from the session before saving:

```js
req.body.owner = req.session.user._id
await Listing.create(req.body)
```

Do not take the owner from a form input.

**Handle the display:** Once you have checked that `listing` itself exists:

```html
<% if (listing.owner) { %>
  <p>Owner: <%= listing.owner.username %></p>
<% } else { %>
  <p>Owner unavailable</p>
<% } %>
```

Fix only the affected test record after identifying its intended owner, or create a replacement test listing. Do not assign all old listings to whoever is currently signed in.

**Confirm:** A new listing has the correct owner. A listing with a missing owner displays a fallback without granting edit access.

---

<a id="a12"></a>

## A12 — Two matching IDs fail an ownership check with `===`

**What it means:** A Mongoose ObjectId and a session ID string are different JavaScript values, even when they represent the same ID.

**Fix:** Use the appropriate ObjectId:

| Query result | Comparison |
| --- | --- |
| Owner is not populated | `listing.owner.equals(req.session.user._id)` |
| Owner is populated | `listing.owner._id.equals(req.session.user._id)` |

Check that both `listing` and `listing.owner` exist before comparing them. The route must already require sign-in.

In EJS, `user._id` comes from `res.locals.user`:

```html
<% if (listing.owner && listing.owner._id.equals(user._id)) { %>
  <a href="/listings/<%= listing._id %>/edit">Edit Listing</a>
<% } %>
```

This view example assumes a protected page and a populated owner.

**Confirm:** With two test accounts, only the owner sees Edit. Then verify the server also enforces ownership using [A13](#a13).

---

<a id="a13"></a>

## A13 — Another user can edit or delete a listing

**Likely cause:** The app hides buttons but does not check ownership on the server.

**Fix:** In each protected **Edit, Update and Delete** handler, check the record and owner before acting. This example uses an **unpopulated** listing:

```js
const listing = await Listing.findById(req.params.listingId)

if (!listing) {
  return res.status(404).send('Listing not found')
}

if (!listing.owner || !listing.owner.equals(req.session.user._id)) {
  return res.status(403).send('You do not have permission to change this listing')
}
```

`403` means the user is not allowed to do this. For Delete, continue with:

```js
await listing.deleteOne()
res.redirect('/listings')
```

For Update, copy only the editable fields before saving:

```js
listing.streetAddress = req.body.streetAddress
listing.city = req.body.city
listing.price = req.body.price
listing.size = req.body.size
await listing.save()
res.redirect(`/listings/${listing._id}`)
```

Do not copy `owner` or `favoritedByUsers` from `req.body` into an update. Keep these operations inside the route's `try/catch`.

**Confirm:** Create a listing as Fatima. Sign in as Sara in a private window. Test the Edit URL and direct PUT and DELETE requests with that second session, using a test listing. They must be rejected and leave the record unchanged. Fatima should still be able to update and delete it.

[Back to advanced errors](../README.md)
