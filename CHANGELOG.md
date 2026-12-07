# Changelog

## [0.2.3] - 2026-12-07

- Add **Remaining filter life** (`filter_remaining`), a sensor that follows the unit display, from 100% after reset to 0% when exhausted.
- Rename the legacy sensor from **Filter Status** to **Filter wear** (`filter_status`). Existing entity IDs and the original scale are preserved, with 0% after reset and 100% when the filter is exhausted. The sensor is disabled by default for newly added devices.
- Use remaining life for filter alerts in Home Assistant Repairs and the dashboard. Report exhaustion at 0% even without a text warning, and clear the repair after a fresh reading confirms an external reset.
- Flag zero ventilation as an error on the dashboard when the filter is exhausted. Show the unit's reported on/off state independently of ventilation.

## [0.2.2] - 2026-10-11

- Apply light color changes as you move the picker, keep the final color when the popup closes, and combine rapid changes to reduce requests.
- Keep room and group lighting commands in order so an earlier color preview cannot override a later power or color command. Keep brightness independent and allow retries after failed writes or external changes.
- Preserve the active white preset when changing brightness on firmware that returns stale custom RGB fields.
- Fix intermittent dashboard startup errors by waiting for Home Assistant's custom-element registry. Reload the dashboard script when its contents change.
- Show dashboard rendering errors with a retry action and recover automatically on subsequent Home Assistant updates.

## [0.2.1] - 2026-10-07

- Rename the dashboard card type from `custom:recuair-dashboard-v2` to `custom:recuair-dashboard`. Update the type in existing YAML dashboards after upgrading.
- Use Home Assistant area names and icons for room cards. Include the device name when an area has several units, and show the all-units card only when at least two units are configured.
- Improve the layout of maintenance notices next to room titles and menus.
- Update HACS and manual installation links after the repository rename. Publish releases from version tags without the `v` prefix, matching the version in the integration manifest.

## [0.2.0] - 2026-10-06

First published fork release. Changes are relative to the upstream revision [`93011f7`][upstream-base] and include work from [upstream PR #3][upstream-pr].

- Add HACS support and ship the bundled integration and optional dashboard in the same `recuair.zip` used for manual installation. Require Home Assistant 2026.9.0 or later.
- Discover units with mDNS and DHCP, support manual setup when no DHCP MAC is available, and preserve existing entity identifiers during upgrades.
- Share one device poll across entity platforms. Use a 60-second default interval, allow 10-second polling, and refresh every 10 seconds while a dashboard is visible. Report communication failures as unavailable.
- Add an optional dashboard with individual and group controls, room history, outdoor temperature averaging, and Czech and English labels. Load the card automatically from the integration package.
- Improve operating-mode and ambient lighting controls, including RGB and brightness handling. Add entities for power state, firmware, warnings and filter service.
- Add confirmed firmware updates and filter resets, with filter reminders in Home Assistant Repairs and checks for failed or incomplete reads.
- Run Python and dashboard regression tests in GitHub Actions. Build reproducible release ZIPs with a SHA-256 checksum.

[0.2.3]: https://github.com/tprochazka/recuair-home-assistant-integration/releases/tag/0.2.3
[0.2.2]: https://github.com/tprochazka/recuair-home-assistant-integration/releases/tag/0.2.2
[0.2.1]: https://github.com/tprochazka/recuair-home-assistant-integration/releases/tag/0.2.1
[0.2.0]: https://github.com/tprochazka/recuair-home-assistant-integration/releases/tag/v0.2.0
[upstream-base]: https://github.com/pavelkrejsa/recuair/commit/93011f7cdb9c13a3f22f7bef9dc523164f410dc4
[upstream-pr]: https://github.com/pavelkrejsa/recuair/pull/3
