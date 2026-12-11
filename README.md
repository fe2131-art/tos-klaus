# klaus for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for klaus 3.0.1,
packaged unmodified from the official upstream Docker image.
Official site: https://github.com/jonashaag/klaus
Help / documentation: https://github.com/jonashaag/klaus
Publisher: fe2131-art

## Package contents

The submitted package (`klaus-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `klaus-fe2131art.lang`, `klaus-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data, and no data is shared with third parties except as stated in the third-party API disclosure below. Data is retained until the user deletes it in the application or uninstalls with data deletion; users can access, correct and delete their data through the application and the NAS file manager, which is also the deletion channel. Security measures: keep the NAS and this application updated and use it on a trusted network as described above. Licence: packaged unmodified from the official upstream Docker image under the ISC licence; the full licence text is in the public source repository (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: Klaus makes no third-party API calls and sends no analytics or telemetry; it only serves the Git repositories in the app data folder to clients authenticated with the random admin password in admin-password.txt, and push is disabled even with the correct password (read-only). Root-start exemption: the start wrapper must run as root to seed the sample repository and random admin password into the TOS data folder, chown it to uid 1000 and let uWSGI bind the privileged port 80, then uWSGI drops privileges with --uid/--gid; Klaus itself runs as unprivileged uid/gid 1000

## Licence

Upstream licence: ISC
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: Klaus makes no third-party API calls and sends no analytics or telemetry; it only serves the Git repositories in the app data folder to clients authenticated with the random admin password in admin-password.txt, and push is disabled even with the correct password (read-only).
