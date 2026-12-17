# zf0x00/homebrew-tap

Homebrew formulae for [OneMemory](https://github.com/zf0x00/one-memory): one shared, local memory across Antigravity, Claude Code, Codex and other AI coding harnesses.

## Install

```bash
brew install zf0x00/tap/one-memory && one-memory install
```

`one-memory install` connects OneMemory to the Antigravity, Claude Code and Codex installs it finds. Restart those harnesses afterwards.

Upgrade with `brew upgrade one-memory`. Before `brew uninstall one-memory`, run `one-memory uninstall --harness all`.

The formula's source template lives in the main repository at [`packaging/homebrew/one-memory.rb`](https://github.com/zf0x00/one-memory/blob/main/packaging/homebrew/one-memory.rb).
