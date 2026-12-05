# fibers Homebrew tap

```sh
brew install fibersdev/tap/fibers
```

Installs the `fibers` CLI on macOS and Linux. Then sign in once and bind
each repo to your workspace:

```sh
fibers login
fibers init --workspace <slug>
```

Upgrade with `brew upgrade fibers`. The Claude Code plugin is a separate
step: see https://fibers.dev/docs/install-plugin

`Formula/fibers.rb` is written by the fibers release pipeline on every
release. Edits made here by hand are overwritten by the next release.
