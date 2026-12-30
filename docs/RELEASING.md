# Releasing

Releases are automated by `.github/workflows/release.yml`, which builds the app,
publishes a GitHub Release with a zipped `MacPower.app`, and (optionally) bumps
the Homebrew cask.

## One-time setup

1. **The tap** is `hesperialabs/homebrew-tap`, shared with MacThermal. The
   release workflow names it in `TAP_REPO`.
2. *(Optional, for auto-bump)* Create a fine-grained token with hesperialabs as
   resource owner and **Contents** read/write on `homebrew-tap`, and add it to this repo's secrets as **`TAP_GITHUB_TOKEN`**.
   If you skip this, the workflow still cuts the release; you just update the
   cask's `version`/`sha256` by hand from the release notes.

You do **not** need to create or maintain the cask file yourself: when the token
is set, **every release regenerates** `homebrew-tap/Casks/macpower.rb` from
`packaging/homebrew/macpower.rb` (filling in your owner, version, and sha256).

The template is the **single source of truth** — customise the cask in
`packaging/homebrew/macpower.rb` in *this* repo, not in the tap, and your changes
propagate on the next release. (Manual edits in the tap will be overwritten.)

## Cutting a release

```sh
git tag v1.0.0
git push --tags
```

The workflow then:
1. builds the icon + `dist/MacPower.app` (`Scripts/make_icon.sh`, `Scripts/bundle.sh`),
2. zips it as `MacPower-v1.0.0.zip` and computes its `sha256`,
3. creates the GitHub Release with that asset and install instructions,
4. bumps `version` + `sha256` in `homebrew-tap/Casks/macpower.rb` (if the token
   is set).

You can also trigger it manually from the Actions tab (**workflow_dispatch**)
with a tag input.

## Install (end users)

```sh
brew install --cask <owner>/tap/macpower
```

## Versioning

The **git tag is the single source of truth** for the app version — you don't
edit any plist by hand. `Scripts/bundle.sh` derives the version, in priority
order:

1. `MACPOWER_VERSION` env var (the release workflow passes the tag, minus `v`),
2. the latest git tag (`git describe --tags`, e.g. `v1.2.0` → `1.2.0`),
3. `0.0.0` fallback.

It stamps that into the `.app`'s `Info.plist` (and, during the build, the
embedded one), so a released `MacPower.app` reports exactly the tag it was built
from. The app reads it back via `AppInfo.version` (shown in the sidebar footer
and Help window). Local `make bundle` picks up your latest tag automatically;
dev runs from Xcode show the committed placeholder version.

## Notes

- The app is **ad-hoc signed, not notarized**, so downloaded copies are
  quarantined by Gatekeeper. The cask `caveats` tell users how to clear it. For a
  frictionless install, sign with a Developer ID and notarize (see the signing
  step you'd add before `ditto` in the workflow).
- The runner is `xcode-27` (macOS 27 + Xcode 27) so the released app builds with
  the macOS 27 SDK and matches local builds; the tools-version 6.4 manifest also
  needs Xcode 27. It's a preview image — move to the GA macOS 27 label once
  GitHub ships it.
