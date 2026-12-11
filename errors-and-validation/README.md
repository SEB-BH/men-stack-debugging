<h1>
  <span class="headline">MEN Stack Debugging</span>
  <span class="subhead">Errors and Validation</span>
</h1>

[Back to advanced errors](../README.md) · [Home](../../README.md)

Use these checks when a controller hides a useful error or accepts values that should fail validation.

| Find your problem | Go to |
| --- | --- |
| The app redirects home whenever something fails | [A17](#a17) |
| Create rejects invalid data, but Update accepts it | [A18](#a18) |

---

<a id="a17"></a>

## A17 — The app redirects home whenever something fails

**Likely cause:** A `catch` block redirects without showing the developer what happened.

**Fix:** In a local development controller, inspect the error in the terminal and send a clear response:

```js
router.get('/:listingId', async (req, res) => {
  try {
    const listing = await Listing.findById(req.params.listingId)
      .populate('owner')

    if (!listing) {
      return res.status(404).send('Listing not found')
    }

    const userHasFavorited = listing.favoritedByUsers.some((userId) => {
      return userId.equals(req.session.user._id)
    })

    res.render('listings/show.ejs', {
      listing: listing,
      userHasFavorited: userHasFavorited
    })
  } catch (error) {
    console.log('Show listing failed:', error.message)

    if (error.name === 'CastError') {
      return res.status(400).send('Invalid listing ID')
    }

    res.status(500).send('Could not load this listing')
  }
})
```

This replaces the existing **protected** Show handler. Keep New above it. Keep the missing-owner guard from [A11](../references-and-ownership/README.md#a11) in the view.

`400` means a bad request; `500` means a server failure. Do not send raw error details or credentials to visitors.

**Confirm:** Test a real listing, a deleted listing's ID, and an invalid ID. Fix the logged cause rather than repeatedly following the redirect.

---

<a id="a18"></a>

## A18 — Create rejects invalid data, but Update accepts it

**Likely cause:** Query-based updates do not run update validators unless enabled.

**Fix:** If your existing route uses `findByIdAndUpdate`, add the third argument:

```js
await Listing.findByIdAndUpdate(listing._id, {
  streetAddress: req.body.streetAddress,
  city: req.body.city,
  price: req.body.price,
  size: req.body.size
}, { runValidators: true })
```

This snippet belongs **after** the record and ownership checks from [A13](../references-and-ownership/README.md#a13). Only pass editable fields.

Alternatively, the `listing.save()` approach in A13 already runs document validation. Use one approach, not both. Update validators only check updated fields; they do not validate every unchanged field in the document.

In the existing `catch` block, handle invalid values before the general error response:

```js
if (error.name === 'ValidationError' || error.name === 'CastError') {
  return res.status(400).send('Check the listing values and try again')
}
```

**Confirm:** Try a negative price against the lesson's `min: 0` rule. The server should reject it and leave the old value unchanged. Then save a valid price. An HTML `min` attribute alone cannot verify server validation.

[Back to advanced errors](../README.md)
