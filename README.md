# Automatos Homebrew tap

Homebrew formulae for Automatos command-line tools.

| Formula | What it installs | Source |
|---|---|---|
| `automatos` | The Automatos CLI, published on PyPI as `automatos-cli` | [`clients/automatos-cli`](https://github.com/AutomatosAI/automatos-ai/tree/main/clients/automatos-cli) |

## Install

```sh
brew install automatosai/tap/automatos
automatos --version
```

`Formula/automatos.rb` is written by the CLI release workflow in
[AutomatosAI/automatos-ai](https://github.com/AutomatosAI/automatos-ai) each time a
`cli-v*` release is published. Until the first release lands, this tap has no
formula and the install command above fails.

## Issues

Report problems with the CLI or the formula in
[AutomatosAI/automatos-ai](https://github.com/AutomatosAI/automatos-ai/issues).
