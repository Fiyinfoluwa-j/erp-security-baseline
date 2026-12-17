# Test method

## Lab

A dedicated AWS account hosts SAP trial and developer systems, switched on only during testing. Its layout follows a small hospital's: one SAP system for finance and materials management, an RFC connection to a second system, and AWS logs sent to a separate account.

## Testing a control

1. Put the lab system in the weak state the control is meant to fix.
2. Apply the control.
3. Run the test on the control page.
4. Record the evidence (report output or log entries) and any effect on normal work.

A control moves from "Draft" to "Lab-tested" only when all four steps are recorded.

## Testing a detection playbook

1. Carry out the activity the playbook is meant to catch.
2. Confirm that it raises an alert, and note how long the alert takes.
3. Count false alerts over a week of routine lab use.

## Outside review

Before each release, reviewers who do not work with the author read the drafts. Their comments and the changes made in response are recorded in each control's change history.

## Live validation

When an employer, consulting client or pilot organization makes a live environment available, the draft is applied there and the results are published in anonymized form: high-risk access removed, time to fix KEV-listed vulnerabilities, audit findings closed, and how much sooner attacks are detected.
