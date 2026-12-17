# A-02: Secure the SAP standard users

| | |
|---|---|
| Control area | A. Roles and authorizations |
| Platform | SAP S/4HANA (ABAP) |
| Priority | Priority 1 (apply first) |
| Status | Draft v0.1, not yet lab-tested |

## Setting

- Change the default passwords of SAP*, DDIC, EARLYWATCH, TMSADM and SAPCPIC in every client, including client 000 and any unused clients.
- Lock SAP* and EARLYWATCH, and lock DDIC except during maintenance that needs it.
- Set profile parameter login/no_automatic_user_sapstar = 1, so that SAP* cannot log on with its built-in password if the user record is deleted.
- Add the standard users to user group SUPER, so that only administrators with authorization for that group can change them.

## Why it matters

The passwords of these users are publicly documented. Attackers try them first, and scanning tools check for them automatically. A standard user with a default password is a direct path to full control of the system.

## How to test

1. Run report RSUSR003. It checks whether the standard users still have default passwords in every client.
2. Check the value of login/no_automatic_user_sapstar in transaction RZ11.
3. Check the lock status of SAP*, DDIC and EARLYWATCH in transaction SU01 or report RSUSR200.
4. Expected result: no default passwords in any client; the parameter is 1; SAP* and EARLYWATCH are locked.

## Evidence to keep

RSUSR003 output; a screenshot of the RZ11 value; lock status list.

## Mappings

| Framework | Reference |
|---|---|
| NIST CSF 2.0 | PR.AA-01, PR.PS-01 |
| HIPAA Security Rule (45 C.F.R. Part 164) | §164.308(a)(5)(ii)(D), §164.312(a)(1) |
| HHS HPH Cybersecurity Performance Goals | Unique credentials |

## Known side effects

TMSADM is used by the transport system and SAPCPIC by some RFC processes. Change their passwords using SAP's documented procedure for each (for TMSADM, through the transport management system), or transports and interfaces can fail.

## Rollback

Restore the previous password from the password vault for the affected technical user and repeat the change with the documented procedure.

## Change history

Dates for each change are recorded in the repository's commit history.

| Version | Change |
|---|---|
| 0.1 | First draft |
