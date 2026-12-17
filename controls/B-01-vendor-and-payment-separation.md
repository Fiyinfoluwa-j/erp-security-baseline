# B-01: Keep vendor bank maintenance apart from invoicing and payment

| | |
|---|---|
| Control area | B. Separation of duties |
| Platform | SAP S/4HANA (ABAP) |
| Priority | Priority 1 (apply first) |
| Status | Draft v0.1, not yet lab-tested |

## Setting

- No single user may both maintain vendor master data, including bank details, and post vendor invoices or run payments.
- Vendor maintenance: transactions such as XK01, XK02, FK01 and FK02 in SAP ECC, or the business partner transaction BP with supplier roles in SAP S/4HANA.
- Invoice posting and payment: transactions such as FB60, MIRO and the payment run F110.
- Where a small team cannot separate these, use a documented compensating control: a second person reviews every vendor bank change before the next payment run (see playbook P-4).

## Why it matters

A user who can change a vendor's bank account and also pay that vendor can redirect payments to an account they control. Changing vendor bank details by email impersonation is a common fraud against hospitals and other organizations.

## How to test

1. Define the conflict in your separation-of-duties rule set (for example, in SAP GRC Access Control, or as a SUIM query for users who hold both sets of authorizations).
2. Create a test user holding both sets of authorizations and confirm that the rule set reports the conflict.
3. Run the rule set against all users.
4. Expected result: no user holds both, or each exception has a named reviewer and a record of reviews.

## Evidence to keep

Rule set definition; conflict report; exception list with compensating-control records.

## Mappings

| Framework | Reference |
|---|---|
| NIST CSF 2.0 | PR.AA-05 |
| HIPAA Security Rule (45 C.F.R. Part 164) | §164.308(a)(4)(ii)(B) |
| HHS HPH Cybersecurity Performance Goals | Separate user and privileged accounts |

## Known side effects

In small finance teams the same person may handle both tasks. The compensating control keeps the work moving without leaving the conflict unchecked.

## Rollback

Not applicable. If a role change blocks urgent work, apply the compensating review while the roles are corrected.

## Change history

Dates for each change are recorded in the repository's commit history.

| Version | Change |
|---|---|
| 0.1 | First draft |
