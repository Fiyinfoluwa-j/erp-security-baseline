# Controls

Draft v0.1. Every control below is an early draft and has not yet been tested in the lab. Settings and thresholds may change after testing.

| ID | Control | Area | Platform | Priority |
|---|---|---|---|---|
| [A-01](A-01-no-sap-all-sap-new.md) | No SAP_ALL or SAP_NEW on everyday users | Roles and authorizations | SAP S/4HANA (ABAP) | 1 |
| [A-02](A-02-standard-users.md) | Secure the SAP standard users | Roles and authorizations | SAP S/4HANA (ABAP) | 1 |
| [A-03](A-03-critical-authorizations.md) | Restrict critical authorizations to named administrator roles | Roles and authorizations | SAP S/4HANA (ABAP) | 1 |
| [A-04](A-04-leavers-and-dormant-accounts.md) | Lock leavers within one business day and review dormant accounts | Roles and authorizations | SAP and AWS | 1 |
| [B-01](B-01-vendor-and-payment-separation.md) | Keep vendor bank maintenance apart from invoicing and payment | Separation of duties | SAP S/4HANA (ABAP) | 1 |
| [C-01](C-01-emergency-access.md) | Emergency access through time-limited, logged IDs | Privileged and emergency access | SAP S/4HANA (ABAP) | 1 |
| [C-02](C-02-aws-root-and-mfa.md) | AWS: protect the root user and require MFA | Privileged and emergency access | AWS | 1 |
| [D-01](D-01-rfc-gateway-acl.md) | Control who can register with and start programs through the RFC gateway | Interfaces and exposure | SAP S/4HANA (ABAP) | 1 |
| [D-02](D-02-unused-web-services.md) | Turn off SAP web services that are not in use | Interfaces and exposure | SAP S/4HANA (ABAP) | 1 |
| [D-03](D-03-aws-security-groups.md) | AWS: never open SAP ports to the internet | Interfaces and exposure | AWS | 1 |
| [E-01](E-01-security-audit-log.md) | Turn on the SAP Security Audit Log and keep a copy off the system | Logging and monitoring | SAP S/4HANA (ABAP) | 1 |
| [E-02](E-02-aws-cloudtrail.md) | AWS: multi-region CloudTrail in a protected bucket, with GuardDuty | Logging and monitoring | AWS | 1 |
| [F-01](F-01-kev-patch-priority.md) | Patch SAP flaws on CISA's exploited list first | Patch priorities | SAP S/4HANA, SAP Business One, SAP HANA | 1 |
| [G-01](G-01-aws-encryption-and-backup.md) | AWS: encrypt SAP data and protect backups from deletion | AWS account and data protection | AWS | 2 |

Priority 1 controls close the paths attackers use most often and should be applied first. See [the template](TEMPLATE.md) for the structure of each control page.
