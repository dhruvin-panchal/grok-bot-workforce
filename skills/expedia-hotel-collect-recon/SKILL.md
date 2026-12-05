---
name: expedia-hotel-collect-recon
description: >-
  Use when reconciling Expedia Partner Central Hotel Collect reservations
  against PMS folios (the recurring OTA reconciliation, or any Expedia recon
  request).
---
# Expedia Hotel Collect reconciliation

Read-only until the owner types YES. Nothing is saved without a YES on the exact list.

1. In Expedia Partner Central (signed in by the owner or from the vault), go to Payments, then "Mark a Hotel Collect no-show or cancellation" (the reconciliations list). Sort by check-out.
2. Take only open rows with a check-out on or before today. Never future check-outs. Skip rows that already show a reconciled amount.
3. For each row, copy the confirmation code. In the PMS (for example Choice Advantage), find the reservation by confirmation number. Note the status: checked out, no-show or cancelled.
4. Open the guest folio and record each night's posted room charge only. No tax, no fees.
5. In Expedia open Reconcile, then "Change booking amount", and read the per-night "Actual amount charged" boxes. Close without saving during the read pass.
6. Classify each row:
   - MATCH: every night is equal. After YES, save with no edit.
   - DIFFERENT: after YES, enter the folio room charge per night and save.
   - NO-SHOW or CANCELLED in the PMS: do not compare. Ask the owner. Default proposal: zero if no fee was charged on the folio (so no commission is paid), or the first night if a no-show fee was charged. Cancelled rows use the cancellation penalty option.
7. Send ONE list (matches, differences night by night, no-shows and cancels with the proposed amount) as an approval card.
8. After YES, save exactly the approved values. If a prefilled box differs from the approved value, skip it and report. Expedia shows no confirmation toast, so confirm by the row showing a reset option and a reconciled amount.
9. Log the results. If the same step fails twice, stop and report.
