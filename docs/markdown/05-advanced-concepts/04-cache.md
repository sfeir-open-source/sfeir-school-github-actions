<!-- .slide: -->
# Cache

"*Use caching when you want to reuse files that don't change often between jobs or workflow runs.*"

* Embedded cache

  * npm, yarn, pnpm	=> setup-node
  * pip, pipenv |	setup-python
  * gradle, maven |	setup-java
  * ruby gems |	setup-ruby
  * go.sum | 	setup-go

* Explicit cache
  * use `actions/cache`

Notes:

##==##
<!-- .slide: -->

# Cache

## actions/cache

![float-right h-200](./assets/images/action_cache.png)

* Provided by GitHub
* Cache directories, path, or pattern
* Restore cache based on the key
  * partially restore key with restore-keys
* Save a new cache on a miss after successful execution, when writes are allowed
* Delete by UI or API

<br/>
<br/>

* Defaults (not universal hard limits)
  * 10 GB per repository; paid expansion depends on account settings
  * Eviction after 7 days without access by default; retention can be configured

Notes:

Storage/retention became configurable in November 2025.
A cache may be missing: always install dependencies before testing.
Never cache secrets; untrusted workflows may read accessible caches.
Since June 2026, low-trust triggers have read-only default-branch cache access by default.
The optional cache-mode setting controls access; do not override safe defaults just to make a lab save a cache.
https://docs.github.com/en/actions/reference/workflows-and-actions/dependency-caching

##==##
<!-- .slide: class="with-code"-->

# Cache

## Code

```yaml[]
- name: Cache npm downloads
  uses: actions/cache@v6
  env:
    cache-name: cache-node-modules
  with:
    # npm cache files are stored in `~/.npm` on Linux/macOS
    path: ~/.npm
    key: ${{ runner.os }}-build-${{ env.cache-name }}-${{ hashFiles('**/package-lock.json') }}
    restore-keys: |
      ${{ runner.os }}-build-${{ env.cache-name }}-
      ${{ runner.os }}-build-
      ${{ runner.os }}-
```

Notes:

##==##
<!-- .slide: -->

# Cache

## cache miss

![center h-800](./assets/images/workflow-run-with-cache-miss.png)

Notes:

##==##
<!-- .slide: -->

# Cache

## cache hit

![center h-800](./assets/images/workflow-run-with-cache-hit.png)

Notes:
