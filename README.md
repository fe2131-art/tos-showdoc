# showdoc for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for showdoc 3.9.11,
packaged unmodified from the official upstream Docker image.
Official site: https://www.showdoc.com.cn/
Help / documentation: https://github.com/star7th/showdoc
Source repository: https://github.com/fe2131-art/tos-showdoc
Publisher: fe2131-art

## Package contents

The submitted package (`showdoc-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `showdoc-fe2131art.lang`, `showdoc-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network as described above. Privacy policy URL: https://github.com/fe2131-art/tos-showdoc#privacy-policy Licence: packaged unmodified from the official upstream Docker image under the Apache-2.0 licence; the full licence text and attribution are in the public source repository https://github.com/fe2131-art/tos-showdoc (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: (1) Update check: when an admin opens the admin page, the server queries https://shipdesk.showdoc.cc for the latest version (only the current version number is sent); no background or scheduled check runs, and no update is downloaded automatically. (2) CDN loads in the browser: pages load MathJax and PrismJS from https://cdn.jsdelivr.net when documents are viewed; only the requested library files are fetched, no document content or personal data is sent. (3) Telemetry / analytics: none. A full source grep of the upstream v3.9.11 tree found no telemetry, analytics or tracking code. (4) Optional features that contact outside services only when an admin configures them: AI assistant, OAuth2 login, RunApi/MCP, and mail sending; none is configured in this package, so none of them contacts anything. (5) Manual update (admin action only): a logged-in admin can download an update zip from ShipDesk (showdoc.cc / showdoc.com.cn, HTTPS 443 only, sha256 verified); no automatic download happens. (6) No SMTP is configured in this package. This package is not affiliated with or endorsed by the ShowDoc project.

## Licence

Upstream licence: Apache-2.0
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: (1) Update check: when an admin opens the admin page, the server queries https://shipdesk.showdoc.cc for the latest version (only the current version number is sent); no background or scheduled check runs, and no update is downloaded automatically. (2) CDN loads in the browser: pages load MathJax and PrismJS from https://cdn.jsdelivr.net when documents are viewed; only the requested library files are fetched, no document content or personal data is sent. (3) Telemetry / analytics: none. A full source grep of the upstream v3.9.11 tree found no telemetry, analytics or tracking code. (4) Optional features that contact outside services only when an admin configures them: AI assistant, OAuth2 login, RunApi/MCP, and mail sending; none is configured in this package, so none of them contacts anything. (5) Manual update (admin action only): a logged-in admin can download an update zip from ShipDesk (showdoc.cc / showdoc.com.cn, HTTPS 443 only, sha256 verified); no automatic download happens. (6) No SMTP is configured in this package. This package is not affiliated with or endorsed by the ShowDoc project.
