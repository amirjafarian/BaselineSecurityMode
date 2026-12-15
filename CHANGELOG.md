---
title: Changelog
layout: default
nav_order: 90
permalink: /changelog/
---

# Changelog

{: .no_toc }

All notable changes to this guide are recorded here.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project
aims to follow [Semantic Versioning](https://semver.org/spec/v2.0.0.html) read against the guide
content: **MAJOR** for a restructure of the guide, **MINOR** for new or substantially revised
settings or sections, **PATCH** for wording fixes, link updates and corrections.

Each release records the date its public Microsoft Learn sources were reviewed.

---

## [Unreleased]

Public documentation for the 2026 rollout preview reviewed 2026-12-15.

### Added

- A separate [2026 rollout preview](rollout-2026.md) with five starter checks, workload pilots,
  and dependency-led changes. It adds 27 references and retains the original guide separately.
- The explorer distinguishes the Exchange application access assessment from enforcement and
  flags controls for which a supported reversal needs to be verified before deployment.

---

## [1.0.4] - 2026-10-27

Public documentation reviewed 2026-10-27 (no source changes).

### Changed

- Removed the "No tenant, customer or telemetry data is included" line under the settings groups
  and the "this page does not connect to or change your environment" clause from the guide notice.

---

## [1.0.3] - 2026-10-27

Public documentation reviewed 2026-10-27 (no source changes).

### Changed

- The guide title now reads "Microsoft 365 security configuration guide - Baseline Security Mode
  (BSM)" and links to Microsoft's public Baseline Security Mode settings page on Microsoft Learn
  (opens in a new tab).

---

## [1.0.2] - 2026-10-27

Public documentation reviewed 2026-10-27 (no source changes).

### Changed

- Impact label **Nothing to do** is now **N/A**. It is used where Microsoft already enforces or
  has retired the behavior, so the customer has nothing to configure. The impact filter, key and
  matrix explain the label, and screen readers announce it as not applicable.

---

## [1.0.1] - 2026-10-27

Public documentation reviewed 2026-10-27 (no content changes).

### Added

- Repository link in the guide footer for the source, corrections and license.

---

## [1.0.0] - 2026-10-27

Public documentation reviewed 2026-10-27.

### Added

- Self-contained technical guide covering 27 settings in five groups: Phase 1 - Start here,
  Phase 2 - Expand protection, Phase 3 - Broader security, Other identity controls and Teams Rooms
  guidance.
- Settings explorer with search and filters for group, product, admin surface, impact, reversal and
  type, and an accessible detail view for each setting.
- Configuration guidance for the whole organization with Baseline Security Mode and, for the Office
  settings, for specific groups of users with Office Cloud Policy.
- Impact and reversal guidance that separates reversible, permanent and service-managed settings.
- Products and admin surfaces view and a copyable deployment plan.
- GitHub Pages site, MIT license and project documentation.
