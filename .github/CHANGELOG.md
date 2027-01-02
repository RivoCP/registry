# Changelog

All notable changes to **RivoCP Registry** will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).

## [Unreleased]

### Added
- **CrowdSec Web UI Addon & 1-Click Docker Template (`registry.json`, `docker-templates.json`):** Added official `addon-crowdsec-web-ui` (`gOOvER/crowdsec-web-ui`, `AGPL-3.0`) and 1-click Docker Compose template `crowdsec-web-ui` (`ghcr.io/goover/crowdsec-web-ui:latest`).
- Initial `registry.json` v1.0 catalog with official RivoCP modules (`phpmyadmin`, `filemanager` FileGator v8, `crowdsec`), server add-ons (`addon-borgbackup`, `addon-valkey`, `addon-docker-runtime`), and Filament 5 themes (`theme-rivocp-midnight`, `theme-rivocp-emerald`, `theme-rivocp-slate`).
- Strict JSON Schemas (`schemas/registry.schema.json`, `schemas/extension.schema.json`) and starter manifest templates (`templates/sample-module/`, `templates/sample-theme/`).
- SHA-pinned GitHub Actions validation (`validate.yml`) and security scanning (`security.yml`: CodeQL, Trivy SARIF, OpenSSF Scorecard), `SECURITY.md`, `CODEOWNERS`, and `dependabot.yml`.
