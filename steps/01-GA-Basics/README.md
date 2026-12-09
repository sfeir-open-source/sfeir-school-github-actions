# 01-GA-Basics

**Goal** : Create a workflow that will test the Node application.

## Prerequisites

* Create your own repository from the [exercise template](https://github.com/sfeir-open-source/sfeir-school-github-actions-template), including `package.json`, `package-lock.json`, tests and `Dockerfile`.
* Enable Actions in your repository. Use branches in this repository for the labs, not pull requests from a fork.

## Create a github workflow file

* create a file `.github/workflows/ex1.yaml` on `main` branch with the following code

```yaml[]
name: npm test
on: 
  workflow_dispatch:
               
jobs:
  job1:
    runs-on: ubuntu-latest
    steps: 
      # TO COMPLETE      
```

## Create one job with `npm install`

* Add the checkout action using the [marketplace](https://github.com/marketplace/actions/checkout)
* Set up Node `lts/*` with this [action](https://github.com/actions/setup-node).
* Run the command `npm install`

## Create another job with `npm test` with a dependency on the first job

* Add the checkout action using the [marketplace](https://github.com/marketplace/actions/checkout)
* Set up the same Node `lts/*` version.
* Specify the `needs` [keyword](https://docs.github.com/en/actions/using-workflows/workflow-syntax-for-github-actions#jobsjob_idneeds)
* Run the command `npm test`

## Watch the workflow fail

* Trigger the workflow
* It fails on `npm test`
* Ask yourself why.

## Let's fix it

* Run `npm test` in the same job as `npm install` in different steps
* Trigger the workflow
* It works !

## Bonus

* Run `npm test` in the same step as `npm install`
