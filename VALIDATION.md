# Validation — v1.3.0

Sources: hermes-agent `main` @ `dad1bda147` (canary v0.23.6-6) — `locales/en.yaml` (3,538 keys),
`locales/_keys.tui.json` (1,451 keys), `locales/_keys.desktop.json` (5,822 keys), and the bundled
Korean `locales/ko.yaml` / `locales/ko.tui.yaml`. The Desktop catalog carries the existing
`ko-locale` overlays forward to the current English catalog; new and changed strings were translated
and reviewed for terminology and natural Korean during this sync.

Coverage: core 3538/3538 · TUI 1451/1451 · desktop 5741/5822 — 81
desktop keys intentionally absent (see the list below).

The core catalog is the bundled Korean one verbatim apart from 22 values upstream still ships in
English (`gateway.model.err_once_local`, `gateway.model.local_next_turn`,
`gateway.usage_limit.*`, `gateway.kanban.wake.*`, `cli.commands.fast.feature_*`,
`cli.config.key_cmd_token`, `cli.config.token_provider`); those are translated in this pack and
keep every `{placeholder}` name intact (0 mismatches).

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
✓ locale ko.desktop — ko.desktop.yaml: 5741 key(s), 5741 match the English 
desktop catalog
✓ locale ko.tui — ko.tui.yaml: 1451 key(s), 1451 match the English tui catalog
✓ locale ko — ko.yaml: 3538 key(s), 3538 match the English core catalog
⚠ no __init__.py — capability probe skipped (manifest-only plugin)
◆ Isolation — portable plugin (no Python): runs anywhere

Validation passed.
```

<!-- VALIDATE_END -->

## Key-set / placeholder parity script

```
[core]     ko.yaml: 3538 keys · en.yaml: 3538 · missing: 0 · stray: 0 · placeholder_mismatch: 0
[tui]      ko.tui.yaml: 1451 keys · _keys.tui.json: 1451 · missing: 0 · stray: 0 · placeholder_mismatch: 0
[desktop]  ko.desktop.yaml: 5741 keys · _keys.desktop.json: 5822 · missing: 81 · stray: 0 · placeholder_mismatch: 0
RESULT: PASS (desktop missing = the documented skips listed below)
```

Generation-time desktop checks: 799 function leaves are expressed as positional templates. Every
template was derived from the English function with sentinel probing (`⟦i⟧`, then empty-string,
numeric and boolean replacements — the shapes `apps/desktop/src/i18n/catalog-completeness.test.ts`
uses); new and changed leaves were translated from the English template with the same argument
order. Placeholder parity against the English templates reports `en-only: 0`, `ko-only: 0`; optional
placeholders that a single positional string cannot branch on are omitted (the English default
wording is used).

## Intentionally absent desktop keys (81)

**Structured leaves (6)**

```
intro.custom
settings.backup.replaces
settings.backup.keeps
sidebar.projects.branchOff
composer.newSessionPlaceholders
composer.followUpPlaceholders
```

**Branching / passthrough function labels (15)**

```
assistant.catalogInstall.requiresHermes
commandCenter.maintenance.bytes
commandCenter.pets.toggleFailed
connectorsPage.tools.conflictBody
desktop.yoloSystem
messaging.waitingSince
rightSidebar.folderTip
settings.model.moaReferenceToggle
settings.plugins.installModal.skillsReady
settings.vault.identifierShown
sidebar.projects.toggle
skills.hub.installBlockedMessage
skills.toggleToolset
ui.sidebar.toggle
webhooks.toggleFailed
```

**Leaves whose Korean copy is identical to English (60)**

```
artifacts.colLocationLink => URL
artifacts.zero => 0
butterbar.legal.after => .
composer.themeTryPost => .
composer.urlPlaceholder => https://example.com/post
composer.voiceEngineLiveShort => GPT-Live
connectorsPage.add.authOauth => OAuth
connectorsPage.add.pastePlaceholder => npx -y @modelcontextprotocol/server-filesystem /path/to/dir
connectorsPage.add.typeStdio => STDIO
connectorsPage.add.url => URL
cron.deliveryLabels.discord => Discord
cron.deliveryLabels.slack => Slack
cron.deliveryLabels.telegram => Telegram
desktop.yoloTitle => YOLO
freeTier.providerName => Nous
install.remoteUrlPlaceholder => https://gateway.example.com/hermes
messaging.fieldCopy.MATRIX_HOMESERVER.placeholder => https://matrix.org
messaging.fieldCopy.MATRIX_USER_ID.placeholder => @hermes:example.org
messaging.fieldCopy.MATTERMOST_URL.placeholder => https://mattermost.example.com
messaging.fieldCopy.SIGNAL_HTTP_URL.placeholder => http://127.0.0.1:8080
modelPicker.pro => Pro
onboarding.pro => Pro
preview.diff => DIFF
profiles.remoteOverride.urlPlaceholder => https://hermes.example.com
promptNotices.desktopCommands.historyHermes => Hermes
prompts.vaultSaveIdentifierPlaceholder => you@example.com
sendDiagnostics.links.discord => Discord
sendDiagnostics.links.github => GitHub Issues
sendDiagnostics.links.portal => Nous Portal Support
settings.appearance.installPlaceholder => publisher.extension
settings.billing.state.autoRefill.notAvailablePill => —
settings.config.attachmentSizeUnit => MB
settings.connections.kindCloud => Hermes Cloud
settings.connections.kindSsh => SSH
settings.customEndpoints.namePlaceholder => Axet Proxy
settings.gateway.cloudSignInTitle => Hermes Cloud
settings.gateway.cloudTitle => Hermes Cloud
settings.gateway.webappOauthPaste.placeholder => http://127.0.0.1:…/webapp/gateway-connections/oauth/callback?…
settings.model.moaTitle => Mixture of Agents
settings.model.subagents.routing.daybreakLabel => Daybreak
settings.model.tasks.mcp.label => MCP
settings.nav.mcp => MCP
settings.notifications.testTitle => Hermes
settings.plugins.installModal.repoPlaceholder => https://github.com/owner/repo
settings.vault.cvcField => CVC
settings.vault.originPlaceholder => https://github.com
settings.vault.originPlaceholderCheckout => https://shop.example.com
shell.modelOptions.daybreak => Daybreak
shell.statusbar.contextUsagePanel.categories.mcp => MCP
shell.statusbar.cron => Cron
shell.statusbar.systemResources.ram => RAM
sidebar.filter.pr => PR
updates.appName => Hermes
updates.versionDetailsDistributionStore => Microsoft Store
webhooks.deliverOptions.discord => Discord
webhooks.deliverOptions.slack => Slack
webhooks.deliverOptions.telegram => Telegram
webhooks.signatureOptions.github => GitHub
webhooks.signatureOptions.gitlab => GitLab
webhooks.signatureOptions.linear => Linear
```
