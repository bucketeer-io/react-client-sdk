# Changelog

## [0.1.2](https://github.com/bucketeer-io/react-client-sdk/compare/v0.1.1...v0.1.2) (2026-12-26)


### Build System

* **deps:** bump example vite to 7.3.8 [SECURITY] ([#23](https://github.com/bucketeer-io/react-client-sdk/issues/23)) ([32b3793](https://github.com/bucketeer-io/react-client-sdk/commit/32b379302abcee3b9b9fc26195a6ec2bea1323fc))

## [0.1.1](https://github.com/bucketeer-io/react-client-sdk/compare/v0.1.0...v0.1.1) (2026-12-11)


### Miscellaneous

* update @bucketeer/js-client-sdk to 2.6.1 ([fcd108c](https://github.com/bucketeer-io/react-client-sdk/commit/fcd108cc93ca183b9158784a5bd6b382c893b23d))


### Build System

* **deps:** bump @bucketeer/js-client-sdk to v2.8.0 ([#20](https://github.com/bucketeer-io/react-client-sdk/issues/20)) ([bb2df8b](https://github.com/bucketeer-io/react-client-sdk/commit/bb2df8b069541260833eb4ec69589919214f98d4))

<!-- dependency-changes:start -->

### JS Client SDK Changes

This release also brings the following changes from the underlying JavaScript client SDK.

#### JS Client SDK ([v2.4.0...v2.8.0](https://github.com/bucketeer-io/javascript-client-sdk/compare/v2.4.0...v2.8.0))

##### Features

* add the HOLDOUT evaluation reason ([javascript-client-sdk#366](https://github.com/bucketeer-io/javascript-client-sdk/issues/366))
* export BKTException type and exception classes ([javascript-client-sdk#356](https://github.com/bucketeer-io/javascript-client-sdk/issues/356))
* support SSE for update evaluation ([javascript-client-sdk#333](https://github.com/bucketeer-io/javascript-client-sdk/issues/333))
* add detailed reason error types ([javascript-client-sdk#307](https://github.com/bucketeer-io/javascript-client-sdk/issues/307))
* add fixed 5-second evaluation event deduplication ([javascript-client-sdk#298](https://github.com/bucketeer-io/javascript-client-sdk/issues/298))

##### Bug Fixes

* catch errors from evaluation update listeners ([javascript-client-sdk#361](https://github.com/bucketeer-io/javascript-client-sdk/issues/361))
* keep the client working when the evaluation storage fails ([javascript-client-sdk#359](https://github.com/bucketeer-io/javascript-client-sdk/issues/359))
* start the stream or poller after the first fetch, like mobile SDKs ([javascript-client-sdk#364](https://github.com/bucketeer-io/javascript-client-sdk/issues/364))
* **streaming:** give up on streams that only send a server error event ([javascript-client-sdk#362](https://github.com/bucketeer-io/javascript-client-sdk/issues/362))
* **client:** clear evaluation update listeners on destroy ([javascript-client-sdk#338](https://github.com/bucketeer-io/javascript-client-sdk/issues/338))
* keep userAttributesUpdated when a poll reply is skipped as stale ([javascript-client-sdk#352](https://github.com/bucketeer-io/javascript-client-sdk/issues/352))
* **lifecycle:** close a destroy-during-init page-lifecycle race ([javascript-client-sdk#336](https://github.com/bucketeer-io/javascript-client-sdk/issues/336))
* **scheduler:** stop event flush loop from resurrecting after stop() ([javascript-client-sdk#337](https://github.com/bucketeer-io/javascript-client-sdk/issues/337))
* **streaming:** correct stream_evaluations endpoint path ([javascript-client-sdk#348](https://github.com/bucketeer-io/javascript-client-sdk/issues/348))
* **streaming:** make polling fallback unconditional ([javascript-client-sdk#347](https://github.com/bucketeer-io/javascript-client-sdk/issues/347))
* **streaming:** reclassify body-dependent 4xx statuses (400, 413, 422) ([javascript-client-sdk#343](https://github.com/bucketeer-io/javascript-client-sdk/issues/343))
* fall back when id_generator return wrong uuidv4 ([javascript-client-sdk#320](https://github.com/bucketeer-io/javascript-client-sdk/issues/320))
* latency metrics should reflect only the most recent (final) network request attempt ([javascript-client-sdk#325](https://github.com/bucketeer-io/javascript-client-sdk/issues/325))
* measure latencySecond with monotonic high-resolution clock ([javascript-client-sdk#322](https://github.com/bucketeer-io/javascript-client-sdk/issues/322))
* duplicate event submissions when sendEvents is called multiple times concurrently ([javascript-client-sdk#296](https://github.com/bucketeer-io/javascript-client-sdk/issues/296))

##### Miscellaneous

* **example:** add polling/streaming mode toggle and status panel ([javascript-client-sdk#349](https://github.com/bucketeer-io/javascript-client-sdk/issues/349))
* **example:** improve example app for more easy testing ([javascript-client-sdk#321](https://github.com/bucketeer-io/javascript-client-sdk/issues/321))
* add new source ID for OpenFeature React providers ([javascript-client-sdk#295](https://github.com/bucketeer-io/javascript-client-sdk/issues/295))

##### Build System

* **deps:** bump build-patch group to v7.3.7 [SECURITY] ([javascript-client-sdk#353](https://github.com/bucketeer-io/javascript-client-sdk/issues/353))
* **deps:** bump build-patch ([javascript-client-sdk#344](https://github.com/bucketeer-io/javascript-client-sdk/issues/344))
* **deps:** bump build-patch group to v7.3.5 [SECURITY] ([javascript-client-sdk#330](https://github.com/bucketeer-io/javascript-client-sdk/issues/330))
* **deps:** bump build-minor ([javascript-client-sdk#323](https://github.com/bucketeer-io/javascript-client-sdk/issues/323))
* **deps:** bump build-patch group to v7.3.2 [SECURITY] ([javascript-client-sdk#318](https://github.com/bucketeer-io/javascript-client-sdk/issues/318))
* **deps:** bump Node.js to v22.22.2 ([javascript-client-sdk#316](https://github.com/bucketeer-io/javascript-client-sdk/issues/316))
* **deps:** bump build-minor ([javascript-client-sdk#302](https://github.com/bucketeer-io/javascript-client-sdk/issues/302))
* **deps:** bump build-minor ([javascript-client-sdk#310](https://github.com/bucketeer-io/javascript-client-sdk/issues/310))
* **deps:** bump build-minor ([javascript-client-sdk#311](https://github.com/bucketeer-io/javascript-client-sdk/issues/311))
* **deps:** bump build-patch ([javascript-client-sdk#309](https://github.com/bucketeer-io/javascript-client-sdk/issues/309))
* bump @typescript-eslint/eslint-plugin from 8.41.0 to 8.46.3 ([javascript-client-sdk#284](https://github.com/bucketeer-io/javascript-client-sdk/issues/284))
* bump @typescript-eslint/parser from 8.41.0 to 8.46.3 ([javascript-client-sdk#279](https://github.com/bucketeer-io/javascript-client-sdk/issues/279))
* bump happy-dom in the test-dependencies group across 1 directory ([javascript-client-sdk#283](https://github.com/bucketeer-io/javascript-client-sdk/issues/283))
* bump the build-patch group with 2 updates ([javascript-client-sdk#275](https://github.com/bucketeer-io/javascript-client-sdk/issues/275))
* **deps:** bump build-minor ([javascript-client-sdk#292](https://github.com/bucketeer-io/javascript-client-sdk/issues/292))

<!-- dependency-changes:end -->

## [0.1.0](https://github.com/bucketeer-io/react-client-sdk/compare/v0.0.2...v0.1.0) (2025-11-20)


### ⚠ BREAKING CHANGES

* add support for react 19 ([#9](https://github.com/bucketeer-io/react-client-sdk/issues/9))

### Features

* add support for react 19 ([#9](https://github.com/bucketeer-io/react-client-sdk/issues/9)) ([aabff35](https://github.com/bucketeer-io/react-client-sdk/commit/aabff35f669b22eb0c60c105b7ca4ed9a328646d))

## [0.0.2](https://github.com/bucketeer-io/react-client-sdk/compare/v0.0.1...v0.0.2) (2025-08-07)


### Build System

* update @bucketeer/js-client-sdk to 2.3.1 ([#6](https://github.com/bucketeer-io/react-client-sdk/issues/6)) ([983bf08](https://github.com/bucketeer-io/react-client-sdk/commit/983bf08f3e8dfa0970076d4feecc78a8a35d7161))

## [0.0.1](https://github.com/bucketeer-io/react-client-sdk/compare/v0.0.1...v0.0.1) (2025-08-01)


### Features

* add initial implementation ([bd95185](https://github.com/bucketeer-io/react-client-sdk/commit/bd95185a07d64a6cb0afe71f1e7b7e9d9c356077))
