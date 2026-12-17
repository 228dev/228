# Contributing

Thank you for helping improve 228.dev.

This repository holds the public pieces: the documentation, the plugin manifests, the MCP Registry entry and the skill. The hosted server and the designs live elsewhere, so questions about them go to [support](SUPPORT.md).

## Pull request titles

Use `type: summary` or `type(scope): summary`. Choose the type that best describes the main change. Start the summary with a verb, describe the outcome and leave off the final period.

| Type | Use for | Example |
| --- | --- | --- |
| feat | New capabilities | `feat(skill): support folder installs` |
| fix | Incorrect behavior | `fix(auth): use the advertised OAuth issuer` |
| docs | Guides, examples and artwork | `docs: refresh the mobile design preview` |
| spec | Protocol contracts and schemas | `spec(mcp): define supported framework values` |
| test | Test coverage | `test: cover expired sessions` |
| ci | Automation and checks | `ci: validate pull request titles` |
| chore | Maintenance and dependencies | `chore(deps): update checkout action` |
| refactor | Internal code cleanup | `refactor: share manifest validation` |
| perf | Performance improvements | `perf: reduce validation time` |
| revert | Undoing a change | `revert: restore the previous logo` |

The Validate workflow checks the lowercase type, optional lowercase scope (letters, digits and single hyphens), one space after the colon and a nonempty, single-line summary without a final period. It checks again when you edit the title. Use the title as the squash commit subject.

## Pull request descriptions

Keep each pull request focused on one outcome. Include related documentation and tests in the same change. A sentence per section is enough for a small correction.

- **Summary** describes what changed and who it affects.
- **Why** explains the problem and links to a relevant issue when available.
- **Validation** lists the checks you ran, their results and anything you could not verify.

## Before you open a pull request

1. For anything larger than a correction, open an issue first so we can agree on the approach.
2. Keep the change to one subject.
3. If you change a manifest, keep the name, version, description and server address the same in all of them.
4. Run the checks. They need Node.js 22 or later and install nothing.

   ```bash
   node scripts/validate.mjs
   node --test scripts/validate.test.mjs
   ```

By contributing, you agree that your work is available under the [MIT License](LICENSE).

## Conduct and security

Everyone taking part follows the [code of conduct](CODE_OF_CONDUCT.md). Report security problems privately, as the [security policy](SECURITY.md) describes.
