# Day 23: Cloud Privilege Escalation (AWS IAM)

## Core idea

In AWS, access comes from identities and their permissions.

- User = a login identity (a person or account).
- Role = an identity with no password. You "become" it by assuming it, if its trust policy allows you.
- Escalation = using one role's permission (e.g. `sts:AssumeRole`, S3 read, Lambda invoke) to reach the next role.

## Tool

AWS Console (IAM, S3, Lambda) and AWS CLI in CloudShell.

## Key terms

- IAM user: signs in directly, with permissions attached or via a group.
- IAM role: no login. Its trust policy lists who can assume it.
- `sts:AssumeRole`: the API call that swaps to a role's permissions.
- Trust relationship: the role's list of allowed callers.

## Table

| Step | Where | What it shows |
|---|---|---|
| 1 | IAM users | McSkidy's, Echo's and Techo's accounts have no policy and no group (locked out) |
| 2 | Temp user's policy | The useful permission is `sts:AssumeRole` on one role |
| 3 | Roles | Trust policy matches the temp user |
| 4 | Switch role | Permissions change to the audit role |
| 5 | S3 bucket | Files include a note naming the next role |
| 6 | Switch role | Permissions change to the ops role (Lambda) |
| 7 | Lambda | Test with no password denied; with password, granted |

## What I did (conceptual walkthrough)

1. Enumerated: checked own user, group, and attached policy.
2. Found the one useful permission: `sts:AssumeRole` on a single role.
3. Checked that role's trust policy. It trusts my user.
4. Assumed the role. Listed its S3 permissions.
5. Read the bucket. Found a file pointing to a second role.
6. Checked the second role's policy: Lambda list, get, and invoke.
7. Assumed it. Invoked the unlock Lambda: denied without the code, granted with it.

## Fix (defender view)

- Least privilege: remove unused `sts:AssumeRole` grants.
- Tighten role trust policies to exact principals.
- Do not store passwords or role names in readable S3 objects.
- Do not use a passcode in a Lambda input as the only control.
- Monitor AssumeRole events in CloudTrail.

## Takeaway

In cloud, a small permission (AssumeRole) can chain into full access.  
Each role's permissions are only as safe as its trust policy and its stored secrets.  
Enumerate roles and policies before acting, as in Day 21.
