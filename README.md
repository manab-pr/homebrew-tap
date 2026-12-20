# Homebrew tap for dolphin

[dolphin](https://github.com/manab-pr/dolphin) is a self-hosted context hub that keeps a team's AI coding agents in sync. This tap installs its command-line tool on macOS and Linux.

```sh
brew install --cask manab-pr/tap/dolphin
```

Homebrew asks you to trust a tap the first time you install from it:

```sh
brew trust manab-pr/tap
```

To update:

```sh
brew upgrade --cask dolphin
```

The cask in `Casks/dolphin.rb` is written by dolphin's release workflow. Report problems in the [dolphin repository](https://github.com/manab-pr/dolphin/issues).
