# Changelog

## 1.0.4 - 2026-12-13

- Restore DNS failover after `NXDOMAIN`. When a custom resolver reports that a domain does not exist, the app tries the remaining servers in `DNS_RESOLVERS` before using cached routes. System DNS behavior is unchanged.
- Fix a browser validation error that could block saving settings with a valid refresh interval in minutes or cache lifetime in days. The panel now accepts values such as 60 minutes and 7 days and still stores them in seconds.

## 1.0.3 - 2026-12-13

- Download external sources in parallel with `FETCH_WORKERS` (default 8). Resolve each unique domain once per update while preserving source attribution, separate caches and exclusion priority.
- Configure `DNS_WORKERS` (default 16) and the shared `DNS_QPS` limit (default 50 queries per second). Retries and TCP fallback count toward this limit.
- Use dnspython to retry truncated replies over TCP and accept only IPv4 records for the requested name or its CNAME target. System DNS mode keeps local hosts overrides, including Docker `extra_hosts`.
- Group settings by purpose in the web panel and expose the new controls in Compose and Portainer. Backups from 1.0.2 import with defaults for the new settings.
- No new listening ports are required. DNS queries use outbound UDP and, when needed, TCP.

## 1.0.2 - 2026-11-15

- Consolidate each list tab into one editor panel, keeping filters, entries, raw editing and actions together; use compact hints and shorten displayed configuration paths.
- Improve source-card alignment, country-card spacing and mobile layout; preserve country selection after moving controls into the shared list panel.
- Add desktop/mobile browser coverage for the unified list layout, displayed paths, localized tabs and country selection.
- Add concise feature summaries to the Russian and English READMEs and document future optional DNS-proxy and IPv6 work. These features are planned, not enabled by this release.

## 1.0.1 - 2026-11-15

This release consolidates the work previously published under the mistaken versions 6.0.0–6.0.2 and the subsequent improvements. The project now uses the 1.x release series. Old image tags remain available for rollback.

- Consolidate release numbering under 1.0.1, allow the explicit transition from installed 6.0.0–6.0.2 builds, and prevent obsolete misnumbered tags from being offered again.
- Describe the application as an IPv4 BGP route publisher for compatible routers, with common setup guidance and separate FRRouting and MikroTik examples.
- Introduce PEER_IP/PEER_AS across settings, diagnostics and Compose while preserving MT_IP/MT_AS in environments, saved overrides, custom BIRD templates and configuration backups. Keep the historic session name for existing scripts and healthchecks.
- Add a pinned FRR 10.7.1 integration test covering the documented community filter, default-route rejection, VPN next-hop rewriting into the Linux FIB, route replacement/withdrawal and rejected BIRD configuration retention.
- Preserve unrelated and hidden setting overrides when toggling a source or saving settings; keep full replacement for configuration restores.
- Support copy controls on ordinary LAN HTTP addresses without the Clipboard API, restoring keyboard focus after copying.
- Clear previous IP-check results before a new request so a language change cannot restore stale success after an error; keep the check button translated.
- Add a compact collapsible menu and a vertical, labelled processing pipeline on mobile; fix clipped stage labels, overlapping Google controls, oversized DNS fields and narrow URL/export forms.
- Add localized list tabs, entry counts, source search/status filters and a selected-countries filter, with locally served SVG flags for all 24 available countries.
- Collapse long source URLs with full-text expansion and copy controls; add address copying to network diagnostics and distinguish runtime addresses from the panel address.
- Add IPv4/CIDR route search and pagination while preserving complete routes.conf and MikroTik Address List exports.
- Add log search, severity filters, grouping of repeated BIRD messages, navigation to the latest events and raw-log downloads.
- Show time settings in minutes or days where appropriate, preserve seconds in the API, shorten the DNS editor and explain source requirements, generation safeguards and save/apply/restart behavior.
- Present route membership decisions before diagnostic details, distinguish IP and full-response details, and keep BIRD daemon information in its own pipeline stage.
- Replace the expandable action explanation with individual hover/focus tooltips; remove duplicate dashboard status badges and the duplicate sidebar update entry.
- Record configuration-download time in the current browser, clarify backup contents and scope, and display a bounded summary of the latest release notes.
- Improve text contrast, keyboard focus indicators and touch targets; extend desktop/mobile browser checks and cover route filtering, log grouping, time conversion and release-note handling.
- Replace spaced sidebar buttons with full-width square rows, grouped backgrounds and separators; use a two-column menu on phones.
- Redesign configuration backups as separate download and restore areas with a custom file chooser, selected filename, validation status and reviewed changes.
- Explain when list revisions are created, translate list names, hide empty review placeholders and display history loading errors in place.
- Prevent outdated import previews from replacing the review of a newly selected backup file.
- Fix narrow-screen clipping of page headers, backup controls and history selectors; extend desktop/mobile browser coverage and isolate backup history between test scenarios.
- Detect the running application container from Docker mount/cgroup metadata instead of treating its hostname as a Docker object name. Support custom hostnames, overridden HOSTNAME variables and private cgroup namespaces.
- Refuse ambiguous container identity rather than selecting an unrelated container by a shared hostname or service label.
- Cover container identity parsing and real image updates/rollback with both a custom kernel hostname and an intentionally incorrect HOSTNAME environment variable.
- Update the image to Debian 13, BIRD 3.4.0 from CZ.NIC, Python 3.15.2, Docker CLI 29.9.3 and Compose 5.7.1; update Supervisor to 4.3.0, pip to 26.3, curl to 8.23.0 and bundled Lucide to 1.73.0.
- Publish successful route status and metrics only after BIRD accepts the snapshot; preserve confirmed routes and source history on failed generation or application.
- Add searchable, paginated route previews that apply the exact reviewed snapshot and reject expired or stale previews.
- Explain IP membership using confirmed sources, domain resolutions and exclusion rules independent of mutable caches.
- Add list revision comparison and restoration, unique backup names, and validated configuration export/import with review and rollback on write failures.
- Move diagnostics, routes, logs and backups into the main menu, replace the updates dashboard notice with a compact header button, and keep the operation log collapsed until opened manually.
- Add desktop/mobile browser workflows in CI and regression coverage for route transactions, provenance and configuration restoration.

## 0.5.3 - 2026-11-15

- Run web-triggered image updates in an independent temporary container that survives application replacement and preserves the Compose project name and host workspace paths.
- Verify Docker health, web API availability and the running application version before reporting success. Restore the previous image and original `.env` after startup or verification failures; leave the working container untouched when image downloads fail.
- Prevent concurrent updates, reject stale or invalid release targets, preserve update state across lost launch responses, and detect interrupted updater containers.
- Keep the web panel polling through restart disconnects, handle expired sessions, show verification and rollback stages, and explain when automatic installation is unavailable.
- Bundle pinned Docker CLI and Compose v2 binaries and use GHCR release images in the repository Compose deployment.
- Add regression tests for release checks, update transactions, authentication, concurrency and UI recovery, plus a CI integration test with real image downloads, container replacement and unhealthy-image rollback.
- Document web update requirements, recovery steps and reproducible Docker tests in Russian and English. Portainer-managed installations continue to update through Portainer.

## 0.5.2 - 2026-11-13

- Separate user lists, settings and their backups into `/etc/bird/config`, with a dedicated configuration volume. Keep routes, cache and runtime data in `/etc/bird/generated` and preserve explicit legacy path overrides.
- Import existing data-volume configuration before loading settings or defaults. Preserve originals and existing destination files, resume interrupted copies, and record completion to prevent stale settings from returning after a reset.
- Move embedded Python out of shell scripts and centralize runtime JSON transactions with process locks and atomic publication.
- Split route updates into source providers, route construction and output modules; separate admin HTTP handling from application services.
- Split the web panel into native ES modules without adding a frontend build step.
- Fix custom-DNS HTTPS downloads after module extraction and keep runtime Python commands available from any container working directory.
- Cover HTTPS connections, runtime concurrency, admin HTTP behavior, JavaScript modules, volume migration, legacy paths and image rollback with regression tests.
- Reorganize Russian and English guides into installation, MikroTik setup, maintenance and development documentation; document storage migration, backups, recovery and the new module structure.

## 0.5.1 - 2026-11-12

- Add authenticated MikroTik Address List `.rsc` downloads and a CLI exporter using confirmed route snapshots, configurable list names, managed-entry cleanup, and safeguards against empty, invalid or changing snapshots.
- Restore the README introduction and move image tags and contributor publishing details into a dedicated Docker images section in both languages.
- Publish AMD64/ARM64 images, with `edge` and SHA tags for main builds and `latest` reserved for releases.

- Download named domain lists from URLs and resolve them during route updates.
- Add source editing and per-list diagnostics to the admin UI and check-IP tool.
- Add a single-container Portainer stack with persistent data and HTTP proxy settings.
- Serve admin icons locally and mirror process output to Docker logs.
- Suppress successful admin polling logs while keeping errors and writes.
- Cover Address List export safety, authentication, downloads, and custom list names with unit and Docker smoke tests.

## 0.5.0 - 2026-11-12

- Consolidated BIRD, the route scheduler, and the admin UI into one `bgp-antifilter` container managed by supervisord.
- Added explicit BIRD bind-address diagnostics to startup logs and runtime/status JSON; restored full runtime and optional BGP checks in the Compose healthcheck.
- Documented Linux as the supported BGP deployment target and added a bridge-network Docker Desktop dev override with a published admin port.
- Made local builds use the `dev` image tag without a version setting in `.env`; self-update now requires an explicit release pin.
- Updated release-version tooling and tests for the single-container layout, and preserved scheduler runtime state across process boundaries.

## 0.4.4 - 2026-07-07

- Added a public `/status.json` endpoint without authentication that exposes only compact operational counters: generated route count, time since the last generation, generation duration, and admin-server uptime.
- Fixed self-update on hosts that still use legacy `docker-compose` v1: the updater now recreates only non-admin services during the restart step so the running admin container does not try to replace itself mid-update.
- Added test coverage for the new public status payload and the legacy Compose restart flow to keep the release path stable in CI.

## 0.4.3 - 2026-06-25

- Fixed manual reload startup in environments without writable `/etc/bird/generated` during tests: the admin server now treats `reload-result.json` persistence as best-effort, so background reload threads still start and CI passes on GitHub Actions.

## 0.4.2 - 2026-06-25

- Allowed literal IPv4 entries in `include-domains.txt` and `exclude-domains.txt`, so fixed addresses now work in the same lists as hostnames without going through DNS resolution.
- Improved the admin UI around route reload visibility: completed reloads now stay visible after polling updates, and source/detail panels preserve their open state and scroll position instead of jumping back to the top every 2 seconds.
- Compacted source and list cards in the admin UI and switched list entries to an adaptive two-column layout on wider screens so large domain/source sets fit on screen more cleanly.

## 0.4.1 - 2026-06-19

- Fixed self-update on hosts that still fall back to legacy `docker-compose`: the updater now strips unsupported `enable_ipv4` from the temporary Compose file while preserving the project name and the remaining network settings.

## 0.4.0 - 2026-06-19

- Added country-based route sources with a dedicated `include-countries.txt` list, runtime wiring, and admin UI support for enabling countries from a prepared toggle list instead of editing raw text manually.
- Added resilient country-prefix fetching: the updater now tries RIPE Stat first and automatically falls back to delegated RIR statistics when RIPE Stat is unavailable, while preserving cache/degraded behavior and source diagnostics.
- Updated the Russian and English documentation to cover the new country list workflow, generated files, and release defaults.

## 0.3.7 - 2026-06-15

- Fixed the default Compose network definition again by explicitly pinning `enable_ipv4: true` alongside `enable_ipv6: false`, so self-updates no longer trip over hosts where Docker compares both network flags during stack recreation.

## 0.3.6 - 2026-06-15

- Fixed the auto-update countdown after a manual route reload so the scheduler now respects the refreshed `next_scheduled_update_unix` from `runtime.json` instead of reverting to an older in-memory deadline.
- Restored live operation-log updates during active route reloads by wiring the dashboard log panel to the same runtime/status payload that drives the progress banner.
- Fixed the authenticated mobile navigation so the sidebar no longer expands beyond the viewport and menu items stay reachable on narrow screens.
- Fixed the left sidebar background on tall pages by separating the full-height column background from the sticky inner navigation container.

## 0.3.5 - 2026-06-15

- Fixed self-update Compose compatibility by preferring `docker compose` v2 when available and falling back to a legacy `docker-compose` v1 command line that strips top-level `name:` while preserving the project name.
- Pinned the default Compose network to `enable_ipv6: false` so stack updates no longer fail on existing deployments that were created without an explicit IPv6 setting.
- Fixed stale admin UI status after external `make update` upgrades by auto-completing `generated/update-runtime.json` when the running version already matches the recorded target release.
- Fixed stale dashboard generation banners after restarts by clearing orphaned `runtime.json` active states when no real route-update lock or background reload thread is present.

## 0.3.4 - 2026-06-14

- Fixed updater version detection so rollback and reported current version use `BGP_ANTIFILTER_VERSION` from `.env` instead of the repository `VERSION` file.
- Refined the Lists UI around Google ranges: moved it into its own tab, added contextual explanations, improved source status visibility, and aligned the layout with the rest of the admin interface.

## 0.3.3 - 2026-06-14

- Fixed the in-app self-updater rollback logic to use the deployed Docker tag from `.env` instead of the repository `VERSION`, so failed updates now restore the correct previous release.
- Made manual route reloads non-blocking in the admin UI, added immediate in-progress visibility on the dashboard, and moved the `Include Google ranges` toggle from `Settings` to `Lists`.
- Fixed runtime scheduling so a successful manual reload resets the next auto-update countdown, and a failed scheduled refresh no longer kills the background scheduler loop.

## 0.3.2 - 2026-06-14

- Added a `make update` target for source-based deployments so production updates can sync Git, align `BGP_ANTIFILTER_VERSION` with `VERSION`, and rebuild containers in one command.
- Fixed stale update banners after manual upgrades by automatically completing `update-runtime.json` when the running app version already matches the target release.

## 0.3.1 - 2026-06-14

- Removed the dedicated updater sidecar and moved self-update execution into the `admin` container while keeping the same admin UI flow and persisted update runtime state.

## 0.3.0 - 2026-06-14

- Added a staged self-update workflow in the admin UI: GitHub release checks, a dedicated `Инструменты -> Обновления` screen, persisted update progress in `generated/update-runtime.json`, and one-click image pull/restart orchestration for `bird` and `admin`.
- Added local updater runtime/helper code plus Docker/Compose wiring for host-level update execution directly from the `admin` container, including repository metadata labels in the image and Compose services.
- Refined the dashboard UX around updates by keeping only a compact notice there when a new release exists and moving the full release management flow into the tools area with dedicated actions and icons.
- Refreshed documentation screenshots and moved the authenticated admin screenshot into the web-admin sections of both README files so the intro now keeps the login screen while detailed admin visuals live with the admin documentation.

## 0.2.6 - 2026-06-14

- Added configurable custom DNS resolvers in the admin settings, including a multiline UI field, DNS timeout control, and runtime diagnostics that distinguish system DNS from user-defined resolvers.
- Switched route generation DNS lookups for include/exclude domains, URL sources, ASN fetches, Google ranges, and the check-IP tool to use the configured resolvers directly instead of relying only on the container's system DNS.
- Tightened the admin UI around long-running updates by polling progress every 2 seconds, keeping source summary cards on one row, and moving the custom DNS field to the end of the update settings so it does not stretch shorter controls.

## 0.2.5 - 2026-06-13

- Reworked route application around a dedicated `generated/routes.last-good.conf` snapshot so startup, apply, and rollback now use a confirmed last-known-good state instead of relying only on the current `routes.conf`.
- Added degraded-state tracking across `runtime.json`, `status.json`, healthcheck behavior, and the admin UI, including optional `HEALTHCHECK_FAIL_ON_DEGRADED=1` for operators who want degraded refresh failures to mark the container unhealthy.
- Expanded verification coverage with startup/runtime unit tests and Docker smoke scenarios for startup snapshot reuse, background refresh, and failed refresh rollback behavior.
- Restructured the README files with quick start, startup/rollback model, troubleshooting runbook tables, clearer admin UI guidance, and updated English copy to match the revised Russian documentation.

## 0.2.4 - 2026-06-12

- Refined startup and reload progress reporting in the admin UI: the banner now shows the current source, fetch attempts, and clearer movement during long-running source checks.
- Fixed duplicate subnet labels in the login canvas by deduplicating rendered `/24` networks instead of raw IP inputs.
- Reworked the README files for end users: added a concise project introduction, section navigation, and removed developer-only release workflow details.
- Added a local release-version helper script and `make release-version` automation to reduce manual version bumps across project files.

## 0.2.3 - 2026-06-12

- Improved startup and reload progress reporting in the admin UI with a live banner, progress bar, current source details, and fetch attempt counters.
- Fixed `update_routes.py` runtime progress writes to stay best-effort outside the container, so local and CI unit tests continue to pass without `/etc/bird` access.
- Deduplicated identical `/24` network labels in the login canvas so multiple IPs from the same subnet no longer render as duplicate network nodes.

## 0.2.2 - 2026-06-12

- Added `REQUIRE_ALL_URL_SOURCES` to control whether missing URL sources fail the update or are skipped when other inputs can still produce routes.
- Improved the admin UI during long-running startup and reloads: the dashboard now shows an active generation state, elapsed time, a progress bar, and per-source progress counters instead of looking stalled.
- Extended runtime state tracking between shell scripts and the route updater so the UI can distinguish initial startup generation from manual or scheduled refreshes.

## 0.2.1 - 2026-06-11

- Reworked the repository layout: `admin-ui/` now holds the web assets, `deploy/` contains runtime shell/BIRD files, `scripts/` contains Python entrypoints, and the root `docker-compose.yml` remains the single convenient Compose entrypoint.
- Split the admin UI into a dedicated `admin` Compose service so the web interface starts independently from BIRD route generation and Docker logs for `bird` remain available.
- Moved tracked list defaults into `default-lists/` and runtime user-editable lists into `generated/config/`, with first-start bootstrap from defaults to avoid `git pull` conflicts on customized lists.
- Added shared runtime path helpers and aligned Compose, CI, release workflow, Makefile, and documentation around the new runtime file locations.
- Expanded the admin UI with network diagnostics, resolver visibility, external IP/location/provider lookup, clearer generation timing, improved check-IP loading states, dynamic login page network labels, and refreshed logo/favicon branding.
- Added admin server test coverage for the new diagnostics helpers and list-writing behavior under the updated runtime layout.

## 0.2.0 - 2026-06-11

- Added a GitHub Actions CI workflow for unit tests, Docker Compose validation, Docker image build, and ShellCheck.
- Moved Python implementation into the `bgp_antifilter` package while keeping existing CLI entrypoints compatible.
- Added a web admin UI with login, dashboard, list editor, diagnostics tools, logs, settings, and route download.
- Added README project preview screenshots for the admin login and dashboard.
- Added route update locking to prevent parallel scheduled and manual refreshes.
- Added `--dry-run` validation mode for route updates.
- Added structured JSON progress logs and additional Prometheus metrics.
- Added a safety guard that rejects overly broad IPv4 prefixes by default.
- Expanded unit coverage for cache fallback, required source failures, exclude-domain failures, dry-run behavior, broad-route validation, and `check-ip`.
- Added operational documentation, risk notes, and Makefile helper commands.
- Added project versioning through `VERSION`, `bgp_antifilter.__version__`, and the Docker image tag.
- Added JSON output for `/check-ip.py --json`.
- Added `/update-routes.py --check-sources` to validate source availability without building routes.
- Added tag-driven GitHub Release and GHCR Docker image publishing workflow.
