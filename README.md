# Homebrew tap for Glintmail

[Glintmail](https://erict16.github.io/glintmail/) is a free, open-source mail app for Mac and Windows with a command line that AI agents such as Claude Code and Codex can use.

## The app and the command

```sh
brew tap erict16/tap
brew trust erict16/tap
brew install --cask glintmail
```

Homebrew asks once to trust a tap that is not its own; that is the second line. You only need it once for both.

This installs the app and the `glintmail` command. The app updates itself.

## Only the command

```sh
brew tap erict16/tap
brew trust erict16/tap
brew install glintmail
```

This installs only `glintmail`, the command line, with no app. It runs on Homebrew's Python and does not need an Apple signature, so macOS shows no warning. Update with `brew upgrade glintmail`. If you already have the app from the cask, you have the command too and don't need this.

## Coming from Ragdoll Mail

Glintmail is Ragdoll Mail with a new name. `brew update` moves `ragdoll-mail` and `ragdoll` over to `glintmail` on its own; your settings, mail and password stay.

The cask and the formula are kept in sync with [packaging/homebrew](https://github.com/erict16/glintmail/tree/main/packaging/homebrew) in the main repository.

## Tuyi

[Tuyi (图译)](https://erict16.github.io/tuyi/) translates the text in DWG / DXF drawings into any language and writes it back into a new file. No AutoCAD needed. Apple silicon Macs only.

```sh
brew tap erict16/tap
brew trust erict16/tap
brew install --cask tuyi
```

This installs the app and the `tuyi` command. Tuyi is not notarized yet: the first time, right-click Tuyi in Applications and choose Open. Update with `brew upgrade --cask tuyi`.
