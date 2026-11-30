# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- Add a `policies.kyverno.io/v1` PolicyException next to the `kyverno.io/v2` one, so the exception also applies to the CEL (ValidatingPolicy) versions of the policies. The CEL one is always rendered; set `kyvernoPolicyExceptions.legacy.enabled: false` to stop rendering the legacy one.
- Label the `kyverno.io/v2` PolicyException with `policy.giantswarm.io/migrated-to-cel: "true"`, to mark it as migrated to CEL.
- Add `kyvernoPolicyExceptions.enabled` to turn off both PolicyExceptions.

### Changed

- Replace the allow-all network policy with a CiliumNetworkPolicy that only allows the kube-apiserver and metrics scraping from alloy, with a plain NetworkPolicy fallback.

## [0.5.2] - 2025-10-23

### Changed

- Build: Switch to pushing to `default` instead of `playground` catalog as this app will be fully supported in production

## [0.5.1] - 2025-08-28

### Changed

- Update PolicyException apiVersion to v2.
- Load container image from gsoci.azurecr.io by default.

## [0.5.0] - 2025-07-17

### Changed

- Upgrade node-problem-detector base chart and app to v0.8.20

## [0.4.0] - 2024-08-01

### Changed

- Make disk space termination threshold configurable with `usedSpaceThreshold` value

## [0.3.1] - 2024-04-08

### Fixed

- Add ingress traffic to NetworkPolicy to make prometheus scraping possible.

## [0.3.0] - 2024-02-27

### Added

- Add default resource requests.

## [0.2.0] - 2023-11-09

### Changed

- Add node label to metrics.
- Split full disk checks by folder.

## [0.1.0] - 2023-11-08

### Added

- Initial release featuring upstream version v0.8.14.


[Unreleased]: https://github.com/giantswarm/node-problem-detector-app/compare/v0.5.2...HEAD
[0.5.2]: https://github.com/giantswarm/node-problem-detector-app/compare/v0.5.1...v0.5.2
[0.5.1]: https://github.com/giantswarm/node-problem-detector-app/compare/v0.5.0...v0.5.1
[0.5.0]: https://github.com/giantswarm/node-problem-detector-app/compare/v0.4.0...v0.5.0
[0.4.0]: https://github.com/giantswarm/node-problem-detector-app/compare/v0.3.1...v0.4.0
[0.3.1]: https://github.com/giantswarm/node-problem-detector-app/compare/v0.3.0...v0.3.1
[0.3.0]: https://github.com/giantswarm/node-problem-detector-app/compare/v0.2.0...v0.3.0
[0.2.0]: https://github.com/giantswarm/node-problem-detector-app/compare/v0.1.0...v0.2.0
[0.1.0]: https://github.com/giantswarm/node-problem-detector-app/compare/v0.0.0...v0.1.0
