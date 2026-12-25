# Changelog

All notable changes to this project are documented in this file.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project uses [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.3.4] - 2026-08-08

### Changed

- Added a clearer product image and reorganized the README around quick start, configuration, behavior and troubleshooting
- Updated official Kilo CLI documentation links to the canonical `kilo.ai` domain

### Security

- Updated the lockfile to resolve high-severity advisories in the development-only `fast-uri`, `js-yaml` and `undici` dependency paths

## [0.3.3] - 2026-08-02

### Changed

- Improved release packaging validation and test reliability. No change to launcher behavior, settings, command IDs or published icon artwork

## [0.3.2] - 2026-08-01

### Changed

- Added explicit type-checking with stricter TypeScript settings, deterministic VS Code compatibility testing and repository editor settings
- Aligned VS Code API types with the minimum supported editor version and excluded engineering-only metadata from the VSIX package
- Restored only the original global settings after integration tests, avoiding persistence of resolved workspace or default values

### Security

- Updated the lockfile to resolve the `brace-expansion` denial-of-service advisory in the development toolchain
- Pinned GitHub Actions to full commit SHAs and disabled persisted checkout credentials in the read-only CI workflow

## [0.3.1] - 2026-07-25

### Security

- The launch command is now read from user-level settings only. `configuration.get('cliCommand')` also resolves workspace and workspace-folder values, so a cloned repository shipping a `.vscode/settings.json` could choose the command sent to the terminal on the first toolbar click. The extension now inspects the setting and reads `globalValue`/`defaultValue`, matching the hardening the sibling launchers have carried since their first release.

## [0.3.0] - 2026-07-14

### Changed

- Superseded the `0.2.11` release with the same direct terminal launch behavior and manual installation guidance

## [0.2.11] - 2026-07-13

### Changed

- Removed automatic npm installation, temporary installer scripts and terminal shell execution inspection
- Kept the trusted-workspace launch flow while sending the configured command directly to the integrated terminal
- Directs users with a missing Kilo CLI only to the verified official installation documentation

### Security

- Reduced the extension runtime surface by removing generated scripts and child-process shell execution

## [0.2.10] - 2026-07-13

### Changed

- Clarified trademark notices, third-party terms references and product metadata

## [0.2.9] - 2026-07-10

### Changed

- Upgraded TypeScript from `^5.0.0` to `^7.0.0` (resolved 7.0.2). No source or configuration changes were required.
- Raised the minimum required VS Code version to `^1.103.0` and aligned `@types/vscode` to match, so `vsce` validation passes against the declared engine floor.

### Security

- Resolved npm security vulnerabilities via `npm audit fix`

## [0.2.8] - 2026-06-19

### Added

- Added `CONTRIBUTING.md`, `SECURITY.md` and `TRADEMARKS.md` governance documents for the public repository
- Added a Workspace Trust check to the launch command so the agent is not started in untrusted workspaces
- Added the `untrustedWorkspaces` capability, machine/window setting scopes and a `test:unit` script

### Changed

- Raised the minimum required VS Code version to `^1.93.0`, the actual floor for the terminal shell integration APIs the launcher uses (previously declared `^1.86.0`)
- Compiled against the `ES2022` target to align with the rest of the launcher family

## [0.2.7] - 2026-06-12

### Changed

- Unified the `LICENSE` copyright holder to **Michael Gasperini (Mikesoft)**. No functional changes.

## [0.2.6] - 2026-06-12

### Changed

- Improved Marketplace discoverability with the **AI** and **Chat** categories, a more descriptive title and summary, and reordered keywords
- Added Marketplace, Open VSX and GitHub Sponsors badges, a `sponsor` link and a pointer to **Super CLI** (the all-in-one launcher) to the README. No functional changes.

## [0.2.5] - 2026-05-30

### Changed

- Documented the existing interactive guided install prompt with the official Kilo CLI npm package command

## [0.2.4] - 2026-05-03

### Changed

- Updated documentation to reflect the current interactive terminal install prompt behavior

## [0.2.3] - 2026-05-03

### Changed

- Shortened the terminal install prompt and hid the internal prompt runner command from normal terminal output

## [0.2.2] - 2026-05-03

### Changed

- Replaced the VS Code missing CLI warning with an interactive terminal install prompt

## [0.2.1] - 2026-05-03

### Fixed

- Reduced false positives in the missing CLI warning when an installed `kilo` command reports unrelated missing files

## [0.2.0] - 2026-04-20

### Added

- Added an `Install` button to the missing CLI warning that opens a new terminal and runs the installation command automatically

### Changed

- Updated end-user documentation for the new one-click install flow

## [0.1.9] - 2026-04-17

### Changed

- Clarified the README for end users, focusing on setup, behavior, configuration and troubleshooting

## [0.1.8] - 2026-04-17

### Changed

- Updated the packaged launcher mark and Marketplace icon assets to match the current branding
- Documented the launcher SVG and Marketplace PNG as separate packaged assets

## [0.1.7] - 2026-04-17

### Changed

- Aligned the command toolbar icon with VS Code UI icon guidance using a minimal monochrome SVG based on `currentColor`
- Regenerated the Marketplace icon as a 256x256 branded PNG asset while keeping the product brand colors for store surfaces

## [0.1.6] - 2026-04-17

### Changed

- Refreshed the extension logos and Marketplace icon assets

## [0.1.5] - 2026-04-17

### Changed

- Added a guided install warning when shell integration confirms that the default `kilo` command is missing from the terminal environment
- Kept the non-blocking launch flow while avoiding false positives for custom commands and unrelated terminal failures
- Updated end-user documentation for the new missing-install feedback path

## [0.1.4] - 2026-04-16

### Changed

- Removed the blocking local `kilo` PATH pre-check so launches rely on the integrated terminal environment
- Opened new terminals in the active editor workspace when possible, with a workspace fallback for multi-root windows
- Opened extension settings using the runtime extension id instead of a hardcoded marketplace identifier

## [0.1.3] - 2026-04-16

### Changed

- Standardized public naming as `Kilo CLI launcher` across metadata and documentation
- Clarified setup and Windows command examples for Kilo CLI launch commands

## [0.1.2] - 2026-04-13

### Changed

- Updated documentation and release packaging

## [0.1.1] - 2026-04-13

### Changed

- Updated release assets and packaging output

## [0.1.0] - 2026-04-13

### Changed

- Published the initial public project details and documentation
- Refined Marketplace presentation and repository materials
- Refreshed release assets and packaging output

## [0.0.9] - 2026-04-12

### Changed

- Updated project maintenance and packaging materials
- Refreshed project documentation

### Fixed

- Improved overall reliability and packaging consistency

## [0.0.8] - 2026-04-12

### Fixed

- General stability improvements

## [0.0.7] - 2026-04-11

### Added

- Added minor usability and packaging improvements

### Changed

- Updated extension metadata, labels and project documentation

### Fixed

- Improved local CLI validation behavior

## [0.0.6] - 2026-04-11

### Added

- Added minor usability and packaging improvements

### Changed

- Updated extension metadata and supporting documentation

### Fixed

- Improved local CLI validation behavior

## [0.0.5] - 2026-04-11

### Changed

- Documentation and packaging updates

## [0.0.4] - 2026-04-11

### Changed

- Release preparation updates

## [0.0.3] - 2026-04-11

### Changed

- Updated project assets

## [0.0.2] - 2026-04-11

### Changed

- Updated Marketplace metadata and release assets
- Refined public project information
- Added support information

## [0.0.1] - 2026-04-11

### Added

- Initial release

[Unreleased]: https://github.com/TheStreamCode/vscode-kilo-cli-launcher/compare/v0.3.4...HEAD
[0.3.4]: https://github.com/TheStreamCode/vscode-kilo-cli-launcher/compare/v0.3.3...v0.3.4
[0.3.3]: https://github.com/TheStreamCode/vscode-kilo-cli-launcher/compare/v0.3.2...v0.3.3
[0.3.2]: https://github.com/TheStreamCode/vscode-kilo-cli-launcher/compare/v0.3.1...v0.3.2
[0.3.1]: https://github.com/TheStreamCode/vscode-kilo-cli-launcher/compare/v0.3.0...v0.3.1
[0.3.0]: https://github.com/TheStreamCode/vscode-kilo-cli-launcher/compare/v0.2.11...v0.3.0
[0.2.11]: https://github.com/TheStreamCode/vscode-kilo-cli-launcher/compare/v0.2.8...v0.2.11
[0.2.8]: https://github.com/TheStreamCode/vscode-kilo-cli-launcher/compare/v0.2.7...v0.2.8
[0.2.7]: https://github.com/TheStreamCode/vscode-kilo-cli-launcher/compare/v0.2.6...v0.2.7
[0.2.6]: https://github.com/TheStreamCode/vscode-kilo-cli-launcher/compare/v0.2.5...v0.2.6
[0.2.5]: https://github.com/TheStreamCode/vscode-kilo-cli-launcher/compare/v0.2.4...v0.2.5
[0.2.4]: https://github.com/TheStreamCode/vscode-kilo-cli-launcher/compare/v0.2.3...v0.2.4
[0.2.3]: https://github.com/TheStreamCode/vscode-kilo-cli-launcher/compare/v0.2.2...v0.2.3
[0.2.2]: https://github.com/TheStreamCode/vscode-kilo-cli-launcher/compare/v0.2.1...v0.2.2
[0.2.1]: https://github.com/TheStreamCode/vscode-kilo-cli-launcher/compare/v0.2.0...v0.2.1
[0.2.0]: https://github.com/TheStreamCode/vscode-kilo-cli-launcher/compare/v0.1.9...v0.2.0
[0.1.9]: https://github.com/TheStreamCode/vscode-kilo-cli-launcher/releases/tag/v0.1.9
