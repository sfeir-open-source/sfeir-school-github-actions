<!-- .slide: class="with-code" -->

# GitHub Runner

* [**GitHub-hosted**](https://docs.github.com/en/actions/using-github-hosted-runners/about-github-hosted-runners)
  * quicker, simpler way to run your workflows

```yaml[]
    runs-on: [ubuntu-latest]
```

<!-- .element: class="big-code" -->

<br/>

* Self-hosted
  * highly configurable way to run workflows

```yaml[]
    runs-on: [self-hosted, linux, ARM64]
```

<!-- .element: class="big-code" -->

Notes:

1 job = 1 Runner
GitHub-hosted: fresh environment per job; self-hosted machines may retain state.
Hosted Linux capacity can run on multiple clouds. IP ranges are available via the API.


##==##
<!-- .slide: -->

# Virtual environments available

| Virtual environment |        YAML workflow label         |           Notes |
|:--------------------|:----------------------------------:|----------------:|
| Windows Server 2025 | `windows-latest` or `windows-2025` |                 |
| Windows Server 2022 |           `windows-2022`           |                 |
| Ubuntu 26.04        |           `ubuntu-26.04`           |                 |
| Ubuntu 24.04        |           `ubuntu-24.04`           |                 |
| Ubuntu 22.04        |           `ubuntu-22.04`           |                 |
| macOS Sequoia 15    |             `macos-15`             | arm64; Intel: `macos-15-intel` |
| macOS Tahoe 26      |    `macos-26` or `macos-latest`    | arm64; Intel: `macos-26-intel` |

Notes:

macOS 13 was retired in December 2025; macOS 14 retirement was announced for November 2, 2026.
The Ubuntu latest migration to 26.04 was announced for October–November 2026; this course does not assume fleet-wide completion.
The latest aliases move over time. Use explicit OS labels when reproducibility matters.
Check available labels and retirement announcements before a session: https://github.com/actions/runner-images#available-images

##==##
<!-- .slide: -->

# Hardware and Pricing

| Virtual environment                     |    CPU    |       RAM | SSD Disk space |
|:----------------------------------------|:---------:|----------:|---------------:|
| Ubuntu / Windows x64 (public repos)      |  4 vCPU   |     16 GB |          14 GB |
| Ubuntu / Windows x64 (private repos)     |  2 vCPU   |      8 GB |          14 GB |
| macOS Intel                             |  4 CPU    |     14 GB |          14 GB |
| macOS arm64                             |  3 CPU    |      7 GB |          14 GB |

<br/>

* [**Billing**](https://docs.github.com/en/billing/concepts/product-billing/github-actions)
  * Standard runners: free for public repositories; included compute allowance for private repositories

<br/>
<br/>

| Operating system | Per-minute rate (USD, standard runners) |
|:-----------------|:---------------------------------------|
| Linux x64 2-core | $0.006                                 |
| macOS            | $0.062                                 |
| Windows x64 2-core | $0.010                               |

Notes:

Standard runner examples, not larger runners or ubuntu-slim. Hardware varies by architecture and runner type.
Specifications and rates checked December 8, 2026; verify before a session.
Included compute moved to a dollar-based allowance in October 2026; the old minute multipliers no longer describe billing.
Larger runners, artifact storage and cache storage have their own billing rules. Self-hosted infrastructure remains your responsibility.
Billing summary on workflow or usage report at organization level.
https://docs.github.com/en/actions/reference/runners/github-hosted-runners
https://docs.github.com/en/billing/reference/actions-runner-pricing

##==##
<!-- .slide: class="with-code" -->

# Preinstalled software

* [**Ubuntu 24.04 LTS**](https://github.com/actions/runner-images/blob/main/images/ubuntu/Ubuntu2404-Readme.md) (image 20261129.29.1):

```
Bash 5.2.21(1)-release
Node.js 22.23.5
Perl 5.38.2
Python 3.12.3
Ruby 3.2.3
...
```

* Customize tools

```yaml[]
    - name: Install jq tool
      run: |
          sudo apt-get update
          sudo apt-get install jq
```

Notes:

apt-get, brew, choco etc
This is a dated image snapshot, not a fixed contract. Check the Set up job log for the image used by a run.
Use setup actions to select the application's language version explicitly.
The Node.js runtime used internally by an action is separate from the version installed for your application.
