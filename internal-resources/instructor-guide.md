# Instructor Guide

        {
          "friendlyName": "Setup",
          "dirName": "setup",
          "type": "Content",
          "skill": "Use the reference alongside an existing app",
          "learningObjective": "Use the reference alongside an existing app.",
          "videoUrl": "",
          "videoLengthInMinutes": 0,
          "estimatedDeliveryTimeInMinutes": 0
        },
                {
          "friendlyName": "Find the Cause",
          "dirName": "concepts",
          "type": "Content",
          "skill": "Read errors and locate their source",
          "learningObjective": "Read errors and locate their source.",
          "videoUrl": "",
          "videoLengthInMinutes": 0,
          "estimatedDeliveryTimeInMinutes": 0
        },
                {
          "friendlyName": "Common Errors",
          "dirName": "regular",
          "type": "Content",
          "skill": "Find a regular error or symptom",
          "learningObjective": "Find a regular error or symptom.",
          "videoUrl": "",
          "videoLengthInMinutes": 0,
          "estimatedDeliveryTimeInMinutes": 0
        },

                {
          "friendlyName": "Fruits Route Checklist",
          "dirName": "route-checklist",
          "type": "Content",
          "skill": "Check routes, forms and view data",
          "learningObjective": "Check routes, forms and view data.",
          "videoUrl": "",
          "videoLengthInMinutes": 0,
          "estimatedDeliveryTimeInMinutes": 0
        },

        {
          "friendlyName": "Advanced — After Open House",
          "dirName": "advanced",
          "type": "Content",
          "skill": "Find advanced debugging help",
          "learningObjective": "Find advanced debugging help.",
          "videoUrl": "",
          "videoLengthInMinutes": 0,
          "estimatedDeliveryTimeInMinutes": 0
        },
        {
          "friendlyName": "Routers and Middleware",
          "dirName": "routers-and-middleware",
          "type": "Content",
          "skill": "Identify and fix routers and middleware problems",
          "learningObjective": "Identify and fix routers and middleware problems.",
          "videoUrl": "",
          "videoLengthInMinutes": 0,
          "estimatedDeliveryTimeInMinutes": 0
        },
        {
          "friendlyName": "Sessions and Sign In",
          "dirName": "sessions-and-sign-in",
          "type": "Content",
          "skill": "Identify and fix sessions and sign in problems",
          "learningObjective": "Identify and fix sessions and sign in problems.",
          "videoUrl": "",
          "videoLengthInMinutes": 0,
          "estimatedDeliveryTimeInMinutes": 0
        },
        {
          "friendlyName": "References and Ownership",
          "dirName": "references-and-ownership",
          "type": "Content",
          "skill": "Identify and fix references and ownership problems",
          "learningObjective": "Identify and fix references and ownership problems.",
          "videoUrl": "",
          "videoLengthInMinutes": 0,
          "estimatedDeliveryTimeInMinutes": 0
        },
        {
          "friendlyName": "Favorites and Related Data",
          "dirName": "favorites-and-related-data",
          "type": "Content",
          "skill": "Identify and fix favorites and related data problems",
          "learningObjective": "Identify and fix favorites and related data problems.",
          "videoUrl": "",
          "videoLengthInMinutes": 0,
          "estimatedDeliveryTimeInMinutes": 0
        },
        {
          "friendlyName": "Errors and Validation",
          "dirName": "errors-and-validation",
          "type": "Content",
          "skill": "Identify and fix errors and validation problems",
          "learningObjective": "Identify and fix errors and validation problems.",
          "videoUrl": "",
          "videoLengthInMinutes": 0,
          "estimatedDeliveryTimeInMinutes": 0
        },
                {
          "friendlyName": "Ask for Help",
          "dirName": "asking-for-help",
          "type": "Content",
          "skill": "Share a focused debugging report",
          "learningObjective": "Share a focused debugging report.",
          "videoUrl": "",
          "videoLengthInMinutes": 0,
          "estimatedDeliveryTimeInMinutes": 0
        },

## Purpose

Give students a reference they can search while working on their own apps. The pages use short checks and fixes, not a sequence of debugging exercises. Students do not need to read every page before using the repo.

The regular section has 28 entries and matches Fruits with `async`/`await`, explicit `.ejs` render paths and image URLs stored as strings. Description and amount examples are labelled as optional added fields.

The advanced section adds 18 entries using the Open House names: `Listing`, `owner`, `favoritedByUsers`, `listingId`, and `req.session.user._id`. A16 is optional for apps with embedded questions or comments. Adapt its field names to the app being discussed.

## Release after Fruits

Use `men-stack-debugging-regular.zip`. It contains the complete regular reference and a short advanced placeholder. Advanced fixes are not included in this archive.

1. Extract the archive.
2. Create an empty GitHub repository named `men-stack-debugging`, then clone it using your repository URL.
3. Copy the **contents** of the extracted `men-stack-debugging` folder into the clone. Do not add another nested folder with that name. Include `.gitignore`.
4. In the cloned repository, review and commit:

```bash
git status
git add .
git commit -m "Add Fruits debugging reference"
git push
```

Share the repository's README link with students. They can read it on GitHub without cloning.

## Update after Open House

Use `men-stack-debugging-complete.zip` to update the **same repository**. The regular files are identical in the two supplied releases.

1. Save or commit any edits you made to the existing reference first.
2. Extract the complete archive into a separate folder.
3. Copy these items into your existing clone, reviewing any custom edits before replacing files:

| Item | Update |
| --- | --- |
| `README.md` | Marks advanced content available and updates the total |
| `advanced/` | Replaces the placeholder and adds the advanced pages |
| `references/README.md` | Adds advanced documentation links |
| `internal-resources/data/config.json` | Adds the advanced navigation entries |

Keep the clone's `.git` folder. The archives contain no Git history or remote configuration.

```bash
git status
git diff --stat
git add README.md advanced references internal-resources/data/config.json
git commit -m "Add Open House debugging reference"
git push
```

Students reading GitHub see the new content immediately. Students with an unmodified clone can run `git pull`. Students who made local edits should preserve those edits before merging updates.

## How to introduce it

Show one familiar symptom, such as missing form data. Open its index entry, locate the suggested log, and reproduce the request. Ask students to use the same sequence when their next error appears.

Keep the routine short: reproduce, read, locate, change one thing, confirm.

## Notes on the examples

- Use the installed package versions from the course app. A07 distinguishes the `connect-mongo` import styles; students should not upgrade dependencies just to match an unrelated tutorial.
- The optional description and amount fields are not assumed to exist in every Fruits app.
- In A13, document `save()` validates the editable values and avoids accepting an owner from form data. A18 also shows the query-update alternative.
- In A14, `$addToSet` prevents new duplicate favorites. The session determines whose favorite changes; the URL alone does not establish identity.
- Session save and destroy examples include callback error handling. Keep public auth routes outside the sign-in guard.
- The supplied code is a reference of snippets, not a complete running app. Check fixes against your app and test database before presenting them as complete route replacements.

## Adding another entry

Keep existing IDs stable so links shared with students continue to work. Add a new entry with:

1. A searchable error message or visible symptom.
2. A short explanation of what it means.
3. The file and exact code to check or change.
4. A concrete way to confirm the result.

Add its link to the section's topic page and main error index. If you add a new page, update the root content where appropriate and both courses in `internal-resources/data/config.json`.

## Curriculum configuration

The config retains the supplied curriculum's organization, `fallback` and `seb` courses, content-entry structure, and navigation settings. Only the repository metadata and page lists have been adapted for this reference. There is no student app or `package.json` in this repo.
