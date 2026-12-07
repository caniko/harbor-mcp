# harbor-mcp

<!-- simit:badges:start -->

[![CI](https://img.shields.io/badge/CI-managed-2088ff)](.github/workflows/ci.yaml)

<!-- simit:badges:end -->

Plans semver-correct version bumps for Cargo packages and Python (PEP 621)
projects across repositories, then applies them in dependency order. Use it as
an MCP server for agents or as a CLI.

```sh
harbor-mcp plan --repo ../core --repo ../app        # read-only plan
harbor-mcp plan --repo . --base v0.11.0             # plan from a release commit
harbor-mcp plan --repo . --json > plan.json
harbor-mcp apply plan.json                           # write the version edits
harbor-mcp inventory --repo .                        # versions, baselines, drift
harbor-mcp mcp                                       # stdio MCP server
```

## What it decides

For each package:

1. **Baseline.** Use a release tag naming the current version
   (`name/vX`, `name-vX`, or `name@X`; bare `vX` or `X` also works for a
   root package or when the repository has one version source). Without a
   matching tag, use the newest version change. If the version never changed,
   an initial version is unreleased and its first release keeps that version;
   a package imported at a later version uses its introduction as the baseline.
   For released packages, `--base REV` (MCP `base`) overrides the comparison
   point with any ancestor of `HEAD`, typically the previous release commit or tag.
2. **Change level.** For packages with a baseline, the level is the strongest
   signal from:
   - Conventional Commits since the baseline on the package's paths: `!` or
     `BREAKING CHANGE` is major, `feat` minor, `docs`/`test`/`ci`/`style`
     nothing, and any other commit a patch. Paths of unreleased dependencies in
     the same repository count too: those dependencies ship inside their
     dependents.
   - Changelog `[Unreleased]` entries read at `HEAD` (not diffed against the
     baseline): `Removed` or a `BREAKING` note is major,
     `Added`/`Changed`/`Deprecated` minor, and other entries a patch.
   - API comparison against the baseline: `cargo semver-checks` for Cargo
     libraries, `griffe check` for Python packages. Both run only for changed
     packages that publish. Commit markers can miss removed public items, so
     `--no-api-checks` (MCP `apiChecks: false`) refuses to plan publishable
     units with a public API unless the package explicitly sets
     `api_check = false`. `--allow-unchecked-publishable` (MCP
     `allowUncheckedPublishable: true`) permits those plans, marking entries
     `api_checked: false` and adding an `api not checked (<reason>)` line to
     the text plan.
3. **Release units.** Packages that share a version source (Cargo
   `version.workspace = true`) or `follow` another package move together at
   the strongest member's level.
4. **Propagation.** A released package that depends on a bumped unit gets at
   least a patch, repeated until nothing changes. Dev dependencies and
   dependency groups don't propagate.
5. **Version arithmetic.** Under Cargo's pre-1.0 rules, a breaking change
   bumps `y` in `0.y.z`; other changes bump `z`. In `0.0.z`, every change
   bumps `z`. A prerelease advances to its release version.
6. **Requirements and anchors.** A dependent whose requirement excludes the
   new version gets a rewrite (Cargo) or a manual item (PEP 508). Anchor
   files such as `CITATION.cff` follow their package; drift is reported.

The plan lists packages dependencies-first and names the steps other tools
own.

## Python API targets

`griffe check` supports only these backend layouts:

- `setuptools.build_meta`: explicit `packages` including every on-disk
  subpackage, optionally with `package-dir = {"" = ...}`, and `py-modules`.
  With no declaration or setup sidecar, a uniquely matching flat or `src/`
  package named after the distribution is assumed.
- `poetry.core.masonry.api`: explicit wheel `packages` without globs or `to`,
  or the default canonical name when exactly one candidate exists.
- `hatchling.build`: explicit wheel `packages`, without build-level `packages`,
  or build- or wheel-level `force-include`, `sources` or `only-include`.
- `maturin`: explicit `python-source` and `module-name`, without
  `python-packages`.

Other layouts and backends, including Flit, are `api_unknown`. Declarations
never fall back to the name heuristic. An unknown layout at either revision
prevents API comparison. With API checks disabled, planning refuses publishable
packages with a detected API target (now or at the baseline) or an unknown API
layout unless you supply `--allow-unchecked-publishable` (or set the
per-package `api_check = false` exemption above).

## What it owns and what it delegates

| Concern                                                                                                        | Owner                                                                                                                 |
| -------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------- |
| Cross-repository package graph, baselines, level, propagation, ordering, pre-1.0 rules, anchors, version edits | harbor-mcp                                                                                                            |
| Rust public-API breakage                                                                                       | [cargo-semver-checks](https://github.com/obi1kenobi/cargo-semver-checks)                                              |
| Python public-API breakage                                                                                     | [griffe](https://mkdocstrings.github.io/griffe/) `check`                                                              |
| Changelog, release commit, signed tag, crates.io/PyPI publishing, workspace publish order                      | [simit](https://github.com/caniko/simit) (`simit release`, `simit release plan`) or the repository's own release tool |
| Lockfiles                                                                                                      | `cargo update --workspace`, `uv lock`                                                                                 |
| Moving flake-input pins in consuming repositories                                                              | Fleetix supply graph (`fleetix_supply_consumers`, `fleetix_supply_land`) and Canix's pin train                        |

harbor-mcp never commits, tags, publishes or deposits archives.

## MCP tools

| Tool        | Effect                                                                                                                          |
| ----------- | ------------------------------------------------------------------------------------------------------------------------------- |
| `inventory` | Packages, versions, baselines, units, dependencies, anchors and drift. Reads no history.                                        |
| `plan`      | The full bump plan. Read-only.                                                                                                  |
| `apply`     | Writes a plan's edits. Lists them unless `write: true`. Refuses if a repository moved past the plan or a touched file is dirty. |

```json
{ "mcpServers": { "harbor-mcp": { "command": "harbor-mcp", "args": ["mcp"] } } }
```

## Configuration

Each repository may commit a `harbor-mcp.toml`; `--config` (or the MCP
`config` argument) layers another on top.

```toml
exclude = ["tests/fixtures/**"]      # manifest globs to skip

[[package]]
id = "cargo:api"                     # or "pypi:<normalized-name>"
paths = ["."]                        # extra paths whose commits count
anchors = [{ file = "CITATION.cff", key = "version" }]
follow = "cargo:other"               # lockstep with another package
api_check = false                    # skip cargo-semver-checks / griffe
```

`examples/syndb.toml` is the SynDB release policy.

## Limits

- A dependency's breaking change reaches a dependent as a patch unless the
  dependent's own API check catches it. Re-exported types are not traced.
- Python requirement rewrites are listed, not written.
- Anchors are top-level `key: value` lines.
- Versions must be semver-like; others are reported and left alone.
