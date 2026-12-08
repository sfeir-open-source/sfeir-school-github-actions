<!-- .slide: class="exercice" -->

# Advanced Concepts

## Lab

**Goal** : Use GitHub Actions advanced concepts

[Lab 4](https://github.com/sfeir-open-source/sfeir-school-github-actions/tree/main/steps/05-Advanced-Concepts/README.md)

Notes:

Trainer: preserve the node_modules caching exercise and let participants choose the cache key and matrix/branch conditions themselves.
The solution scopes installed dependencies by OS, architecture, resolved Node version and lockfile. Its restore-keys prefix retains the platform and Node version while allowing a different lockfile hash. It installs dependencies on a miss or partial match, so restored dependencies are updated before testing.
Caching npm downloads is a useful production alternative, but a different exercise; discuss it after this lab rather than replacing its goal.

##--##
<!-- .slide: class="transition blue"-->

# [[Ξ]](https://github.com/sfeir-open-source/sfeir-school-github-actions/tree/main/steps/05-Advanced-Concepts-solution) Solution
