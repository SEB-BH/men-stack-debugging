<h1>
  <span class="headline">MEN Stack Debugging</span>
  <span class="subhead">Favorites and Related Data</span>
</h1>

[Back to advanced errors](../README.md) · [Home](../../README.md)

For Open House, the saved array is named `favoritedByUsers`. Check that exact name in the schema, query and view.

| Find your problem | Go to |
| --- | --- |
| Favorites are duplicated, never removed, or saved for the wrong user | [A14](#a14) |
| `userHasFavorited is not defined`, or the Favorite button never changes | [A15](#a15) |
| An embedded question or comment changes, but the change disappears | [A16](#a16) |

---

<a id="a14"></a>

## A14 — Favorites are duplicated, never removed, or saved for the wrong user

**Check:** The lesson's routes are mounted at `/listings`:

| Action | Controller route | Database change |
| --- | --- | --- |
| Favorite | `POST /:listingId/favorited-by/:userId` | Add the signed-in user's ID |
| Unfavorite | `DELETE /:listingId/favorited-by/:userId` | Remove the signed-in user's ID |

**Fix:** Inside the protected Favorite handler's `try` block:

```js
const listing = await Listing.findByIdAndUpdate(req.params.listingId, {
  $addToSet: { favoritedByUsers: req.session.user._id }
})

if (!listing) {
  return res.status(404).send('Listing not found')
}

res.redirect(`/listings/${req.params.listingId}`)
```

`$addToSet` avoids adding the same ID again. It does not clean up duplicates already saved.

In the Unfavorite handler, use the same result check and redirect, but replace the query with:

```js
const listing = await Listing.findByIdAndUpdate(req.params.listingId, {
  $pull: { favoritedByUsers: req.session.user._id }
})
```

Use the session ID for the database change even though the lesson URL contains `:userId`. A visitor can change URL parameters. `$pull` removes matching entries, including duplicates of that ID.

**Confirm:** Favorite twice: the account appears once. Unfavorite: its entries disappear. Another account's favorite remains.

---

<a id="a15"></a>

## A15 — `userHasFavorited is not defined`, or the Favorite button never changes

**Likely cause:** The Show route did not calculate or pass the value, or the view uses another name.

**Fix:** In the existing protected Show handler, after checking that `listing` exists:

```js
const userHasFavorited = listing.favoritedByUsers.some((userId) => {
  return userId.equals(req.session.user._id)
})

res.render('listings/show.ejs', {
  listing: listing,
  userHasFavorited: userHasFavorited
})
```

This assumes the array contains **unpopulated ObjectIds**, as in the lesson. If you populated `favoritedByUsers`, compare each user's `_id` instead.

`some()` returns true when at least one entry matches. The view should use the same `userHasFavorited` spelling in its condition.

If `.some()` reports an error, check that `favoritedByUsers` is an array in the schema and that you are using the correct property name.

**Confirm:** Favorite, follow the redirect, and check for Unfavorite. Sign in as another account; its button state should be independent.

---

<a id="a16"></a>

## A16 — An embedded question or comment changes, but the change disappears

**Use this entry if:** Your app includes embedded questions or comments, as in the earlier related-data work.

**Likely cause:** The child was edited in memory, but its parent document was not saved. Another possibility is using the parent ID as the child ID.

**Fix:** For a schema with `listing.questions`, use separate parameters such as `/:listingId/questions/:questionId`:

```js
const listing = await Listing.findById(req.params.listingId)

if (!listing) {
  return res.status(404).send('Listing not found')
}

const question = listing.questions.id(req.params.questionId)

if (!question) {
  return res.status(404).send('Question not found')
}
```

After your app's existing check that this user may edit the question, update and save the **parent**:

```js
question.text = req.body.text
await listing.save()
res.redirect(`/listings/${listing._id}`)
```

Use your actual array and text-field names. This pattern is for embedded subdocuments; a separate referenced model is saved separately.

**Confirm:** Edit a permitted test question, refresh, and restart the app. Its text should remain saved. Check that a different question was not changed.

[Back to advanced errors](../README.md)
