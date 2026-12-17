# B-02: SAP Business One: keep vendor bank changes apart from payments

| | |
|---|---|
| Control area | B. Separation of duties |
| Platform | SAP Business One |
| Priority | Priority 1 (apply first) |
| Status | Draft v0.2, not yet lab-tested |

## Setting

- No single user may both maintain business partner master data, including vendor bank details, and create outgoing payments or run the payment wizard.
- Set the authorizations for Business Partner Master Data and for Outgoing Payments and the Payment Wizard so that each user holds only one side.
- Where a small team cannot separate these, a second person reviews every vendor bank change before the next payment run, using the change history for the business partner record.

## Why it matters

A user who can change a vendor's bank account and also pay that vendor can redirect payments. Changing vendor bank details through a fake email from a supplier is a common fraud against small organizations, including healthcare providers.

## How to test

1. List the users with full authorization for Business Partner Master Data, and the users with full authorization for Outgoing Payments or the Payment Wizard. Compare the two lists.
2. Log on as a test user with only payment authorizations and try to change a vendor's bank details. Expected result: blocked.
3. Expected result overall: no user appears on both lists, or each exception has a named reviewer and a record of reviews.

## Evidence to keep

The two authorization lists with date; test record; review log for exceptions.

## Mappings

| Framework | Reference |
|---|---|
| NIST CSF 2.0 | PR.AA-05 |
| HIPAA Security Rule (45 C.F.R. Part 164) | §164.308(a)(4)(ii)(B) |
| HHS HPH Cybersecurity Performance Goals | Separate user and privileged accounts |

## Known side effects

In very small finance teams the same person may do both. The review step keeps the work moving while making the conflict visible.

## Rollback

Not applicable. If a change blocks urgent work, apply the review step while the authorizations are corrected.

## Change history

Dates for each change are recorded in the repository's commit history.

| Version | Change |
|---|---|
| 0.2 | First draft |
