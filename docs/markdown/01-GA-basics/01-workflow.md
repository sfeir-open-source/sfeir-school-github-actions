<!-- .slide: class="with-code"-->

# Workflow

"A workflow is a configurable automated process that will run one or more jobs on a runner"

<br/>

* Defined by YAML files located in folder `.github/workflows`
* Triggered by an event in your repository, manually, or scheduled
* Multiple workflows in repository
* A **workflow** is composed of one or more **jobs**
* A **job** is composed of one or more **steps**
* Each GitHub-hosted job gets a fresh runner environment
* Can be enforced

Notes:

* Can be enforced through Repository Rules (Enterprise edition)


##==##
<!-- .slide: -->
# Workflow

![center](./assets/images/overview-actions-simple.png)

Notes:
