# skwish-cli

This repository hosts release artefacts for the **skwish** command-line tool, distributed via the [`rennarda/homebrew-skwish`](https://github.com/rennarda/homebrew-skwish) Homebrew tap.

The CLI source code lives in the main private Skwish repo. Each release tag here corresponds to a notarised Universal binary tarball attached as a release asset. The Homebrew formula's `url` field points at those assets.

## Install

```sh
brew tap rennarda/skwish
brew install skwish
```

See the tap repo for full instructions, requirements, and how the IAP unlock works.

## Releases

Maintainers: cut new releases by running `scripts/release-cli.sh <version>` from the main Skwish repo on a developer Mac. The script handles SwiftPM build, Developer ID signing, notarytool submission, and tarball production — then prints the values needed to bump the formula in `homebrew-skwish`.
