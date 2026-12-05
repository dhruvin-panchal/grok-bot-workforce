---
name: booking-com-recon
description: >-
  Use when reconciling Booking.com reservations against PMS folios (the
  recurring OTA reconciliation, or any Booking.com recon request).
---
# Booking.com reconciliation

Read-only until the owner types YES on one list.

1. In the PMS (for example Choice Advantage), open any Booking.com reservation, note its IATA number, and search the period by that number to list every Booking.com reservation. Booking.com reservation numbers are not stored in the PMS, so match by guest name and dates.
2. In the Booking.com extranet (signed in by the owner or from the vault, never typed by the bot), pull the Reservations list for the same check-out window. Do not wait on invoices or a special reconciliation view.
3. Only checked-out stays. Never future check-outs.
4. Compare each stay's Booking.com amount to the PMS folio room charges.
   - Match: mark fully paid, as is.
   - Booking.com lower than the folio: keep Booking.com's amount and mark the stay fully paid. Booking.com amounts cannot be edited the way Expedia amounts can.
   - Booking.com higher than the folio: ask the owner.
   - No-show in the PMS: propose marking no-show, fee waived unless a fee was charged. Past stays have no cancel option, so cancellations are also proposed as no-show with no fee.
   - Missing in the PMS, or name uncertain: ask the owner.
   - Date changes may be greyed out for past stays. Report it instead of retrying.
5. Send ONE list for the owner's YES. Then make only the approved changes and report each one.
6. Log the results. If the same step fails twice, stop and report.
