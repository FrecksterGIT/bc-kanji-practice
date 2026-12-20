## [3.0.10](https://github.com/FrecksterGIT/bc-kanji-practice/compare/v3.0.9...v3.0.10) (2026-12-20)

### Bug Fixes

- apply limitToLearned to the max level cap ([1ea3952](https://github.com/FrecksterGIT/bc-kanji-practice/commit/1ea3952a18ba1ee856388ecdbbe9eeb1bc5254a3))

## [3.0.9](https://github.com/FrecksterGIT/bc-kanji-practice/compare/v3.0.8...v3.0.9) (2026-12-16)

### Bug Fixes

- **deps-dev:** bump semantic-release from 26.0.1 to 26.0.2 ([#269](https://github.com/FrecksterGIT/bc-kanji-practice/issues/269)) ([fcda2c8](https://github.com/FrecksterGIT/bc-kanji-practice/commit/fcda2c880d3890c7575c65396c0d9607c8254855))

## [3.0.8](https://github.com/FrecksterGIT/bc-kanji-practice/compare/v3.0.7...v3.0.8) (2026-12-06)

## [3.0.7](https://github.com/FrecksterGIT/bc-kanji-practice/compare/v3.0.6...v3.0.7) (2026-12-03)

### Bug Fixes

- **deps:** maintenance updates ([#268](https://github.com/FrecksterGIT/bc-kanji-practice/issues/268)) ([3730c29](https://github.com/FrecksterGIT/bc-kanji-practice/commit/3730c2997c9147f8b7b0faaeb1f030b82488ddf5))

## [3.0.6](https://github.com/FrecksterGIT/bc-kanji-practice/compare/v3.0.5...v3.0.6) (2026-12-02)

### Bug Fixes

- update dependencies and pnpm tooling ([#267](https://github.com/FrecksterGIT/bc-kanji-practice/issues/267)) ([b642dd7](https://github.com/FrecksterGIT/bc-kanji-practice/commit/b642dd7cc211b8bc805dce2f361d386dddf50ac6))

## [3.0.5](https://github.com/FrecksterGIT/bc-kanji-practice/compare/v3.0.4...v3.0.5) (2026-11-29)

### Bug Fixes

- update dependencies and pnpm tooling ([#266](https://github.com/FrecksterGIT/bc-kanji-practice/issues/266)) ([07d8e7f](https://github.com/FrecksterGIT/bc-kanji-practice/commit/07d8e7f1184619960e8e79ba783fdfdcfe7b28c7))

## [3.0.4](https://github.com/FrecksterGIT/bc-kanji-practice/compare/v3.0.3...v3.0.4) (2026-11-22)

### Bug Fixes

- keep marked view progress when unmarking items ([#261](https://github.com/FrecksterGIT/bc-kanji-practice/issues/261)) ([64cdb08](https://github.com/FrecksterGIT/bc-kanji-practice/commit/64cdb08913f62e80c5e6d747380eca44aec52d62))

## [3.0.3](https://github.com/FrecksterGIT/bc-kanji-practice/compare/v3.0.2...v3.0.3) (2026-11-22)

### Bug Fixes

- update frontend tooling dependencies- [#260](https://github.com/FrecksterGIT/bc-kanji-practice/issues/260)⁠ ([3c9a3b0](https://github.com/FrecksterGIT/bc-kanji-practice/commit/3c9a3b099c7fb2e020738fc39f39e7b3443efb25))

## [3.0.2](https://github.com/FrecksterGIT/bc-kanji-practice/compare/v3.0.1...v3.0.2) (2026-11-07)

### Bug Fixes

- make WaniKani sync resumable and retryable ([9e6e7f3](https://github.com/FrecksterGIT/bc-kanji-practice/commit/9e6e7f3352006c7a9e3de8173ecf2ab7ce06a51e))

## [3.0.1](https://github.com/FrecksterGIT/bc-kanji-practice/compare/v3.0.0...v3.0.1) (2026-11-07)

### Bug Fixes

- convert trailing n on submit and play audio for kana vocabulary ([6aaf766](https://github.com/FrecksterGIT/bc-kanji-practice/commit/6aaf766eeea47a95a66b1468362f56ffd5cbfb32))
- incremental sync follows next_url past the first page ([29a358e](https://github.com/FrecksterGIT/bc-kanji-practice/commit/29a358e8c949b092e24e1957d1e93ba7ed1fdfe1))
- keep saved settings on IndexedDB upgrade and merge defaults ([3a013f1](https://github.com/FrecksterGIT/bc-kanji-practice/commit/3a013f172ae0aebe7a2e9321056bcdeaa78a9fcb))
- render mnemonic markup as React nodes instead of innerHTML ([d6093b0](https://github.com/FrecksterGIT/bc-kanji-practice/commit/d6093b0bcbb7b5dfe88b56726ea22ed9f191fb72))
- settings page handles invalid keys, retries and destructive actions ([d4eaeb8](https://github.com/FrecksterGIT/bc-kanji-practice/commit/d4eaeb8e9a9c66c37c8f2f52bfe08523e2fd75b9))
- tell an invalid API key apart from a failed WaniKani request ([34276ef](https://github.com/FrecksterGIT/bc-kanji-practice/commit/34276ef0295e269bab39615353c6b445d74b8272))

### Performance Improvements

- self-host Noto Sans JP instead of loading it from Google Fonts ([69af7b8](https://github.com/FrecksterGIT/bc-kanji-practice/commit/69af7b872fdc2f104f7386b088cfc478c7a76c7c))

# [3.0.0](https://github.com/FrecksterGIT/bc-kanji-practice/compare/v2.14.0...v3.0.0) (2026-11-04)

### Features

- replace loading state with Suspense and cached sync promises ([#248](https://github.com/FrecksterGIT/bc-kanji-practice/issues/248)) ([8d40f2e](https://github.com/FrecksterGIT/bc-kanji-practice/commit/8d40f2e0558c044ed7bbb618d975cb1bf2768018))

### BREAKING CHANGES

- The previous loading-state behavior has been removed in favor of Suspense.

# [2.14.0](https://github.com/FrecksterGIT/bc-kanji-practice/compare/v2.13.3...v2.14.0) (2026-11-02)

### Features

- add Playwright e2e tests with WaniKani HAR fixtures ([5e76ee9](https://github.com/FrecksterGIT/bc-kanji-practice/commit/5e76ee9269511330386626d15069bc904c302451))

## [2.13.3](https://github.com/FrecksterGIT/bc-kanji-practice/compare/v2.13.2...v2.13.3) (2026-10-31)

### Bug Fixes

- version rendering ([5c96442](https://github.com/FrecksterGIT/bc-kanji-practice/commit/5c964420ca39064fd4e1d21099401a3ddb1caa24))

## [2.13.2](https://github.com/FrecksterGIT/bc-kanji-practice/compare/v2.13.1...v2.13.2) (2026-10-31)

### Bug Fixes

- **deps:** update semantic-release plugins and reorganize `tailwindcss` ([85a87bf](https://github.com/FrecksterGIT/bc-kanji-practice/commit/85a87bf9490a64d40bac726ec21d257ed7b54c03))

## [2.13.1](https://github.com/FrecksterGIT/bc-kanji-practice/compare/v2.13.0...v2.13.1) (2026-10-31)

### Bug Fixes

- **deps:** update TypeScript to v7.0.2 ([a920159](https://github.com/FrecksterGIT/bc-kanji-practice/commit/a9201599661df19875adedd53f30b2cb985701c4))

# [2.13.0](https://github.com/FrecksterGIT/bc-kanji-practice/compare/v2.12.2...v2.13.0) (2026-10-31)

### Features

- **tooling:** replace prettier and eslint with ox tools ([#246](https://github.com/FrecksterGIT/bc-kanji-practice/issues/246)) ([9fc8c78](https://github.com/FrecksterGIT/bc-kanji-practice/commit/9fc8c7878dc426a2668662a86182e29ad63c9b86))

## [2.12.2](https://github.com/FrecksterGIT/bc-kanji-practice/compare/v2.12.1...v2.12.2) (2026-10-31)

### Bug Fixes

- **deps:** update eslint to v10.14.0 across dependencies ([edbfa06](https://github.com/FrecksterGIT/bc-kanji-practice/commit/edbfa067dc937b0eff92b726d0195b03b16aa384))

## [2.12.1](https://github.com/FrecksterGIT/bc-kanji-practice/compare/v2.12.0...v2.12.1) (2026-10-31)

### Bug Fixes

- **deps:** update multiple dependencies to latest patch versions ([41e4267](https://github.com/FrecksterGIT/bc-kanji-practice/commit/41e426775925350895e4846c906fbb80ddb55d00))

# [2.12.0](https://github.com/FrecksterGIT/bc-kanji-practice/compare/v2.11.69...v2.12.0) (2026-10-31)

### Features

- switch to pnpm ([#245](https://github.com/FrecksterGIT/bc-kanji-practice/issues/245)) ([fa59519](https://github.com/FrecksterGIT/bc-kanji-practice/commit/fa59519cc9c264f25f5c5056e27cac31307dc5ac))

## [2.11.69](https://github.com/FrecksterGIT/bc-kanji-practice/compare/v2.11.68...v2.11.69) (2026-10-26)

### Bug Fixes

- **deps:** update dependencies to latest versions ([1d8cd9a](https://github.com/FrecksterGIT/bc-kanji-practice/commit/1d8cd9a82a8746779689f4f13a41cc318c21dddc))

## [2.11.68](https://github.com/FrecksterGIT/bc-kanji-practice/compare/v2.11.67...v2.11.68) (2026-09-19)

### Bug Fixes

- **deps:** update dependencies to latest versions ([b72bddc](https://github.com/FrecksterGIT/bc-kanji-practice/commit/b72bddc0fb35304e3a91bacff17d65bbe85348c0))

## [2.11.67](https://github.com/FrecksterGIT/bc-kanji-practice/compare/v2.11.66...v2.11.67) (2026-09-17)

### Bug Fixes

- **deps:** update dependencies to latest versions ([52369d3](https://github.com/FrecksterGIT/bc-kanji-practice/commit/52369d38a206afe4b2f1c13da756b53b6b5b53da))

## [2.11.66](https://github.com/FrecksterGIT/bc-kanji-practice/compare/v2.11.65...v2.11.66) (2026-09-13)

### Bug Fixes

- **deps:** update dependencies to latest versions ([c0a200e](https://github.com/FrecksterGIT/bc-kanji-practice/commit/c0a200ea753b80eb5200338eaebdcec1118ade41))

## [2.11.65](https://github.com/FrecksterGIT/bc-kanji-practice/compare/v2.11.64...v2.11.65) (2026-09-11)

### Bug Fixes

- **deps:** update dependencies to latest versions ([64ec762](https://github.com/FrecksterGIT/bc-kanji-practice/commit/64ec762c4c5697a12276741f40a851007045bed3))

## [2.11.64](https://github.com/FrecksterGIT/bc-kanji-practice/compare/v2.11.63...v2.11.64) (2026-09-06)

### Bug Fixes

- **deps:** update dependencies to latest versions ([2877c0b](https://github.com/FrecksterGIT/bc-kanji-practice/commit/2877c0b4a33799e89d6dc744c80e367bdfe9e5a5))

## [2.11.63](https://github.com/FrecksterGIT/bc-kanji-practice/compare/v2.11.62...v2.11.63) (2026-09-05)

### Bug Fixes

- **deps:** update dependencies to latest versions ([844d48d](https://github.com/FrecksterGIT/bc-kanji-practice/commit/844d48dbf77e41aca270b7f2e2c60b7e98af3e8a))

## [2.11.62](https://github.com/FrecksterGIT/bc-kanji-practice/compare/v2.11.61...v2.11.62) (2026-08-29)

### Bug Fixes

- **deps:** update dependencies to latest versions ([8c12762](https://github.com/FrecksterGIT/bc-kanji-practice/commit/8c12762ec0af252af260e3b280e0061e2c0eefa3))

## [2.11.61](https://github.com/FrecksterGIT/bc-kanji-practice/compare/v2.11.60...v2.11.61) (2026-08-20)

### Bug Fixes

- **deps:** update dependencies to latest versions ([4cb49ac](https://github.com/FrecksterGIT/bc-kanji-practice/commit/4cb49acf6e987eef858a7b6a15065ff907159cc8))

## [2.11.60](https://github.com/FrecksterGIT/bc-kanji-practice/compare/v2.11.59...v2.11.60) (2026-08-18)

### Bug Fixes

- **deps:** update dependencies to latest versions ([37a9f7d](https://github.com/FrecksterGIT/bc-kanji-practice/commit/37a9f7db748ec6c291a21a9caf9e4149a69f9c24))

## [2.11.59](https://github.com/FrecksterGIT/bc-kanji-practice/compare/v2.11.58...v2.11.59) (2026-08-14)

### Bug Fixes

- **deps:** update dependencies to latest versions ([78e7686](https://github.com/FrecksterGIT/bc-kanji-practice/commit/78e76865029dc10e9800c3bb99d419ae1809a670))

## [2.11.58](https://github.com/FrecksterGIT/bc-kanji-practice/compare/v2.11.57...v2.11.58) (2026-08-09)

### Bug Fixes

- **deps:** update dependencies to latest versions ([31722c8](https://github.com/FrecksterGIT/bc-kanji-practice/commit/31722c85605e91533c73ceaf569e73a035342116))

## [2.11.57](https://github.com/FrecksterGIT/bc-kanji-practice/compare/v2.11.56...v2.11.57) (2026-07-23)

### Bug Fixes

- **deps:** update to latest versions ([0e79f41](https://github.com/FrecksterGIT/bc-kanji-practice/commit/0e79f41f1501639d49e100a0bf2cf3dcf26d5bba))

## [2.11.56](https://github.com/FrecksterGIT/bc-kanji-practice/compare/v2.11.55...v2.11.56) (2026-07-17)

### Bug Fixes

- **deps:** update to latest versions ([99079b6](https://github.com/FrecksterGIT/bc-kanji-practice/commit/99079b625af0c818771facce79e4e4e1b188d7e8))

## [2.11.55](https://github.com/FrecksterGIT/bc-kanji-practice/compare/v2.11.54...v2.11.55) (2026-07-14)

### Bug Fixes

- **deps:** update to latest versions ([96bbd1f](https://github.com/FrecksterGIT/bc-kanji-practice/commit/96bbd1f94481747bd3c597ae4cbb76094cd05be1))

## [2.11.54](https://github.com/FrecksterGIT/bc-kanji-practice/compare/v2.11.53...v2.11.54) (2026-07-13)

### Bug Fixes

- **deps:** update to latest versions ([c8cfa56](https://github.com/FrecksterGIT/bc-kanji-practice/commit/c8cfa56f564407037f3d60996d6814708b7bc795))

## [2.11.53](https://github.com/FrecksterGIT/bc-kanji-practice/compare/v2.11.52...v2.11.53) (2026-07-13)

### Bug Fixes

- **deps:** update to latest versions ([0630533](https://github.com/FrecksterGIT/bc-kanji-practice/commit/063053363e5dd21a67b21d1fe7d82179f93f39f7))

## [2.11.52](https://github.com/FrecksterGIT/bc-kanji-practice/compare/v2.11.51...v2.11.52) (2026-07-08)

### Bug Fixes

- **deps:** update to latest versions ([4bc7da6](https://github.com/FrecksterGIT/bc-kanji-practice/commit/4bc7da64e18950c2b7e802fcc9b60a70d5d304e8))

## [2.11.51](https://github.com/FrecksterGIT/bc-kanji-practice/compare/v2.11.50...v2.11.51) (2026-07-03)

### Bug Fixes

- **deps:** update to latest versions ([edb7447](https://github.com/FrecksterGIT/bc-kanji-practice/commit/edb7447d5abe5243ca0b9b5c5e01a44cded490aa))

## [2.11.50](https://github.com/FrecksterGIT/bc-kanji-practice/compare/v2.11.49...v2.11.50) (2026-07-01)

### Bug Fixes

- **deps:** update to latest versions ([50a0558](https://github.com/FrecksterGIT/bc-kanji-practice/commit/50a055855b50ca9c2c70c0d07bfa409703c959e3))

## [2.11.49](https://github.com/FrecksterGIT/bc-kanji-practice/compare/v2.11.48...v2.11.49) (2026-06-28)

### Bug Fixes

- **deps:** update to latest versions ([39436a8](https://github.com/FrecksterGIT/bc-kanji-practice/commit/39436a8cbfbb2036965fa322356d1e091bd6d99c))

## [2.11.48](https://github.com/FrecksterGIT/bc-kanji-practice/compare/v2.11.47...v2.11.48) (2026-06-16)

### Bug Fixes

- **deps:** update to latest versions ([6ef5f5a](https://github.com/FrecksterGIT/bc-kanji-practice/commit/6ef5f5a28728e48e689b24d443aafc09ceeecadb))

## [2.11.47](https://github.com/FrecksterGIT/bc-kanji-practice/compare/v2.11.46...v2.11.47) (2026-06-09)

### Bug Fixes

- **deps:** update to latest versions ([a0f5e6d](https://github.com/FrecksterGIT/bc-kanji-practice/commit/a0f5e6dd9c657d187a48cf659a92d8a1e64f40c2))

## [2.11.46](https://github.com/FrecksterGIT/bc-kanji-practice/compare/v2.11.45...v2.11.46) (2026-06-06)

### Bug Fixes

- **deps:** update to latest versions ([e9a30cd](https://github.com/FrecksterGIT/bc-kanji-practice/commit/e9a30cd31ba2bfb34cca4726a6547ec9e04c9aa8))

## [2.11.45](https://github.com/FrecksterGIT/bc-kanji-practice/compare/v2.11.44...v2.11.45) (2026-06-04)

### Bug Fixes

- **deps:** update to latest versions ([28b2bcd](https://github.com/FrecksterGIT/bc-kanji-practice/commit/28b2bcde3689d30b51ae02f36e2e9b27e523383f))

## [2.11.44](https://github.com/FrecksterGIT/bc-kanji-practice/compare/v2.11.43...v2.11.44) (2026-06-03)

### Bug Fixes

- **deps:** update to latest versions ([8185aa5](https://github.com/FrecksterGIT/bc-kanji-practice/commit/8185aa57d1f728bd899aa271a66474faa0c3e988))

## [2.11.43](https://github.com/FrecksterGIT/bc-kanji-practice/compare/v2.11.42...v2.11.43) (2026-05-26)

### Bug Fixes

- **deps:** update to latest versions ([6a5b22f](https://github.com/FrecksterGIT/bc-kanji-practice/commit/6a5b22f8f856c4a60f61fe8e62c2408558d0c130))

## [2.11.42](https://github.com/FrecksterGIT/bc-kanji-practice/compare/v2.11.41...v2.11.42) (2026-05-18)

### Bug Fixes

- **deps:** update to latest versions ([ac8bf9d](https://github.com/FrecksterGIT/bc-kanji-practice/commit/ac8bf9d5e4722ab7f642331fdb84fdc7c478c47f))

## [2.11.41](https://github.com/FrecksterGIT/bc-kanji-practice/compare/v2.11.40...v2.11.41) (2026-05-15)

### Bug Fixes

- **deps:** update to latest versions ([f8a9488](https://github.com/FrecksterGIT/bc-kanji-practice/commit/f8a94888b19ade744c8d66abb569f6d013419901))

## [2.11.40](https://github.com/FrecksterGIT/bc-kanji-practice/compare/v2.11.39...v2.11.40) (2026-05-12)

### Bug Fixes

- **deps:** update to latest versions ([6e692d8](https://github.com/FrecksterGIT/bc-kanji-practice/commit/6e692d83cfa65c315b79cea338cb883d44ff944b))

## [2.11.39](https://github.com/FrecksterGIT/bc-kanji-practice/compare/v2.11.38...v2.11.39) (2026-05-09)

### Bug Fixes

- **deps:** update to latest versions ([010bc7b](https://github.com/FrecksterGIT/bc-kanji-practice/commit/010bc7bd41bc977ac7237ac5da7a1f250a2f69c0))

## [2.11.38](https://github.com/FrecksterGIT/bc-kanji-practice/compare/v2.11.37...v2.11.38) (2026-05-08)

### Bug Fixes

- **deps:** update to latest versions ([3b153ce](https://github.com/FrecksterGIT/bc-kanji-practice/commit/3b153ce1858d9f5eba5f54c466974b7d826eb128))
- **deps:** update to latest versions ([fcc0721](https://github.com/FrecksterGIT/bc-kanji-practice/commit/fcc07210df4a48f4b8e86f8ca68b6d4275cf8d9e))

## [2.11.38](https://github.com/FrecksterGIT/bc-kanji-practice/compare/v2.11.37...v2.11.38) (2026-05-04)

### Bug Fixes

- **deps:** update to latest versions ([fcc0721](https://github.com/FrecksterGIT/bc-kanji-practice/commit/fcc07210df4a48f4b8e86f8ca68b6d4275cf8d9e))

## [2.11.37](https://github.com/FrecksterGIT/bc-kanji-practice/compare/v2.11.36...v2.11.37) (2026-05-01)

### Bug Fixes

- **deps:** update to latest versions ([5492060](https://github.com/FrecksterGIT/bc-kanji-practice/commit/54920602453f2986b1a91514e3d4c5969fd4e258))

## [2.11.36](https://github.com/FrecksterGIT/bc-kanji-practice/compare/v2.11.35...v2.11.36) (2026-04-30)

### Bug Fixes

- **deps:** update to latest versions ([571f2da](https://github.com/FrecksterGIT/bc-kanji-practice/commit/571f2dace2a5981fea0582ff325da222a28fc5d0))

## [2.11.35](https://github.com/FrecksterGIT/bc-kanji-practice/compare/v2.11.34...v2.11.35) (2026-04-23)

### Bug Fixes

- **deps:** update to latest versions ([8618469](https://github.com/FrecksterGIT/bc-kanji-practice/commit/86184696398a7b1a55eca983ec48d95d19f6d388))

## [2.11.34](https://github.com/FrecksterGIT/bc-kanji-practice/compare/v2.11.33...v2.11.34) (2026-04-22)

### Bug Fixes

- **deps:** update to latest versions ([af84d4e](https://github.com/FrecksterGIT/bc-kanji-practice/commit/af84d4e84f3448a0578477f87cdbc9308adcfd0c))

## [2.11.33](https://github.com/FrecksterGIT/bc-kanji-practice/compare/v2.11.32...v2.11.33) (2026-04-20)

### Bug Fixes

- **deps:** update to latest versions ([ddec497](https://github.com/FrecksterGIT/bc-kanji-practice/commit/ddec49781266c7c8a54c3859d696bd8f7d938f8a))

## [2.11.32](https://github.com/FrecksterGIT/bc-kanji-practice/compare/v2.11.31...v2.11.32) (2026-04-18)

### Bug Fixes

- **deps:** update to latest versions ([007fdd1](https://github.com/FrecksterGIT/bc-kanji-practice/commit/007fdd1beb56c831629e22b434b9b2d069bf7658))

## [2.11.31](https://github.com/FrecksterGIT/bc-kanji-practice/compare/v2.11.30...v2.11.31) (2026-04-14)

### Bug Fixes

- **deps:** update to latest versions ([3da3747](https://github.com/FrecksterGIT/bc-kanji-practice/commit/3da37478d814fa91ef21476e747976e5ae02a998))

## [2.11.30](https://github.com/FrecksterGIT/bc-kanji-practice/compare/v2.11.29...v2.11.30) (2026-04-10)

### Bug Fixes

- **deps:** update to latest versions ([e54981d](https://github.com/FrecksterGIT/bc-kanji-practice/commit/e54981dc1a16027252fd81b5d3efd3c198f4a441))

## [2.11.29](https://github.com/FrecksterGIT/bc-kanji-practice/compare/v2.11.28...v2.11.29) (2026-04-07)

### Bug Fixes

- **deps:** update to latest versions ([0dcb9b9](https://github.com/FrecksterGIT/bc-kanji-practice/commit/0dcb9b927b8967d253c5d781142d782d813dd0d1))

## [2.11.28](https://github.com/FrecksterGIT/bc-kanji-practice/compare/v2.11.27...v2.11.28) (2026-04-03)

### Bug Fixes

- **deps:** update to latest versions ([78bff0e](https://github.com/FrecksterGIT/bc-kanji-practice/commit/78bff0ed53fbbcc5d2f84b6cadd8c651ea9ed17f))

## [2.11.27](https://github.com/FrecksterGIT/bc-kanji-practice/compare/v2.11.26...v2.11.27) (2026-04-01)

### Bug Fixes

- **deps:** update to latest versions ([f4de8df](https://github.com/FrecksterGIT/bc-kanji-practice/commit/f4de8df58ec001027f2f3424ea3eb6da5f6d9685))

## [2.11.26](https://github.com/FrecksterGIT/bc-kanji-practice/compare/v2.11.25...v2.11.26) (2026-03-28)

### Bug Fixes

- **deps:** update to latest versions ([5729dee](https://github.com/FrecksterGIT/bc-kanji-practice/commit/5729deed9e6bdfc6fabb0228067d1ca4b3744505))

## [2.11.25](https://github.com/FrecksterGIT/bc-kanji-practice/compare/v2.11.24...v2.11.25) (2026-03-21)

### Bug Fixes

- **deps:** update to latest versions ([70eb653](https://github.com/FrecksterGIT/bc-kanji-practice/commit/70eb653526d647d4b0fbadc7bcdf5817a5c286ba))

## [2.11.24](https://github.com/FrecksterGIT/bc-kanji-practice/compare/v2.11.23...v2.11.24) (2026-03-20)

### Bug Fixes

- **deps:** update to latest versions ([b50717a](https://github.com/FrecksterGIT/bc-kanji-practice/commit/b50717aad17c1358c4eeb4b64e5f5f1987e6ce50))

## [2.11.23](https://github.com/FrecksterGIT/bc-kanji-practice/compare/v2.11.22...v2.11.23) (2025-11-14)

### Bug Fixes

- **deps:** update to latest versions ([bef6304](https://github.com/FrecksterGIT/bc-kanji-practice/commit/bef6304c9b739349ff5f557224ea2f0378255a74))

## [2.11.22](https://github.com/FrecksterGIT/bc-kanji-practice/compare/v2.11.21...v2.11.22) (2025-11-11)

### Bug Fixes

- **deps:** update to latest versions ([ffd75bc](https://github.com/FrecksterGIT/bc-kanji-practice/commit/ffd75bc007b8021e7b2b73f0305061fb24d8a96f))

## [2.11.21](https://github.com/FrecksterGIT/bc-kanji-practice/compare/v2.11.20...v2.11.21) (2025-11-02)

### Bug Fixes

- **deps:** update to latest versions ([36d2091](https://github.com/FrecksterGIT/bc-kanji-practice/commit/36d2091a2e061b40409553f8ca138a4160cd32c6))

## [2.11.20](https://github.com/FrecksterGIT/bc-kanji-practice/compare/v2.11.19...v2.11.20) (2025-10-24)

### Bug Fixes

- **deps:** update to latest versions ([7f708e7](https://github.com/FrecksterGIT/bc-kanji-practice/commit/7f708e790d88b0815a0c37d5e7f0bd8185670109))

## [2.11.19](https://github.com/FrecksterGIT/bc-kanji-practice/compare/v2.11.18...v2.11.19) (2025-10-22)

### Bug Fixes

- **deps:** update to latest versions ([fd8e305](https://github.com/FrecksterGIT/bc-kanji-practice/commit/fd8e3055822b7a74201eaac39622e63e19db3b6e))

## [2.11.18](https://github.com/FrecksterGIT/bc-kanji-practice/compare/v2.11.17...v2.11.18) (2025-09-29)

### Bug Fixes

- **deps:** update to latest versions ([7ec4ccd](https://github.com/FrecksterGIT/bc-kanji-practice/commit/7ec4ccdb46628e4d7583ace5c7901c0c35a9e2e8))

## [2.11.17](https://github.com/FrecksterGIT/bc-kanji-practice/compare/v2.11.16...v2.11.17) (2025-09-28)

### Bug Fixes

- **deps:** update dependencies to latest versions ([64efbc9](https://github.com/FrecksterGIT/bc-kanji-practice/commit/64efbc93d12c4e89398f9fb033cfc6584a21d16e))

## [2.11.16](https://github.com/FrecksterGIT/bc-kanji-practice/compare/v2.11.15...v2.11.16) (2025-09-27)

### Bug Fixes

- **deps:** update dependencies to latest versions ([89e4e47](https://github.com/FrecksterGIT/bc-kanji-practice/commit/89e4e471fd5186742686d673bb12de688fbcc588))

## [2.11.15](https://github.com/FrecksterGIT/bc-kanji-practice/compare/v2.11.14...v2.11.15) (2025-09-18)

### Bug Fixes

- **deps:** update dependencies to latest versions ([bd3c376](https://github.com/FrecksterGIT/bc-kanji-practice/commit/bd3c376e347caddec37fcb3629389fc98692ee7b))

## [2.11.14](https://github.com/FrecksterGIT/bc-kanji-practice/compare/v2.11.13...v2.11.14) (2025-09-12)

### Bug Fixes

- **deps:** update dependencies to latest versions ([8a3a0a5](https://github.com/FrecksterGIT/bc-kanji-practice/commit/8a3a0a5f18272711d4c74e28d420843262bf5a96))

## [2.11.13](https://github.com/FrecksterGIT/bc-kanji-practice/compare/v2.11.12...v2.11.13) (2025-09-05)

### Bug Fixes

- **deps:** update dependencies to latest versions ([29f670e](https://github.com/FrecksterGIT/bc-kanji-practice/commit/29f670ebd72f0b0f9fb3e1bbee3d9fb378017220))

## [2.11.12](https://github.com/FrecksterGIT/bc-kanji-practice/compare/v2.11.11...v2.11.12) (2025-08-29)

### Bug Fixes

- **deps:** update dependencies to latest versions ([b7ed4d4](https://github.com/FrecksterGIT/bc-kanji-practice/commit/b7ed4d4a5fb039d6147ee0e660960d70f9ac688e))

## [2.11.11](https://github.com/FrecksterGIT/bc-kanji-practice/compare/v2.11.10...v2.11.11) (2025-08-19)

### Bug Fixes

- **deps:** update dependencies to latest versions ([84604e9](https://github.com/FrecksterGIT/bc-kanji-practice/commit/84604e9a107c20df5777307c174b9f3b79b51b85))

## [2.11.10](https://github.com/FrecksterGIT/bc-kanji-practice/compare/v2.11.9...v2.11.10) (2025-08-15)

### Bug Fixes

- **deps:** update dependencies to latest versions ([a10b85c](https://github.com/FrecksterGIT/bc-kanji-practice/commit/a10b85c309eb4ef8b7908d2adc81b4ef3e2e2133))

## [2.11.9](https://github.com/FrecksterGIT/bc-kanji-practice/compare/v2.11.8...v2.11.9) (2025-08-08)

### Bug Fixes

- maintenance ([2c1955c](https://github.com/FrecksterGIT/bc-kanji-practice/commit/2c1955c9d2a17e15f3faa35614477e62e8dc313e))

## [2.11.8](https://github.com/FrecksterGIT/bc-kanji-practice/compare/v2.11.7...v2.11.8) (2025-08-05)

### Bug Fixes

- **deps:** update dependencies to latest versions ([cb45eb2](https://github.com/FrecksterGIT/bc-kanji-practice/commit/cb45eb27fcff0dd8992caa8d1c401698f7ab7602))

## [2.11.7](https://github.com/FrecksterGIT/bc-kanji-practice/compare/v2.11.6...v2.11.7) (2025-08-02)

### Bug Fixes

- **deps:** update dependencies to latest versions ([beb20fc](https://github.com/FrecksterGIT/bc-kanji-practice/commit/beb20fcb0fb013290b7f8c3e8c981407f2e24922))

## [2.11.6](https://github.com/FrecksterGIT/bc-kanji-practice/compare/v2.11.5...v2.11.6) (2025-07-26)

### Bug Fixes

- **deps:** update dependencies to latest versions ([ecc3934](https://github.com/FrecksterGIT/bc-kanji-practice/commit/ecc3934d3025430afaaafdacde3f5083340b722d))

## [2.11.5](https://github.com/FrecksterGIT/bc-kanji-practice/compare/v2.11.4...v2.11.5) (2025-07-19)

### Bug Fixes

- extract term lists into a component ([18d76f3](https://github.com/FrecksterGIT/bc-kanji-practice/commit/18d76f38bf14453b0e013fcb67c6fbca3507ba17))

## [2.11.4](https://github.com/FrecksterGIT/bc-kanji-practice/compare/v2.11.3...v2.11.4) (2025-07-18)

### Bug Fixes

- **deps:** update dependencies to latest versions ([587fbe1](https://github.com/FrecksterGIT/bc-kanji-practice/commit/587fbe1398ba6bbba1908d4f1cbdf1e2a9d7cf49))

## [2.11.3](https://github.com/FrecksterGIT/bc-kanji-practice/compare/v2.11.2...v2.11.3) (2025-07-12)

### Bug Fixes

- **deps:** update dependencies to latest versions ([b572887](https://github.com/FrecksterGIT/bc-kanji-practice/commit/b5728875038546edfbc989ea87933bd5cb40f337))

## [2.11.2](https://github.com/FrecksterGIT/bc-kanji-practice/compare/v2.11.1...v2.11.2) (2025-06-13)

### Bug Fixes

- **deps:** update dependencies to latest versions ([b75d0df](https://github.com/FrecksterGIT/bc-kanji-practice/commit/b75d0df3adc6e97d6537479255b9654aca96feff))

## [2.11.1](https://github.com/FrecksterGIT/bc-kanji-practice/compare/v2.11.0...v2.11.1) (2025-06-02)

### Bug Fixes

- **deps:** replace react-router-dom with react-router ([d377e44](https://github.com/FrecksterGIT/bc-kanji-practice/commit/d377e44d6c96f2d693a156700fd95d9961f46c8c))

# [2.11.0](https://github.com/FrecksterGIT/bc-kanji-practice/compare/v2.10.5...v2.11.0) (2025-05-22)

### Features

- accessibility improvements ([f076d68](https://github.com/FrecksterGIT/bc-kanji-practice/commit/f076d68610baf68c029e6c7c3744ba6389389aa1))

## [2.10.5](https://github.com/FrecksterGIT/bc-kanji-practice/compare/v2.10.4...v2.10.5) (2025-05-18)

### Bug Fixes

- improvements for smaller viewports ([d270705](https://github.com/FrecksterGIT/bc-kanji-practice/commit/d270705591a1c78ee70b61866054538141dfe87e))

## [2.10.4](https://github.com/FrecksterGIT/bc-kanji-practice/compare/v2.10.3...v2.10.4) (2025-05-18)

### Bug Fixes

- improvements for smaller viewports ([bdef232](https://github.com/FrecksterGIT/bc-kanji-practice/commit/bdef232c8fb2e281f1c526237512e3c7fc86dc9d))

## [2.10.3](https://github.com/FrecksterGIT/bc-kanji-practice/compare/v2.10.2...v2.10.3) (2025-05-18)

### Bug Fixes

- improvements for smaller viewports ([d9cc55d](https://github.com/FrecksterGIT/bc-kanji-practice/commit/d9cc55d10b11db0d2928e9a9bb4a1cd92111fd80))

## [2.10.2](https://github.com/FrecksterGIT/bc-kanji-practice/compare/v2.10.1...v2.10.2) (2025-05-18)

### Bug Fixes

- improvements for smaller viewports ([954e183](https://github.com/FrecksterGIT/bc-kanji-practice/commit/954e183b0efdfe493abb67e00dc7f4b11af6d3fb))

## [2.10.1](https://github.com/FrecksterGIT/bc-kanji-practice/compare/v2.10.0...v2.10.1) (2025-05-18)

### Bug Fixes

- the swipe direction was not natural ([232cccf](https://github.com/FrecksterGIT/bc-kanji-practice/commit/232cccf6cbe16eeca8cfad42dbb2ab0b44f204c9))

# [2.10.0](https://github.com/FrecksterGIT/bc-kanji-practice/compare/v2.9.4...v2.10.0) (2025-05-18)

### Features

- support swiping for items ([7f738ae](https://github.com/FrecksterGIT/bc-kanji-practice/commit/7f738ae914b89e08c4d67db38314f6bf27e9aee0))

## [2.9.4](https://github.com/FrecksterGIT/bc-kanji-practice/compare/v2.9.3...v2.9.4) (2025-05-15)

### Bug Fixes

- optimize imports and streamline configuration files ([8a18a5d](https://github.com/FrecksterGIT/bc-kanji-practice/commit/8a18a5d920a73a94a1cf35e2902f73849febd0c6))

## [2.9.3](https://github.com/FrecksterGIT/bc-kanji-practice/compare/v2.9.2...v2.9.3) (2025-05-11)

### Bug Fixes

- menu click reshuffles items ([d4dd8e5](https://github.com/FrecksterGIT/bc-kanji-practice/commit/d4dd8e5380cfefa9ea95237da7a5ce7e0c83f959))

## [2.9.2](https://github.com/FrecksterGIT/bc-kanji-practice/compare/v2.9.1...v2.9.2) (2025-05-10)

### Bug Fixes

- streamline kanji composition table for vocabulary ([c0ff318](https://github.com/FrecksterGIT/bc-kanji-practice/commit/c0ff318abdaeb459c95b862c0c9c900612c90207))

## [2.9.1](https://github.com/FrecksterGIT/bc-kanji-practice/compare/v2.9.0...v2.9.1) (2025-05-03)

### Bug Fixes

- more prominent progress bar ([b3feca5](https://github.com/FrecksterGIT/bc-kanji-practice/commit/b3feca57761f039769d303083420a162b42ed1d7))

# [2.9.0](https://github.com/FrecksterGIT/bc-kanji-practice/compare/v2.8.0...v2.9.0) (2025-05-03)

### Features

- move item listings into an overlay ([7fa33a1](https://github.com/FrecksterGIT/bc-kanji-practice/commit/7fa33a1595f98e3f482a1d49499e47226ff2785b))

# [2.8.0](https://github.com/FrecksterGIT/bc-kanji-practice/compare/v2.7.0...v2.8.0) (2025-05-03)

### Features

- move the marked items list into state ([179f3cd](https://github.com/FrecksterGIT/bc-kanji-practice/commit/179f3cd539d4ea41a05bc1f8302c3cb4fb63c400))
- persist settings in the database ([bf1377e](https://github.com/FrecksterGIT/bc-kanji-practice/commit/bf1377ef1bb4be8e26e1960d30196a36cc717e31))

# [2.7.0](https://github.com/FrecksterGIT/bc-kanji-practice/compare/v2.6.2...v2.7.0) (2025-05-03)

### Features

- additional keyboard shortcut to show details ([ffeef19](https://github.com/FrecksterGIT/bc-kanji-practice/commit/ffeef19f9fda90dd2ad1b66b49e892bc761747d7))

## [2.6.2](https://github.com/FrecksterGIT/bc-kanji-practice/compare/v2.6.1...v2.6.2) (2025-05-03)

### Bug Fixes

- revert vendor bundle splitting ([717941c](https://github.com/FrecksterGIT/bc-kanji-practice/commit/717941cd8063e7708a8d0f0228c69b32544fa667))

## [2.6.1](https://github.com/FrecksterGIT/bc-kanji-practice/compare/v2.6.0...v2.6.1) (2025-05-03)

### Bug Fixes

- don't rely on location for item loading ([43a867b](https://github.com/FrecksterGIT/bc-kanji-practice/commit/43a867b6baeea7450cda47f63359746cd20a5d03))

# [2.6.0](https://github.com/FrecksterGIT/bc-kanji-practice/compare/v2.5.1...v2.6.0) (2025-05-03)

### Features

- extended sorting options ([f3b2794](https://github.com/FrecksterGIT/bc-kanji-practice/commit/f3b2794d25c786f0543a5663a81da26bc108458d))

## [2.5.1](https://github.com/FrecksterGIT/bc-kanji-practice/compare/v2.5.0...v2.5.1) (2025-05-02)

### Bug Fixes

- keep focus on the kana input field ([0146feb](https://github.com/FrecksterGIT/bc-kanji-practice/commit/0146feb50a9f7e52e580419f9a7747bc348eae28))

# [2.5.0](https://github.com/FrecksterGIT/bc-kanji-practice/compare/v2.4.0...v2.5.0) (2025-05-02)

### Features

- display context sentences for vocabulary ([eef3086](https://github.com/FrecksterGIT/bc-kanji-practice/commit/eef30867e617c8285eba2f556417edb721d88bee))

# [2.4.0](https://github.com/FrecksterGIT/bc-kanji-practice/compare/v2.3.1...v2.4.0) (2025-05-02)

### Features

- responsive menu ([67f3d89](https://github.com/FrecksterGIT/bc-kanji-practice/commit/67f3d896dbf9beeabd5156f592adcd7ecc823d00))

## [2.3.1](https://github.com/FrecksterGIT/bc-kanji-practice/compare/v2.3.0...v2.3.1) (2025-05-02)

### Bug Fixes

- show burned items ([a7b4055](https://github.com/FrecksterGIT/bc-kanji-practice/commit/a7b4055725d49a0d0c60ac903d4e3a8dd59b666c))

# [2.3.0](https://github.com/FrecksterGIT/bc-kanji-practice/compare/v2.2.0...v2.3.0) (2025-05-02)

### Features

- help dialog with some information ([d0f4676](https://github.com/FrecksterGIT/bc-kanji-practice/commit/d0f4676138e055a5adcff6e166e979ff6266fec1))
- keyboard support for navigation and marking items ([c4e4c77](https://github.com/FrecksterGIT/bc-kanji-practice/commit/c4e4c77193e74267617fde28acac91558e33f807))

# [2.2.0](https://github.com/FrecksterGIT/bc-kanji-practice/compare/v2.1.0...v2.2.0) (2025-05-01)

### Features

- **db:** merge and simplify IndexedDB logic into a unified module ([a3dd6e1](https://github.com/FrecksterGIT/bc-kanji-practice/commit/a3dd6e11d37f3692354d9c7fad6301c931e10687))
- **fetch:** dedupe api requests ([6592252](https://github.com/FrecksterGIT/bc-kanji-practice/commit/6592252d5ec9d73c55d41cb66ab08cfdcd58880f))

# [2.1.0](https://github.com/FrecksterGIT/bc-kanji-practice/compare/v2.0.0...v2.1.0) (2025-05-01)

### Features

- add keyboard navigation for levels ([32cb993](https://github.com/FrecksterGIT/bc-kanji-practice/commit/32cb9933cbebc9b72f2ecbf7ed14ac601db0d5d5))

# [2.0.0](https://github.com/FrecksterGIT/bc-kanji-practice/compare/v1.8.0...v2.0.0) (2025-05-01)

### Features

- use wanikani subject resources ([#15](https://github.com/FrecksterGIT/bc-kanji-practice/issues/15)) ([680439a](https://github.com/FrecksterGIT/bc-kanji-practice/commit/680439a710498c1c05ee198fe00eb438b50296d0))

### BREAKING CHANGES

- WaniKani-specific features and API dependencies have been removed.

- refactor: optimize imports in SessionProvider

* Group and reorder `WanikaniUserResponse` and `WanikaniUserData` imports.
* Remove redundant import statements.

- feat(Items): add fallback message for cases where no items are available

- chore(data): remove local json resource files

- chore(deps): cleanup unused dependencies

# [1.8.0](https://github.com/FrecksterGIT/bc-kanji-practice/compare/v1.7.1...v1.8.0) (2025-04-29)

### Features

- require a valid Wanikani-API key to access to application ([16b5ffc](https://github.com/FrecksterGIT/bc-kanji-practice/commit/16b5ffc572d6fe6941d425d1ebd4d4e5a6ce03e7))

## [1.7.1](https://github.com/FrecksterGIT/bc-kanji-practice/compare/v1.7.0...v1.7.1) (2025-04-27)

### Bug Fixes

- don't go to the next item after editing a correct answer ([2e3fa93](https://github.com/FrecksterGIT/bc-kanji-practice/commit/2e3fa93bb08b6de7268ae132a99de73bca173951))

# [1.7.0](https://github.com/FrecksterGIT/bc-kanji-practice/compare/v1.6.0...v1.7.0) (2025-04-27)

### Features

- validate on pressing the enter key ([90a9af1](https://github.com/FrecksterGIT/bc-kanji-practice/commit/90a9af18c6c2b89c828aed45ca5dc55e54fb5334))

# [1.6.0](https://github.com/FrecksterGIT/bc-kanji-practice/compare/v1.5.0...v1.6.0) (2025-04-27)

### Features

- validate on pressing the enter key ([534f41b](https://github.com/FrecksterGIT/bc-kanji-practice/commit/534f41b43c54e286dbc904aa6cab5e8023e1cfb6))

# [1.5.0](https://github.com/FrecksterGIT/bc-kanji-practice/compare/v1.4.7...v1.5.0) (2025-04-27)

### Features

- manage marked items in settings ([03611d8](https://github.com/FrecksterGIT/bc-kanji-practice/commit/03611d8c6322e90ca5d715969ace597691b804e8))

## [1.4.7](https://github.com/FrecksterGIT/bc-kanji-practice/compare/v1.4.6...v1.4.7) (2025-04-26)

### Bug Fixes

- cycle to next invalid on enter ([1b8230c](https://github.com/FrecksterGIT/bc-kanji-practice/commit/1b8230cce4f1ebef5072e63a6f0e9a27c25a4135))

## [1.4.6](https://github.com/FrecksterGIT/bc-kanji-practice/compare/v1.4.5...v1.4.6) (2025-04-26)

### Bug Fixes

- mark button positioning ([0d998cc](https://github.com/FrecksterGIT/bc-kanji-practice/commit/0d998cc6a31aa72d5b905a8605fc629964ce3dee))

## [1.4.5](https://github.com/FrecksterGIT/bc-kanji-practice/compare/v1.4.4...v1.4.5) (2025-04-26)

### Bug Fixes

- hint display for kanji ([c87e75b](https://github.com/FrecksterGIT/bc-kanji-practice/commit/c87e75bea1e07d732e37debe6a27034f9eec5baa))

## [1.4.4](https://github.com/FrecksterGIT/bc-kanji-practice/compare/v1.4.3...v1.4.4) (2025-04-26)

### Bug Fixes

- versioning ([2cfc19b](https://github.com/FrecksterGIT/bc-kanji-practice/commit/2cfc19b5939b6a88461993021af152bad9805c82))

## [1.4.3](https://github.com/FrecksterGIT/bc-kanji-practice/compare/v1.4.2...v1.4.3) (2025-04-26)

### Bug Fixes

- versioning ([5249cb8](https://github.com/FrecksterGIT/bc-kanji-practice/commit/5249cb85d8c56a48644a41aef1f5777f5caba27a))
