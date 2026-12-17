# Releasing @anseta/pay

Development happens in the private BCWResearch/anseta-pay-sdk repository. This repository only receives releases.

1. In BCWResearch/anseta-pay-sdk, a release is promoted to `prod` and tagged `v<version>`.
2. That repository's release workflow pushes one squashed commit, with a short message, and the same tag here.
3. The tag starts `.github/workflows/release.yml`, which checks the tag against `package.json` and the CHANGELOG, builds, tests, and publishes to npm with provenance through Trusted Publishing.

Nobody publishes from a laptop, and no npm token is stored in GitHub.
