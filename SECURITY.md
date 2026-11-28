# Security policy

## Supported versions

Security fixes are provided for the latest stable release of each project:
[Vidp](https://github.com/vidplabs/vidp/releases/latest) and
[Vingine](https://github.com/vidplabs/vingine/releases/latest). Older
releases and prerelease builds are not supported.

## Reporting a vulnerability

Use GitHub's private vulnerability reporting feature:

- [Report a vulnerability in Vidp](https://github.com/vidplabs/vidp/security/advisories/new)
- [Report a vulnerability in Vingine](https://github.com/vidplabs/vingine/security/advisories/new)

If you are unsure which project is affected, start with Vidp. Do not post
security details in public issues, discussions, or pull requests.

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
