<h1>
  <span class="headline">MEN Stack Debugging</span>
  <span class="subhead">Advanced — After Open House</span>
</h1>

[Home](../README.md)

Use these entries after sessions, controllers and related data. Start with the regular checks when the cause is unclear.

## Browse by topic

| Topic | Covers |
| --- | --- |
| [Routers and Middleware](./routers-and-middleware/README.md) | A01–A03 |
| [Sessions and Sign In](./sessions-and-sign-in/README.md) | A04–A09 |
| [References and Ownership](./references-and-ownership/README.md) | A10–A13 |
| [Favorites and Related Data](./favorites-and-related-data/README.md) | A14–A16 |
| [Errors and Validation](./errors-and-validation/README.md) | A17–A18 |

## Find your message or symptom

| Message or symptom | Fix |
| --- | --- |
| Listing routes stopped working after moving them to a controller | [A01](./routers-and-middleware/README.md#a01) |
| `Router.use() requires a middleware function` or `argument handler must be a function` | [A02](./routers-and-middleware/README.md#a02) |
| Every request hangs after adding middleware | [A03](./routers-and-middleware/README.md#a03) |
| `req.session` or `req.session.user` is undefined | [A04](./sessions-and-sign-in/README.md#a04) |
| `user is not defined` in the navbar, or `user.username` crashes | [A05](./sessions-and-sign-in/README.md#a05) |
| Sign-in loops, `secret option required`, or login disappears after restart | [A06](./sessions-and-sign-in/README.md#a06) |
| `MongoStore.create is not a function` | [A07](./sessions-and-sign-in/README.md#a07) |
| Sign-in or sign-out only takes effect after another refresh | [A08](./sessions-and-sign-in/README.md#a08) |
| A correct password is rejected, or bcrypt reports missing arguments | [A09](./sessions-and-sign-in/README.md#a09) |
| `listing.owner.username` is blank, or populate reports a schema error | [A10](./references-and-ownership/README.md#a10) |
| `Cannot read properties of null` for a populated owner | [A11](./references-and-ownership/README.md#a11) |
| Two matching IDs fail an ownership check with `===` | [A12](./references-and-ownership/README.md#a12) |
| Another user can edit or delete a listing | [A13](./references-and-ownership/README.md#a13) |
| Favorites are duplicated, never removed, or saved for the wrong user | [A14](./favorites-and-related-data/README.md#a14) |
| `userHasFavorited is not defined`, or the Favorite button never changes | [A15](./favorites-and-related-data/README.md#a15) |
| An embedded question or comment changes, but the change disappears | [A16](./favorites-and-related-data/README.md#a16) |
| The app redirects home whenever something fails | [A17](./errors-and-validation/README.md#a17) |
| Create rejects invalid data, but Update accepts it | [A18](./errors-and-validation/README.md#a18) |

[How to find the cause](../concepts/README.md) · [Ask for help](../asking-for-help/README.md)
