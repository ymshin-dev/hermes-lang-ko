# Validation — v1.1.0

Sources: hermes-agent `main` @ `ad2b705b49` (v0.22.6+414) — `locales/en.yaml` (3,515 keys),
`locales/_keys.tui.json` (1,390 keys), `locales/_keys.desktop.json` (5,523 keys), and the bundled
Korean `locales/ko.yaml` / `locales/ko.tui.yaml`. The Desktop catalog starts from the existing
`ko-locale` overlays (`313fa2eedf`) and was carried forward to the current English catalog; new
and changed strings were translated with Gemini 3.5 Flash Lite and then reviewed for terminology
and natural Korean.

Coverage: core 3515/3515 · TUI 1390/1390 · desktop 5449/5523 — 74
desktop keys intentionally absent (see the list below).

## `hermes plugins validate` (run from this repository)

<!-- VALIDATE_BEGIN -->

```
✓ manifest — plugin.yaml parses
✓ manifest fields — name, version, description present
✓ requires_hermes — spec '>=0.21.6' parses
✓ config schema — not declared
✓ requires_env — all entries UPPER_SNAKE
✓ oauth — not declared
✓ loadable — entry: locales/ (language pack)
✓ python dependencies — none declared
✓ capability probe — skipped (no __init__.py)
✓ built-in tool collisions — no tools to check
✓ security scan — safe
✓ no core override — no runtime rebinds of Hermes core
✓ locale ko.desktop — ko.desktop.yaml: 5449 key(s), 5449 match the English
desktop catalog
✓ locale ko.tui — ko.tui.yaml: 1390 key(s), 1390 match the English tui catalog
✓ locale ko — ko.yaml: 3515 key(s), 3515 match the English core catalog
⚠ no __init__.py — capability probe skipped (manifest-only plugin)
◆ Isolation — portable plugin (no Python): runs anywhere

Validation passed.
```

<!-- VALIDATE_END -->

## Key-set / placeholder parity script

```
[core]     ko.yaml: 3515 keys · en.yaml: 3515 · missing: 0 · stray: 0 · placeholder_mismatch: 0
[tui]      ko.tui.yaml: 1390 keys · _keys.tui.json: 1390 · missing: 0 · stray: 0 · placeholder_mismatch: 0
[desktop]  ko.desktop.yaml: 5449 keys · _keys.desktop.json: 5523 · missing: 74 · stray: 0 · placeholder_mismatch: 0
RESULT: PASS (desktop missing = the documented skips listed below)
```

Generation-time desktop checks: 734 function leaves are expressed as positional templates. The
carried-over leaves keep the sentinel-probed templates from the original pack generation
(`⟦i⟧`, then empty-string, numeric and boolean replacements — the shapes
`apps/desktop/src/i18n/catalog-completeness.test.ts` uses); new and changed leaves were translated
from the English template with the same argument order. Placeholder parity against the English
templates reports `en-only: 0`, `ko-only: 0`; optional placeholders that a single positional string
cannot branch on are omitted (the English default wording is used).

## Intentionally absent desktop keys (74)

**Structured leaves (4)**

```
composer.followUpPlaceholders
composer.newSessionPlaceholders
intro.custom
sidebar.projects.branchOff
```

**Branching / boolean-toggle function leaves (11)** — rendering picks a side on a boolean or count
argument; a positional string would pin one branch, so English shows through:

```
commandCenter.pets.toggleFailed
connectorsPage.tools.conflictBody
desktop.yoloSystem
messaging.waitingSince
settings.model.moaReferenceToggle
settings.plugins.installModal.skillsReady
sidebar.projects.toggle
skills.hub.installBlockedMessage
skills.toggleToolset
ui.sidebar.toggle
webhooks.toggleFailed
```

**Korean copy identical to English (59)** — plain URLs, numeric strings, product names and
placeholder examples; shipping them would pin a frozen English copy over Hermes's bundled English:

```
artifacts.colLocationLink
artifacts.zero
assistant.catalogInstall.requiresHermes
butterbar.legal.after
commandCenter.maintenance.bytes
composer.themeTryPost
composer.urlPlaceholder
composer.voiceEngineLiveShort
connectorsPage.add.authOauth
connectorsPage.add.pastePlaceholder
connectorsPage.add.typeStdio
connectorsPage.add.url
cron.deliveryLabels.discord
cron.deliveryLabels.slack
cron.deliveryLabels.telegram
desktop.yoloTitle
freeTier.providerName
install.remoteUrlPlaceholder
messaging.fieldCopy.MATRIX_HOMESERVER.placeholder
messaging.fieldCopy.MATRIX_USER_ID.placeholder
messaging.fieldCopy.MATTERMOST_URL.placeholder
messaging.fieldCopy.SIGNAL_HTTP_URL.placeholder
modelPicker.pro
onboarding.pro
preview.diff
profiles.remoteOverride.urlPlaceholder
promptNotices.desktopCommands.historyHermes
prompts.vaultSaveIdentifierPlaceholder
rightSidebar.folderTip
sendDiagnostics.links.discord
sendDiagnostics.links.github
sendDiagnostics.links.portal
settings.appearance.installPlaceholder
settings.billing.state.autoRefill.notAvailablePill
settings.config.attachmentSizeUnit
settings.connections.kindCloud
settings.connections.kindSsh
settings.customEndpoints.namePlaceholder
settings.gateway.cloudSignInTitle
settings.gateway.cloudTitle
settings.model.moaTitle
settings.model.tasks.mcp.label
settings.nav.mcp
settings.notifications.testTitle
settings.plugins.installModal.repoPlaceholder
settings.vault.cvcField
settings.vault.identifierShown
settings.vault.originPlaceholder
settings.vault.originPlaceholderCheckout
shell.modelOptions.daybreak
shell.statusbar.contextUsagePanel.categories.mcp
shell.statusbar.cron
shell.statusbar.systemResources.ram
sidebar.filter.pr
updates.appName
updates.versionDetailsDistributionStore
webhooks.deliverOptions.discord
webhooks.deliverOptions.slack
webhooks.deliverOptions.telegram
```

## Note on the core and TUI catalogs

They mirror the Korean translations Hermes itself bundles (`locales/ko.yaml` and
`locales/ko.tui.yaml` on `main`). Hermes keeps updating those files upstream; this pack carries the
`ad2b705b49` (v0.22.6+414) revision so the declared language validates terminal-to-desktop, and a
partial pack still degrades key-by-key to the bundled English if upstream revises wording.
