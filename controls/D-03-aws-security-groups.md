# D-03: AWS: never open SAP ports to the internet

| | |
|---|---|
| Control area | D. Interfaces and exposure |
| Platform | AWS |
| Priority | Priority 1 (apply first) |
| Status | Draft v0.1, not yet lab-tested |

## Setting

- Security groups for SAP servers must not allow inbound traffic from 0.0.0.0/0 or ::/0 to SAP ports: dispatcher 32NN, gateway 33NN, message server 36NN, sapstartsrv 5NN13 and 5NN14, HANA 3NN13 and 3NN15, and the ICM HTTP and HTTPS ports (NN is the instance number).
- Administrators reach the servers through AWS Systems Manager Session Manager or a bastion host, not through open SSH or RDP ports.
- Place SAP servers in private subnets.

## Why it matters

Internet scanners find open SAP ports within hours. An exposed gateway, message server or management port gives attackers a direct target, often without any password.

## How to test

1. Enable the AWS Config managed rule vpc-sg-open-only-to-authorized-ports, and restricted-ssh for port 22.
2. Use VPC Reachability Analyzer, or an external scan, to check that SAP ports are not reachable from the internet.
3. Expected result: rules compliant; no SAP port reachable from outside the VPC.

## Evidence to keep

AWS Config report; Reachability Analyzer output or scan results.

## Mappings

| Framework | Reference |
|---|---|
| NIST CSF 2.0 | PR.IR-01, PR.PS-01 |
| HIPAA Security Rule (45 C.F.R. Part 164) | §164.312(e)(1) |
| HHS HPH Cybersecurity Performance Goals | Network segmentation |

## Known side effects

Users who connected with SAP GUI over the internet will need a VPN or SAP Router.

## Rollback

Add a narrow rule for a specific source address range, with an end date, while the VPN is set up.

## Change history

Dates for each change are recorded in the repository's commit history.

| Version | Change |
|---|---|
| 0.1 | First draft |
