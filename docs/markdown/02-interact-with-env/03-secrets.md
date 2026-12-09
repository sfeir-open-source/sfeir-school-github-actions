<!-- .slide: class="two-column"-->
# Secrets 

* Encrypted storage
* Masked in logs (best effort): never print secrets
* 3 levels
  * repository
  * environment
  * organization

##--##

![mr-200 mt-200 ](./assets/images/secrets.png)

Notes:

48 KB size limit. <br/>
1,000 organization secrets, 100 repository secrets, and 100 environment secrets. <br/>
access 100 <br/>

only alphanumeric characters ([a-z], [A-Z], [0-9]) or underscores (_). Spaces are not allowed. <br/>
no starting with the GITHUB_ prefix. <br/>
no starting with a number. <br/>
no case-sensitive. <br/>

##==##
<!-- .slide: class="two-column"-->

## Secret in action: 

```yaml[]
steps:
  - name: Hello world action
    uses: octo-org/example-action@v1 # Placeholder: choose a trusted action
    with: # Set the secret as an input
      super_secret: ${{ secrets.SuperSecret }}
```

##--##

## Secret in bash :

```yaml[]
steps:
  - shell: bash
    env:
      SUPER_SECRET: ${{ secrets.SuperSecret }}
    run: |
      example-command "$SUPER_SECRET"
```

Notes: 

Préco : utiliser un outil tiers pour stocker des secrets et les injecter par une action <br/>
secrets.GITHUB_TOKEN is available automatically. Transformed secrets may not be masked.
For cloud authentication, prefer short-lived credentials via OIDC when supported.

