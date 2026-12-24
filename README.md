# wine-arm64

CI that builds the [athei/mach9](https://github.com/athei/mach9) arm64 Wine
bundle with FEX from the [lazuee/FEX](https://github.com/lazuee/FEX) fork, for
the Obsidian Games on Mac launcher. Nothing is forked: each workflow checks out
mach9's own build scripts at a release commit, applies the patches in
[`patches/`](patches), and builds on GitHub's macOS 27 runner (`xcode-27`).

Modelled on [mybaixinyu/wowsilicon-arm64](https://github.com/mybaixinyu/wowsilicon-arm64).

## Workflows

Both are manual (**Actions → run workflow**).

| Workflow | mach9 | FEX pin | Loader | Runs? |
|---|---|---|---|---|
| [`build-v4.yml`](.github/workflows/build-v4.yml) | v0.4.0 | `adf45136` | reused from mach9's signed `v0.4.0` release | yes |
| [`build-v8.yml`](.github/workflows/build-v8.yml) | v0.8.1 | `b1c21f77` | ad-hoc | no — see below |

Each uploads `wine-<name>-macos-arm64.tar.xz` (+ its `.sha256`, symbols and
component notes) as a build artifact.

## Signing

This repo holds no Apple Developer ID or Mach9 provisioning profile, so it
cannot sign the loader macOS requires.

- **v0.4.0** keeps its loader as a small `wine.app`; the rest of the tree loads
  through it. The build downloads the signed `wine.app` from mach9's `v0.4.0`
  release (verifying its SHA-256) and bundles it as-is, so the result runs.
- **v0.8.1** seals its entire runtime inside one team-signed `wine.app`, so that
  trick does not apply. Its bundle is signed ad hoc and does **not** start until
  it is re-signed with Mach9's certificate — which the Obsidian Games app does at
  install time.

Mach9's signed loader is only ever reused as-is, never re-signed or edited.

## Patches

`patches/v4` and `patches/v8` apply in order to the mach9 scripts at their
release commit:

- `0001-stage-fex-with-destdir` — stage FEX with `DESTDIR` so the fork's data
  files land in the tree.
- `0002-reuse-signed-loader` (v4) — bundle the signed `wine.app` from a release
  instead of signing one (`LOADER_RELEASE`).
- `0002-adhoc-sign-without-cert` (v8) — sign the bundle ad hoc when no
  certificate is present (`LOADER_ADHOC`).

FEX itself is pointed at the fork by the workflow (`FEX_REPO` + the pin above),
not a patch.

## Notes

- A cold first build compiles Mesa, GStreamer, FEX, DXMT and vkd3d-proton from
  source and can take a few hours; a rolling `ccache` speeds later runs.
- The Wine source is pinned to the exact commit each release was built from
  (`wine_ref`), because mach9's `pins/wine-src.ref` is a moving branch that has
  drifted past these releases. Pass `wine_ref` or `fex_ref` to override.
