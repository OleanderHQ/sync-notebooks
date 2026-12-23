<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/logo/dark.svg">
  <img src=".github/logo/light.svg" alt="oleander" width="160">
</picture>

# Sync Notebooks Action
 
GitHub Action that keeps [oleander](https://oleander.dev) notebooks in sync with the `*.notebook.yaml` files in your repository. On pull requests it plans each changed notebook and writes the diff to the job summary. On merge, it saves and publishes them.

See [Sync notebooks](https://docs.oleander.dev/cli/ci#sync-notebooks) in the oleander docs, and [`oleander notebooks sync`](https://docs.oleander.dev/cli/notebooks#sync-a-folder-from-ci) for what each run does.

## Usage

Add an oleander API key as the repository secret `OLEANDER_API_KEY`, then:

```yaml
name: oleander notebooks
on:
  pull_request:
    paths: ["notebooks/**"]
  push:
    branches: [main]
    paths: ["notebooks/**"]

jobs:
  notebooks:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: OleanderHQ/sync-notebooks@v1
        with:
          api-key: ${{ secrets.OLEANDER_API_KEY }}
          path: notebooks
```

To start, pull your existing notebooks with `oleander notebooks pull --all`.

## Inputs

| Name | Default | Description |
| --- | --- | --- |
| `api-key` | required | API key to sync with. Notebooks are saved and published as its owner. |
| `path` | `.` | Files or directories to search for `*.notebook.yaml`, one per line. |
| `mode` | `auto` | `plan`, `sync`, or `auto`. `plan` saves nothing. `auto` plans on pull requests and syncs otherwise. |
| `approve` | `true` | Apply changes that add outputs, a schedule, destinations or a budget. Merging the pull request is the approval. |
| `publish` | `true` | When syncing, publish saved changes to live notebooks. |
| `delete` | `false` | Delete notebooks whose `*.notebook.yaml` files were removed, with their run history and result tables. Plans list them as "would delete". Without it, removed files are reported and the notebooks stay in oleander. |
| `base-ref` | PR base, or the commit before the push | Git ref to compare against for removed files. |
| `cli-version` | latest | CLI version to install, like `1.0.2`. |

The step fails if any file is invalid, needs approval, changed in oleander while syncing, or fails to delete. The action installs the CLI with [setup-cli](https://github.com/OleanderHQ/setup-cli) and passes the key as `OLEANDER_API_KEY`, so no profile is saved on the runner. Tested on Ubuntu runners.
