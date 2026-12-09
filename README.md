# Setup cuenv

GitHub Action to install [cuenv](https://github.com/cuenv/cuenv) in your workflow.
It installs one exact release, checks the binary's SHA-256 before it runs, and
seeds the CUE schema module from digest-checked layers so a moved tag cannot
change what a task runs.

## Usage

```yaml
steps:
  - uses: actions/checkout@v4

  - name: Setup cuenv
    uses: cuenv/setup-cuenv@<commit-sha>
    with:
      version: 0.87.0

  - name: Run cuenv task
    run: cuenv task build
```

Pin the action by commit SHA, as you would any third-party action.

## Inputs

| Input | Description | Default |
| --- | --- | --- |
| `version` | **Required.** The exact release to install, without a `v` prefix, such as `0.87.0`. There is no `latest`. | |
| `sha256-linux-x64`, `sha256-linux-arm64`, `sha256-darwin-arm64` | SHA-256 of the binary for that platform. The one for the runner's platform is used. When it is empty, the digest GitHub publishes for the release asset is used. Set the digests of every platform you run on to also guard against a tampered release. | |
| `schema` | `true` seeds a fresh CUE cache with the verified `github.com/cuenv/cuenv` schema module and sets `CUE_REGISTRY=none`. Every module the project imports must then be that schema. `false` leaves CUE alone. | `true` |
| `schema-zip-sha256` | SHA-256 of the zip layer `registry.cue.works` serves for the module version. When empty, the digest in the registry manifest is used. | |
| `schema-module-sha256` | SHA-256 of the `module.cue` layer of the same version. When empty, the digest in the registry manifest is used. | |
| `github-token` | Token used to read the release asset digest. | `${{ github.token }}` |

Leaving the digests empty checks the downloads against what GitHub and the
registry publish now. Passing them, copied from the release, pins the result:
a changed binary or schema fails the step. cuenv is on `PATH` only once every
check has passed.

## Platform Support

- **Linux**: x86_64 and arm64
- **macOS**: arm64
