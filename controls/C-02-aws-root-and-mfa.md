# C-02: AWS: protect the root user and require MFA

| | |
|---|---|
| Control area | C. Privileged and emergency access |
| Platform | AWS |
| Priority | Priority 1 (apply first) |
| Status | Draft v0.1, not yet lab-tested |

## Setting

- Enable multifactor authentication (MFA) on the root user of every AWS account that hosts or connects to the SAP system.
- Delete any access keys on the root user, and use the root user only for the few tasks that require it.
- Require MFA for every human user, preferably through AWS IAM Identity Center or a federated identity provider.
- Administrators work through roles with temporary credentials, not long-lived IAM user access keys.

## Why it matters

The root user can do anything in the account, including deleting the SAP servers, their backups and the logs. Stolen passwords and leaked access keys are among the most common causes of cloud breaches.

## How to test

1. Enable the AWS Config managed rules root-account-mfa-enabled, iam-root-access-key-check and mfa-enabled-for-iam-console-access.
2. Download the IAM credential report and check the root user and all IAM users.
3. Expected result: all three rules compliant; no root access keys; no human user without MFA.

## Evidence to keep

AWS Config compliance report; IAM credential report.

## Mappings

| Framework | Reference |
|---|---|
| NIST CSF 2.0 | PR.AA-01, PR.AA-03, PR.AA-05 |
| HIPAA Security Rule (45 C.F.R. Part 164) | §164.312(d), §164.312(a)(1) |
| HHS HPH Cybersecurity Performance Goals | Multifactor authentication, Separate user and privileged accounts |

## Known side effects

Scripts that used root or IAM user access keys will stop working when the keys are removed. Move them to IAM roles first.

## Rollback

Re-enable a removed IAM user key for a fixed period while the script is moved to a role. Do not restore root access keys.

## Change history

Dates for each change are recorded in the repository's commit history.

| Version | Change |
|---|---|
| 0.1 | First draft |
