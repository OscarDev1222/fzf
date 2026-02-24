## Cursor Cloud specific instructions

### Overview

fzf is a Go CLI tool (command-line fuzzy finder). There are no runtime services — it builds to a single static binary.

### Build & Run

The Makefile requires `FZF_VERSION` since this fork has no git tags. Set it before any `make` command:

```sh
FZF_VERSION=0.68.0 make          # build binary to target/
FZF_VERSION=0.68.0 make install  # copy binary to bin/fzf
FZF_VERSION=0.68.0 make test     # Go unit tests
FZF_VERSION=0.68.0 make lint     # gofmt + rubocop + shfmt
```

See `Makefile` for all targets.

### Gotchas

- **Go vendor directory conflict**: Do NOT install Ruby gems into `vendor/` (e.g. `bundle config set path vendor/bundle`). Go will interpret `vendor/` as a Go vendor directory and fail to build. Gems are configured to install into `.bundle/gems` instead.
- **Ruby version**: The `.tool-versions` specifies Ruby 3.4, but Ruby 3.2 (from apt) works fine for all gems (minitest, rubocop).
- **Integration tests** (`make itest` / `ruby test/runner.rb`) require a running tmux session and take several minutes. They are interactive tests that drive fzf inside tmux panes.
- **shfmt** is required for `make lint` — it validates shell script formatting via `shell/update.sh --check`.
