# Security policy

Finolo AI stores account data and encrypted Groww Trade API credentials, so security reports are a priority.

## Reporting a vulnerability

Please **do not open a public issue**. Use GitHub's private vulnerability reporting instead: open the affected
repository, go to **Security → Report a vulnerability**, and include:

- what is affected (repo, endpoint, page) and the impact,
- steps to reproduce or a proof of concept,
- any suggested fix.

We aim to acknowledge reports within 3 working days and to keep you updated until the fix ships.

## Scope

In scope: authentication and sessions, access to other users' data, handling of Groww credentials,
injection, and secrets exposure in code or CI. Out of scope: denial of service, social engineering, and
findings that need a compromised device.

## Supported versions

Only the latest `main` of each repository and the currently deployed release receive security fixes.
