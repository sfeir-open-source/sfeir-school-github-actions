# 05-Advanced Concepts

**Goal** : Use GitHub Actions advanced concepts

## Prerequisites

Continue in the template-based repository from Lab 1, with its `package-lock.json`, tests and `Dockerfile`.

## Use the cache action to store node_modules

* create a file `.github/workflows/ex6-cache.yaml` on `main` branch with the following code

```yaml[]
name: cache
on: 
  workflow_dispatch:

jobs:
  run-npm-install:
    runs-on: ubuntu-latest
    steps:
        - name: checkout
          uses: actions/checkout@v7
        - name : setup node
          uses: actions/setup-node@v7
          with:
            node-version: 'lts/*'
        - name: run install
          shell: bash
          run: |
            npm install

  run-npm-test:
    runs-on: ubuntu-latest
    needs: run-npm-install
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
            npm test
```

* Use the [cache](https://github.com/marketplace/actions/cache) action to cache `./node_modules`.

## Use a matrix to perform a test on several configurations

* create a file `.github/workflows/ex6-matrix.yaml` on `main` branch with the following code

```yaml[]
name: npm test
on: 
  workflow_dispatch:

jobs:
  run-npm-install:
    runs-on: ubuntu-latest
    steps:
        - name: checkout
          uses: actions/checkout@v7
        - name : setup node
          uses: actions/setup-node@v7
          with:
            node-version: 'lts/*'
        - name: run install
          shell: bash
          run: |
            npm install
            npm test
```

* Run test on :
  * Node versions `'22'`, `lts/*`
  * runner os `ubuntu-latest` and `ubuntu-22.04`

* Bonus : 
  * Run Node version `'24'` only for the OS `ubuntu-latest`.

## Build on PR and build docker image on main

* Create a branch `feat/docker-workflow`, add `.github/workflows/ex6-build-docker.yaml` with the following code and open a PR to `main`.

```yaml[]
name: build docker
on: 
  pull_request:
  push:
    branches: 
      - main

jobs:
  run-npm-install:
    runs-on: ubuntu-latest
    steps:
        - name: checkout
          uses: actions/checkout@v7
        - name : setup node
          uses: actions/setup-node@v7
          with:
            node-version: 'lts/*'
        - name: run install
          shell: bash
          run: |
            npm install
            npm test
```

* Add a job to build the Dockerfile only for the main branch with the command: `docker build -t ${{ github.sha }} .`.
* This builds the template's minimal Dockerfile; building and deploying a production application image is outside this lab.
* Check your workflow run 
* Merge your pull request and check the workflow run
