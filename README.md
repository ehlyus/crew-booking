# Crew Booking

**Status:** Planned. This repository contains the project outline.

Crew Booking will let a producer reserve a crew slot and see whether it is still held while a payment timeout is reconciled. The demo will use fictional bookings, a simulated payment provider, and synthetic traffic.

## Planned milestones

1. **Booking and payment reconciliation.** Build a TypeScript booking interface, an ASP.NET Core API, and a persistent PostgreSQL booking status. Demonstrate that a lost payment response and a competing reservation still leave one authorization and one confirmed booking.
2. **Worker recovery.** Stop a consumer after it commits a booking confirmation and before it acknowledges the message. Demonstrate that redelivery leaves one confirmation in the database.
3. **Rollout and rollback.** Compare stable and candidate booking status views under the same synthetic workload. Route new requests back to the stable version while preserving pending bookings.
