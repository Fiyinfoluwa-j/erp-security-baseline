# ERP Security Baseline for SAP and AWS: Healthcare Edition

An open, testable security baseline for SAP ERP systems that organizations run themselves on Amazon Web Services (SAP S/4HANA and SAP Business One, version for SAP HANA), written for small and resource-constrained healthcare organizations.

**Status: draft v0.3.** The controls in this repository are early drafts. Lab 01 (labs/LAB-01.md) has been tested end to end; the controls themselves are still drafts.. Do not apply them to a production system without testing them in your own environment first.

## Why this exists

Federal guidance such as the NIST Cybersecurity Framework 2.0, the HIPAA Security Rule and HHS's Healthcare and Public Health Cybersecurity Performance Goals tells organizations what outcomes to reach. It does not say which SAP and AWS settings to change. Large organizations hire specialists to work that out. Rural and community hospitals usually cannot. This baseline turns those outcomes into specific settings, each with a test that shows whether it is in place.

## Scope

- Four layers: the AWS account and network; the SAP HANA database; SAP Business One (version for SAP HANA); and SAP S/4HANA. Both SAP products run on SAP HANA and can be hosted on AWS, so the AWS and HANA controls apply to both.
- The SAP application, database and AWS account are treated as one environment, because access gained in one often opens a path to the others.
- Out of scope for this edition: SAP Business ByDesign and other SAP-managed cloud services; the SAP NetWeaver Java stack; ERP products from other vendors; and clinical systems such as electronic health records.
- Draft v0.2 covers all four layers. Each control page names its platform.

## Structure

The baseline has seven control areas:

| Area | Name |
|---|---|
| A | Roles and authorizations |
| B | Separation of duties |
| C | Privileged and emergency access |
| D | Interfaces and exposure |
| E | Logging and monitoring |
| F | Patch priorities |
| G | AWS account and data protection |

Each control page lists the setting, why it matters, how to test it, the evidence to keep, its mappings to NIST CSF 2.0, the HIPAA Security Rule and the HHS performance goals, known side effects and a rollback step. Controls are ranked by priority so that a team of one or two people knows where to start.

- [Control list](controls/README.md)
- [Mappings (CSV)](mappings/control-mappings.csv)
- [Test method](docs/method.md)

## Roadmap

| Release | Content |
|---|---|
| v0.1 (this draft) | First draft controls across all seven areas |
| v0.9 | Healthcare edition, lab-tested and reviewed by outside reviewers, with anonymized results |
| v1.0 | Adds detection playbooks for the SAP Security Audit Log and AWS CloudTrail |
| Later | Energy and finance editions; annual updates for new KEV entries and SAP releases |

## How to contribute

Problems, corrections and suggestions are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

Documents are licensed under Creative Commons Attribution 4.0 International (CC BY 4.0); see [LICENSE-DOCS](LICENSE-DOCS). Scripts, when added, are licensed under the Apache License 2.0; see [LICENSE-CODE](LICENSE-CODE).

## Disclaimer

This material is provided as is, without warranty. It is general guidance, not legal or compliance advice. Test every change in a non-production system first. SAP, SAP NetWeaver and SAP S/4HANA are trademarks of SAP SE. Amazon Web Services and AWS are trademarks of Amazon.com, Inc. This project is independent and is not affiliated with or endorsed by SAP SE or Amazon.

## Author

Fiyinfoluwa Olajide
