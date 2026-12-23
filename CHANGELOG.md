# Changelog

All notable changes to this project will be documented in this file. See [commit-and-tag-version](https://github.com/absolute-version/commit-and-tag-version) for commit guidelines.

## [1.0.1](https://github.com/Accessible-Ecosystem/core/compare/v1.0.0...v1.0.1) (2026-12-23)

### Build System

* bump commit-and-tag-version from 13.6.0 to 13.6.1 ([#16](https://github.com/Accessible-Ecosystem/core/issues/16)) ([1172f74](https://github.com/Accessible-Ecosystem/core/commit/1172f74b208fe6a922e500120a93a11088727d16))
* bump commitizen from 6.0.1 to 6.1.0 ([#15](https://github.com/Accessible-Ecosystem/core/issues/15)) ([8d447ad](https://github.com/Accessible-Ecosystem/core/commit/8d447ad4a30b2238c827a2790609eb7806ea6f6a))
* bump eslint from 10.16.0 to 10.17.0 ([#13](https://github.com/Accessible-Ecosystem/core/issues/13)) ([9aab2a6](https://github.com/Accessible-Ecosystem/core/commit/9aab2a614524ef25ed95ff28946c49cb9a9a753e))
* bump eslint-plugin-jsdoc from 65.8.0 to 65.9.0 ([#19](https://github.com/Accessible-Ecosystem/core/issues/19)) ([87c5a69](https://github.com/Accessible-Ecosystem/core/commit/87c5a697584032a30fde28591cf4a93e96c9812d))
* bump jsdom from 31.2.0 to 31.3.0 ([#18](https://github.com/Accessible-Ecosystem/core/issues/18)) ([a7881c2](https://github.com/Accessible-Ecosystem/core/commit/a7881c222d50e5670292d691400dc5f0b92f6c39))
* bump lint-staged from 17.7.0 to 17.7.1 ([#20](https://github.com/Accessible-Ecosystem/core/issues/20)) ([466e223](https://github.com/Accessible-Ecosystem/core/commit/466e22350a89177d9d3b77bbfb08928d2683c8d9))
* bump prettier from 3.10.2 to 3.10.3 ([#17](https://github.com/Accessible-Ecosystem/core/issues/17)) ([a97b1cf](https://github.com/Accessible-Ecosystem/core/commit/a97b1cf88f3691f6adbc485a8d01b596d63fa44f))
* bump vite from 8.4.2 to 8.4.4 ([#14](https://github.com/Accessible-Ecosystem/core/issues/14)) ([4f0d82a](https://github.com/Accessible-Ecosystem/core/commit/4f0d82a78da1826e2c83b2a9c417a60814f84d96))
* **github:** add dependabot settings ([de44002](https://github.com/Accessible-Ecosystem/core/commit/de440023c9217e3b119f70077bec625863634e0d))
* **github:** use ci scope for ci changes in dependabot ([4393030](https://github.com/Accessible-Ecosystem/core/commit/439303028daba212087cda0564412d92f5abb78a))

## 1.0.0 (2026-12-11)

### Features

* add a policy starter kit ([79bbce8](https://github.com/Accessible-Ecosystem/core/commit/79bbce85d55ae28996a78b4e2037d94a0704b8e2))
* add ability to split controller and trigger elements ([f0ce00e](https://github.com/Accessible-Ecosystem/core/commit/f0ce00eae7fbf931254a60a2eff0393f428861d3))
* add ability to track and cancel animation frames ([0f84abc](https://github.com/Accessible-Ecosystem/core/commit/0f84abc94db6171fb80d469d56f75a04bde510c4))
* add initial code ([506f206](https://github.com/Accessible-Ecosystem/core/commit/506f2065f4b0c8ac3e2e139e3bb77ba13813e5cb))
* allow components to always listen for events on private event target ([694f7e9](https://github.com/Accessible-Ecosystem/core/commit/694f7e911576964f6b29716f696ee12757e4da32))
* change license to ISC to keep in line with accessible menu ([b89b4e2](https://github.com/Accessible-Ecosystem/core/commit/b89b4e2d380a880e91ae117f95527ada1e486588))
* **collapsible:** add expand on focus and collapse on blur ([de172ec](https://github.com/Accessible-Ecosystem/core/commit/de172ec63b613c4f11558e471a751f5c2fb88513))
* do not assume aria-expanded ([16d5e46](https://github.com/Accessible-Ecosystem/core/commit/16d5e466ebd040dc43040ce6ebb5d0fe40c2054c))
* **events:** integrate pre/post events properly into expand and collapse ([282c836](https://github.com/Accessible-Ecosystem/core/commit/282c8369222f6d433d4d910105eda64560931ed2))
* **field:** add event prefix control ([1b89727](https://github.com/Accessible-Ecosystem/core/commit/1b8972772951f8d74e857f0a41c6fd358de4d39b))
* implement responsive and collapsable component classes ([7c3a809](https://github.com/Accessible-Ecosystem/core/commit/7c3a80964b282dbb98e1de968a4afa131010f5d9))
* make bootstrapping and initialization safer and add register events ([34ebb9b](https://github.com/Accessible-Ecosystem/core/commit/34ebb9b05f3d9ecbb6edb4d3a7ecb80c608b1e02))
* make breakpoint and mediaquery reactively update listeners ([6a44550](https://github.com/Accessible-Ecosystem/core/commit/6a44550bdc60a7cc4a1a0a74009c31e31713c918))
* make controller optional ([b0c9f30](https://github.com/Accessible-Ecosystem/core/commit/b0c9f3027784b21db61fa9f6d8d321696ab3011e))

### Bug Fixes

* **component:** properly cancel collapse and expand events when an opposite event fires ([1e109bb](https://github.com/Accessible-Ecosystem/core/commit/1e109bb3283d366ab4c0048311d4a3feaa70c851)), references [#6](https://github.com/Accessible-Ecosystem/core/issues/6)
* **component:** properly cancel collapse and expand events when an opposite event fires ([42e0555](https://github.com/Accessible-Ecosystem/core/commit/42e05555ca186cccb5e53d98097250a50fe161a6)), references [#6](https://github.com/Accessible-Ecosystem/core/issues/6)
* **component:** properly clear out validation errors ([707ba60](https://github.com/Accessible-Ecosystem/core/commit/707ba60cc59c91d873b3f87c0591c34b69839ad5))
* correct spelling of collapsible ([ed17f99](https://github.com/Accessible-Ecosystem/core/commit/ed17f99cf3f0e2bb852bf1b31c93131623b87ee6))
* **events:** register base events in contructor ([bc1d92e](https://github.com/Accessible-Ecosystem/core/commit/bc1d92e5b22071840678498a6e4efa86567aa2d6))
* **initialize:** set valid to false if initialize fails ([46a11f8](https://github.com/Accessible-Ecosystem/core/commit/46a11f8dffb2a4c5e1ce3cd25e8778d86072e0f6))
* **lifecycle:** only act on self lifecycle events ([ec134d4](https://github.com/Accessible-Ecosystem/core/commit/ec134d47435da3bd93dcbbdea3f019abab33f840))
* **storage:** correctly check for type errors ([fdc27ab](https://github.com/Accessible-Ecosystem/core/commit/fdc27ab71936899f28912d616ba83dd4378e48d8))
* **storage:** properly dispose of global object ([96ad781](https://github.com/Accessible-Ecosystem/core/commit/96ad781f1658bcfaf39718aeb9df893cd2ad7f32))
* update all naming to reflect new org name ([c919f0b](https://github.com/Accessible-Ecosystem/core/commit/c919f0bae7f1b9d39bc33c941066e61ed2de3519))
* **validate:** make class list check more robust ([25f772b](https://github.com/Accessible-Ecosystem/core/commit/25f772bfa3eee78496b27463a8aadf6d94847e4d))

### Documentation

* add accessibility policy and issue type ([566cb4e](https://github.com/Accessible-Ecosystem/core/commit/566cb4ec815a1fe78cf67089e07f4f1a6391cbfc))
* add Coldfront Labs as sponsor ([f624528](https://github.com/Accessible-Ecosystem/core/commit/f62452853fef3ee755c226435ae6a50099b2886f))
* add requirement for AI disclosure to PRs ([179e816](https://github.com/Accessible-Ecosystem/core/commit/179e816b8a0ac07e88b9e06ae5f81e9adf9e9709))
* **ai:** add agents and unslop skill ([a196f1f](https://github.com/Accessible-Ecosystem/core/commit/a196f1f25288468a1ed54b167b22234c0ec13dd5))
* **contributions:** include explicit instructions on how ai contributions are handled ([1f84d18](https://github.com/Accessible-Ecosystem/core/commit/1f84d18bf056839e73e4c9509d22dbe2a50dd044))
* **github:** update pr and issue templates ([1321044](https://github.com/Accessible-Ecosystem/core/commit/13210449f89abcdca9598fc63b56477203f7d40e))
* make code of conduct easier to read and understand ([2c94d1e](https://github.com/Accessible-Ecosystem/core/commit/2c94d1ec5211cc8b248c518dee6f9ff4d3e4893e))
* minor documentation cleanup ([f4e007d](https://github.com/Accessible-Ecosystem/core/commit/f4e007d99074721dcc9f52c66e71ad3ccc57a0c1))
* update code of conduct ([5b07d60](https://github.com/Accessible-Ecosystem/core/commit/5b07d60bfff0a44b37666e5fb82242ee6e64f42c))
* update commit convenstion to match contribution docs ([95082a8](https://github.com/Accessible-Ecosystem/core/commit/95082a806d823af09a331ebd78e5f17194c1dcfa))
* update security policy to be easier to read and understand ([f7973ee](https://github.com/Accessible-Ecosystem/core/commit/f7973eecd3b279fbac4c629d97603ab2fcd2acd3))
* update wording with more plain language ([24e4082](https://github.com/Accessible-Ecosystem/core/commit/24e408221878b759f50ff3743c884d612348941f))

### Build System

* **npm:** commit lockfile for consistent testing ([6a4c796](https://github.com/Accessible-Ecosystem/core/commit/6a4c7961d4cd80769e8a6e8c49a3c4d1dde0a7ab))
* **npm:** export all src components ([b8bad50](https://github.com/Accessible-Ecosystem/core/commit/b8bad504e7bd9357e47d22759e6a96b9a7f0fd1e))
* **npm:** export all src components ([bcb9ad8](https://github.com/Accessible-Ecosystem/core/commit/bcb9ad8782a44207109e7095c3f9f3f2e09f023a))
* **npm:** update all dependencies to latest ([ed84967](https://github.com/Accessible-Ecosystem/core/commit/ed84967e687a3c464891567beb60577d16c4170e))
* **release:** correct prerelease script ([0df83bb](https://github.com/Accessible-Ecosystem/core/commit/0df83bb602625a52ca016b45d21cb303757e0a68))
* **release:** only add current release file ([7666eb8](https://github.com/Accessible-Ecosystem/core/commit/7666eb8a0b6b9afc245cc5c734dcdbb906f3ae60))
* **script:** update current-release script ([8b3ccb4](https://github.com/Accessible-Ecosystem/core/commit/8b3ccb4221ff6665975791ea3cd42942ee4fdc09))

### Continuous Integration

* add action to check other packages against changes to core ([f13866a](https://github.com/Accessible-Ecosystem/core/commit/f13866ad6c5154224b7cb5d18af161e4cb6661bb))
* clean up unneeded tests and jobs ([06147a3](https://github.com/Accessible-Ecosystem/core/commit/06147a3863659527df465fd1b6205cf21f0e2179))
* **dependants:** add graupl ([7c8fb19](https://github.com/Accessible-Ecosystem/core/commit/7c8fb1922069be3b4e5841c75cbcc08182fbce5d))
* **dependents:** add graupl core and navigation shelf coverage ([b1af62d](https://github.com/Accessible-Ecosystem/core/commit/b1af62d964c60253cd578383836257ea136f3d89))
* **release:** remove reference to workspaces ([c2e80d2](https://github.com/Accessible-Ecosystem/core/commit/c2e80d2bd577bbde5665d70949bbd98ce9f393e0))
* remove build test ([1713aa5](https://github.com/Accessible-Ecosystem/core/commit/1713aa5af5762b00159d22977e1d78ff42f98cac))

## [1.0.0-beta.14](https://github.com/Accessible-Ecosystem/core/compare/v1.0.0-beta.13...v1.0.0-beta.14) (2026-11-03)


### Features

* do not assume aria-expanded ([16d5e46](https://github.com/Accessible-Ecosystem/core/commit/16d5e466ebd040dc43040ce6ebb5d0fe40c2054c))
* make bootstrapping and initialization safer and add register events ([34ebb9b](https://github.com/Accessible-Ecosystem/core/commit/34ebb9b05f3d9ecbb6edb4d3a7ecb80c608b1e02))
* make controller optional ([b0c9f30](https://github.com/Accessible-Ecosystem/core/commit/b0c9f3027784b21db61fa9f6d8d321696ab3011e))


### Reverts

* Revert "ci: target accessible menu's new branch temporarily" ([dcc11d3](https://github.com/Accessible-Ecosystem/core/commit/dcc11d36607e023049fb43bdbc909d6c0f2979c4))

## [1.0.0-beta.13](https://github.com/Accessible-Ecosystem/core/compare/v1.0.0-beta.12...v1.0.0-beta.13) (2026-11-03)


### Features

* allow components to always listen for events on private event target ([694f7e9](https://github.com/Accessible-Ecosystem/core/commit/694f7e911576964f6b29716f696ee12757e4da32))
* **events:** integrate pre/post events properly into expand and collapse ([282c836](https://github.com/Accessible-Ecosystem/core/commit/282c8369222f6d433d4d910105eda64560931ed2))


### Continuous Integration

* target accessible menu's new branch temporarily ([ec8c33d](https://github.com/Accessible-Ecosystem/core/commit/ec8c33d67393dc33cb44a1fd048ebb93d954d011))

## [1.0.0-beta.12](https://github.com/Accessible-Ecosystem/core/compare/v1.0.0-beta.11...v1.0.0-beta.12) (2026-11-01)


### Features

* change license to ISC to keep in line with accessible menu ([b89b4e2](https://github.com/Accessible-Ecosystem/core/commit/b89b4e2d380a880e91ae117f95527ada1e486588))

## [1.0.0-beta.11](https://github.com/Accessible-Ecosystem/core/compare/v1.0.0-beta.10...v1.0.0-beta.11) (2026-10-31)


### Bug Fixes

* **component:** properly cancel collapse and expand events when an opposite event fires ([1e109bb](https://github.com/Accessible-Ecosystem/core/commit/1e109bb3283d366ab4c0048311d4a3feaa70c851)), closes [#6](https://github.com/Accessible-Ecosystem/core/issues/6)

## [1.0.0-beta.10](https://github.com/Accessible-Ecosystem/core/compare/v1.0.0-beta.9...v1.0.0-beta.10) (2026-10-31)


### Features

* add a policy starter kit ([79bbce8](https://github.com/Accessible-Ecosystem/core/commit/79bbce85d55ae28996a78b4e2037d94a0704b8e2))
* **collapsible:** add expand on focus and collapse on blur ([de172ec](https://github.com/Accessible-Ecosystem/core/commit/de172ec63b613c4f11558e471a751f5c2fb88513))


### Bug Fixes

* **component:** properly cancel collapse and expand events when an opposite event fires ([42e0555](https://github.com/Accessible-Ecosystem/core/commit/42e05555ca186cccb5e53d98097250a50fe161a6)), closes [#6](https://github.com/Accessible-Ecosystem/core/issues/6)


### Documentation

* add accessibility policy and issue type ([566cb4e](https://github.com/Accessible-Ecosystem/core/commit/566cb4ec815a1fe78cf67089e07f4f1a6391cbfc))
* add Coldfront Labs as sponsor ([f624528](https://github.com/Accessible-Ecosystem/core/commit/f62452853fef3ee755c226435ae6a50099b2886f))
* add requirement for AI disclosure to PRs ([179e816](https://github.com/Accessible-Ecosystem/core/commit/179e816b8a0ac07e88b9e06ae5f81e9adf9e9709))
* **ai:** add agents and unslop skill ([a196f1f](https://github.com/Accessible-Ecosystem/core/commit/a196f1f25288468a1ed54b167b22234c0ec13dd5))
* **contributions:** include explicit instructions on how ai contributions are handled ([1f84d18](https://github.com/Accessible-Ecosystem/core/commit/1f84d18bf056839e73e4c9509d22dbe2a50dd044))
* **github:** update pr and issue templates ([1321044](https://github.com/Accessible-Ecosystem/core/commit/13210449f89abcdca9598fc63b56477203f7d40e))
* make code of conduct easier to read and understand ([2c94d1e](https://github.com/Accessible-Ecosystem/core/commit/2c94d1ec5211cc8b248c518dee6f9ff4d3e4893e))
* update code of conduct ([5b07d60](https://github.com/Accessible-Ecosystem/core/commit/5b07d60bfff0a44b37666e5fb82242ee6e64f42c))
* update commit convenstion to match contribution docs ([95082a8](https://github.com/Accessible-Ecosystem/core/commit/95082a806d823af09a331ebd78e5f17194c1dcfa))
* update security policy to be easier to read and understand ([f7973ee](https://github.com/Accessible-Ecosystem/core/commit/f7973eecd3b279fbac4c629d97603ab2fcd2acd3))

## [1.0.0-beta.9](https://github.com/Accessible-Ecosystem/core/compare/v1.0.0-beta.8...v1.0.0-beta.9) (2026-10-22)


### Continuous Integration

* add action to check other packages against changes to core ([f13866a](https://github.com/Accessible-Ecosystem/core/commit/f13866ad6c5154224b7cb5d18af161e4cb6661bb))

## [1.0.0-beta.8](https://github.com/Accessible-Ecosystem/core/compare/v1.0.0-beta.7...v1.0.0-beta.8) (2026-10-21)


### Features

* add ability to split controller and trigger elements ([f0ce00e](https://github.com/Accessible-Ecosystem/core/commit/f0ce00eae7fbf931254a60a2eff0393f428861d3))

## [1.0.0-beta.7](https://github.com/Accessible-Ecosystem/core/compare/v1.0.0-beta.6...v1.0.0-beta.7) (2026-10-21)


### Features

* make breakpoint and mediaquery reactively update listeners ([6a44550](https://github.com/Accessible-Ecosystem/core/commit/6a44550bdc60a7cc4a1a0a74009c31e31713c918))

## [1.0.0-beta.6](https://github.com/Accessible-Ecosystem/core/compare/v1.0.0-beta.5...v1.0.0-beta.6) (2026-10-19)


### Features

* add ability to track and cancel animation frames ([0f84abc](https://github.com/Accessible-Ecosystem/core/commit/0f84abc94db6171fb80d469d56f75a04bde510c4))

## [1.0.0-beta.5](https://github.com/Accessible-Ecosystem/core/compare/v1.0.0-beta.4...v1.0.0-beta.5) (2026-10-15)


### Features

* **field:** add event prefix control ([1b89727](https://github.com/Accessible-Ecosystem/core/commit/1b8972772951f8d74e857f0a41c6fd358de4d39b))


### Documentation

* update wording with more plain language ([24e4082](https://github.com/Accessible-Ecosystem/core/commit/24e408221878b759f50ff3743c884d612348941f))

## [1.0.0-beta.4](https://github.com/Accessible-Ecosystem/core/compare/v1.0.0-beta.3...v1.0.0-beta.4) (2026-10-15)


### Bug Fixes

* correct spelling of collapsible ([ed17f99](https://github.com/Accessible-Ecosystem/core/commit/ed17f99cf3f0e2bb852bf1b31c93131623b87ee6))

## [1.0.0-beta.3](https://github.com/Accessible-Ecosystem/core/compare/v1.0.0-beta.2...v1.0.0-beta.3) (2026-10-15)


### Bug Fixes

* **lifecycle:** only act on self lifecycle events ([ec134d4](https://github.com/Accessible-Ecosystem/core/commit/ec134d47435da3bd93dcbbdea3f019abab33f840))

## [1.0.0-beta.2](https://github.com/Accessible-Ecosystem/core/compare/v1.0.0-beta.1...v1.0.0-beta.2) (2026-10-14)


### Features

* implement responsive and collapsable component classes ([7c3a809](https://github.com/Accessible-Ecosystem/core/commit/7c3a80964b282dbb98e1de968a4afa131010f5d9))


### Documentation

* minor documentation cleanup ([f4e007d](https://github.com/Accessible-Ecosystem/core/commit/f4e007d99074721dcc9f52c66e71ad3ccc57a0c1))

## [1.0.0-beta.1](https://github.com/Accessible-Ecosystem/core/compare/v1.0.0-beta.0...v1.0.0-beta.1) (2026-10-08)


### Build System

* **npm:** commit lockfile for consistent testing ([6a4c796](https://github.com/Accessible-Ecosystem/core/commit/6a4c7961d4cd80769e8a6e8c49a3c4d1dde0a7ab))


### Continuous Integration

* **release:** remove reference to workspaces ([c2e80d2](https://github.com/Accessible-Ecosystem/core/commit/c2e80d2bd577bbde5665d70949bbd98ce9f393e0))

## 1.0.0-beta.0 (2026-10-08)


### Features

* add initial code ([506f206](https://github.com/Accessible-Ecosystem/core/commit/506f2065f4b0c8ac3e2e139e3bb77ba13813e5cb))


### Bug Fixes

* **component:** properly clear out validation errors ([707ba60](https://github.com/Accessible-Ecosystem/core/commit/707ba60cc59c91d873b3f87c0591c34b69839ad5))
* **events:** register base events in contructor ([bc1d92e](https://github.com/Accessible-Ecosystem/core/commit/bc1d92e5b22071840678498a6e4efa86567aa2d6))
* **initialize:** set valid to false if initialize fails ([46a11f8](https://github.com/Accessible-Ecosystem/core/commit/46a11f8dffb2a4c5e1ce3cd25e8778d86072e0f6))
* **storage:** correctly check for type errors ([fdc27ab](https://github.com/Accessible-Ecosystem/core/commit/fdc27ab71936899f28912d616ba83dd4378e48d8))
* **storage:** properly dispose of global object ([96ad781](https://github.com/Accessible-Ecosystem/core/commit/96ad781f1658bcfaf39718aeb9df893cd2ad7f32))
* update all naming to reflect new org name ([c919f0b](https://github.com/Accessible-Ecosystem/core/commit/c919f0bae7f1b9d39bc33c941066e61ed2de3519))
* **validate:** make class list check more robust ([25f772b](https://github.com/Accessible-Ecosystem/core/commit/25f772bfa3eee78496b27463a8aadf6d94847e4d))


### Build System

* **npm:** export all src components ([b8bad50](https://github.com/Accessible-Ecosystem/core/commit/b8bad504e7bd9357e47d22759e6a96b9a7f0fd1e))
* **npm:** export all src components ([bcb9ad8](https://github.com/Accessible-Ecosystem/core/commit/bcb9ad8782a44207109e7095c3f9f3f2e09f023a))
* **release:** correct prerelease script ([0df83bb](https://github.com/Accessible-Ecosystem/core/commit/0df83bb602625a52ca016b45d21cb303757e0a68))
* **release:** only add current release file ([7666eb8](https://github.com/Accessible-Ecosystem/core/commit/7666eb8a0b6b9afc245cc5c734dcdbb906f3ae60))
* **script:** update current-release script ([8b3ccb4](https://github.com/Accessible-Ecosystem/core/commit/8b3ccb4221ff6665975791ea3cd42942ee4fdc09))


### Continuous Integration

* clean up unneeded tests and jobs ([06147a3](https://github.com/Accessible-Ecosystem/core/commit/06147a3863659527df465fd1b6205cf21f0e2179))
* remove build test ([1713aa5](https://github.com/Accessible-Ecosystem/core/commit/1713aa5af5762b00159d22977e1d78ff42f98cac))
