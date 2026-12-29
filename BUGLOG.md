# Bug log

Write one row per bug you fixed. A "bug" is one root cause; one complaint can point to two bugs,
and two complaints can point to the same bug.

| # | Complaint(s) | Symptom (what people saw) | Root cause (file, function, why it was wrong) | Fix | Test that proves it |
| --- | --- | --- | --- | --- | --- |
| 1 | C? | | | | `test/...test.js`: "test name" |
| 2 | | | | | |

## The migration I added

File: `db/migrations/001_create_tables.sql`

It creates two tables: `holds` for temporary reservations and `bookings` for confirmed bookings. It also adds indexes to search slots and phone numbers faster.

## Replay results

- Self-check day 2026-11-28: fingerprint a69ef5830d; 81 responses differed from expected.
- Proof day 2026-12-05: fingerprint cc1fb1b005.

## One thing I learned

I learned how to identify and fix booking engine bugs related to slot timings, pricing and phone number validation. I also learned how to test my changes using Node.js.
