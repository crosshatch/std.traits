---
name: require-returned-row-for-unconditional-upserts
path: "**/*.{ts,tsx,mts,cts}"
subject: Functions that upsert a single row and return the row or selected columns using RETURNING, with an unconditional update on conflict.
assertion: A successful call returns the required result. If the database API allows an empty result, handle it as a failure in the function that performs the upsert. Optional results are appropriate for lookups and writes that may legitimately skip a row, such as ON CONFLICT DO NOTHING or a conditional update.
purpose: Callers can use the saved row directly. An unexpected empty result stops the operation where it occurs, before a caller can silently drop dependent writes.
---
