# faucet for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for faucet 0.1.15,
packaged unmodified from the official upstream Docker image.
Official site: https://github.com/faucetdb/faucet
Help / documentation: https://wiki.faucetdb.ai
Source repository: https://github.com/fe2131-art/tos-faucet
Publisher: fe2131-art

## Package contents

The submitted package (`faucet-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `faucet-fe2131art.lang`, `faucet-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network as described above. Privacy policy URL: https://github.com/fe2131-art/tos-faucet#privacy-policy Licence: packaged unmodified from the official upstream Docker image under the MIT licence; the full licence text and attribution are in the public source repository https://github.com/fe2131-art/tos-faucet (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: Faucet connects out only to the database servers you configure; no external database is required, as a SQLite file in the app data folder (/data/<file>.db) can be published instead. Its anonymous usage telemetry (PostHog, US, on by default upstream) is disabled in this package with FAUCET_TELEMETRY=0, and there is no update check. There is no default account: on first start open http://<NAS>:18965/ immediately and create the administrator in the setup wizard; the setup endpoint then closes. Keep the port on a trusted LAN only and never forward it: the connection is unencrypted HTTP and /openapi.json is readable without authentication. Connection passwords for databases you connect are stored in the configuration database in the app data folder, so protect backups of that folder.

## Licence

Upstream licence: MIT
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: Faucet connects out only to the database servers you configure; no external database is required, as a SQLite file in the app data folder (/data/<file>.db) can be published instead. Its anonymous usage telemetry (PostHog, US, on by default upstream) is disabled in this package with FAUCET_TELEMETRY=0, and there is no update check. There is no default account: on first start open http://<NAS>:18965/ immediately and create the administrator in the setup wizard; the setup endpoint then closes. Keep the port on a trusted LAN only and never forward it: the connection is unencrypted HTTP and /openapi.json is readable without authentication. Connection passwords for databases you connect are stored in the configuration database in the app data folder, so protect backups of that folder.
