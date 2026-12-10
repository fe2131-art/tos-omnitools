# omnitools for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for omnitools 0.7.0,
packaged unmodified from the official upstream Docker image.
Official site: https://github.com/iib0011/omni-tools
Help / documentation: https://omnitools.app
Publisher: fe2131-art

## Package contents

The submitted package (`omnitools-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `omnitools-fe2131art.lang`, `omnitools-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data, and no data is shared with third parties except as stated in the third-party API disclosure below. Data is retained until the user deletes it in the application or uninstalls with data deletion; users can access, correct and delete their data through the application and the NAS file manager, which is also the deletion channel. Security measures: keep the NAS and this application updated and use it on a trusted network as described above. Licence: packaged unmodified from the official upstream Docker image under the MIT licence; the full licence text is in the public source repository (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: the page loads a GitHub star button iframe from ghbtns.com by default; the video/audio tools download the FFmpeg core from unpkg.com when used and some PDF tools download a Ghostscript WebAssembly build from cdn-wasm.b-cdn.net when used; links to github.com, discord.gg and locize.app are followed only if clicked. Fonts are self-hosted and no telemetry or analytics is sent. Root-start exemption: the official iib0011/omni-tools image has no USER: its entrypoint and the nginx master process run as root binding port 80, while the nginx workers run as the nginx user

## Licence

Upstream licence: MIT
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: the page loads a GitHub star button iframe from ghbtns.com by default; the video/audio tools download the FFmpeg core from unpkg.com when used and some PDF tools download a Ghostscript WebAssembly build from cdn-wasm.b-cdn.net when used; links to github.com, discord.gg and locize.app are followed only if clicked. Fonts are self-hosted and no telemetry or analytics is sent.
