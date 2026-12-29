# berth-labs/homebrew-berth

Homebrew tap for [**Berth**](https://github.com/berth-labs/berth) — a local-first macOS workbench for AI coding sessions, shared context, MCP servers and skills.

## Install

```sh
brew tap berth-labs/berth
brew trust berth-labs/berth
brew install --cask berth-labs/berth/berth
```

Homebrew requires trusting third-party taps before installing from them; `brew trust berth-labs/berth` grants that trust once.

## Upgrade

```sh
brew upgrade --cask berth
```

## Uninstall

```sh
brew uninstall --cask berth
brew untap berth-labs/berth
```

`Casks/berth.rb` is updated automatically from the latest stable [GitHub Release](https://github.com/berth-labs/berth/releases) `berth.rb` asset by the **Sync cask** workflow. Manual runs are available from the Actions tab.

See the [main repository](https://github.com/berth-labs/berth) for documentation, releases and issues.
