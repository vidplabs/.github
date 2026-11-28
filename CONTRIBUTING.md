# Contributing to Vidp Labs

For substantial changes, open an issue first. Keep pull requests focused, explain what changed and why, and include the tests you ran. See [Support](https://github.com/vidplabs/.github/blob/main/SUPPORT.md) for where to ask questions.

## Build and test

For [Vidp](https://github.com/vidplabs/vidp), use a supported macOS version and install the Homebrew build dependencies:

```sh
brew install mpv pkg-config
export PKG_CONFIG_PATH="$(./scripts/mpv-pkg-config-path.sh)"
./scripts/test-parser.sh
bash scripts/test-release-sources.sh
swift build -c debug
swift test
```

For [Vingine](https://github.com/vidplabs/vingine), run `swift test` and follow the [engine's contributing guide](https://github.com/vidplabs/vingine/blob/main/CONTRIBUTING.md) for its API and platform conventions.

## License and sign-off

Contributions are submitted under the receiving repository's license: GPL-3.0-or-later for Vidp's first-party application code, Apache-2.0 for Vingine, and the repository's stated license elsewhere. That does not change third-party or artwork terms. Contribute only work you have the right to submit.

Sign off each commit under the [Developer Certificate of Origin](https://developercertificate.org/) with `git commit -s`, using your real name and an email you control. If you use GitHub's email privacy setting, use the noreply address shown in your email settings rather than someone else's address. For example, the maintainer's GitHub noreply address is `99809028+mdopeace@users.noreply.github.com`.

The DCO is not a contributor license agreement (CLA). A later relicensing would need the relevant copyright holders’ consent unless their existing license already permits it.

If you use AI assistance, a human must review, test as appropriate, and sign off on the contribution.
