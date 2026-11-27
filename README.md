# homebrew-gaze

Homebrew tap for [Gaze](https://github.com/pearleseed/Gaze), Face ID-style face unlock for macOS.

```sh
brew install --cask pearleseed/gaze/gaze
```

Or tap first:

```sh
brew tap pearleseed/gaze
brew install --cask gaze
```

Upgrade with `brew upgrade --cask gaze`. Requires macOS 26 (Tahoe) or later.

Gaze releases are not Apple-notarized; the cask clears the quarantine flag on install and upgrade.

The cask is maintained in the Gaze repository at `Tools/Release/Homebrew/gaze.rb` and copied here on each release.
