# Development flow

How a change to this repo gets to `main`. The binding rules are in [AGENTS.md](../AGENTS.md#development-flow); the
steps as a model are in [architecture/dev-flow](architecture/dev-flow/atlas.yaml).

1. Commit: the `prek` commit hooks.
2. Push: `prek run --all-files`, advisory.
3. Landing: a pull request with the required check `gate`.
4. After the merge: `ci.yml` on `main`.
5. Nightly: `nightly.yml`, the hooks again and a secret scan of the whole history.
