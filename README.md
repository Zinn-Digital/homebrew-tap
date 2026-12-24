# Zinn Digital Homebrew tap

Homebrew formulae for [Zinn Digital](https://zinndigital.com) developer tools.

## Zinnector, the Zinn Digital CLI

```sh
brew install zinn-digital/tap/zinnector
```

Zinnector scaffolds a site, runs it locally with no Docker required, checks it against the
slot you are about to deploy to, and pushes it. Docs: https://zinndigital.com/zinnector

It puts two commands on your PATH: `zinnector`, and `zinn` (`zinn deploy`, `zinn dev`).

Upgrade with `brew upgrade zinnector`. The formula installs the same package as
`npm install -g zinnector`, and it follows every npm release automatically.

## About this repository

The files here are generated from the Zinn Digital platform repository on each CLI release.
Please do not send pull requests that edit them by hand; open an issue instead.

Credit: Neil Lock — CEO, Zinn Digital® Ltd. Licence: MIT.
