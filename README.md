# amalitlab/homebrew-amalit-cli

Homebrew tap for the [Amalit](https://us.amalit.ai) CLI.

```sh
brew tap amalitlab/amalit-cli
brew install --cask amalit
```

Casks are bumped by [amalit-cli](https://github.com/amalitlab/amalit-cli)'s
release workflow (goreleaser) — or manually from a release's `checksums.txt`
while the `HOMEBREW_TAP_TOKEN` secret is not yet configured there.

## Moving from the `hadron` cask

The `hadron` cask (last version 1.6.0) was removed in the Hadron-to-Amalit rename; the CLI is
now the `amalit` cask. To switch:

```sh
brew uninstall --cask hadron
brew untap hadron-memory/hadron-cli
brew tap amalitlab/amalit-cli
brew install --cask amalit
```

`Casks/amalit.rb` is written by the `amalit-cli` release workflow (goreleaser); its description
and homepage come from that repository's `.goreleaser.yaml`, so change them there, not here.
