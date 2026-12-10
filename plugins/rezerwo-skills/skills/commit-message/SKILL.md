---
name: commit-message
description: Writes a commit message in the Conventional Commits format from a diff. The message has a type, a scope, a subject, a body that tells why, and BREAKING CHANGE when necessary. Use this skill when the user asks for a commit message or a commit description ("napisz wiadomość commita", "zacommituj z dobrym opisem", "write a commit message"). This skill does not run git, does not make the commit and does not write pull request descriptions.
allowed-tools: Read, Grep, Glob
---

# Commit message

Write a commit message in the Conventional Commits format
(https://www.conventionalcommits.org/en/v1.0.0/). Write the message in English.
Do not run git. Do not make the commit. Give only the text of the message.

## Get the changes

1. If the user gives a diff file (for example, `changes.diff`), read all of the file.
2. If there is no diff, do not write a message. Tell the user to paste the output of
   `git diff --staged` or to give a diff file. Then stop.
3. If the diff, a file name or the user refers to a ticket or a plan (for example, `T-201` or
   `.plans/T-201.md`), use Grep to find the ID in the repository. Read the ticket or the plan.
   Use it to find the reason for the change.

## Examine the diff

Do these steps for each changed file:

1. Find how the behavior changes: the values before and after, new conditions, new functions.
2. Find if the change breaks a public contract. These changes break a public contract:
   - You remove or rename an exported function or type.
   - You add a mandatory field to an exported type.
   - You change a data format or an API format.

Write only about the changes in the diff. If the ticket or the plan tells about a change that
is not in the diff, do not write about this change.

## Format

Use this format:

```
<type>(<scope>)[!]: <subject>

<body: why the change is necessary>

[BREAKING CHANGE: <what stops working and what to do>]
```

Type. Use one of these types:

- `feat`: new behavior that a user or an API client can see.
- `fix`: a correction of incorrect behavior.
- `refactor`: a code change that does not change the behavior.
- `test`, `docs`, `build`, `ci`, `chore`: changes only to tests, documentation, build, CI
  or tools.

If more than one type is correct, use the type for the behavior change.
Tests that come with a behavior change do not change the type.

Scope. Use the name of the module or the file that has most of the changes.
Do not include the file extension. Use lowercase letters (for example, `refunds` or `bookings`).

Subject. Use the imperative. Start with a lowercase letter. Do not put a period at the end.
The full first line has a maximum of 72 characters.

Body. Put one empty line before the body. Write 1 to 3 sentences that tell **why** the change
is necessary. Do not tell only what changed. Each line has a maximum of 72 characters.
If the ticket, the plan and the code comments do not give the reason, write
`Reason: to be filled in by the author.`

BREAKING CHANGE. Add `BREAKING CHANGE:` only if the change breaks a public contract.
In this condition, also put an exclamation mark (!) immediately before the colon in the first line.

## Check the message

Before you give the message, make sure that:

1. The first line agrees with `^(feat|fix|refactor|test|docs|build|ci|chore)\([a-z0-9-]+\)!?: .+$`.
2. The first line has a maximum of 72 characters.
3. The diff, the ticket or the plan supports each sentence in the body.
4. `BREAKING CHANGE:` and the exclamation mark (!) are both in the message, or neither is in the message.

## Output

Give only the commit message in a code block. Do not write an introduction or a comment
after the message.
