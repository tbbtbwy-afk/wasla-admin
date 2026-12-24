# Notes

Things that look wrong but are deliberate. Read this before reporting a finding.

## Data

**One driver-authored rating exists and is kept on purpose.**
`ratings/4Dv76MAvwgyM2c1sHSwC_64yjTW3E7hRjZ88x83ZOOL1tbp93` — written by driver
`64yjTW3E7hRjZ88x83ZOOL1tbp93` («ttt gg») about trip `4Dv76MAvwgyM2c1sHSwC`, 1 star.

It predates the rule of 2026-12-24 that refuses a rating whose author is the driver of
the trip (`get(.../trips/$(request.resource.data.tripId)).data.driverId != request.auth.uid`).
Riders are not rated anywhere in the product; this is test data from Ehab's own test
driver on a test trip, and it is not visible on any screen.

Kept deliberately: a ratings document cannot be deleted (`allow update, delete: if false`),
so removing it would mean loosening the rule for the sake of cleaning up test data.
Do not report it again as a finding, and do not delete it.

## Checking the rating rule still holds

The clause lives in `firestore.rules` in the Firebase console for project `wasla-app-eg`,
inside `match /ratings/{ratingId}` → `allow create`. It is proven in the Firestore
emulator (see `wasla-admin` history for the case list): the trip's own driver is refused
403, a rider is allowed 200.
