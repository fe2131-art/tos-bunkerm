# bunkerm for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for bunkerm v2.1.0,
packaged unmodified from the official upstream Docker image.
Official site: https://github.com/bunkeriot/BunkerM
Help / documentation: https://github.com/bunkeriot/BunkerM
Source repository: https://github.com/fe2131-art/tos-bunkerm
Publisher: fe2131-art

## Package contents

The submitted package (`bunkerm-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `bunkerm-fe2131art.lang`, `bunkerm-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network as described above. Privacy policy URL: https://github.com/fe2131-art/tos-bunkerm#privacy-policy Licence: packaged unmodified from the official upstream Docker image under the Apache-2.0 licence; the full licence text and attribution are in the public source repository https://github.com/fe2131-art/tos-bunkerm (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: as packaged BunkerM sends nothing outside the container on its own; upstream's one-time free Community activation, which would silently contact https://api.bunkerai.dev on first start with a random instance ID, is disabled by pointing the activation and BunkerAI cloud URLs at a loopback discard address, and the optional paid BunkerAI cloud assistant stays off. Everything except creating local automation agents (watchers and schedules, capped at two in the Community edition) works without activation; to enable agents you may obtain a free Community key for the instance ID shown in the dashboard from bunkerai.dev yourself and paste it into the dashboard, where it is verified locally. It contacts only what you configure: the MQTT clients and bridges you set up and a local LLM endpoint if you configure one. Nothing is sent to the BunkerM author or this package's publisher, and there is no telemetry. The dashboard at http://<NAS>:18989 and MQTT at <NAS>:19089 are plain HTTP and plain MQTT without TLS, protected by the administrator account you create and per-client MQTT passwords, so keep both ports on a trusted LAN only and never expose them to the internet.

## Licence

Upstream licence: Apache-2.0
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: as packaged BunkerM sends nothing outside the container on its own; upstream's one-time free Community activation, which would silently contact https://api.bunkerai.dev on first start with a random instance ID, is disabled by pointing the activation and BunkerAI cloud URLs at a loopback discard address, and the optional paid BunkerAI cloud assistant stays off. Everything except creating local automation agents (watchers and schedules, capped at two in the Community edition) works without activation; to enable agents you may obtain a free Community key for the instance ID shown in the dashboard from bunkerai.dev yourself and paste it into the dashboard, where it is verified locally. It contacts only what you configure: the MQTT clients and bridges you set up and a local LLM endpoint if you configure one. Nothing is sent to the BunkerM author or this package's publisher, and there is no telemetry. The dashboard at http://<NAS>:18989 and MQTT at <NAS>:19089 are plain HTTP and plain MQTT without TLS, protected by the administrator account you create and per-client MQTT passwords, so keep both ports on a trusted LAN only and never expose them to the internet.
