# Changelog

## [5.2.0](https://github.com/wittdennis/charts/compare/home-assistant-matter-server-5.1.2...home-assistant-matter-server-5.2.0) (2026-12-30)


### Features

* **home-assistant-matter-server:** add hostNetwork value ([e7f8816](https://github.com/wittdennis/charts/commit/e7f88168271747d837cc65fdf789ab70e229ce40))

## [5.1.2](https://github.com/wittdennis/charts/compare/home-assistant-matter-server-5.1.1...home-assistant-matter-server-5.1.2) (2026-12-17)


### Bug Fixes

* **deps:** update ghcr.io/matter-js/matterjs-server docker tag to v1.6.2 ([62f03aa](https://github.com/wittdennis/charts/commit/62f03aa79a29355dc70582769e2c3df8714fe3cc))

## [5.1.1](https://github.com/wittdennis/charts/compare/home-assistant-matter-server-5.1.0...home-assistant-matter-server-5.1.1) (2026-11-26)


### Bug Fixes

* **deps:** update ghcr.io/matter-js/matterjs-server docker tag to v1.6.1 ([a71cd58](https://github.com/wittdennis/charts/commit/a71cd58a90582ebd94ed51bb56079c8daaf9da46))

## [5.1.0](https://github.com/wittdennis/charts/compare/home-assistant-matter-server-5.0.0...home-assistant-matter-server-5.1.0) (2026-11-15)


### Features

* **home-assistant-matter-server:** add auto subscription and custom cluster poll interval values ([267b3b1](https://github.com/wittdennis/charts/commit/267b3b1a993ba607c8cac4ef5cb6bd3d8641abd9))
* **home-assistant-matter-server:** add dcl attestation values ([74a6317](https://github.com/wittdennis/charts/commit/74a63170f496aec562cef1927e0142132224169f))
* **home-assistant-matter-server:** add ota and test-net dcl values ([18e73a4](https://github.com/wittdennis/charts/commit/18e73a406e687edbbff581afcdc4e5bb07b9156c))


### Bug Fixes

* **deps:** update ghcr.io/matter-js/matterjs-server docker tag to v1.6.0 ([170629c](https://github.com/wittdennis/charts/commit/170629c13f44d5f3c9acf651d0eb095efba6bcfc))

## [5.0.0](https://github.com/wittdennis/charts/compare/home-assistant-matter-server-4.4.4...home-assistant-matter-server-5.0.0) (2026-11-09)


### ⚠ BREAKING CHANGES

* **home-assistant-matter-server:** pod and containers run as 1000:1000 without privileges. Existing data is handed over through fsGroup; volumes without fsGroup support need `chown -R 1000:1000` on the data. Bluetooth adapter mode uses BlueZ over D-Bus by default, set bluetoothCommissioning.bindings=hci and root security contexts for the raw HCI backend.

### Features

* **home-assistant-matter-server:** run matter server unprivileged as image user ([0eedc22](https://github.com/wittdennis/charts/commit/0eedc226a0d113fbff49cbe2737a1aefe7659fb7))

## [4.4.4](https://github.com/wittdennis/charts/compare/home-assistant-matter-server-4.4.3...home-assistant-matter-server-4.4.4) (2026-10-24)


### Bug Fixes

* **deps:** update ghcr.io/matter-js/matterjs-server docker tag to v1.5.5 ([3f2f113](https://github.com/wittdennis/charts/commit/3f2f11340c3c7f0f3162539416f662dcf8bf8974))

## [4.4.3](https://github.com/wittdennis/charts/compare/home-assistant-matter-server-4.4.2...home-assistant-matter-server-4.4.3) (2026-10-24)


### Bug Fixes

* **deps:** update ghcr.io/matter-js/matterjs-server docker tag to v1.5.4 ([717f356](https://github.com/wittdennis/charts/commit/717f356d2687116003a7e603a9e060cfdcb8821a))

## [4.4.2](https://github.com/wittdennis/charts/compare/home-assistant-matter-server-4.4.1...home-assistant-matter-server-4.4.2) (2026-10-23)


### Bug Fixes

* **deps:** update ghcr.io/matter-js/matterjs-server docker tag to v1.5.3 ([8c94e34](https://github.com/wittdennis/charts/commit/8c94e34f4b6efe2b204a2cdd6071db96e7b3d7cb))

## [4.4.1](https://github.com/wittdennis/charts/compare/home-assistant-matter-server-4.4.0...home-assistant-matter-server-4.4.1) (2026-10-22)


### Bug Fixes

* **deps:** update ghcr.io/matter-js/matterjs-server docker tag to v1.5.1 ([79e8251](https://github.com/wittdennis/charts/commit/79e8251158221412696da204099e75c834824164))
* **deps:** update ghcr.io/matter-js/matterjs-server docker tag to v1.5.2 ([6bd17e1](https://github.com/wittdennis/charts/commit/6bd17e1c97484e6eb4bfa939c66c587a13c23fe9))

## [4.4.0](https://github.com/wittdennis/charts/compare/home-assistant-matter-server-4.3.0...home-assistant-matter-server-4.4.0) (2026-10-20)


### Features

* **home-assistant-matter-server:** add listen addresses and ble proxy mode ([a58776c](https://github.com/wittdennis/charts/commit/a58776cebcd823cab9251536be61bd1492cf6a20))
* **home-assistant-matter-server:** add port, dashboard, time sync and log format values ([f2b2e5b](https://github.com/wittdennis/charts/commit/f2b2e5b22e6a88a980c5a181e04a46248cb714bd))
* **home-assistant-matter-server:** add values schema ([a123d0d](https://github.com/wittdennis/charts/commit/a123d0d3588b5a0655f871cef744e315f2c7dd7e))


### Bug Fixes

* **deps:** update ghcr.io/matter-js/matterjs-server docker tag to v1.5.0 ([f8614ef](https://github.com/wittdennis/charts/commit/f8614ef9a04faca933b31e02e1609adc504e5f53))

## [4.3.0](https://github.com/wittdennis/charts/compare/home-assistant-matter-server-4.2.1...home-assistant-matter-server-4.3.0) (2026-10-11)


### Features

* **home-assistant-matter-server:** add extraArgs and extraEnv values ([31cd99e](https://github.com/wittdennis/charts/commit/31cd99ecec8a3c7106915130483e8e35f9926b56))

## [4.2.1](https://github.com/wittdennis/charts/compare/home-assistant-matter-server-4.2.0...home-assistant-matter-server-4.2.1) (2026-09-03)


### Bug Fixes

* **home-assistant-matter-server:** render adapter ID as string ([c29fa45](https://github.com/wittdennis/charts/commit/c29fa4516cb5264534ee007192f7112579ac1bb0))

## [4.2.0](https://github.com/wittdennis/charts/compare/home-assistant-matter-server-4.1.37...home-assistant-matter-server-4.2.0) (2026-08-09)


### Features

* publish chart as oci artifact ([66c2ee4](https://github.com/wittdennis/charts/commit/66c2ee47a02dd44682cccca55bc53b4011108168))

## Changelog
All notable changes to this project will be documented in this file. See [conventional commits](https://www.conventionalcommits.org/) for commit guidelines.

- - -
## home-assistant-matter-server-4.1.37 - 2026-08-07
#### Bug Fixes
- (**deps**) update ghcr.io/matter-js/matterjs-server docker tag to v1.4.0 - (fc604ef) - wittdennis-renovate[bot]

- - -

## home-assistant-matter-server-4.1.36 - 2026-07-30
#### Bug Fixes
- (**deps**) update ghcr.io/matter-js/matterjs-server docker tag to v1.3.3 - (8ee5465) - wittdennis-renovate[bot]

- - -

## home-assistant-matter-server-4.1.35 - 2026-07-28
#### Bug Fixes
- (**deps**) update ghcr.io/matter-js/matterjs-server docker tag to v1.3.2 - (340a10c) - wittdennis-renovate[bot]

- - -

## home-assistant-matter-server-4.1.34 - 2026-07-24
#### Bug Fixes
- (**deps**) update ghcr.io/matter-js/matterjs-server docker tag to v1.3.1 - (996538f) - wittdennis-renovate[bot]

- - -

## home-assistant-matter-server-4.1.33 - 2026-07-22
#### Bug Fixes
- (**deps**) update ghcr.io/matter-js/matterjs-server docker tag to v1.3.0 - (973ef1e) - wittdennis-renovate[bot]

- - -

## home-assistant-matter-server-4.1.32 - 2026-07-20
#### Bug Fixes
- (**deps**) update ghcr.io/matter-js/matterjs-server docker tag to v1.2.8 - (d5a470c) - wittdennis-renovate[bot]

- - -

## home-assistant-matter-server-4.1.31 - 2026-07-17
#### Bug Fixes
- (**deps**) update ghcr.io/matter-js/matterjs-server docker tag to v1.2.7 - (c5dacd0) - wittdennis-renovate[bot]

- - -

## home-assistant-matter-server-4.1.30 - 2026-07-16
#### Bug Fixes
- (**deps**) update ghcr.io/matter-js/matterjs-server docker tag to v1.2.6 - (d98b891) - wittdennis-renovate[bot]

- - -

## home-assistant-matter-server-4.1.29 - 2026-07-13
#### Bug Fixes
- (**deps**) update ghcr.io/matter-js/matterjs-server docker tag to v1.2.5 - (6d7e909) - wittdennis-renovate[bot]

- - -

## home-assistant-matter-server-4.1.28 - 2026-07-13
#### Bug Fixes
- (**deps**) update ghcr.io/matter-js/matterjs-server docker tag to v1.2.4 - (7e7dc76) - wittdennis-renovate[bot]

- - -

## home-assistant-matter-server-4.1.27 - 2026-07-13
#### Bug Fixes
- (**deps**) update ghcr.io/matter-js/matterjs-server docker tag to v1.2.2 - (e9a6699) - wittdennis-renovate[bot]

- - -

## home-assistant-matter-server-4.1.26 - 2026-07-10
#### Bug Fixes
- (**deps**) update ghcr.io/matter-js/matterjs-server docker tag to v1.2.1 - (9903446) - wittdennis-renovate[bot]

- - -

## home-assistant-matter-server-4.1.25 - 2026-07-09
#### Bug Fixes
- (**deps**) update ghcr.io/matter-js/matterjs-server docker tag to v1.2.0 - (de102b9) - wittdennis-renovate[bot]

- - -

## home-assistant-matter-server-4.1.24 - 2026-07-02
#### Bug Fixes
- (**deps**) update ghcr.io/matter-js/matterjs-server docker tag to v1.1.7 - (169b4f3) - wittdennis-renovate[bot]

- - -

## home-assistant-matter-server-4.1.23 - 2026-07-01
#### Bug Fixes
- (**deps**) update ghcr.io/matter-js/matterjs-server docker tag to v1.1.6 - (dc28da8) - wittdennis-renovate[bot]

- - -

## home-assistant-matter-server-4.1.22 - 2026-06-29
#### Bug Fixes
- (**deps**) update ghcr.io/matter-js/matterjs-server docker tag to v1.1.4 - (1e588e5) - wittdennis-renovate[bot]

- - -

## home-assistant-matter-server-4.1.21 - 2026-06-26
#### Bug Fixes
- (**deps**) update ghcr.io/matter-js/matterjs-server docker tag to v1.1.2 - (d515357) - wittdennis-renovate[bot]

- - -

## home-assistant-matter-server-4.1.20 - 2026-06-23
#### Bug Fixes
- (**deps**) update ghcr.io/matter-js/matterjs-server docker tag to v1.1.1 - (5c574bf) - wittdennis-renovate[bot]

- - -

## home-assistant-matter-server-4.1.19 - 2026-06-17
#### Bug Fixes
- (**deps**) update ghcr.io/matter-js/matterjs-server docker tag to v1.1.0 - (1172ed8) - wittdennis-renovate[bot]

- - -

## home-assistant-matter-server-4.1.18 - 2026-06-11
#### Bug Fixes
- (**deps**) update ghcr.io/matter-js/matterjs-server docker tag to v1 - (264a038) - wittdennis-renovate[bot]

- - -

## home-assistant-matter-server-4.1.17 - 2026-06-02
#### Bug Fixes
- (**deps**) update ghcr.io/matter-js/matterjs-server docker tag to v0.8.0 - (28e2a31) - wittdennis-renovate[bot]

- - -

## home-assistant-matter-server-4.1.16 - 2026-05-25
#### Bug Fixes
- (**deps**) update docker.io/library/busybox docker tag to v1.38.0 - (b032cd9) - wittdennis-renovate[bot]

- - -

## home-assistant-matter-server-4.1.15 - 2026-05-21
#### Bug Fixes
- (**deps**) update ghcr.io/matter-js/matterjs-server docker tag to v0.7.1 - (b672aa7) - wittdennis-renovate[bot]

- - -

## home-assistant-matter-server-4.1.14 - 2026-05-20
#### Bug Fixes
- (**home-assistant-matter-server**) use correct main branch in chart urls - (2b5b9ab) - Dennis Witt

- - -

## home-assistant-matter-server-4.1.13 - 2026-05-18
#### Bug Fixes
- (**deps**) update ghcr.io/matter-js/matterjs-server docker tag to v0.7.0 - (220c9e4) - wittdennis-renovate[bot]

- - -

## home-assistant-matter-server-4.1.12 - 2026-05-08
#### Bug Fixes
- (**deps**) update ghcr.io/matter-js/matterjs-server docker tag to v0.6.8 - (e209adb) - wittdennis-renovate[bot]

- - -

## home-assistant-matter-server-4.1.11 - 2026-05-07
#### Bug Fixes
- (**deps**) update ghcr.io/matter-js/matterjs-server docker tag to v0.6.7 - (d2f7c31) - wittdennis-renovate[bot]

- - -

## home-assistant-matter-server-4.1.10 - 2026-05-07
#### Bug Fixes
- (**deps**) update ghcr.io/matter-js/matterjs-server docker tag to v0.6.6 - (288eceb) - wittdennis-renovate[bot]

- - -

## home-assistant-matter-server-4.1.9 - 2026-05-04
#### Bug Fixes
- (**deps**) update ghcr.io/matter-js/matterjs-server docker tag to v0.6.5 - (7cbb77e) - wittdennis-renovate[bot]

- - -

## home-assistant-matter-server-4.1.8 - 2026-04-30
#### Bug Fixes
- (**deps**) update ghcr.io/matter-js/matterjs-server docker tag to v0.6.4 - (d1f4f9d) - wittdennis-renovate[bot]

- - -

## home-assistant-matter-server-4.1.7 - 2026-04-29
#### Bug Fixes
- (**deps**) update ghcr.io/matter-js/matterjs-server docker tag to v0.6.3 - (a49911d) - wittdennis-renovate[bot]

- - -

## home-assistant-matter-server-4.1.6 - 2026-04-27
#### Bug Fixes
- (**deps**) update ghcr.io/matter-js/matterjs-server docker tag to v0.6.2 - (7b40131) - wittdennis-renovate[bot]

- - -

## home-assistant-matter-server-4.1.5 - 2026-04-16
#### Bug Fixes
- (**deps**) update ghcr.io/matter-js/matterjs-server docker tag to v0.6.1 - (bb7ccda) - wittdennis-renovate[bot]

- - -

## home-assistant-matter-server-4.1.4 - 2026-04-15
#### Bug Fixes
- (**deps**) update ghcr.io/matter-js/matterjs-server docker tag to v0.6.0 - (e0ddfed) - wittdennis-renovate[bot]

- - -

## home-assistant-matter-server-4.1.3 - 2026-04-10
#### Bug Fixes
- (**deps**) update ghcr.io/matter-js/matterjs-server docker tag to v0.5.15 - (2fb9a8a) - wittdennis-renovate[bot]

- - -

## home-assistant-matter-server-4.1.2 - 2026-04-02
#### Bug Fixes
- (**deps**) update ghcr.io/matter-js/matterjs-server docker tag to v0.5.13 - (1264590) - wittdennis-renovate[bot]

- - -

## home-assistant-matter-server-4.1.1 - 2026-04-01
#### Bug Fixes
- (**deps**) update ghcr.io/matter-js/matterjs-server docker tag to v0.5.12 - (cab9554) - wittdennis-renovate[bot]
#### Miscellaneous Chores
- (**home-assistant-matter-server**) update renovate regex versioning for busybox - (167a30a) - Dennis Witt

- - -

## home-assistant-matter-server-4.1.0 - 2026-03-31
#### Features
- (**home-assistant-matter-server**) add init container to remove lock files left behind after unclean shutdown - (3b25d08) - Dennis Witt

- - -

## home-assistant-matter-server-4.0.12 - 2026-03-27
#### Bug Fixes
- (**deps**) update ghcr.io/matter-js/matterjs-server docker tag to v0.5.10 - (5adffda) - wittdennis-renovate[bot]

- - -

## home-assistant-matter-server-4.0.11 - 2026-03-26
#### Bug Fixes
- (**deps**) update ghcr.io/matter-js/matterjs-server docker tag to v0.5.9 - (7a7796a) - wittdennis-renovate[bot]

- - -

## home-assistant-matter-server-4.0.10 - 2026-03-26
#### Bug Fixes
- (**deps**) update ghcr.io/matter-js/matterjs-server docker tag to v0.5.8 - (78bccab) - wittdennis-renovate[bot]

- - -

## home-assistant-matter-server-4.0.9 - 2026-03-16
#### Bug Fixes
- (**mattter-server**) filters need top-level attribute, otherwise filters will be indented too far - (498e04a) - Fabian Gruber

- - -

## home-assistant-matter-server-4.0.8 - 2026-03-13
#### Bug Fixes
- (**deps**) update ghcr.io/matter-js/matterjs-server docker tag to v0.5.7 - (e5166eb) - wittdennis-renovate[bot]

- - -

## home-assistant-matter-server-4.0.7 - 2026-03-12
#### Bug Fixes
- (**deps**) update ghcr.io/matter-js/matterjs-server docker tag to v0.5.6 - (4147dc8) - wittdennis-renovate[bot]
#### Documentation
- (**home-assistant-matter-server**) readme update - (0d8277b) - Dennis Witt

- - -

## home-assistant-matter-server-4.0.6 - 2026-03-11
#### Bug Fixes
- (**deps**) update ghcr.io/matter-js/matterjs-server docker tag to v0.5.5 - (add4051) - wittdennis-renovate[bot]
#### Documentation
- fix end of line in files - (f2ba3d9) - Dennis Witt

- - -

## home-assistant-matter-server-4.0.5 - 2026-03-08
#### Bug Fixes
- (**deps**) update ghcr.io/matter-js/matterjs-server docker tag to v0.5.4 - (75bf489) - wittdennis-renovate[bot]

- - -

## home-assistant-matter-server-4.0.4 - 2026-03-07
#### Bug Fixes
- (**deps**) update ghcr.io/matter-js/matterjs-server docker tag to v0.5.3 - (ef6a902) - wittdennis-renovate[bot]

- - -

## home-assistant-matter-server-4.0.3 - 2026-03-07
#### Bug Fixes
- (**deps**) update ghcr.io/matter-js/matterjs-server docker tag to v0.5.2 - (7cb12da) - wittdennis-renovate[bot]

- - -

## home-assistant-matter-server-4.0.2 - 2026-03-06
#### Bug Fixes
- (**deps**) update ghcr.io/matter-js/matterjs-server docker tag to v0.5.1 - (b4cbe77) - wittdennis-renovate[bot]

- - -

## home-assistant-matter-server-4.0.1 - 2026-03-05
#### Bug Fixes
- (**deps**) update ghcr.io/matter-js/matterjs-server docker tag to v0.5.0 - (929de65) - wittdennis-renovate[bot]

- - -

## home-assistant-matter-server-4.0.0 - 2026-03-04
#### Features
- <span style="background-color: #d73a49; color: white; padding: 2px 6px; border-radius: 3px; font-weight: bold; font-size: 0.85em;">BREAKING</span>(**home-assistant-matter-server**) use matterjs implementation as matter server - (70f6327) - Dennis Witt
- add memos chart - (966c70d) - Dennis Witt
#### Bug Fixes
- (**home-assistant-matter-server**) remove deprecated option paa-root-cert-dir - (b8de4c3) - Dennis Witt
#### Miscellaneous Chores
- (**version**) home-assistant-matter-server-4.0.0-preview.1 - (a151394) - github-actions

- - -

## home-assistant-matter-server-4.0.0-preview.1 - 2026-03-04
#### Features
- <span style="background-color: #d73a49; color: white; padding: 2px 6px; border-radius: 3px; font-weight: bold; font-size: 0.85em;">BREAKING</span>(**home-assistant-matter-server**) use matterjs implementation as matter server - (a7dd5a0) - Dennis Witt
- add memos chart - (966c70d) - Dennis Witt

- - -

## home-assistant-matter-server-3.3.0 - 2026-02-17
#### Features
- (**home-assisstant-matter-server**) Add logging level config for global and sdk (#258) - (b0a962a) - Sean Johnson

- - -

## home-assistant-matter-server-3.2.0 - 2026-01-20
#### Features
- (**ddb-proxy**) add route block for gateway api usage - (a36861e) - Dennis Witt
- (**foundry**) add route block for gateway api usage - (54f19a8) - Dennis Witt
- (**home-assistant-matter-server**) add route block for gateway api usage - (01b978e) - Dennis Witt
- (**node-red**) add route block for gateway api usage - (c6c9e31) - Dennis Witt

- - -

## home-assistant-matter-server-3.1.3 - 2025-12-22
#### Bug Fixes
- (**home-assistant-matter-server**) made networkInterface optional as it is optional in the implementation - (066c8c9) - Dennis Witt

- - -

## home-assistant-matter-server-3.1.2 - 2025-12-15
#### Bug Fixes
- (**deps**) update dependency matter-js/python-matter-server to v8.1.2 - (e940b1b) - wittdennis-renovate[bot]

- - -

## home-assistant-matter-server-3.1.1 - 2025-10-06
#### Bug Fixes
- update source repository for python-matter-server - (2854713) - Philipp Holler

- - -

## home-assistant-matter-server-3.1.0 - 2025-09-26
#### Bug Fixes
- **(deps)** update dependency home-assistant-libs/python-matter-server to v8.1.1 - (c44db23) - wittdennis-renovate[bot]
#### Features
- **(home-assistant-matter-server)** added ability to set enableServiceLinks - (4d474c0) - Dennis Witt
- **(home-assistant-matter-server)** added ability to specify a startupProbe - (c19ecba) - Dennis Witt

- - -

## home-assistant-matter-server-3.0.1 - 2025-08-14
#### Bug Fixes
- **(deps)** update dependency home-assistant-libs/python-matter-server to v8.1.0 - (89428d5) - wittdennis-renovate[bot]

- - -

## home-assistant-matter-server-3.0.0 - 2025-05-19
#### Bug Fixes
- remove default value for networkInterface - (85fe6e7) - Dennis Witt

- - -

## home-assistant-matter-server-2.0.0 - 2025-05-17
#### Features
- added required networkInterface value to specify network interface that should be used - (f223ba2) - Dennis Witt

- - -

## home-assistant-matter-server-1.1.0 - 2025-05-16
#### Bug Fixes
- **(deps)** update dependency home-assistant-libs/python-matter-server to v8 - (5d7ebeb) - wittdennis-renovate[bot]
#### Features
- otbr chart - (f5648a6) - Dennis Witt

- - -

## home-assistant-matter-server-1.0.1 - 2025-01-22
#### Bug Fixes
- **(matter-server)** correctly set hostNetwork and dnsPolicy - (56c15b2) - Dennis Witt

- - -

## home-assistant-matter-server-1.0.0 - 2025-01-17
#### Bug Fixes
- add chart metadata - (95a054b) - Dennis Witt
#### Features
- add home-assistant-matter-server - (06aad57) - Dennis Witt
#### Miscellaneous Chores
- **(version)** home-assistant-matter-server-0.1.0-rc.1 - (f13c64d) - github-actions

- - -

## home-assistant-matter-server-0.1.0-rc.1 - 2025-01-16
#### Features
- add home-assistant-matter-server - (bedb71c) - Dennis Witt
