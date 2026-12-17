# C-01: Emergency access through time-limited, logged IDs

| | |
|---|---|
| Control area | C. Privileged and emergency access |
| Platform | SAP S/4HANA (ABAP) |
| Priority | Priority 1 (apply first) |
| Status | Draft v0.1, not yet lab-tested |

## Setting

- Create a small number of emergency IDs (often called firefighter IDs). Keep them locked, with passwords held in a password vault.
- Unlock an emergency ID only on a request that states the reason and the expected duration, approved by a second person.
- Record all Security Audit Log events for emergency IDs (see E-01).
- Lock the ID and change its password when the work ends, and have the owner of the affected process review the activity log within two business days.
- Organizations with SAP GRC Access Control can use its emergency access management feature; others can run the same steps manually.

## Why it matters

Administrators sometimes need broad access to fix an outage. Without a controlled process, broad access becomes permanent, and nobody can say afterward what was changed. HIPAA requires emergency access procedures, and a controlled emergency ID is how that works in SAP.

## How to test

1. Check that every emergency ID is locked outside approved sessions.
2. For each session in the review period, match the request, the approval, the Security Audit Log entries and the reviewer's sign-off.
3. Expected result: every session has all four, and each review is complete within two business days.

## Evidence to keep

Emergency ID register; request and approval records; Security Audit Log extracts; signed reviews.

## Mappings

| Framework | Reference |
|---|---|
| NIST CSF 2.0 | PR.AA-05, DE.CM-03 |
| HIPAA Security Rule (45 C.F.R. Part 164) | §164.312(a)(2)(ii), §164.312(b) |
| HHS HPH Cybersecurity Performance Goals | Separate user and privileged accounts |

## Known side effects

The process adds a step during an outage. Keep the request short and allow approval by phone, recorded afterward.

## Rollback

Not applicable.

## Change history

Dates for each change are recorded in the repository's commit history.

| Version | Change |
|---|---|
| 0.1 | First draft |
