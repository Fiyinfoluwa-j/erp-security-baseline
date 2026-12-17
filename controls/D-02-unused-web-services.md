# D-02: Turn off SAP web services that are not in use

| | |
|---|---|
| Control area | D. Interfaces and exposure |
| Platform | SAP S/4HANA (ABAP) |
| Priority | Priority 1 (apply first) |
| Status | Draft v0.1, not yet lab-tested |

## Setting

- ABAP: keep active in transaction SICF only the services on an approved list. Deactivate the rest.
- Do not expose SAP web services to the internet unless there is a documented business need, and put a reverse proxy or web application firewall in front of those that are exposed.

## Why it matters

Every active service is a possible way in. CISA has listed SAP web-facing components among actively exploited vulnerabilities, including CVE-2025-31324 in 2025 and CVE-2025-42884 in November 2026. Both affect SAP NetWeaver Java components, which are outside this edition's scope, but they show how attackers use exposed SAP web services.

## How to test

1. Export the active services from SICF and compare them with the approved list.
2. Scan the system's web ports from outside the network and from another subnet.
3. Expected result: only approved services respond.

## Evidence to keep

SICF export; scan results with date and source.

## Mappings

| Framework | Reference |
|---|---|
| NIST CSF 2.0 | PR.PS-01, PR.PS-02, PR.IR-01 |
| HIPAA Security Rule (45 C.F.R. Part 164) | §164.308(a)(1)(ii)(B), §164.312(e)(1) |
| HHS HPH Cybersecurity Performance Goals | Mitigate known vulnerabilities, Configuration management |

## Known side effects

Some web services support Fiori apps, portals or integrations. Check the ICM log or HTTP access logs for a few weeks to see which services are used before you deactivate them.

## Rollback

Reactivate the service in SICF.

## Change history

Dates for each change are recorded in the repository's commit history.

| Version | Change |
|---|---|
| 0.1 | First draft |
