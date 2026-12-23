# Changelog

## Unreleased

- Install downloads the latest wasm and `.sigstore.jsonl` sidecar from GitHub `/releases/latest/download` using the stable reverse-DNS names.
- Install paths use `file:~`. Zellij 0.45.1 expands `~` in `file:` plugin locations.
- Release Please uses the `rust` release type, so the release pull request bumps `Cargo.toml`. The tag stays `vMAJOR.MINOR.PATCH`.
- Snapshot tests run every `shots/*.yaml`. `screenshot.svg` stays at the repository root. Other pictures stay beside their YAML scripts.

## [1.0.1](https://github.com/fulldecent/zellij-plugin-template/compare/v1.0.0...v1.0.1) (2026-12-23)


### Bug Fixes

* classify skipped commits by subject and ignore superseded pending releases ([f78bc44](https://github.com/fulldecent/zellij-plugin-template/commit/f78bc44d5707bdd3d025d4361168e6f02bc52260))
* treat a draft release as still unpublished ([dd7fb5f](https://github.com/fulldecent/zellij-plugin-template/commit/dd7fb5fb752de90ddb2ef821e73d688eb0e6c157))
* use a published release or the bootstrap tag as the scan baseline ([7eec3e1](https://github.com/fulldecent/zellij-plugin-template/commit/7eec3e183ade70dbc32cd7335070ac51d2710f5e))
* use an unreleased version tag as the bootstrap scan baseline ([794d219](https://github.com/fulldecent/zellij-plugin-template/commit/794d2190faae2f74ed00ccfa611fa4144a480605))

## [1.0.0](https://github.com/fulldecent/zellij-plugin-template/compare/v0.5.0...v1.0.0) (2026-12-02)


### Features

* attest the download URL and the latest manifest ([fe3e05b](https://github.com/fulldecent/zellij-plugin-template/commit/fe3e05b84127ae5873a93e2d53bc5d46c9091a1a))
* target Zellij 0.46 ([b71dedb](https://github.com/fulldecent/zellij-plugin-template/commit/b71dedbc023495efa485274c013e5803234e46df))
* target Zellij 0.46 ([80429c2](https://github.com/fulldecent/zellij-plugin-template/commit/80429c2ebb0c4733da70aeb1c9eafec52fa04b40))


### Bug Fixes

* install the toolchain before selecting cargo ([f4c224a](https://github.com/fulldecent/zellij-plugin-template/commit/f4c224ab3c0b1ba455ac54df7eac3b1cf2903380))
* stop the snapshot script when rustup which fails ([cb8df64](https://github.com/fulldecent/zellij-plugin-template/commit/cb8df6472661a678bc327696306fde8193cfb43d))


### Miscellaneous Chores

* set the next release to 1.0.0 ([7dcb09c](https://github.com/fulldecent/zellij-plugin-template/commit/7dcb09ccdbf1acd1f0a993608b08bba096834ce1))

## [0.5.0](https://github.com/fulldecent/zellij-plugin-template/compare/v0.4.0...v0.5.0) (2026-10-13)


### Features

* collect plugin practices from status-bar-ng ([1415454](https://github.com/fulldecent/zellij-plugin-template/commit/141545426d5d2a72d0bbf9f2d7b13553a7b615a3))


### Bug Fixes

* adopt status-bar-ng install and release practices ([5c806f5](https://github.com/fulldecent/zellij-plugin-template/commit/5c806f57ded405dae2b627b220da40ec669dbfbe))
* compare snapshot output names from the YAML name field ([2aa4027](https://github.com/fulldecent/zellij-plugin-template/commit/2aa4027dac6763db10716fbea604db053fd50404))
* copy each snapshot svg by name ([37e484e](https://github.com/fulldecent/zellij-plugin-template/commit/37e484edab1189b7d57734fcf6e43407989e0dd8))
* fail empty snapshot glob and install via rustup run ([8c2d390](https://github.com/fulldecent/zellij-plugin-template/commit/8c2d39082c2b4bbd34a0e9c8423629a8e74e9d5c))
* invoke cargo only via rustup which ([58bd5d7](https://github.com/fulldecent/zellij-plugin-template/commit/58bd5d7a8eb987d0a86b8aa85b999172a1640890))
* invoke cargo with rustup which, matching rust-template ([3a99e15](https://github.com/fulldecent/zellij-plugin-template/commit/3a99e1534f6608efc822bde71800f8aebfbb2968))
* rename LICENSE to LICENSE.md ([4f1557a](https://github.com/fulldecent/zellij-plugin-template/commit/4f1557a2aec389795e9c25374cccad10cbe13de4))
* trap snapshot temp dirs and keep legacy layout sed ([55bd200](https://github.com/fulldecent/zellij-plugin-template/commit/55bd200851e92d6b1a4c0803ff590b4d566c2bf4))

## [0.4.0](https://github.com/fulldecent/zellij-plugin-template/compare/v0.3.0...v0.4.0) (2026-10-08)


### Features

* simpler install ([3b9a272](https://github.com/fulldecent/zellij-plugin-template/commit/3b9a27245bc0bebbbffe8d55dda914256fce22ef))

## [0.3.0](https://github.com/fulldecent/zellij-plugin-template/compare/0.2.0...v0.3.0) (2026-10-08)


### Features

* add release process ([78107e2](https://github.com/fulldecent/zellij-plugin-template/commit/78107e24183227c19067949abea64bf34e9932b6))


### Bug Fixes

* build snapshot wasm with rust-toolchain.toml ([e70bf6d](https://github.com/fulldecent/zellij-plugin-template/commit/e70bf6d2a7477a3828c6c487a0557b1eb3fc0a06))
