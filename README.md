<div align="center">
  <img src=".github/assets/social-banner.png" alt="RivoCP Registry Banner" width="100%" />

  # RivoCP Registry

  **Official Extension, Module & Theme Store Catalog for [RivoCP](https://github.com/RivoCP/rivocp)**

  [![Validate Registry](https://github.com/RivoCP/registry/actions/workflows/validate.yml/badge.svg)](https://github.com/RivoCP/registry/actions/workflows/validate.yml)
  [![Security Scanning](https://github.com/RivoCP/registry/actions/workflows/security.yml/badge.svg)](https://github.com/RivoCP/registry/actions/workflows/security.yml)
  [![OpenSSF Scorecard](https://api.scorecard.dev/projects/github.com/RivoCP/registry/badge)](https://scorecard.dev/viewer/?uri=github.com/RivoCP/registry)
  [![License](https://img.shields.io/badge/License-BSD--3--Clause-blue.svg)](LICENSE)
  [![Support](https://img.shields.io/badge/Support-donate.goover.dev-ff69b4?logo=ko-fi&logoColor=white)](https://donate.goover.dev)
</div>

---

## ✨ Overview

**RivoCP Registry** is the central, CI-validated index (`registry.json`) for official and community **RivoCP Modules**, **Filament 5 Themes**, and **Server Add-Ons**.

- **Live Feed URLs:**
  - Modules & Themes: `https://raw.githubusercontent.com/RivoCP/registry/main/registry.json`
  - 1-Click PHP Web Apps: `https://raw.githubusercontent.com/RivoCP/registry/main/apps.json`
  - Curated Docker Core Templates: `https://raw.githubusercontent.com/RivoCP/registry/main/docker-templates.json`
- **Zero-Trust Validation:** Every pull request (plus a weekly scheduled CI check) automatically verifies JSON Schema compliance, HTTPS-only URLs, DB major-version pinning, and `docker compose config`.

## 📦 Submitting a Module or Theme
1. Create your module or theme repository using [templates/sample-module/rivocp-extension.json](templates/sample-module/rivocp-extension.json) or [templates/sample-theme/rivocp-theme.json](templates/sample-theme/rivocp-theme.json).
2. Publish a tagged GitHub Release with a `.zip` archive and its `sha256sum`.
3. Add your entry to [registry.json](registry.json) and open a Pull Request.

## 📚 Related Repositories & Documentation
- **Core & Panel:** [RivoCP/rivocp](https://github.com/RivoCP/rivocp)
- **Bare-Metal AutoInstaller:** [RivoCP/autoinstaller](https://github.com/RivoCP/autoinstaller)
- **Docker & E2E Harness:** [RivoCP/docker](https://github.com/RivoCP/docker)
- **Security Policy:** [SECURITY.md](SECURITY.md)
- **Changelog:** [CHANGELOG.md](CHANGELOG.md)
- **Contributors:** [CONTRIBUTORS.md](CONTRIBUTORS.md)
