# 02-Interact-With-Env

Update the previous workflow to use the environment variable.

**Goal** : Create a workflow that interacts with GitHub

## Prerequisites

* Continue in your template-based repository from Lab 1. Enable Issues in repository settings.
* Use a branch in your own repository, not a fork: fork PRs normally have read-only credentials.

* create a file `.github/workflows/ex3_switch_node_version.yaml` on `feat/myfeature` branch with the following code

```yaml[]
name: Switch Node version
on: 
  pull_request:

jobs:
  run-npm-test:
    runs-on: ubuntu-latest
    steps:
        - name: checkout
          uses: actions/checkout@v7
        - name : setup node
          uses: actions/setup-node@v7
          with:
            node-version: 'lts/*'
        - name: run test
          shell: bash
          run: |
            npm install
            npm test
```

* create a pull request

## Switch Node version

* Specify an environment variable NODE_VERSION=22
* Use this variable to setup node
* Check node version with the command `node -v`

## Interact with Github API

* Create `.github/workflows/ex3_interact_with_github_api.yaml` on `feat/myfeature` with the following code

```yaml[]
name: interact with Github API
on: 
  pull_request:

jobs:
  create-issue:
    runs-on: ubuntu-latest
    steps:
```

* Add a step which create an issue with [Github API](https://docs.github.com/en/rest/issues/issues#create-an-issue) when workflow is triggered
  * Don't forget authentication: `--header 'authorization: Bearer <my-token>'`.
  * Reduce SHA on 7 characters with `${GITHUB_SHA::7}` in a step and use it as output in next step
  * Use the short-sha in the issue title
  * Every new run may create an issue; close the practice issues afterwards.

<details>
  <summary>Tips</summary>

* Curl request
  
```bash
  curl --request POST \
  --url https://api.github.com/repos/<specify your repo with github context>/issues \
  --header 'authorization: Bearer <specify github token>' \
  --header 'content-type: application/json' \
  --data '{
    "title": "Automated issue for commit: ${{ steps.short_sha.outputs.sha_short }}",
    "body": "This issue was automatically created by the GitHub Action workflow **${{ github.workflow }}**. \n\n The commit hash was: _${{ steps.short_sha.outputs.sha_short }}_."
    }' \
  --fail
```

* Create a step with id: `short_sha` for sha_short output

</details>

## Bonus

* Generate a fine-grained PAT and store it as a secret for calling the GitHub API. Restrict it to the practice repository, grant only the needed permission, set an expiry and revoke it afterwards. Never print it.
