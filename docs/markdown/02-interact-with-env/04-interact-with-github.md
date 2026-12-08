<!-- .slide: class="with-code" -->
# Interact with GitHub

GitHub provides a token to interact with the GitHub API

- Automatically generated for each job
- Scoped to the **current repository**; defaults depend on repository/organization settings

```yaml[]
jobs:
  job1:
    permissions:
      actions: read # read | write | none
      checks: read # read | write | none
      # ...
      issues: write
```
- It's a secret ! `${{ secrets.GITHUB_TOKEN }}`
- Usually prevents recursive workflow runs; dispatch events are exceptions

Notes:

Can configure restrictive or permissive mode at org/repo level <br/>
The YAML is a permissions fragment; adapt it to a complete job. Declare only the permissions it needs. <br/>
Default RO only for repos created after Feb 2, 2023. Older repos default to read-write. <br/>
Prefer the built-in token. For cross-repository access, consider a GitHub App or a narrowly scoped, expiring fine-grained PAT. <br/>
Fork pull requests normally get a read-only token; do not switch to pull_request_target to bypass this for untrusted code. <br/>
workflow_dispatch and repository_dispatch can trigger workflows. Current documentation also describes approval-required runs for automation-created/updated PRs (opened, synchronize, reopened). <br/>
GITHUB_TOKEN expires when a job finishes or after a maximum of 24 hours. <br/>
