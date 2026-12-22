## Bug 1: Missing comma in ServiceRequest schema
- File: src/models/ServiceRequest.js
- Why it happened: There was no comma after the `priority` line before `status`, which caused a syntax error and failed ESLint.
- Fix: I added the missing comma at the end of the `priority` field definition.

## Bug 2: Assignment instead of comparison in admin check
- File: src/middleware/auth.js
- Why it happened: Inside `requireAdmin`, the condition used `req.user.role = 'admin'`, which changed the role to admin instead of checking it and let students hit admin routes.
- Fix: I changed `=` to `===` so it actually compares the user's role.

## Bug 3: Password hash returned in user responses
- File: src/models/User.js
- Why it happened: The User model did not hide the `password` field when converting a user document to JSON, so auth routes sent back the hashed password.
- Fix: I added a `toJSON` transform on `userSchema` that deletes `ret.password` before returning the response.

## Bug 4: Missing ownership check on GET /api/requests/:id
- File: src/routes/requests.js
- Why it happened: The `GET /:id` route did not check `isOwnerOrAdmin` like `PUT` and `DELETE` did, so any student could view another student's request.
- Fix: I added an `isOwnerOrAdmin(req.user, request)` check and returned status `403` if the user is not the owner or an admin.

## Bug 5: Status workflow allowed skipping steps
- File: src/utils/workflow.js
- Why it happened: `canTransition` used `next > current`, which let a request jump over statuses instead of moving forward one step at a time.
- Fix: I changed the return line to `next === current + 1`.

## Bug 6: Unresolved stats counted Closed requests
- File: src/routes/requests.js
- Why it happened: The aggregation in `GET /api/requests/stats/unresolved-by-category` only excluded `Resolved`, so `Closed` requests were still counted as open.
- Fix: I changed the `$match` stage to `{ status: { $nin: ['Resolved', 'Closed'] } }` so both finished statuses are excluded.

## Bug 7: Invalid IDs returned 500 and leaked stack traces
- File: src/middleware/errorHandler.js
- Why it happened: Mongoose `CastError` and `ValidationError` fell through to a `500` response instead of `400`, and the response also sent `stack: err.stack`.
- Fix: I added checks to return `400` for `CastError` and `ValidationError`, removed `stack` from the JSON response, and returned a generic message for `500` errors.

## Warning 1: Duplicate index warning on email
- File: src/models/User.js
- Why it happened: `email` already had `unique: true` on the field, and `userSchema.index({ email: 1 }, { unique: true })` created the same index again, causing a Mongoose warning.
- Fix: I removed the duplicate `userSchema.index({ email: 1 }, { unique: true });` line.