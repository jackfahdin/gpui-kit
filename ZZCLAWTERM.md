# ZzClawTerm fork notes

This branch carries ZzClawTerm's local source and CI changes to `gpui-kit` on
the `nyaterm` branch.

- Fork: <https://github.com/jackfahdin/gpui-kit>
- Upstream: <https://github.com/nyakang/gpui-kit>
- Branch: `nyaterm`
- Previous upstream revision: `a4c92a92dfe87c194a2f2859468f6d80b936c2ae`
- Merged upstream revision: `d8a11025b4cb1b279cc8548b004436113611cfb2`
- Coherent Zed revision: `d546d5176c9f01716ced403ae7717b7084e42388`

## Local changes

- All six Zed-derived workspace dependencies use `jackfahdin/zed` at the
  coherent revision above. This prevents duplicate GPUI source identities and
  type mismatches between the application, Kit, Base and Component.
- `script/check-gpui-pin.ts` requires those dependencies to use the owned fork,
  matching the source-of-truth policy.
- The native facade test command in `.github/workflows/nyaterm.yml` quotes
  `exports::` so the workflow is valid YAML.
- Upstream now coalesces rounded-quad fragments in the block-surface tests, so
  the earlier local test correction is no longer carried separately. Menu,
  notification and native-overlay implementations come from the upstream
  `nyaterm` branch without a second copy.
- `NYATERM.md` remains as the historical patch record from the original fork.

## Validation on Windows

```sh
cargo check -p gpui-kit -p gpui-component
cargo test -p gpui-base --test block_surface --features test-support
cargo test -p gpui-component menu::popup_menu --lib
```

The Kit and Component checks passed. All ten block-surface tests and all seven
selected popup-menu tests passed. The lockfile uses one coherent
`jackfahdin/zed` source. Bun is not installed on the validation host, so the pin
script is left for the branch workflow, where Bun is installed explicitly.

## Upstream sync — 2026-11-30

Merge `nyakang/gpui-kit` `d8a11025b4cb1b279cc8548b004436113611cfb2`
while preserving the owned-fork dependency policy and local test-support fixes.

- Keep all six Zed dependencies on `jackfahdin/zed` at
  `d546d5176c9f01716ced403ae7717b7084e42388`; Cargo regenerated the lockfile
  with one corresponding source identity.
- Keep the pin check pointed at the owned fork and retain the quoted native
  facade test command in the branch workflow.
- Remove the accidentally duplicated `Styled` and `ParentElement` impls for
  `Observed<E>`, retaining the original implementations whose bounds match its
  `Element` implementation.
- Use `E: ScrollableElement + Element` for the test-support `ScrollableElement`
  impl and express its wrapper supertrait requirements on `Self`. `Observed<E>`
  uses registration-bearing prepaint state rather than `Option<Hitbox>`, so the
  previous associated-type bound made the wrapper's `Element` implementation
  ineligible and blocked observed popup menus from using `vertical_scrollbar`.
- Enable Component's own `test-support` feature for library tests through a
  self dev-dependency, matching Base. Joint Base/Component test runs therefore
  cannot enable observed elements without their Component forwarding impls.
- Retain the upstream `NYATERM.md` additions alongside this fork record.

Validation on Windows with Rust 1.99.1:

```sh
RUSTUP_AUTO_INSTALL=0 cargo check -p gpui-component --features test-support
RUSTUP_AUTO_INSTALL=0 cargo test -p gpui-base -p gpui-component --lib -- --test-threads=4
RUSTUP_AUTO_INSTALL=0 cargo fmt --all -- --check
RUSTUP_AUTO_INSTALL=0 cargo metadata --locked --format-version 1
```

The Component check, formatting and locked metadata resolution passed. Base
passed 1813 library tests and Component passed 863, for 2676 tests with no
failures. The resolved graph contains 23 packages from one `jackfahdin/zed`
source at the coherent revision and no `nyakang/zed` package. Bun is not
installed on this host, so `bun script/check-gpui-pin.ts` remains covered by the
branch workflow rather than local execution.

The coherent Zed revision was subsequently advanced to
`d546d5176c9f01716ced403ae7717b7084e42388` to include the macOS Objective-C
fixture and headless owned-upload CI fixes. Cargo regenerated 23 package source
entries to the same revision. The complete Base/Component suite again passed
1813 + 863 tests, and formatting and locked metadata resolution passed.
