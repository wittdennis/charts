# Changelog

## [3.0.3](https://github.com/wittdennis/charts/compare/memos-3.0.2...memos-3.0.3) (2026-11-28)


### Bug Fixes

* **deps:** update dependency usememos/memos to v26.11.3 ([495188c](https://github.com/wittdennis/charts/commit/495188c52f262dc68fc1e7f03be34abe4bee31b0))
* **deps:** update neosmemo/memos docker tag to v26.11.3 ([9933ff9](https://github.com/wittdennis/charts/commit/9933ff945a8e397adfdac46628f653006403cb0e))

## [3.0.2](https://github.com/wittdennis/charts/compare/memos-3.0.1...memos-3.0.2) (2026-11-23)


### Bug Fixes

* **deps:** update dependency usememos/memos to v26.11.2 ([41d7506](https://github.com/wittdennis/charts/commit/41d75069f8f57520ae8dfaca9cfeb06847b90814))
* **deps:** update neosmemo/memos docker tag to v26.11.2 ([75bcf69](https://github.com/wittdennis/charts/commit/75bcf6992919a0866d464d9ce21c3ab6495ed108))

## [3.0.1](https://github.com/wittdennis/charts/compare/memos-3.0.0...memos-3.0.1) (2026-11-16)


### Bug Fixes

* **deps:** update dependency usememos/memos to v26.11.1 ([e695cb7](https://github.com/wittdennis/charts/commit/e695cb7fc3e28aea6781c08ce0320370d4b89e44))

## [3.0.0](https://github.com/wittdennis/charts/compare/memos-2.0.0...memos-3.0.0) (2026-11-03)


### ⚠ BREAKING CHANGES

* **memos:** memos 26.x invalidates cached access tokens, so API clients have to sign in again. The upload and memo length instance settings are removed without migration and fall back to 32 MiB per file and 8 KiB per memo; set them again under Settings > Usage limits. /etc/secrets is no longer read, config moves to /etc/memos/config. The API moves from /api/v1 to /api. Upgrading from versions older than 0.31.0 requires running 0.31.0 first.

### Bug Fixes

* **deps:** update neosmemo/memos docker tag to v26 ([be78002](https://github.com/wittdennis/charts/commit/be7800262ef203df4b245974331f8e673b71eae7))
* **memos:** use healthz endpoint for readiness probe ([8b7d587](https://github.com/wittdennis/charts/commit/8b7d5879af8ad895b44d1a218e33968c16626ec7))

## [2.0.0](https://github.com/wittdennis/charts/compare/memos-1.4.1...memos-2.0.0) (2026-09-26)


### ⚠ BREAKING CHANGES

* **memos:** If you previously omitted memos.instanceUrl you now have to set it. This is a upstream change from memos.

### Bug Fixes

* **memos:** instanceUrl is now mandatory ([d312af1](https://github.com/wittdennis/charts/commit/d312af190c117f96cd1cb782269addb9b8c33bfb))

## [1.4.1](https://github.com/wittdennis/charts/compare/memos-1.4.0...memos-1.4.1) (2026-09-26)


### Bug Fixes

* **deps:** update neosmemo/memos docker tag to v0.31.0 ([55b70ad](https://github.com/wittdennis/charts/commit/55b70adc346baca2e5edc57944a33bb6d918359b))

## [1.4.0](https://github.com/wittdennis/charts/compare/memos-1.3.0...memos-1.4.0) (2026-08-09)


### Features

* publish chart as oci artifact ([66c2ee4](https://github.com/wittdennis/charts/commit/66c2ee47a02dd44682cccca55bc53b4011108168))

## Changelog
All notable changes to this project will be documented in this file. See [conventional commits](https://www.conventionalcommits.org/) for commit guidelines.

- - -
## memos-1.3.0 - 2026-07-27
#### Features
- (**memos**) add values schema - (7320bf4) - Dennis Witt
- (**memos**) add instanceUrl introduced in 0.30.0 - (33fe905) - Dennis Witt
#### Bug Fixes
- (**deps**) update neosmemo/memos docker tag to v0.30.0 - (637f624) - wittdennis-renovate[bot]
#### Tests
- (**memos**) add unit test - (45c53ff) - Dennis Witt

- - -

## memos-1.2.1 - 2026-06-05
#### Bug Fixes
- (**deps**) update neosmemo/memos docker tag to v0.29.1 - (a97fc9a) - wittdennis-renovate[bot]

- - -

## memos-1.2.0 - 2026-05-28
#### Features
- (**memos**) add loglevel value - (6a991b9) - Dennis Witt
#### Bug Fixes
- (**deps**) update neosmemo/memos docker tag to v0.29.0 - (831267d) - wittdennis-renovate[bot]

- - -

## memos-1.1.5 - 2026-05-20
#### Bug Fixes
- (**memos**) use correct main branch in chart urls - (859e6cc) - Dennis Witt

- - -

## memos-1.1.4 - 2026-04-27
#### Bug Fixes
- (**deps**) update neosmemo/memos docker tag to v0.28.0 - (7693551) - wittdennis-renovate[bot]

- - -

## memos-1.1.3 - 2026-04-20
#### Bug Fixes
- (**deps**) update neosmemo/memos docker tag to v0.27.1 - (853a3f3) - wittdennis-renovate[bot]

- - -

## memos-1.1.2 - 2026-03-16
#### Bug Fixes
- (**memos**) adding filters to route would lead to invalid yaml - (9895ed8) - Dennis Witt
#### Documentation
- fix end of line in files - (f2ba3d9) - Dennis Witt

- - -

## memos-1.1.1 - 2026-02-23
#### Bug Fixes
- (**deps**) update neosmemo/memos docker tag to v0.26.2 - (e591950) - wittdennis-renovate[bot]

- - -

## memos-1.1.0 - 2026-02-18
#### Features
- (**memos**) add possibility to define database driver - (84d7e06) - Dennis Witt
#### Bug Fixes
- (**memos**) use correct path for liveness and readiness probes - (9b6c3ff) - Dennis Witt

- - -

## memos-1.0.2 - 2026-02-18
#### Bug Fixes
- (**memos**) use correct version tag for container - (1eec9d6) - Dennis Witt

- - -

## memos-1.0.1 - 2026-02-18
#### Bug Fixes
- (**memos**) use correct name for memos data volume mount - (279e868) - Dennis Witt

- - -

## memos-1.0.0 - 2026-02-18
#### Features
- add memos chart - (966c70d) - Dennis Witt
