# Lab 01: Find, detect and remove an over-privileged AWS user

**Control areas:** Privileged and emergency access; Logging and monitoring
**Baseline controls:** C-02 (AWS: protect the root user and require MFA), E-02 (AWS: CloudTrail with GuardDuty)
**Time:** about 30 minutes  **Cost:** none (IAM and CloudTrail event history are free)
**Level:** a practitioner who can run the AWS CLI
**Tested:** December 17, 2026, in AWS CloudShell

## Why this matters

In an SAP-on-AWS environment, an AWS identity with full administrator rights can stop instances, copy disk snapshots or turn off logging, without ever touching SAP's own access controls. Accounts like this are often created for a project and then forgotten. This lab has you create one on purpose, find it with the baseline's test, confirm that the action shows up in the audit trail, and then remove it.

## Before you start

- Use a non-production AWS account that you control.
- Use AWS CloudShell (the >_ icon in the console), which has the AWS CLI built in. Sign in with an identity that can manage IAM users.
- IAM is a global service, so its events are recorded in us-east-1. The detection step uses that region.

## Step 1. Create the weak state

    aws iam create-user --user-name lab01-overpriv
    aws iam attach-user-policy --user-name lab01-overpriv --policy-arn arn:aws:iam::aws:policy/AdministratorAccess

## Step 2. Run the baseline's test

    aws iam list-entities-for-policy --policy-arn arn:aws:iam::aws:policy/AdministratorAccess --entity-filter User --query 'PolicyUsers[].UserName'

**Expected result:** lab01-overpriv appears. In a hardened account, the list names only approved, documented admin or break-glass users.

## Step 3. Confirm the change was logged

    aws cloudtrail lookup-events --region us-east-1 --lookup-attributes AttributeKey=EventName,AttributeValue=AttachUserPolicy --max-results 5

**Expected result:** an AttachUserPolicy event naming lab01-overpriv and the identity that made the change. Events can take several minutes to appear (about 7 minutes in testing). Press q to exit the output.

## Step 4. Fix it, and test again

    aws iam detach-user-policy --user-name lab01-overpriv --policy-arn arn:aws:iam::aws:policy/AdministratorAccess

Run the Step 2 command again. **Expected result:** lab01-overpriv is gone from the list (an empty [] means no users hold the policy directly).

## Step 5. Clean up

    aws iam delete-user --user-name lab01-overpriv

## Record your evidence

Save the output of Steps 2, 3 and 4 with the date. Those three outputs are the control's test record: the weak state, the detection and the fix.

## Feedback

If you tried this lab, please open a GitHub issue that says what worked, what was unclear, and how long it took.
