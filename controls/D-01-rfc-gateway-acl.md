# D-01: Control who can register with and start programs through the RFC gateway

| | |
|---|---|
| Control area | D. Interfaces and exposure |
| Platform | SAP S/4HANA (ABAP) |
| Priority | Priority 1 (apply first) |
| Status | Draft v0.1, not yet lab-tested |

## Setting

- Maintain the gateway access control lists: the reginfo file (which external programs may register) and the secinfo file (which programs may be started).
- Set profile parameter gw/acl_mode = 1, so that the gateway refuses connections when the ACL files are missing.
- Do not use wildcard entries that allow any host (for example, HOST=*) except for the local system entries SAP documents for this purpose.
- Restrict RFC destinations (transaction SM59) that store a user and password for another system, and review them every quarter.

## Why it matters

A gateway without ACLs lets an attacker on the network register a fake program or start operating-system commands on the SAP server. Unprotected gateways have been a known attack path for many years.

## How to test

1. Check gw/acl_mode, gw/reg_info and gw/sec_info in RZ11, and review the ACL files.
2. In the gateway monitor (transaction SMGW), review registered programs and the gateway log.
3. From a lab host that is not in the ACL, try to register a program. Expected result: the gateway refuses it, and the attempt appears in the gateway log.

## Evidence to keep

Parameter values; copies of the reginfo and secinfo files; the refused attempt in the gateway log.

## Mappings

| Framework | Reference |
|---|---|
| NIST CSF 2.0 | PR.PS-01, PR.IR-01 |
| HIPAA Security Rule (45 C.F.R. Part 164) | §164.312(e)(1), §164.312(a)(1) |
| HHS HPH Cybersecurity Performance Goals | Network segmentation |

## Known side effects

Interfaces that register from hosts not in the ACL will stop. Turn on gateway logging first and collect the legitimate registrations for a few weeks before you enforce the lists.

## Rollback

Add the missing legitimate host to the ACL and reload it in SMGW.

## Change history

Dates for each change are recorded in the repository's commit history.

| Version | Change |
|---|---|
| 0.1 | First draft |
