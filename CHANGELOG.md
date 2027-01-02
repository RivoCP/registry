# Changelog

All notable changes to **RivoCP Registry** will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).

## [Unreleased]

### Added
- **Micro-Patch `HF-2027-01-02-04` (`patches.json`):** Overhauls the Mail Domains overview table with clickable Mailboxes & Aliases counters, active security icon chips, clickable live Mail-DNS check, and compact ActionGroup menu (pinned to `RivoCP/rivocp@1bad921` with verified SHA-256).
- **Micro-Patch `HF-2027-01-02-03` (`patches.json`):** Suppresses false `beforeunload` ("Leave site?") prompts unless a user genuinely edited a form field (pinned to `RivoCP/rivocp@35c5425` with verified SHA-256).
- **Micro-Patch `HF-2027-01-02-02` (`patches.json`):** Adds CRITICAL-first sorting and contextual 1-click Fix buttons to Security Audit findings (pinned to `RivoCP/rivocp@a434ad2` with verified SHA-256).
- **Micro-Patch `HF-2027-01-02-01` (`patches.json`):** First production `v1.0.0` signed micro-patch hardening `patch-alert-banner.blade.php` (pinned to `RivoCP/rivocp@49a031e` with verified SHA-256).

## [1.0.0] - 2027-01-02

### Added
- **CrowdSec Web UI Addon & 1-Click Docker Template (`registry.json`, `docker-templates.json`):** Added official `addon-crowdsec-web-ui` (`gOOvER/crowdsec-web-ui`, `AGPL-3.0`) and 1-click Docker Compose template `crowdsec-web-ui` (`ghcr.io/goover/crowdsec-web-ui:latest` bound to `127.0.0.1:8096` with CrowdSec LAPI `host.docker.internal:8085` and WAL SQLite).

## [0.0.3] - 2026-12-11

### Changed
- **Licensing (`LICENSE`, `README.md`):** Switched `RivoCP/registry` to **GNU Affero General Public License v3.0 or later (`AGPL-3.0-or-later`)** under `RivoCP Project`.

### Added
- Curated 1-Click PHP Web App catalog (`apps.json`) with 14 official upstream apps (WordPress, Nextcloud, Laravel, Matomo, BookStack, Joomla, Drupal, MediaWiki, TYPO3, Contao, Flarum, PrestaShop, Grav, FreshRSS) supporting `archive`, `composer`, and `github_release` sources.
- Curated Docker Compose Core Templates catalog (`docker-templates.json`) with 10 major-version-pinned stacks (Vaultwarden, Uptime Kuma, n8n, WordPress, Nextcloud, Forgejo, Paperless-ngx, Umami, Ghost, Immich) bound strictly to `127.0.0.1`.
- Automated weekly GitHub Actions validation workflow (`.github/workflows/validate-catalogs.yml`) verifying `apps.json` and `docker-templates.json` schemas, DB version pinning, and `docker compose config`.
- Initial `registry.json` v1.0 catalog with official RivoCP modules (`phpmyadmin`, `filemanager` FileGator v8, `crowdsec`), server add-ons (`addon-borgbackup`, `addon-valkey`, `addon-docker-runtime`), and Filament 5 themes (`theme-rivocp-midnight`, `theme-rivocp-emerald`, `theme-rivocp-slate`).
- Strict JSON Schemas (`schemas/registry.schema.json`, `schemas/extension.schema.json`) and starter manifest templates (`templates/sample-module/`, `templates/sample-theme/`).
- SHA-pinned GitHub Actions validation (`validate.yml`) and security scanning (`security.yml`: CodeQL, Trivy SARIF, OpenSSF Scorecard), `SECURITY.md`, `CODEOWNERS`, and `dependabot.yml`.
