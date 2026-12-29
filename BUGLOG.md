# Bug log

| Complaint(s)| Symptom (what people saw)| Root cause (file, function, why it was wrong)| Fix| Test that proves it
1| C2| Vijay Nagar did not show the 11 PM–midnight slot on Fridays and Saturdays.| "src/slots.js" – slot generation did not support the special late closing time.| Added late closing support until midnight on Fridays and Saturdays.| "test/slots.test.js": "VN-C1 on a Saturday also has the late 23:00 slot"
2| C3| Box cricket showed the wrong price for the 5 PM slot.| "src/pricing.js" – the peak-hour condition did not correctly include 5 PM.| Corrected the peak-hour condition to include 17:00–22:00.| "test/pricing.test.js": "weekday box cricket: off-peak before 17:00, peak from 17:00"
3| C5| Valid Indian mobile numbers with +91, 91 or leading 0 were not handled correctly.| "src/phone.js" – phone validation did not normalize Indian number formats.| Added phone number normalization and validation; valid numbers are stored as 10 digits.| "test/holds.test.js": "invalid phone numbers are refused with 400 INVALID_PHONE" and phone format tests in "test/my-rules.test.js"

## The migration I added

File: "db/migrations/001_create_tables.sql"

It creates two tables: "holds" for temporary reservations and "bookings" for confirmed bookings. It also adds indexes to search slots and phone numbers faster.

## Replay results

- Self-check day 2026-11-28: fingerprint a69ef5830d; 81 responses differed from expected.
- Proof day 2026-12-05: fingerprint cc1fb1b005.

## One thing I learned

I learned how to identify and fix booking engine bugs related to slot timings, pricing and phone number validation. I also learned how to test my changes using Node.js.
