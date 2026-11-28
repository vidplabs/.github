# Security policy

## Supported versions

Security fixes are provided for the latest stable release of each project:
[Vidp](https://github.com/vidplabs/vidp/releases/latest) and
[Vingine](https://github.com/vidplabs/vingine/releases/latest). Older
releases and prerelease builds are not supported.

## Reporting a vulnerability

Open the **Security and quality** tab for the affected project and choose
**Report a vulnerability**:

- [Vidp security](https://github.com/vidplabs/vidp/security)
- [Vingine security](https://github.com/vidplabs/vingine/security)

For the **Homebrew tap** (`vidplabs/homebrew-vidp`), the **website**
(`vidplabs/vidplabs.github.io`), or reports that affect multiple repositories,
use [Vidp security](https://github.com/vidplabs/vidp/security) and choose
**Report a vulnerability**. Name the affected repository and include any
relevant cask version, website URL, or commit. The Vidp form is also the
fallback if you are unsure where the issue belongs.

Do not post security details in public issues, discussions, or pull requests.

Include the affected project and version, your macOS version if relevant,
the impact, and enough context for us to investigate. Remove secrets and
personal data from attachments. We aim to acknowledge reports within
seven calendar days.

## App signing and updates

Official Vidp app releases are ad-hoc signed, not notarized by Apple.
Vidp checks GitHub Releases for updates on launch and when you choose
**Check for Updates**. When you install an update through the app, Vidp
checks the downloaded archive against the SHA-256 checksum published
with that release. Homebrew users can also update through
`brew upgrade --cask vidp`.
