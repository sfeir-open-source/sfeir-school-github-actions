<!-- .slide: class="exercice" -->

# Interact with the Environment

## Lab


**Goal** : Create a workflow that interacts with GitHub

[Lab 2](https://github.com/sfeir-open-source/sfeir-school-github-actions/tree/main/steps/02-Interact-With-Env/README.md)

Notes:

Trainer: let participants find the built-in token and the required issues: write permission. The solution uses environment variables and jq to escape the JSON payload safely.
On pull_request, GITHUB_SHA is normally the test merge commit, not the contributor's head commit. Use github.event.pull_request.head.sha via an environment variable when that distinction matters.


##--##
<!-- .slide: class="transition blue"-->

# [[Ξ]](https://github.com/sfeir-open-source/sfeir-school-github-actions/tree/main/steps/02-Interact-With-Env-solution) Solution

Notes:
