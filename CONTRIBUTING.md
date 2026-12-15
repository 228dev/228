# Contributing

Thank you for helping improve 228.dev.

This repository holds the public pieces: the documentation, the plugin manifests, the MCP Registry entry and the skill. The hosted server and the designs live elsewhere, so questions about them go to [support](SUPPORT.md).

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
