
# SFEIR School GitHub Actions

<p align="center">
 <img style="display:block" width="20%" height="20%" src="./docs/assets/images/sfeir-school-logo.png" alt="SFEIR School logo">
</p>

<br/>

[Discover the SFEIR Schools ( French Content )](https://sfeir.com/fr/le-contenus-dexperts-de-la-technologie-et-de-linnovation/formation-gratuite-avec-nos-experts/)

## Slides

You can view the [slides](https://sfeir-open-source.github.io/sfeir-school-github-actions).

## Develop

To run docs locally, go in directory `docs` and run `npx --yes serve@14.2.4 --listen 5000` with Node.js 24, or if you don't have Node, use Docker with `docker compose up`, and open slides on http://localhost:5000/.

## Workshop

Workshops are in directory `steps` :

* two directories per workshop :
  * one with a README.md with workshop steps and source file to complete
  * a second directory suffixed with `-solution` which contains source file with solutions.

## Contributing

### Contributing Guidelines

Read through our [contributing guidelines][contributing] to learn about our submission process, coding rules and more.

### Want to Help?

Want to file a bug, contribute some code, or improve documentation? Excellent! Read up on our guidelines for [contributing][contributing] and then check out one of our issues labeled as <kbd>help wanted</kbd> or <kbd>good first issue</kbd>.

### Code of Conduct

Help us keep this project open and inclusive. Please read and follow our [Code of Conduct][codeofconduct].

## Training maintenance — December 8, 2026

The course remains an introduction: workflow/job/step isolation, contexts and secrets, reusable workflows, marketplace security, then matrices, artifacts and caching. The Reveal/SFEIR structure is unchanged.

Reviewed against the February 18, 2026 baseline (`2519c17`). Subsequent dependency commits had updated only some solution files; action versions are now aligned across slides, exercises, solutions and executable examples.

### Relevant changes since the baseline

| Topic | What changed / course treatment | Official source |
|:------|:-------------------------------|:----------------|
| Action releases | checkout v7, setup-node v7, cache v6, upload-artifact v7 and download-artifact v8. The runtime inside a JavaScript action is distinct from the application's Node version. | [Releases](https://github.com/actions/checkout/releases), [Node runtime migration](https://github.blog/changelog/2026-09-23-node-20-is-no-longer-available-in-github-actions/) |
| Application Node.js | Node 20 reached end of life in April 2026. Labs retain their original `lts/*` selectors; explicit matrix versions are updated to 22 and 24 instead of obsolete 18/20. | [Release schedule](https://github.com/nodejs/Release#release-schedule) |
| Artifacts | Single-file unarchived uploads are optional; archive behavior remains the default. Download v8 fails digest validation mismatches by default. | [February 26 announcement](https://github.blog/changelog/2026-02-26-github-actions-now-supports-uploading-and-downloading-non-zipped-artifacts/), [download v8](https://github.com/actions/download-artifact/releases/tag/v8.0.0) |
| Concurrency | Optional `queue: max` allows up to 100 pending runs; the default still retains only one pending run. Added a short note, not another lab. | [May 7 announcement](https://github.blog/changelog/2026-05-07-github-actions-concurrency-groups-now-allow-larger-queues/) |
| Cache security | Low-trust triggers have read-only default-branch cache access by default; cache access controls were expanded. Labs do not override these protections. | [June 26 announcement](https://github.blog/changelog/2026-06-26-read-only-actions-cache-for-untrusted-triggers/), [September 10 controls](https://github.blog/changelog/2026-09-10-control-github-actions-cache-access-with-cache-mode/) |
| Runners | New images and moving `latest` aliases; obsolete macOS entries replaced. Existing environment/hardware tables are retained with updated values, and the preinstalled-software example identifies its image version. | [Ubuntu migration announcement](https://github.blog/changelog/2026-09-17-ubuntu-26-generally-available-and-latest-migration/), [macOS 14 retirement announcement](https://github.blog/changelog/2026-10-01-github-actions-macos-14-runner-image-retirement/) |
| Billing | Included compute changed to a dollar-based entitlement in October. The existing OS comparison table now shows per-minute prices instead of obsolete multipliers; verify account allowances before teaching. | [Current billing documentation](https://docs.github.com/en/billing/concepts/product-billing/github-actions) |

Migration announcements describe announced schedules, not a live check of every runner. In particular, this review does not assert that every `ubuntu-latest` runner has migrated to 26.04.

### Corrections to material already stale in February

* Reusable workflows allow 10 total levels and 50 unique called workflows, increased in [November 2025](https://github.blog/changelog/2025-11-06-new-releases-for-github-actions-november-2025/).
* The cache's 10 GB / seven-day values are defaults, not universal hard limits; [configuration expanded in November 2025](https://github.blog/changelog/2025-11-20-github-actions-cache-size-can-now-exceed-10-gb-per-repository/).
* Fixed the reusable solution's `.yml`/`.yaml` mismatch, the safe version of the script-injection example, job-output syntax and secret-handling examples.
* Labs now specify the application template and same-repository PR requirement without adding solution recipes. Cache solutions retain the original `node_modules` exercise, separate incompatible configurations and handle cache misses.

### Intentional teaching failures

`steps/01-GA-Basics-solution/two_jobs.yaml`, incomplete starters and the explicitly labelled vulnerable marketplace example are intentional; do not mechanically make every snippet pass. Keep explanations and detailed recipes in solution files or presenter notes, not in participant instructions.

Before a session, rerun the exercises in a disposable template-based repository, with Issues enabled and a branch/PR in that repository. Check current action releases, runner image manifests and billing; delete practice issues afterwards. The external application template is maintained separately from this repository.

**External template follow-up:** local tests and the application build passed on Node 24 against template commit `28f4dfeff1b90bf363b760a67cb0c5a9bf42a72d`. However, `npm audit` on December 8, 2026 reported 13 vulnerable dependencies (including 2 critical and 6 high). Its Vite/Vitest toolchain needs a separate update in the template repository before the next session. Do not expose its development or test UI servers publicly; these labs only require command-line tests. This branch does not fix that external repository.

[contributing]: CONTRIBUTING.md
[codeofconduct]: https://github.com/sfeir-open-source/code-of-conduct/blob/master/CODE_OF_CONDUCT.md
