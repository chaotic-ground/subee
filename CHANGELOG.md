# Changelog

## [0.19.2](https://github.com/chaotic-ground/subee/compare/v0.19.1...v0.19.2) (2026-12-12)


### Bug Fixes

* stop dropping new background posts past the 200-post caps ([4bad186](https://github.com/chaotic-ground/subee/commit/4bad1861c0512ef95ad0a34eb1c4513721910f65))
* stop dropping new background posts past the 200-post caps ([c78b4c3](https://github.com/chaotic-ground/subee/commit/c78b4c3252f53a20b99200c81d2c3e8957f44e83))

## [0.19.1](https://github.com/chaotic-ground/subee/compare/v0.19.0...v0.19.1) (2026-10-05)


### Bug Fixes

* **android:** hand an interrupted pull-to-refresh off to the worker ([252dcf2](https://github.com/chaotic-ground/subee/commit/252dcf2ba721454052f83f39997d06eec7da3243))
* **android:** keep background sync alive across stale web pushes ([7d06b13](https://github.com/chaotic-ground/subee/commit/7d06b138bef0c39f8fee4c20c44c4912c6ae6ed0))
* **android:** keep background sync alive and finish interrupted refreshes ([16e0888](https://github.com/chaotic-ground/subee/commit/16e0888fa4a1f582ba5f35ec05a0beafc2326181))
* **android:** poll accounts without a sinceId in the background worker ([8dc066c](https://github.com/chaotic-ground/subee/commit/8dc066cbfb07e0335fb65d48c6cc760943ec60f2))
* **android:** poll accounts without a sinceId in the background worker ([19b1d61](https://github.com/chaotic-ground/subee/commit/19b1d611f73c5940c898e5b221683efe646eb072))
* page polls forward with min_id so no posts are skipped ([fa6e579](https://github.com/chaotic-ground/subee/commit/fa6e5793d29a33496c8543e4febafa2d2b2d0e42))
* page polls forward with min_id so no posts are skipped ([bc2662e](https://github.com/chaotic-ground/subee/commit/bc2662e9c88d856c18bb3562ff6a48c1ace929b1))
* retry account lookups that failed transiently ([fd222e6](https://github.com/chaotic-ground/subee/commit/fd222e6402a363b8cdc57474a9a8186576212f9f))
* retry account lookups that failed transiently ([60983c0](https://github.com/chaotic-ground/subee/commit/60983c02e9724e0245acf5360521d0fb08e49f1e))
* stop wasted polling and implicit loads in the feed ([647d420](https://github.com/chaotic-ground/subee/commit/647d4203e79c3217fcffe228be305fd426da3967))
* stop wasted polling and implicit loads in the feed ([e4cf514](https://github.com/chaotic-ground/subee/commit/e4cf514911a8ddb409dccb1dcf00ecb284fa0453))

## [0.19.0](https://github.com/chaotic-ground/subee/compare/v0.18.1...v0.19.0) (2026-06-27)


### Features

* pull-to-refresh mirrors the visible floating button's action ([b5e4430](https://github.com/chaotic-ground/subee/commit/b5e4430a0bfefd9d0f416f2b9537ee94fc9c0912))

## [0.18.1](https://github.com/chaotic-ground/subee/compare/v0.18.0...v0.18.1) (2026-06-27)


### Bug Fixes

* drop the 🦋 marker on Bridgy Fed posts with merged Bluesky counts ([5b52283](https://github.com/chaotic-ground/subee/commit/5b52283bafc0f845263a8a2f6a0a1ec31dfde6e3))

## [0.18.0](https://github.com/chaotic-ground/subee/compare/v0.17.2...v0.18.0) (2026-06-27)


### Features

* fold Bluesky (AtProto) engagement into Bridgy Fed post counts ([e94fd18](https://github.com/chaotic-ground/subee/commit/e94fd18d5620a8da22d29e7adb713aa0be1e9fb5))

## [0.17.2](https://github.com/chaotic-ground/subee/compare/v0.17.1...v0.17.2) (2026-06-23)


### Bug Fixes

* preserve boundary post when ≥200 new posts arrive from background sync ([2c4734d](https://github.com/chaotic-ground/subee/commit/2c4734d1132cd084f5bb4e9626f034ccc1717370))
* preserve boundary post when ≥200 new posts arrive from background sync ([daf3a5a](https://github.com/chaotic-ground/subee/commit/daf3a5a4f696960c5127a853937a5ccfa8b8ee34))

## [0.17.1](https://github.com/chaotic-ground/subee/compare/v0.17.0...v0.17.1) (2026-06-22)


### Bug Fixes

* restore double-rAF timing so cold-start divider centering works ([1165d6a](https://github.com/chaotic-ground/subee/commit/1165d6a3cc4c076965624299d9df19e2c957b067))
* restore double-rAF timing so cold-start divider centering works ([1165d6a](https://github.com/chaotic-ground/subee/commit/1165d6a3cc4c076965624299d9df19e2c957b067))
* restore double-rAF timing so cold-start divider centering works ([371ef53](https://github.com/chaotic-ground/subee/commit/371ef53a68a6d2bbc26da48e5f34636cc140e3ba))

## [0.17.0](https://github.com/chaotic-ground/subee/compare/v0.16.0...v0.17.0) (2026-06-21)


### Features

* long-press a post timestamp to copy its URL ([86378a1](https://github.com/chaotic-ground/subee/commit/86378a1d05526c432b1272ec591e32a10959d213))
* long-press a post's timestamp to copy its URL ([9b9d831](https://github.com/chaotic-ground/subee/commit/9b9d831bf49b73037a04c29e8fe68bcacb41028f))

## [0.16.0](https://github.com/chaotic-ground/subee/compare/v0.15.1...v0.16.0) (2026-06-21)


### Features

* make "+ Subscribe" the prominent CTA, mute "Subscribed" ([d834d8d](https://github.com/chaotic-ground/subee/commit/d834d8d2cc9622dc737f26aeae7a2dfefa811561))
* make "+ Subscribe" the prominent CTA, mute "Subscribed" ([5d43cfe](https://github.com/chaotic-ground/subee/commit/5d43cfec75ff9b9eac6cd1f8071a1bc64b72003c))

## [0.15.1](https://github.com/chaotic-ground/subee/compare/v0.15.0...v0.15.1) (2026-06-21)


### Bug Fixes

* retry divider centering until the feed actually renders on cold start ([b0e7163](https://github.com/chaotic-ground/subee/commit/b0e7163348260754940414359ed5d847766a8919))
* retry divider centering until the feed renders on cold start ([75e414c](https://github.com/chaotic-ground/subee/commit/75e414c159dd7e53f65579b1fa55060daed8a825))

## [0.15.0](https://github.com/chaotic-ground/subee/compare/v0.14.0...v0.15.0) (2026-06-20)


### Features

* center the seam on "N new" flush, matching cold-start entry ([dd78014](https://github.com/chaotic-ground/subee/commit/dd78014be4cbad2c48047a6ee0ca6ede35466dea))
* center the seam on "N new" flush, matching cold-start entry ([7b86913](https://github.com/chaotic-ground/subee/commit/7b86913611859802f5ff9e09669fb921b3c23d53))

## [0.14.0](https://github.com/chaotic-ground/subee/compare/v0.13.2...v0.14.0) (2026-06-20)


### Features

* center the "New posts above" divider on cold-start entry ([09bb5a4](https://github.com/chaotic-ground/subee/commit/09bb5a44172757b035dd063b0e950cf4707dc29c))
* center the "New posts above" divider on cold-start entry ([dc4ba6f](https://github.com/chaotic-ground/subee/commit/dc4ba6fa3e1fd6bac657bf20a49547c56bd38229))

## [0.13.2](https://github.com/chaotic-ground/subee/compare/v0.13.1...v0.13.2) (2026-06-18)


### Bug Fixes

* confirm before unsubscribing from a post card ([3466f0d](https://github.com/chaotic-ground/subee/commit/3466f0d6672ccda7fdc8141f3667ba36f6c2ae4b))

## [0.13.1](https://github.com/chaotic-ground/subee/compare/v0.13.0...v0.13.1) (2026-06-18)


### Bug Fixes

* let the Back gesture leave the app instead of scrolling to top ([0caf79a](https://github.com/chaotic-ground/subee/commit/0caf79a5e3d0842e06869eee9cc2895c99eec330))

## [0.13.0](https://github.com/chaotic-ground/subee/compare/v0.12.0...v0.13.0) (2026-06-18)


### Features

* remove the Home (public timeline) tab ([226c861](https://github.com/chaotic-ground/subee/commit/226c861ffdcc51dc520706faa5547aa294862a76))

## [0.12.0](https://github.com/chaotic-ground/subee/compare/v0.11.0...v0.12.0) (2026-06-17)


### Features

* replace idle "synced ago" label with a back-to-top floating button ([06f6e21](https://github.com/chaotic-ground/subee/commit/06f6e2159c518ed544f1e1c73ed1738b2186823c))

## [0.11.0](https://github.com/chaotic-ground/subee/compare/v0.10.3...v0.11.0) (2026-06-17)


### Features

* let Import merge subscriptions instead of always replacing ([e05eb5d](https://github.com/chaotic-ground/subee/commit/e05eb5dc3d4a57df315f49478e73215d48eace59))
* mark the read boundary on cold start and clarify the Refresh button ([c6a578a](https://github.com/chaotic-ground/subee/commit/c6a578a68c8c68c56a67057a71a5381e7310b366))

## [0.10.3](https://github.com/chaotic-ground/subee/compare/v0.10.2...v0.10.3) (2026-06-16)


### Bug Fixes

* never load the feed implicitly; load only on pull-to-refresh/Refresh ([d2a0070](https://github.com/chaotic-ground/subee/commit/d2a00706f8a5006f2e423d9409f78e169969fd63))

## [0.10.2](https://github.com/chaotic-ground/subee/compare/v0.10.1...v0.10.2) (2026-06-15)


### Bug Fixes

* don't poll on app open; show what background sync already fetched ([f4ad4fe](https://github.com/chaotic-ground/subee/commit/f4ad4fe19743b2e52589315662023171ef79a1c3))

## [0.10.1](https://github.com/chaotic-ground/subee/compare/v0.10.0...v0.10.1) (2026-06-14)


### Bug Fixes

* address static-analysis bugs (Android native) ([88292c7](https://github.com/chaotic-ground/subee/commit/88292c7fde7087c3bdf8053bba80d5c5bec0b54f))
* address static-analysis bugs (web) ([300e8d7](https://github.com/chaotic-ground/subee/commit/300e8d71afd21048dc6b94c65c673a62cfec99bb))

## [0.10.0](https://github.com/chaotic-ground/subee/compare/v0.9.2...v0.10.0) (2026-06-14)


### Features

* pull-to-refresh + press feedback; drop inline divider button ([55d1e54](https://github.com/chaotic-ground/subee/commit/55d1e548c13870f847a1a3b6b900722f53160e99))

## [0.9.2](https://github.com/chaotic-ground/subee/compare/v0.9.1...v0.9.2) (2026-06-14)


### Bug Fixes

* keep the on-open auto-poll silent (no loading dots, 429 backoff) ([1ca64ff](https://github.com/chaotic-ground/subee/commit/1ca64ff62ae38a76af89a0f9b757f93b60b8ae8b))

## [0.9.1](https://github.com/chaotic-ground/subee/compare/v0.9.0...v0.9.1) (2026-06-14)


### Bug Fixes

* don't show initial-load dots during the background auto-poll ([0a8eb72](https://github.com/chaotic-ground/subee/commit/0a8eb72b1dc5f5dcb13459623f1dcc5a04c573ca))

## [0.9.0](https://github.com/chaotic-ground/subee/compare/v0.8.0...v0.9.0) (2026-06-13)


### Features

* auto-poll once on app open to surface new posts as "N new" ([2a9c47e](https://github.com/chaotic-ground/subee/commit/2a9c47e97228d7caffd979e65be28031af19a22d))

## [0.8.0](https://github.com/chaotic-ground/subee/compare/v0.7.2...v0.8.0) (2026-06-13)


### Features

* divider-aware refresh / jump affordances ([6a40e10](https://github.com/chaotic-ground/subee/commit/6a40e1017a42e3ec9609710d39d958f6917faaac))
* keep the floating Refresh button visible at the top too ([2603851](https://github.com/chaotic-ground/subee/commit/2603851df8147c533e91d13e11c92e37e44ec30e))

## [0.7.2](https://github.com/lens0021/subee/compare/v0.7.1...v0.7.2) (2026-06-13)


### Bug Fixes

* attach scroll-save listeners once the feed is ready ([9fdba72](https://github.com/lens0021/subee/commit/9fdba72b23787f49103095f32f58ce4547a80364))

## [0.7.1](https://github.com/lens0021/subee/compare/v0.7.0...v0.7.1) (2026-06-13)


### Bug Fixes

* **android:** open post links in the system browser, not the app WebView ([6a3d29e](https://github.com/lens0021/subee/commit/6a3d29e8de14dad3d143b52f619e3398a4092da1))
* restore scroll by post anchor instead of pixel offset ([2caf033](https://github.com/lens0021/subee/commit/2caf0337d8ede19fa3073a73c59858e6a8399e22))

## [0.7.0](https://github.com/lens0021/subee/compare/v0.6.0...v0.7.0) (2026-06-13)


### Features

* show the account-status grid during polling, only at the top ([ca413c9](https://github.com/lens0021/subee/commit/ca413c91b7a89ab159b0b8200023996499b06922))
* stage initial feed build into the buffer instead of inserting live ([4753781](https://github.com/lens0021/subee/commit/47537812026e2119b7ce66495af8a45675dd33fa))


### Performance Improvements

* lower foreground feed concurrency from 10 to 3 ([e8901e5](https://github.com/lens0021/subee/commit/e8901e580d44839bed9309b00b6a519036373cb5))

## [0.6.0](https://github.com/lens0021/subee/compare/v0.5.0...v0.6.0) (2026-06-13)


### Features

* accept profile URLs when subscribing and repair bad saved handles ([6febc97](https://github.com/lens0021/subee/commit/6febc97b8c9f3ce8855293cad2e6d74069c64149))

## [0.5.0](https://github.com/lens0021/subee/compare/v0.4.0...v0.5.0) (2026-06-13)


### Features

* restore scroll position after returning to a backgrounded app ([218f422](https://github.com/lens0021/subee/commit/218f4227c8c8169cae1097ce805749be6f1477a2))


### Performance Improvements

* **android:** reuse the HTTP connection across sequential polls ([f2a8d33](https://github.com/lens0021/subee/commit/f2a8d33501a76859def685013e9a8a1180af757f))
* **android:** skip background polling when battery is low ([93971a0](https://github.com/lens0021/subee/commit/93971a0af75233bc3962367c8d362c4792789342))
* **android:** skip redundant native sync-state writes ([d54fdc4](https://github.com/lens0021/subee/commit/d54fdc4d346d17a64c79d31f12ee5a2951977673))
* **android:** stop enabling the unused WebSQL database ([2b4a224](https://github.com/lens0021/subee/commit/2b4a224873a9c41e1929aab740c45a98ae1cbf47))

## [0.4.0](https://github.com/lens0021/subee/compare/v0.3.0...v0.4.0) (2026-06-13)


### Features

* **android:** back off on HTTP 429 from the home instance ([0d0658b](https://github.com/lens0021/subee/commit/0d0658b047d39d15257dc3f6b6ef85891f151b49))


### Performance Improvements

* **android:** poll accounts concurrently in background worker ([9dd85b5](https://github.com/lens0021/subee/commit/9dd85b5d18c9cec2af0b81d114d2f7e1911991c2))
* **android:** return pending count from recordPollResults ([4664f3e](https://github.com/lens0021/subee/commit/4664f3e4f19ee680432e2e8923872e676e91cb02))
* **android:** revert background polling to sequential ([0a5def1](https://github.com/lens0021/subee/commit/0a5def1b910d270cd1d82923976254298f4f2923))

## [0.3.0](https://github.com/lens0021/subee/compare/v0.2.3...v0.3.0) (2026-06-13)


### Features

* quieter background sync — 4h interval, in-place silent notification ([7cc99e7](https://github.com/lens0021/subee/commit/7cc99e7e716f20f7cf791b3ea4e1b2bd5e616e33))

## [0.2.3](https://github.com/lens0021/subee/compare/v0.2.2...v0.2.3) (2026-06-13)


### Miscellaneous Chores

* cut 0.2.3 to publish fixed-keystore-signed APK ([a630e69](https://github.com/lens0021/subee/commit/a630e69b3dc3455c8f3dc684cef2bf985ae6d830))

## [0.2.2](https://github.com/lens0021/subee/compare/v0.2.1...v0.2.2) (2026-06-13)


### Bug Fixes

* auto-load subscribed feed after importing into an empty feed ([518d63d](https://github.com/lens0021/subee/commit/518d63d38e06d9f01d5e5478bafea03999da6f2c))

## [0.2.1](https://github.com/lens0021/subee/compare/v0.2.0...v0.2.1) (2026-06-13)


### Bug Fixes

* route service worker requests through WebViewAssetLoader ([336c97e](https://github.com/lens0021/subee/commit/336c97efc6579a1c3e63729e760bfec9683f3c2c))

## [0.2.0](https://github.com/lens0021/subee/compare/v0.1.0...v0.2.0) (2026-06-13)


### Features

* add Android APK with native WorkManager background polling ([588a7c2](https://github.com/lens0021/subee/commit/588a7c226d28e3c620738a8b0f1d1fe46b31811a))
* add boost and favourite buttons with OAuth write scope ([f3f57ed](https://github.com/lens0021/subee/commit/f3f57edfd7f149f58665469aaee949c505759adb))
* add cog option to keep account status grid visible after load ([d00e5f4](https://github.com/lens0021/subee/commit/d00e5f4697d3eeed25b7e73877cd45b763ffc7d1))
* add IDB-backed kv storage wrapper ([89caf6c](https://github.com/lens0021/subee/commit/89caf6cc6407a20dd1ef89e2309a8b7e917aa18c))
* add IDB-backed kv storage wrapper (PR A) ([4541eec](https://github.com/lens0021/subee/commit/4541eeceef202a7d5b6e9f1e582b9516e0ac9bbd))
* add logout confirmation; update CLAUDE.md ([b0c80e2](https://github.com/lens0021/subee/commit/b0c80e20d8df6f14282a919778e510a84e18a165))
* add periodicsync handler in service worker ([ad1d0be](https://github.com/lens0021/subee/commit/ad1d0be468c9db2dd4c0fcc4df3ec0e3745df78c))
* always show AccountStatusGrid; rename cog menu items ([48c34b5](https://github.com/lens0021/subee/commit/48c34b5937823fdcf62d0b61389e522644f1ceb0))
* background polling, post/cursor cache, and refresh divider ([97c6656](https://github.com/lens0021/subee/commit/97c6656cd00677a2bbf5247dbd48810ebf29562e))
* cache images via service worker to avoid rate limiting ([1e46747](https://github.com/lens0021/subee/commit/1e4674768bf879cea3fe88912a649df4e4f17414))
* display Misskey emoji reactions on federated posts ([9640b83](https://github.com/lens0021/subee/commit/9640b839494d037d71862732325ec87c127821a4))
* exclude subscribed accounts' original posts from both timelines ([13f607c](https://github.com/lens0021/subee/commit/13f607c51f165b62b0ef445b26725021973a9e8a))
* extract polling into pure pollFeed function ([9fac18a](https://github.com/lens0021/subee/commit/9fac18a176252adbfeb256fb8580ff7ab3e35cee))
* extract polling into pure pollFeed function (PR E) ([fe97749](https://github.com/lens0021/subee/commit/fe977493098122bd1e0f26fb2ae2eb9feabd68e5))
* initial subee project setup ([8b00386](https://github.com/lens0021/subee/commit/8b00386083c7745c9b30f8bf674f2bae08b50bef))
* make Subscribed the first and default tab ([b025d99](https://github.com/lens0021/subee/commit/b025d9997643c40e7385a0861b085478b7a891e1))
* manual poll-on-demand refresh with per-cycle batching and progress ([d0d4261](https://github.com/lens0021/subee/commit/d0d426155e12ccbf4089f2d364c16a38b2758487))
* migrate auth tokens to IDB (PR B) ([38d74fc](https://github.com/lens0021/subee/commit/38d74fc7ed7eb29115fb004aa0af3a69c4cce759))
* migrate auth tokens to IDB-backed kv ([a87b622](https://github.com/lens0021/subee/commit/a87b62299221243c38d5c56db0547cafadf8fe93))
* migrate cursor cache to IDB (PR C) ([ed3b546](https://github.com/lens0021/subee/commit/ed3b54603e0085c6a67430d2a0412afb57692742))
* migrate cursor cache to IndexedDB ([2e6429e](https://github.com/lens0021/subee/commit/2e6429e03171e6d82222a7770ebe71abca1f584d))
* migrate posts/account/misskey caches to IDB (PR D) ([782c63f](https://github.com/lens0021/subee/commit/782c63f424bb77458bff3ab4bd9e15c0b56d6e9f))
* migrate posts/account/misskey caches to IndexedDB ([6fe5995](https://github.com/lens0021/subee/commit/6fe59953d4eda1ea0e23b73bf6c7e0a37c6a592d))
* persist and restore scroll position per tab across reloads ([28deea8](https://github.com/lens0021/subee/commit/28deea804bb5409f1853806774810e445a1bab7b))
* persist Misskey caches to localStorage ([a6757a1](https://github.com/lens0021/subee/commit/a6757a1bcc65475e216748a907bb7ccf2885e1c5))
* preserve tab scroll position and add PWA manifest ([57e28f9](https://github.com/lens0021/subee/commit/57e28f9eec73fe0da97ddbd02ca5cc3575fa9ae3))
* register periodicSync + settings UI (PR H) ([c56bfc3](https://github.com/lens0021/subee/commit/c56bfc36be478fa2cb94b1f8cc61345b36d0875e))
* register periodicSync from app + settings UI ([5e0e282](https://github.com/lens0021/subee/commit/5e0e28253ec4a40cbfe24300c17816f68083a000))
* render instance custom emoji in display names ([fa10df5](https://github.com/lens0021/subee/commit/fa10df59f7c3c604e38be99323b799a340b06457))
* show per-account loading status as dot grid in Subscribed tab ([4c700cb](https://github.com/lens0021/subee/commit/4c700cb5b672ca7afcc899ca087dfb8f10a7ec0b))
* show relative time since last poll on Refresh button ([91ea741](https://github.com/lens0021/subee/commit/91ea74119be3023d7eff274d6e155855695d834f))
* skeleton placeholder for lazy images; incremental refresh ([bc581e3](https://github.com/lens0021/subee/commit/bc581e3397398c1b6e1ed28549d6dc3756e2b5da))
* SW periodicsync handler (PR G) ([e1fcc49](https://github.com/lens0021/subee/commit/e1fcc49afdcd3f998cc20f3fb393f4a133830289))


### Bug Fixes

* auto-poll and flush when posts cache expires on page refresh ([0087848](https://github.com/lens0021/subee/commit/008784868204e75d9013c371d6e0ea395a130fa8))
* cache Misskey notes/show network errors to prevent repeated blocked requests ([461b78a](https://github.com/lens0021/subee/commit/461b78a33029f2857b6f1fddfd270eb9659c9544))
* camelize API responses and remove link underline ([7130a56](https://github.com/lens0021/subee/commit/7130a5679b19a62870340472cfaea96fa74d5242))
* clarify refresh button label to "checked Xm ago" ([874f6ad](https://github.com/lens0021/subee/commit/874f6adede2c83e760604b7012840d6b7489e83f))
* deduplicate concurrent Misskey API requests with in-flight promise cache ([1039e82](https://github.com/lens0021/subee/commit/1039e82124ebe218791bf2df7284a70993ad329d))
* disable Import button when text is empty ([ce81125](https://github.com/lens0021/subee/commit/ce8112592fb6979e5da9e033ed4418a32a3ddfd3))
* disable Import button when text is empty ([4eacf98](https://github.com/lens0021/subee/commit/4eacf98bae1d7baf311a25e1db9b2ffcd4cce199))
* do not apply excludeSubscribed filter on Subscribed tab ([0f7ef6a](https://github.com/lens0021/subee/commit/0f7ef6a268590a02a7f926889f9ca32886bd8fe7))
* do not apply excludeSubscribed filter on Subscribed tab ([05e27c9](https://github.com/lens0021/subee/commit/05e27c935bcbef5b2de9a813b82d4cd1c15e5b95))
* don't fetch on subscribe — load lazily on mount only ([6cd9125](https://github.com/lens0021/subee/commit/6cd9125efbb9898d2b02c0a41ae906b8b76048aa))
* extend post cache TTL to 7 days and remove auto-poll on refresh ([046e3c9](https://github.com/lens0021/subee/commit/046e3c9ff4653ab1ba803aa31214695fd8b6a315))
* fetch subscribed feed via user's own instance for local status IDs ([da500b2](https://github.com/lens0021/subee/commit/da500b249d7552923612ae9393824ff5d689dcb8))
* instant page refresh with no API calls or status grid ([f93073f](https://github.com/lens0021/subee/commit/f93073f75c3c74f825e54479f525b6fa96cd0045))
* keep timeline visible when rate-limited or on transient errors ([4794d08](https://github.com/lens0021/subee/commit/4794d08f1578bbcd4197e301df14ef6a6b94467f))
* look up reaction emoji URL with full shortcode including @. ([8b62b3c](https://github.com/lens0021/subee/commit/8b62b3cf0c742c9c48d5c163c8b2db41112c3522))
* move Subscribe button to footer left to prevent accidental taps ([4c77270](https://github.com/lens0021/subee/commit/4c7727035aae44fac556a779e2e2faa128035b0d))
* prevent header overflow on mobile by truncating instance hostname ([7ff11eb](https://github.com/lens0021/subee/commit/7ff11eb8b86778016d6c6a4b87a9683bbfe3e3a3))
* prevent horizontal overflow from long URLs in post content ([39824a1](https://github.com/lens0021/subee/commit/39824a1a2671112e043bb6ad817571233cf15db5))
* reduce Misskey API noise and improve cache correctness ([00c0ba6](https://github.com/lens0021/subee/commit/00c0ba651cf357a3769f4666c2fe81d59fb8ed20))
* remove automatic poll on page refresh ([8433d1d](https://github.com/lens0021/subee/commit/8433d1d27cd8d78a0763a3df4b898a964d3a7191))
* remove per-account status cache to prevent localStorage quota exhaustion ([71d3fb3](https://github.com/lens0021/subee/commit/71d3fb317d5f5b36e76d96d310ec801a042aa454))
* render custom emoji shortcodes in post body ([104a4f8](https://github.com/lens0021/subee/commit/104a4f8c830784787522cfb452d33d1611120b31))
* replace full emoji list cache with per-emoji lookup via /api/emoji ([bbc8716](https://github.com/lens0021/subee/commit/bbc87163347a92f0e616c8def6056da93b5fdc8b))
* replace title tooltip with tap/click to show handle in status grid ([be364ac](https://github.com/lens0021/subee/commit/be364ac28271fe3d9317d6da194e94af1359fe73))
* reserve aspect-ratio for media to eliminate CLS ([d3c4e9b](https://github.com/lens0021/subee/commit/d3c4e9b6332f448454ba70489d758f255106d840))
* reserve space for media to eliminate CLS on scroll ([53ba028](https://github.com/lens0021/subee/commit/53ba02804108e811ffa2ca4fcfc5b7d09c81af57))
* resolve local Misskey emoji URLs for reactions ([1c58474](https://github.com/lens0021/subee/commit/1c5847444597b1994a0df507837eed7b2ec428a3))
* restore mouse wheel and keyboard scrolling in tab containers ([cdfacc4](https://github.com/lens0021/subee/commit/cdfacc424ffa107e87432e94dec0bd75da3565b7))
* scroll divider to center of screen on flush ([86ac0e8](https://github.com/lens0021/subee/commit/86ac0e87692f590e41a46fb9dec59a43a8637417))
* show distinct labels for resolving vs loading in account status grid ([3e06b71](https://github.com/lens0021/subee/commit/3e06b714c636279454039154216516e350170c6d))
* show settings menu on all tabs; replace ⋯ with cog icon ([f7bb7ea](https://github.com/lens0021/subee/commit/f7bb7eaff6b003370b8c02a94915b08f79986d14))
* sticky export/import toolbar, remove count label, block back button ([34711fc](https://github.com/lens0021/subee/commit/34711fc2dae44b0cae202dd034a981dc911edf03))
* update playwright port to match vite default (5173) ([73c3576](https://github.com/lens0021/subee/commit/73c3576cbed815de9118ce57eef8f42cb6f5c189))
* use granular OAuth scopes matching fefme, add scope versioning ([7d24888](https://github.com/lens0021/subee/commit/7d24888261f2bb1608932d40e65cafa87888e89c))
* use local status ID for reblog/favourite instead of URL resolution ([0763de6](https://github.com/lens0021/subee/commit/0763de69ca1500864c36cdb015e72653521268aa))


### Performance Improvements

* cache account ID lookups with 24h TTL ([f86f28f](https://github.com/lens0021/subee/commit/f86f28ff21073b483cc8353cb98133252399c81b))
* cache account statuses with 5 min TTL ([7ea1eb0](https://github.com/lens0021/subee/commit/7ea1eb03402a72755283b5bbda52132121239436))
* extend post cache TTL from 5 min to 24 hours ([04e5a56](https://github.com/lens0021/subee/commit/04e5a565af0076c40b2539ad7e5590895e220153))
* hide excluded posts with CSS instead of re-filtering array ([db7e3be](https://github.com/lens0021/subee/commit/db7e3bef989f0ab631b98fe5372b4bcf6c954442))
* parallel fetching with progressive rendering for subscribed feed ([09afe13](https://github.com/lens0021/subee/commit/09afe13e6bfbd141b82a6155d1288bf88c630ad4))
* persist API caches to localStorage and lazy-load images ([7df34da](https://github.com/lens0021/subee/commit/7df34daa595a69c91ef9af6e92380f8bda34446e))
* skip offscreen post rendering with content-visibility ([e52f1fe](https://github.com/lens0021/subee/commit/e52f1fe2aae23a367a8bca1b3171c05d6c7f5cec))
