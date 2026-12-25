# AGENTS.md

- Purpose: the public release feed for CRED Desktop (the macOS DMG, ZIP and `latest-mac.yml` update file). There is no source code here; see README.md.
- Owner: the CRED Desktop maintainers in credinvest/cred-platform-ts (`apps/desktop`).
- How changes ship: electron-builder in cred-platform-ts publishes a GitHub release here. Nothing is committed by hand, except docs.
- Do not touch: never archive this repo, make it private, or rename or delete the latest release or its `latest-mac.yml`. Installed apps read it for updates.
- This repo is public. Never add internal rules, plans, ticket details or customer names here.
