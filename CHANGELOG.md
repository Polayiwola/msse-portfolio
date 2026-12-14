# Golden Bike Shop – Requirements Change Log, v1.0 to v2.0

Driver D1: improve staff search, filtering, bike availability, rental status and location across the four Golden Bike Shop stores.

Baseline: v1.0, the MSSE 601 integrated design package (October 18, 2026). Each entry below is copied from the change log of the week that made it. Sources follow the five categories used in the v2.0 package: the owner's words (forum answers A1–A24, October 28, October 31 and November 13, 2026), an accepted defect, a vague test, a trace gap, and the Week 7 change (the owner's half-budget, four-weeks-earlier request).

## Counts

| Source | Entries |
|---|---|
| Owner's words | 19 |
| Accepted defect | 7 |
| Vague test | 17 |
| Trace gap | 4 |
| Week 7 change | 5 |
| **Total** | **52** |

| Week | Version | Entries |
|---|---|---|
| 1 | v1.0 audit | 0 |
| 2 | v1.1 | 8 |
| 3 | v1.2 | 5 |
| 4 | v1.3 | 8 |
| 5 | v1.4 | 8 |
| 6 | v1.5 | 18 |
| 7 | v1.6 | 5 |

W4-09 (the Week 4 process choice) is recorded in the Week 4 package but excluded from these counts because it changed no requirement. Of the five Week 7 entries, W7-01 and W7-03 changed requirement text; W7-02, W7-04 and W7-05 reaffirmed or retained a requirement.

## Entries

| Change | Week | Req IDs | What changed | Source category | Evidence |
|---|---|---|---|---|---|
| C-01 | 2 | FR-03 | Immediate eligibility separated from booking-period availability; rental, reservation, service, return-check and transfer blockers excluded | Owner's words | A1, A3, A10 |
| C-02 | 2 | FR-07 | Workshop bike shown unavailable; only a mechanic authorizes release | Owner's words | A4, A9 |
| C-03 | 2 | FR-16 (new) | Search by type and frame size; store, rentable-now result and local eligible count | Owner's words | A3, A14 |
| C-04 | 2 | FR-17 (new) | In-transit status with destination and approximate arrival | Owner's words | A5, A11 |
| C-05 | 2 | FR-18 (new) | Returned bikes blocked during wipe-down and check; no automatic 30-minute release | Owner's words | A10 |
| C-06 | 2 | FR-19 (new) | Out-today customers, due-back times and lateness after one hour; supports phone follow-up | Owner's words | A6, A12, A14 |
| C-07 | 2 | FR-20 (new) | Investigation of long-idle bikes; threshold not specified | Owner's words | A2, A13 |
| C-08 | 2 | NFR-05 / UX | 95% of searches within 3 s; avoid June retraining | Owner's words | A7, A14 |
| W3-01 | 3 | FR-03/04/18/19 | Projected returns shown apart from confirmed stock; waitlist and optional free upgrade proposed (Conflict 1) | Owner's words | A6, A10, A12 |
| W3-02 | 3 | FR-16/17, NFR-01 | On Van is a distinct status; rentable-now count excludes On Van bikes (Conflict 2) | Owner's words | A5, A11 |
| W3-03 | 3 | FR-16, FR-06 | FR-16 reworded to "confirmed rentable now at the selected branch"; FR-06 aligned with the battery/fault/15-minute rule | Accepted defect | UC-01 step ambiguity review |
| W3-04 | 3 | FR-07/18 | Returned – Awaiting Check state; mechanic-only release; v1.0 direct Returned → Available transition removed | Owner's words | A4, A9, A10 |
| W3-05 | 3 | FR-18/19/06 | Checked – Not Rentable state; overdue defined as one hour; fresh telemetry at release | Owner's words | A4, A9, A10 |
| W4-01 | 4 | S-01; FR-16/17/18, NFR-01 | Verified rentable-now search; negative scenarios restored from UC-01 extensions | Trace gap | UC-01; Week 4 §5 comparison |
| W4-02 | 4 | S-02/03; FR-03/04/18/19 | Period-based reservation and projected-return handling; forecast kept distinct from confirmed rentability | Owner's words | Conflict 1; owner waitlist replies |
| W4-03 | 4 | S-04/05; FR-07/18, NFR-01 | Return-check and workshop-release flows; unmatched-return, central-update and release-recheck exceptions restored | Trace gap | UC-03, UC-04; Week 4 §5 comparison |
| W4-04 | 4 | S-06/07/09; FR-16/17/19, NFR-01 | Stories for transfers, overdue follow-up and consistent four-store counts | Owner's words | A5, A11 |
| W4-05 | 4 | S-10; FR-20 | Idle-bike review story documented below the v2.0 line | Trace gap | UC-09; story map |
| W4-06 | 4 | S-11/12; FR-21 (new), FR-07/15, NFR-02 | Staff workshop booking above the v2.0 line; customer online booking (S-12) below it | Owner's words | A16, A17, A21, A22, A24 |
| W4-07 | 4 | S-13; FR-22 (new) | Manager control of the held-back capacity and the booking-opening window | Owner's words | A18, A23 |
| W4-08 | 4 | S-14; FR-23 (new) | Handling for bookings affected by a mechanic absence or unavailable bay | Owner's words | A19, A20 |
| W5-09 | 5 | FR-03/04/06/07 | Whole-period eligibility, waitlist versus confirmed booking, e-bike validity, future bay overlaps | Owner's words | A10, A16 |
| W5-10 | 5 | FR-16/17/18/19 | Requested-branch count, On Van dispatch/receipt, passed return check, one-hour overdue made measurable | Accepted defect | Week 5 checklist; §3 rewrites |
| W5-11 | 5 | FR-12, NFR-04 | Role-matrix authorization and logging; 100% of unauthorized attempts denied | Accepted defect | Week 5 checklist; 601 GB-SEC-04 |
| W5-12 | 5 | FR-08/15 | Repair-status visibility and post-commit notice; five-minute notice target assumed | Accepted defect | Week 5 checklist findings |
| W5-13 | 5 | FR-20 | Idle report fields; owner-defined idle-day threshold kept rather than invented | Accepted defect | Peter checklist P01 |
| W5-14 | 5 | FR-21/22/23, Q06 | 1.5-hour tune-up; 25% owner-adjustable buffer; opened calendar months; affected-booking list | Owner's words | A17, A18, A20, A23 |
| W5-15 | 5 | Q01–Q06, T01–T03 | Scale, meter, minimum and target set; broker, Q06 window and performance assumptions corrected | Accepted defect | Minnette and Peter checklist findings |
| W5-16 | 5 | All driver IDs | Verification method and one-line check for each requirement, linked to a 601 test or a documented gap | Trace gap | Week 5 §7 |
| W6-M01 | 6 | Q03 | Telemetry exclusion rewritten with a testable pass condition | Vague test | Week 6 §3 |
| W6-M02 | 6 | Q04 | Response-time fixture defined; 12 concurrent sessions marked provisional | Vague test | Week 6 §3 |
| W6-M03 | 6 | Q05 | Release gates: missing evidence denies release | Vague test | Week 6 §3 |
| W6-M04 | 6 | Q06, FR-22 | Holdback covers staff and online bookings; adjustment range left to the owner | Vague test | Week 6 §3 |
| W6-M05 | 6 | NFR-04 | Deny and log any operation not in the approved role-operation matrix | Vague test | Week 6 §3 |
| W6-C01 | 6 | FR-06 | Faulted-bike case given a defined pass | Vague test | Week 6 §3 |
| W6-C02 | 6 | Q02 | Zero double-bookings with pre-launch and in-season meters | Accepted defect | Team Undefined inspection |
| W6-C03 | 6 | FR-03 | Projected returns listed separately; waitlist means no deposit or confirmation | Vague test | Week 6 §3 |
| W6-C04 | 6 | FR-04 | Recheck, deposit, commit, then confirm; refund after a paid-but-failed commit | Vague test | Week 6 §3 |
| W6-C05 | 6 | FR-07 | Workshop release pass condition defined | Vague test | Week 6 §3 |
| W6-C06 | 6 | FR-12 | Return-check signer left to the owner; matrix denies it until he answers | Vague test | Week 6 §3 |
| W6-C07 | 6 | FR-23 | List every booking assigned to an unavailable bay or mechanic for the originating store to ring | Vague test | Week 6 §3 |
| W6-P01 | 6 | FR-16 | On Van visibility in search put to the owner | Vague test | Week 6 §3 |
| W6-P02 | 6 | FR-17 | Dispatch records On Van, destination and approximate arrival; arrival tolerance put to the owner | Vague test | Week 6 §3 |
| W6-P03 | 6 | FR-18 | Status after a failed check defined; checklist items still to be defined | Vague test | Week 6 §3 |
| W6-P04 | 6 | FR-19 | Overdue only after more than 60 minutes with no recorded return; owner to confirm | Vague test | Week 6 §3 |
| W6-P05 | 6 | FR-20 | Idle threshold N left open for the owner; no number invented | Vague test | Week 6 §3 |
| W6-P06 | 6 | FR-22 | Holdback measured against each store's daily bay hours; owner to confirm hours | Vague test | Week 6 §3 |
| W7-01 | 7 | FR-08 | Customer repair-status screen dropped; internal tracking and release gates retained | Week 7 change | Owner's Week 7 message |
| W7-02 | 7 | FR-20 | Existing deferral reaffirmed (not a new cut) | Week 7 change | Owner's Week 7 message; Week 4 §4 |
| W7-03 | 7 | FR-11/12, NFR-04 | Customer own-repair read operation removed; FR-05 and other customer access controls retained | Week 7 change | FR-08 impact trace |
| W7-04 | 7 | FR-15 | Ready for Pickup notice and other confirmations retained | Week 7 change | Owner's Week 7 message |
| W7-05 | 7 | FR-19 | Due-back, overdue and bikes-out lists retained; exact lateness boundary still open | Week 7 change | A12; W6-P04 |

Week 6 entry summaries are condensed from the Week 6 Team Records (W6-M01–M05, W6-C01–C07, W6-P01–P06), where the full before-and-after wording is kept.
