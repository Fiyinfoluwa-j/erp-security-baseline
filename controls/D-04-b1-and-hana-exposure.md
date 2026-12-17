# D-04: SAP Business One and HANA: keep server services off the internet and require TLS

| | |
|---|---|
| Control area | D. Interfaces and exposure |
| Platform | SAP Business One, SAP HANA, AWS |
| Priority | Priority 1 (apply first) |
| Status | Draft v0.2, not yet lab-tested |

## Setting

- Do not expose the Business One server tools, such as the System Landscape Directory and Control Center, the Service Layer and the license service, to the internet. Allow them only from the application server, the administrators' network or the VPN. Check the ports used by your installation; the Business One defaults include 40000 for the System Landscape Directory and 50000 for the Service Layer.
- Do not expose the SAP HANA SQL ports (3NN13 and 3NN15, where NN is the instance number) to the internet.
- Require TLS for client connections to SAP HANA (the sslEnforce setting in the communication section of the configuration), and use HTTPS for the Business One Service Layer.
- Apply these limits with AWS security groups as described in D-03.

## Why it matters

Business One and HANA server components are built to be reached from inside the company network. Exposed to the internet, they give attackers a direct target, and unencrypted database connections expose passwords and patient-related business data on the network.

## How to test

1. From outside the VPC, scan the server's public address for the Business One and HANA ports. Expected result: no response.
2. Check the HANA setting: SELECT * FROM SYS.M_INIFILE_CONTENTS WHERE KEY = 'sslenforce';
3. Try a non-TLS client connection to HANA from the lab. Expected result: refused.
4. Expected result overall: no exposed ports; TLS enforced.

## Evidence to keep

Scan results with date and source; configuration query output; refused connection.

## Mappings

| Framework | Reference |
|---|---|
| NIST CSF 2.0 | PR.IR-01, PR.DS-02, PR.PS-01 |
| HIPAA Security Rule (45 C.F.R. Part 164) | §164.312(e)(1), §164.312(e)(2)(ii) |
| HHS HPH Cybersecurity Performance Goals | Network segmentation, Strong encryption |

## Known side effects

Remote users who connected directly will need the VPN or a remote desktop service. Enforcing TLS on HANA requires certificates on the server and correct settings on each client; test each client before enforcing.

## Rollback

Allow a specific source address for a limited period; set sslEnforce back to false while client certificates are fixed.

## Change history

Dates for each change are recorded in the repository's commit history.

| Version | Change |
|---|---|
| 0.2 | First draft |
