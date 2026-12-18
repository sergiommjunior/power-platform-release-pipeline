# Power Platform release pipeline

An Azure DevOps pipeline that builds the "Store Requests" Power Platform solution and deploys it to
DEV, TST and PRD with the Power Platform CLI (`pac`).

This is a practice project. It starts from a pipeline that broke three release rules and shows how
each one was fixed. All environments, IDs and addresses are sample values.

## How a release works

```
Build  ->  DEV  ->  TST  ->  approval  ->  PRD
```

1. **Build** packs the managed solution, runs the solution checker and publishes the result.
2. **DEV** and **TST** import that same package, one after the other.
3. **PRD** runs only if TST succeeded, the run is from `main`, and the release manager approves it.

Each deployment stage reads its own client secret from Azure Key Vault, signs in, and imports the
solution with the settings file of its environment.

## What was fixed

| Problem | Risk | Fix |
|---|---|---|
| PRD was a regular job that depended only on the build and always ran | Production could be deployed without approval, or after TST failed | PRD is a `deployment` job on the `prd` environment and depends on TST |
| One client secret was written in the pipeline and used everywhere | Anyone with access to the repository could read it | Each stage reads its own secret from Key Vault at run time |
| TST used the production service desk and the DEV connection | Tests could create real tickets in production | `settings/tst.json` uses the test address and TST's own connection |

Two more changes were made along the way:

- **Repository checkout.** Deployment jobs in Azure DevOps do not check out the repository by default,
  so the import could not have found its settings file. Each deployment stage now checks it out.
- **Production only from `main`.** The trigger limits automatic runs to `main`, but a manual run can
  use any branch. PRD is now skipped for other branches.

The original secret is still in the git history. Removing a secret from a file does not make it safe:
in a real project it must also be revoked and replaced.

## Files

- [`pipelines/release.yml`](pipelines/release.yml): the pipeline.
- [`settings/`](settings): one deployment settings file per environment.
- [`RELEASE_RULES.md`](RELEASE_RULES.md): the three release rules.
- [`ENVIRONMENTS.md`](ENVIRONMENTS.md): the correct values for each environment.
- [`check/check.py`](check/check.py): checks the files against the rules.

## Run the check

You need Python 3 and nothing else:

```
python3 check/check.py
```

On Windows, if it stops with a `UnicodeEncodeError`, turn on UTF-8 first. In PowerShell:

```
$env:PYTHONUTF8=1; python3 check/check.py
```

## Using it in Azure DevOps

The pipeline has not been run in Azure DevOps, and the check only looks at the text of the files.
To run it, you would need:

- The solution source in `src/StoreRequests`, which is not in this repository.
- Your own environment URLs, tenant ID and application IDs in `pipelines/release.yml`, and your own
  values in `settings/`.
- Azure DevOps environments named `dev`, `tst` and `prd`, with an approval check on `prd`.
- A Key Vault named `kv-storerequests` with the secrets `pp-secret-dev`, `pp-secret-tst` and
  `pp-secret-prd`, and a service connection named `azure-keyvault-reader` that can read them.
- A sign-in step in the Build stage. `pac solution check` calls an online service, and Build does not
  sign in yet.

A branch control check for `main` on the `prd` environment is also recommended, because a condition in
the YAML file can be edited in another branch.

## Credits

The original project and exercise are by [Natanael Cobos](https://github.com/natacobos):
[store-requests-release](https://github.com/natacobos/store-requests-release). The fixes are by
[Sergio Júnior](https://github.com/sergiommjunior).
