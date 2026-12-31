# Security

## Report a vulnerability

Report a vulnerability privately through GitHub: open the repository's Security tab and click "Report a vulnerability". The report is visible only to the maintainers. Do not open a public issue for a vulnerability.

This repository is a fork of [pepecoinppc/pepecoin](https://github.com/pepecoinppc/pepecoin) with no affiliation to the Pepecoin project. A report about code this fork changed (the native Apple Silicon build and its CI) belongs here. A vulnerability in the inherited Pepecoin, Dogecoin or Bitcoin Core code should also go to that project, since it affects every build of it.

## Checks that run

- **macOS arm64** (`.github/workflows/macos-arm64.yml`, every pull request and push to master): builds the bundle and checks that it is arm64, that its Berkeley DB version keeps `wallet.dat` compatible, and that it loads no library from outside the bundle other than the system frameworks.
- **linter** (`.github/workflows/linter.yml`, every push and pull request): checks the translation files.
- **Continuous Integration** (`.github/workflows/ci.yml`): the inherited cross-platform build and tests, run by hand only.
- **Scorecard** (`.github/workflows/scorecard.yml`, weekly and on push to master): the OpenSSF Scorecard checks, with results on the Security tab.
- **CodeQL** code scanning for C/C++, Python and the workflows, turned on as the repository's default setup.
- **Dependabot** (`.github/dependabot.yml`): weekly update pull requests for the actions, 7 days after each release.

## Known, accepted risks

- The inherited code has had no independent security audit, and the fork has not reviewed it beyond the files it changed. The ten code-scanning alerts open in December 2026 are all in inherited code: secp256k1 and univalue, the Python test and translation tools, and `share/rpcuser/rpcuser.py`, which prints the password it generates by design. This fork does not change that code.
