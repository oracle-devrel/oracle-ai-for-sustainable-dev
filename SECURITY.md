# Security policy

## Reporting a vulnerability

Please do **not** open a public GitHub issue for a security problem in this
repository. Report it to Oracle Security Alerts at <secalert_us@oracle.com>, and
include the repository name, a description of the issue and, where possible,
the steps to reproduce it.

## Handling credentials

Every script in this repository expects a local `env.properties` file
(`ai/java-ai/run.sh` and friends do `export \`cat env.properties\``). That file
holds live credentials, so:

- `env.properties` is gitignored. Keep your copy on your workstation only.
- Start from [`env.properties.example`](env.properties.example), which is the
  only version of the file that belongs in the repository.
- Do not paste keys, wallet passwords or tenancy OCIDs into notebooks, docs,
  screenshots, issue comments or pull request descriptions.
- Prefer instance principals, resource principals or short-lived session tokens
  over long-lived user API keys wherever the sample allows it.
- If a credential does reach a commit, treat it as compromised: rotate it first,
  then clean up the file. Removing it from the working tree does not remove it
  from history, and this repository is public.

## Known history

This repository once tracked a root `env.properties` containing real API keys.
The file was removed in November 2024, but it remains in the public commit
history and the affected keys had to be rotated by hand. If you are cloning this
repository to run the samples, do not reuse anything you find in the history -
generate your own credentials.

## Scope

This policy covers the code in this repository. Vulnerabilities in OCI or Oracle
AI Database services themselves should go through the same
<secalert_us@oracle.com> address.
