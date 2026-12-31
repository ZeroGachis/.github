# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).


## [7.11.2](https://github.com/ZeroGachis/.github/compare/v7.11.1...v7.11.2) (2026-12-31)


### Bug Fixes

* ignore the vulnerabilities of the base image used by the build ([3793b09](https://github.com/ZeroGachis/.github/commit/3793b09f4a6b6ad376f22624d0595e8cbe629860))

## [7.11.1](https://github.com/ZeroGachis/.github/compare/v7.11.0...v7.11.1) (2026-12-28)


### Bug Fixes

* keep the files to scan when fetching the trivy ignore rules ([518cdda](https://github.com/ZeroGachis/.github/commit/518cddaccab6f1954cb3a3e1c0cfa71ca6e78d71))

## [7.11.0](https://github.com/ZeroGachis/.github/compare/v7.10.3...v7.11.0) (2026-12-28)


### Features

* add an option to disable the cache of the poetry-install action ([9340d93](https://github.com/ZeroGachis/.github/commit/9340d93dc3cc6081f541d3ea2082654525b734a4))

## [7.10.3](https://github.com/ZeroGachis/.github/compare/v7.10.2...v7.10.3) (2026-12-08)


### Bug Fixes

* Fix linear team name for smart order & smart tasking ([f8d0da6](https://github.com/ZeroGachis/.github/commit/f8d0da6252c2d18f8c4d719d9deeebb2e6824915))
* run security scan workflows on Node 24 instead of Node 20 ([6ac7946](https://github.com/ZeroGachis/.github/commit/6ac79464bd8a94c7efa8c2c12410205a57c8776f))

## [7.10.2](https://github.com/ZeroGachis/.github/compare/v7.10.1...v7.10.2) (2026-11-24)


### Bug Fixes

* skip buildx cache export on tag builds ([23ebcb8](https://github.com/ZeroGachis/.github/commit/23ebcb85251fb98ab9a828c975ddbfd456fa8764))

## [7.10.1](https://github.com/ZeroGachis/.github/compare/v7.10.0...v7.10.1) (2026-11-17)


### Bug Fixes

* add fail-fast parameter for all dbt-test workflows ([30b28d6](https://github.com/ZeroGachis/.github/commit/30b28d6d394ec9100aadcb8a06a4451696e78c8b))


### Miscellaneous Chores

* rename dbt variable for clarity ([7bea092](https://github.com/ZeroGachis/.github/commit/7bea092da161460e882d0c603ed231cf203a8a31))

## [7.10.0](https://github.com/ZeroGachis/.github/compare/v7.9.0...v7.10.0) (2026-11-16)


### Features

* **gh-release-please:** forward the versioning strategy to release-please ([fbc3fc4](https://github.com/ZeroGachis/.github/commit/fbc3fc4fdc76349d7a1dd63813039c80b44acc4a))

## [7.9.0](https://github.com/ZeroGachis/.github/compare/v7.8.4...v7.9.0) (2026-11-16)


### Features

* derive dbt profile and docs path from environment_name ([#651](https://github.com/ZeroGachis/.github/issues/651)) ([ae83bc8](https://github.com/ZeroGachis/.github/commit/ae83bc8fe33416984029cfc40f10931d9314768b))

## [7.8.4](https://github.com/ZeroGachis/.github/compare/v7.8.3...v7.8.4) (2026-11-09)


### Bug Fixes

* **argocd_check_kube_enabled:** call argocd_sync at v7 ([284a984](https://github.com/ZeroGachis/.github/commit/284a984c391ee39c7b7a87940758711124699415))

## [7.8.3](https://github.com/ZeroGachis/.github/compare/v7.8.2...v7.8.3) (2026-11-09)


### Bug Fixes

* Add commiters name on release-please PR description ([d210f1e](https://github.com/ZeroGachis/.github/commit/d210f1ec332fee6630e43c593f5311a1bc74858f))


### Documentation

* Add explanation on why inputs are stored as env variables ([b7bf719](https://github.com/ZeroGachis/.github/commit/b7bf7196837f8495a0d7abf4f75173dc0af695c1))


### Code Refactoring

* make default value consistent with the others ([91bd26c](https://github.com/ZeroGachis/.github/commit/91bd26ca3a0b3b8ace01d53faed743bf08fe4686))

## [7.8.2](https://github.com/ZeroGachis/.github/compare/v7.8.1...v7.8.2) (2026-10-26)


### Bug Fixes

* **run-docker-with-db:** wait for postgres to accept TCP connections ([bbc5c15](https://github.com/ZeroGachis/.github/commit/bbc5c15b99bce3edc049405bf6663021c26124f5))

## [7.8.1](https://github.com/ZeroGachis/.github/compare/v7.8.0...v7.8.1) (2026-10-26)


### Code Refactoring

* Remove deprecated terraform step to upload terraform output to github artifact ([2d7788e](https://github.com/ZeroGachis/.github/commit/2d7788eab1d477ee6d2c2db3c2bcb77b5bdf9a94))

## [7.8.0](https://github.com/ZeroGachis/.github/compare/v7.7.1...v7.8.0) (2026-10-20)


### Features

* **release-please:** credit commit authors in generated changelogs ([07dc96b](https://github.com/ZeroGachis/.github/commit/07dc96bab20aac622e435e42401b720c7d07cf27))

## [7.7.1](https://github.com/ZeroGachis/.github/compare/v7.7.0...v7.7.1) (2026-10-14)


### Bug Fixes

* still keep warn test failure as non blocking warning message ([f0f5a59](https://github.com/ZeroGachis/.github/commit/f0f5a5966538c45a42294ebaa85e3f9760280c04))
* still keep warn test failure as non blocking warning message ([6b78eaf](https://github.com/ZeroGachis/.github/commit/6b78eaff7daf0bc8176f20cc160c907374b0ba30))

## [7.7.0](https://github.com/ZeroGachis/.github/compare/v7.6.0...v7.7.0) (2026-10-13)


### Features

* remove package tables from dbt tests ci ([b9b97fb](https://github.com/ZeroGachis/.github/commit/b9b97fbce7f4edc97228ea16a2527c24be7e82d2))

## [7.6.0](https://github.com/ZeroGachis/.github/compare/v7.5.2...v7.6.0) (2026-09-17)


### Features

* **build-image:** expose the job token for GitHub Packages registries ([615a2aa](https://github.com/ZeroGachis/.github/commit/615a2aa25d25d4826ae53be71751f2701ddfd15a))

## [7.5.2](https://github.com/ZeroGachis/.github/compare/v7.5.1...v7.5.2) (2026-09-15)


### Bug Fixes

* **argocd_sync:** point the Homebrew action at its renamed default branch ([7bdc9ce](https://github.com/ZeroGachis/.github/commit/7bdc9cef89f235e206d24578ee7884be063182e6))

## [7.5.1](https://github.com/ZeroGachis/.github/compare/v7.5.0...v7.5.1) (2026-09-09)


### Miscellaneous Chores

* Bump googleapis/release-please-action from v4 to v5 to use node 24 instead of the deprecated node 20 ([a33ec84](https://github.com/ZeroGachis/.github/commit/a33ec848b640d4d90d3b2511f7999624b1ef6df8))

## [7.5.0](https://github.com/ZeroGachis/.github/compare/v7.4.12...v7.5.0) (2026-09-09)


### Features

* Add a poetry-auth composite action ([d886fd2](https://github.com/ZeroGachis/.github/commit/d886fd2d42cb6d7955aa15ddbfd7b29d6ae20f1b))

## [7.4.12](https://github.com/ZeroGachis/.github/compare/v7.4.11...v7.4.12) (2026-07-08)


### Miscellaneous Chores

* bump min espresso version for emulator ([5c3893c](https://github.com/ZeroGachis/.github/commit/5c3893c49d1bcc810bfc14dfaa9defdd388406da))

## [7.4.11](https://github.com/ZeroGachis/.github/compare/v7.4.10...v7.4.11) (2026-07-01)


### Code Refactoring

* Map Devx Github team to the DevX linear team ([2f326d1](https://github.com/ZeroGachis/.github/commit/2f326d19139068f102822a77a23616bfec5c7220))

## [7.4.10](https://github.com/ZeroGachis/.github/compare/v7.4.9...v7.4.10) (2026-06-12)


### Bug Fixes

* Missing shell attribute ([adfdfe1](https://github.com/ZeroGachis/.github/commit/adfdfe130a04917be0f916b417e8be3722fb1024))

## [7.4.9](https://github.com/ZeroGachis/.github/compare/v7.4.8...v7.4.9) (2026-06-12)


### Bug Fixes

* Re-install python dependencies when the python installed version changed ([e0793dc](https://github.com/ZeroGachis/.github/commit/e0793dcee95380e77002af9967a8ff49c0d21c0c))

## [7.4.8](https://github.com/ZeroGachis/.github/compare/v7.4.7...v7.4.8) (2026-06-02)


### Bug Fixes

* add conventionnal commit ([3882a06](https://github.com/ZeroGachis/.github/commit/3882a0604e5c7fc4bf7bb1fe3dc6c1f3282b59ae))

## [7.4.7](https://github.com/ZeroGachis/.github/compare/v7.4.6...v7.4.7) (2026-06-02)


### Miscellaneous Chores

* **dbt:** Add run_specific_dbt_tests condition ([#589](https://github.com/ZeroGachis/.github/issues/589)) ([8814bee](https://github.com/ZeroGachis/.github/commit/8814bee78bd8e4babdecbfbad3d6fc5533dd6b08))

## [7.4.6](https://github.com/ZeroGachis/.github/compare/v7.4.5...v7.4.6) (2026-05-20)


### Miscellaneous Chores

* rename transformer envvar applying convention ([0d68f6c](https://github.com/ZeroGachis/.github/commit/0d68f6c949005b43c6b9962d6180a10d0262d45c))

## [7.4.5](https://github.com/ZeroGachis/.github/compare/v7.4.4...v7.4.5) (2026-05-05)


### Miscellaneous Chores

* add runner type input for build image ([faeb1e6](https://github.com/ZeroGachis/.github/commit/faeb1e689ec569e934fe28aa9ce3187e98297db4))

## [7.4.4](https://github.com/ZeroGachis/.github/compare/v7.4.3...v7.4.4) (2026-04-30)


### Bug Fixes

* fix terraform_k8s version to follow latest SW workflow ([96f33b5](https://github.com/ZeroGachis/.github/commit/96f33b516a5f9f1bdeb4fe5fb3f4c180778a39fa))

## [7.4.3](https://github.com/ZeroGachis/.github/compare/v7.4.2...v7.4.3) (2026-04-30)


### Bug Fixes

* fix terraform_k8s version to follow latest SW workflow ([664ad26](https://github.com/ZeroGachis/.github/commit/664ad26ff2a45e1c8a393acd31eacc5bf6836432))

## [7.4.2](https://github.com/ZeroGachis/.github/compare/v7.4.1...v7.4.2) (2026-04-29)


### Bug Fixes

* fix terraform version to previous major ([95e55bc](https://github.com/ZeroGachis/.github/commit/95e55bcdb98d47db53def91e57cde8042ba7913d))

## [7.4.1](https://github.com/ZeroGachis/.github/compare/v7.4.0...v7.4.1) (2026-04-29)


### Bug Fixes

* Login to both &lt;env&gt; ECR to fetch the image and Tools' ECR to fetch the base image ([0c13c5c](https://github.com/ZeroGachis/.github/commit/0c13c5c9055ad3a3c21271fa0c7096bbed6d287a))
* Remove useless step id's to prevent duplicates ([a271d3f](https://github.com/ZeroGachis/.github/commit/a271d3f33c1e489c0b553c1929e5ee385fb2d6f1))

## [7.4.0](https://github.com/ZeroGachis/.github/compare/v7.3.35...v7.4.0) (2026-04-29)


### Features

* **security-scan:** Ignore vulnerabilities from base image layers by default ([6e32810](https://github.com/ZeroGachis/.github/commit/6e328100fad9285890ca7ee949817df01927772b))


### Code Refactoring

* Make ECR url and image ref accessible as step output to be reusable in multiple steps ([f0a6fd7](https://github.com/ZeroGachis/.github/commit/f0a6fd724ffbda71da83860b8aac74afaed08259))
* Pull the image explicitly, so that the step 'Analyze docker image' just have to read it locally ([68adcc0](https://github.com/ZeroGachis/.github/commit/68adcc049fc8636ab6a3f39478bcc9230e36011e))

## [7.3.35](https://github.com/ZeroGachis/.github/compare/v7.3.34...v7.3.35) (2026-04-28)


### Bug Fixes

* Bump trivy from 0.69.3 to 0.70.0 ([1b5b782](https://github.com/ZeroGachis/.github/commit/1b5b7826b9738def9a356cba643c2508acd7b7da))

## [7.3.34](https://github.com/ZeroGachis/.github/compare/v7.3.33...v7.3.34) (2026-04-28)


### Bug Fixes

* security-scan workflow should ignore unfixed vulnerabilities to reduce noise ([bdf0612](https://github.com/ZeroGachis/.github/commit/bdf0612aa541c76e13b740be57eb80c6e328a560))

## [7.3.33](https://github.com/ZeroGachis/.github/compare/v7.3.32...v7.3.33) (2026-04-21)


### Bug Fixes

* Use org-level vulnerability ignore rules by default ([065bf74](https://github.com/ZeroGachis/.github/commit/065bf74d804bccfd19190b68a38505a3aa325a41))


### Miscellaneous Chores

* **ci:** upgrade GitHub Actions to Node.js 24 compatible versions ([057c021](https://github.com/ZeroGachis/.github/commit/057c021064f7350fb46741c40d00ca7c3d5d958f))

## [7.3.32](https://github.com/ZeroGachis/.github/compare/v7.3.31...v7.3.32) (2026-04-21)


### Continuous Integration

* Fix wrong linear name team for SmartHacks ([7fde2ad](https://github.com/ZeroGachis/.github/commit/7fde2ad7fdda3d3642a8eafc28b809c9989e8287))

## [7.3.31](https://github.com/ZeroGachis/.github/compare/v7.3.30...v7.3.31) (2026-04-20)


### Continuous Integration

* Fix missing semicolon ([f66ba01](https://github.com/ZeroGachis/.github/commit/f66ba01c1e9b2434e657a70e4b3a7121cb6b6e7f))

## [7.3.30](https://github.com/ZeroGachis/.github/compare/v7.3.29...v7.3.30) (2026-04-20)


### Bug Fixes

* Allow to disable using org-level vulnerability ignore rules ([3d07d99](https://github.com/ZeroGachis/.github/commit/3d07d99ad2c44e977a86137708f9be5d1d1d9ac7))

## [7.3.29](https://github.com/ZeroGachis/.github/compare/v7.3.28...v7.3.29) (2026-04-20)


### Bug Fixes

* get-linear-team-from-codeowner can map QA code owner to the QA linear team ([9e81e13](https://github.com/ZeroGachis/.github/commit/9e81e13552e93815d940a1b8cd2e2467c7bb3e9c))
* get-linear-team-from-codeowner can map Smarthacks code owner to the SmartHacks linear team ([6280bdb](https://github.com/ZeroGachis/.github/commit/6280bdb7efdc574de30301b1e2b7cd23a3149779))

## [7.3.28](https://github.com/ZeroGachis/.github/compare/v7.3.27...v7.3.28) (2026-04-15)


### Bug Fixes

* Enable to override aws_account_id and aws_region in security-scan-image ([ac8b107](https://github.com/ZeroGachis/.github/commit/ac8b107465de8a331ddc3f0fe954a16c4953ed5c))

## [7.3.27](https://github.com/ZeroGachis/.github/compare/v7.3.26...v7.3.27) (2026-04-14)


### Bug Fixes

* Each job get its secrets from vault ([c78a4b0](https://github.com/ZeroGachis/.github/commit/c78a4b05eaae3c1749664e01cc3146d2c855de35))

## [7.3.26](https://github.com/ZeroGachis/.github/compare/v7.3.25...v7.3.26) (2026-04-14)


### Bug Fixes

* Remove mask to see if it works ([e787d4e](https://github.com/ZeroGachis/.github/commit/e787d4eb431e6a8c31868c83e4ea90d8a2cd3d78))

## [7.3.25](https://github.com/ZeroGachis/.github/compare/v7.3.24...v7.3.25) (2026-04-14)


### Bug Fixes

* Mask the linear access token only after writing it to  to avoid having the value being ***** ([0c066b9](https://github.com/ZeroGachis/.github/commit/0c066b9d2b9b440194129f13feaac9b2163601bc))

## [7.3.24](https://github.com/ZeroGachis/.github/compare/v7.3.23...v7.3.24) (2026-04-14)


### Bug Fixes

* Only read PULLREQUEST_VAULT_URL to access the vault in stage ([1a72609](https://github.com/ZeroGachis/.github/commit/1a726099499af4eb0bda5235528e758812bb65a8))

## [7.3.23](https://github.com/ZeroGachis/.github/compare/v7.3.22...v7.3.23) (2026-04-14)


### Bug Fixes

* Log linear response body in case of a failure ([5fc1e99](https://github.com/ZeroGachis/.github/commit/5fc1e992482ed33a64dc3297db91fb69d7d6e964))

## [7.3.22](https://github.com/ZeroGachis/.github/compare/v7.3.21...v7.3.22) (2026-04-14)


### Bug Fixes

* Inline & remove the action get-linear-token in the only workflow that uses it (refresh-linear-access-token) ([1430f12](https://github.com/ZeroGachis/.github/commit/1430f125ea6a1dd54d6e9985ea38b74fd2094289))
* security-scan-notify-alerts now consumes the linear access token stored in Vault ([6c49c3b](https://github.com/ZeroGachis/.github/commit/6c49c3b453c03d61ae7d0a5c283ad98f12682ff7))

## [7.3.21](https://github.com/ZeroGachis/.github/compare/v7.3.20...v7.3.21) (2026-04-14)


### Bug Fixes

* Improving error handling in refresh-linear-access-token workflow ([3f96cfd](https://github.com/ZeroGachis/.github/commit/3f96cfdad8dcdececea4e546098c2faa6edc4278))

## [7.3.20](https://github.com/ZeroGachis/.github/compare/v7.3.19...v7.3.20) (2026-04-14)


### Bug Fixes

* Add daily workflow to get and store a Linear client access token in vault ([37cec4c](https://github.com/ZeroGachis/.github/commit/37cec4c19410957963569a7f1d58eafc3dcf3423))

## [7.3.19](https://github.com/ZeroGachis/.github/compare/v7.3.18...v7.3.19) (2026-04-14)


### Bug Fixes

* Fix typo that which caused get-trivy-ignore-rules to always return an empty string ([e62b0d0](https://github.com/ZeroGachis/.github/commit/e62b0d073b51a4e517e694e777869f79d538e950))

## [7.3.18](https://github.com/ZeroGachis/.github/compare/v7.3.17...v7.3.18) (2026-04-13)


### Bug Fixes

* Checking-out the current repository in the end wipes out the entire directory's content as no .git directory is found ([83e22d5](https://github.com/ZeroGachis/.github/commit/83e22d5fff6388b50d8941431210eaaed36374dc))

## [7.3.17](https://github.com/ZeroGachis/.github/compare/v7.3.16...v7.3.17) (2026-04-13)


### Bug Fixes

* Fix github stringly boolean evaluation ([e3f11ff](https://github.com/ZeroGachis/.github/commit/e3f11ff8d45914642ed7287c6334aa9fd79e8fde))

## [7.3.16](https://github.com/ZeroGachis/.github/compare/v7.3.15...v7.3.16) (2026-04-13)


### Bug Fixes

* Add logging to ease debugging ([e02ca67](https://github.com/ZeroGachis/.github/commit/e02ca6799e3a2eba46e04c5947755513968de455))
* Fix typo in output ([f36e362](https://github.com/ZeroGachis/.github/commit/f36e3626269c9a4c4ed936bd53ae437de97e0a0b))

## [7.3.15](https://github.com/ZeroGachis/.github/compare/v7.3.14...v7.3.15) (2026-04-13)


### Bug Fixes

* Only fetch .trivyignore file from the current repository and do not clean the current directory to keep the previously fetched files ([ac0d6ca](https://github.com/ZeroGachis/.github/commit/ac0d6ca12f592affdaa6cfbb94cddf50004ded58))

## [7.3.14](https://github.com/ZeroGachis/.github/compare/v7.3.13...v7.3.14) (2026-04-13)


### Bug Fixes

* typo ([ffe388a](https://github.com/ZeroGachis/.github/commit/ffe388a4147d2295a23068464ce8e54324e3415c))

## [7.3.13](https://github.com/ZeroGachis/.github/compare/v7.3.12...v7.3.13) (2026-04-13)


### Bug Fixes

* Replace actions/create-github-app-token deprecated inputs app-id with client-id ([240c44f](https://github.com/ZeroGachis/.github/commit/240c44f2f3a17e1d4ef6d53f6e2d13a9d735c039))
* Replace appendFileSync with writeFileSync to avoid amending an existing file: overriding it is clearer ([92f9131](https://github.com/ZeroGachis/.github/commit/92f913191a4588b48584c9b3043be39813f918d9))
* Rework merge-trivyignore-files in JS to be more clear ([9be1106](https://github.com/ZeroGachis/.github/commit/9be1106b36a863a7074ae72f4ab75973d3070ba7))
* Upgrade actions/create-github-app-token from v1 to v3 ([b86e440](https://github.com/ZeroGachis/.github/commit/b86e44035f31a5f58cf329fc5dcd2edc5d7179a4))
* Use actions/checkout to retrieve .trivyignore files instead of JS to reduce unecessary code ([6f8cbf8](https://github.com/ZeroGachis/.github/commit/6f8cbf8be6efcfdad2d47dcf7f9ccd3c11899854))

## [7.3.12](https://github.com/ZeroGachis/.github/compare/v7.3.11...v7.3.12) (2026-04-13)


### Bug Fixes

* Replace 'needs' steps by 'if' as 'needs' is not available for custom actions ([44538a6](https://github.com/ZeroGachis/.github/commit/44538a69683591d1e915e9a6be231714f2d0a5c4))
* typo ([3ab7d42](https://github.com/ZeroGachis/.github/commit/3ab7d421b9bce53d08b318cea62ab384aa1145d0))

## [7.3.11](https://github.com/ZeroGachis/.github/compare/v7.3.10...v7.3.11) (2026-04-13)


### Bug Fixes

* Add a unified way to get trivy ignore rules for each security scan workflows ([78f6efd](https://github.com/ZeroGachis/.github/commit/78f6efde2205b0b24d3a1a939c1e1840d07fd848))
* security-scan-notify-alerts now exit with an error when it fails to authenticate to linear when searching for existing issues ([f71d91c](https://github.com/ZeroGachis/.github/commit/f71d91c7c4819a75292595a8aa0d898cff06c200))


### Miscellaneous Chores

* Reformat security-scan-notify-alerts workflow ([b4b2b27](https://github.com/ZeroGachis/.github/commit/b4b2b275f7408288a0f12c8051171b6ecbfed184))

## [7.3.10](https://github.com/ZeroGachis/.github/compare/v7.3.9...v7.3.10) (2026-04-10)


### Bug Fixes

* Retrieve trivy suppression rules from ZeroGachis/platform-core and use them during security-scan-iac ([adac8b0](https://github.com/ZeroGachis/.github/commit/adac8b01be3cd80ada8f6193f0223f320df6f760))

## [7.3.9](https://github.com/ZeroGachis/.github/compare/v7.3.8...v7.3.9) (2026-04-09)


### Bug Fixes

* Allow to skip files during the filesystem scan ([e49c6bc](https://github.com/ZeroGachis/.github/commit/e49c6bcdeb72cb4dc4c9bbf5f8f66cfccbe82b55))

## [7.3.8](https://github.com/ZeroGachis/.github/compare/v7.3.7...v7.3.8) (2026-04-09)


### Bug Fixes

* Make security-scan's repository input only required when scan-image is enabled ([614fcca](https://github.com/ZeroGachis/.github/commit/614fcca513c294a4bafa34d984167e9317404cb9))

## [7.3.7](https://github.com/ZeroGachis/.github/compare/v7.3.6...v7.3.7) (2026-04-09)


### Bug Fixes

* Merge trivy image and trivy fs reports in the same Github Security tab ([2118a43](https://github.com/ZeroGachis/.github/commit/2118a43ef8cb9c8d162186f37c64cc58bf8d6f1c))

## [7.3.6](https://github.com/ZeroGachis/.github/compare/v7.3.5...v7.3.6) (2026-04-09)


### Bug Fixes

* security-scan workflow should always run notify-alerts ([62e448a](https://github.com/ZeroGachis/.github/commit/62e448a1845c7bfdc3f971b1e2960e7ac32e70eb))

## [7.3.5](https://github.com/ZeroGachis/.github/compare/v7.3.4...v7.3.5) (2026-04-08)


### Bug Fixes

* Remove usage of undefined inputs in security-scan-notify-alerts ([c7c6cf1](https://github.com/ZeroGachis/.github/commit/c7c6cf1a7006553b41b00bb8176af6fe59358160))

## [7.3.4](https://github.com/ZeroGachis/.github/compare/v7.3.3...v7.3.4) (2026-04-03)


### Bug Fixes

* Split the owner and the repository to grant access to ([bd2ef41](https://github.com/ZeroGachis/.github/commit/bd2ef41546b67d6c57ad25e11034107771edd803))

## [7.3.3](https://github.com/ZeroGachis/.github/compare/v7.3.2...v7.3.3) (2026-04-03)


### Bug Fixes

* Specify the repository to grant access to ([c7b11de](https://github.com/ZeroGachis/.github/commit/c7b11de60bc8eefc3156413d18fcb531de8dbe5d))

## [7.3.2](https://github.com/ZeroGachis/.github/compare/v7.3.1...v7.3.2) (2026-04-03)


### Bug Fixes

* Use Smartway bot app to get an access token that can fetch content from another repository ([4890ef9](https://github.com/ZeroGachis/.github/commit/4890ef95db37159887b9b9a94add7c77f11b347d))

## [7.3.1](https://github.com/ZeroGachis/.github/compare/v7.3.0...v7.3.1) (2026-04-03)


### Miscellaneous Chores

* **ci:** Add Github API version ([24657f1](https://github.com/ZeroGachis/.github/commit/24657f1676c1333f0839df75333354f6353a8059))

## [7.3.0](https://github.com/ZeroGachis/.github/compare/v7.2.10...v7.3.0) (2026-04-03)


### Features

* Retrieve trivy suppression rules from ZeroGachis/base-docker-images and use them during scan-image ([a02fd57](https://github.com/ZeroGachis/.github/commit/a02fd57b6b1f51a77c520494a6d34f2c31378882))


### Code Refactoring

* Rewrite in JS and handle error cases better ([5be2920](https://github.com/ZeroGachis/.github/commit/5be2920a0d71a2b04becc3259351ca33539ad771))

## [7.2.10](https://github.com/ZeroGachis/.github/compare/v7.2.9...v7.2.10) (2026-04-03)


### Bug Fixes

* Allow to skip some vulnerability scanning steps ([8e710f1](https://github.com/ZeroGachis/.github/commit/8e710f156e42917dc2150a4bb0d8acbc97a36aa7))

## [7.2.9](https://github.com/ZeroGachis/.github/compare/v7.2.8...v7.2.9) (2026-04-02)


### Bug Fixes

* Add severity to the linear issue description ([fe63bcf](https://github.com/ZeroGachis/.github/commit/fe63bcf46bb7ce0e23a8408b0282510136989d8c))

## [7.2.8](https://github.com/ZeroGachis/.github/compare/v7.2.7...v7.2.8) (2026-04-02)


### Bug Fixes

* Do not mask the access token before passing it as the output of the step ([4890fe0](https://github.com/ZeroGachis/.github/commit/4890fe0445476a38f1157a15eb179ac56c9ab1b2))

## [7.2.7](https://github.com/ZeroGachis/.github/compare/v7.2.6...v7.2.7) (2026-04-02)


### Bug Fixes

* Match on security_severity_level instead of severity ([e030cc6](https://github.com/ZeroGachis/.github/commit/e030cc6c12f231a65258bbc0381fec2302e48b53))


### Miscellaneous Chores

* Add log to know the number of alert fetched ([a8b2018](https://github.com/ZeroGachis/.github/commit/a8b2018444f6a87f86a38e54a33980b3a0e68f99))

## [7.2.6](https://github.com/ZeroGachis/.github/compare/v7.2.5...v7.2.6) (2026-04-02)


### Bug Fixes

* Use import instead of require to load JS deps as Github Action consider them as ECMAScript modules ([cc9816e](https://github.com/ZeroGachis/.github/commit/cc9816eafcd7cea7d043f2facfc95758bbd113c1))

## [7.2.5](https://github.com/ZeroGachis/.github/compare/v7.2.4...v7.2.5) (2026-04-02)


### Bug Fixes

* Add missing Vault env variables in security-scan-notify-alerts ([75da3b6](https://github.com/ZeroGachis/.github/commit/75da3b6decc4ec3db296954f4c727d663ee51242))

## [7.2.4](https://github.com/ZeroGachis/.github/compare/v7.2.3...v7.2.4) (2026-04-02)


### Bug Fixes

* robustness for workspace key prefix ([a01717a](https://github.com/ZeroGachis/.github/commit/a01717a4a0115436a424de2b33659c5f411ff8c6))

## [7.2.3](https://github.com/ZeroGachis/.github/compare/v7.2.2...v7.2.3) (2026-04-02)


### Bug Fixes

* Do not hardcode the AWS region in security-scan-image ([4fc94d8](https://github.com/ZeroGachis/.github/commit/4fc94d80c85473c7d8c793d55d9b1e15f74781f5))

## [7.2.2](https://github.com/ZeroGachis/.github/compare/v7.2.1...v7.2.2) (2026-04-02)


### Bug Fixes

* Add missing AWS env variables to security-scan-image to login to ECR ([b11b366](https://github.com/ZeroGachis/.github/commit/b11b36640b764114e39f9fc4d41911c86eb030e7))

## [7.2.1](https://github.com/ZeroGachis/.github/compare/v7.2.0...v7.2.1) (2026-04-02)


### Bug Fixes

* Add missing permissions on security-scan-image-workflow ([89698fa](https://github.com/ZeroGachis/.github/commit/89698fad6d4b9706248b35477c3f516c8d985fc9))

## [7.2.0](https://github.com/ZeroGachis/.github/compare/v7.1.12...v7.2.0) (2026-04-02)


### Features

* Add a security-scan workflow that do all security scans and create issues on linear; to be used in place of security_scan_repo ([0977ef4](https://github.com/ZeroGachis/.github/commit/0977ef4e666e7ddfa43b177fd229a6d2d026a530))
* Add a workflow 'security-scan-filesystem' to scan vulnerability of the filesystem and send the reports on Github Code Scanning ([01b0874](https://github.com/ZeroGachis/.github/commit/01b0874b8c8c6abee642e3d900dfb768ef02dada))
* Add a workflow 'security-scan-iac' to scan vulnerability of the IAC condif and send the reports on Github Code Scanning ([daf35c6](https://github.com/ZeroGachis/.github/commit/daf35c669d0dd3ab83e4e2635066a1f8196ad8d6))
* Add a workflow 'security-scan-image' to scan vulnerability of a docker image and send the reports on Github Code Scanning ([0e2def3](https://github.com/ZeroGachis/.github/commit/0e2def341932043946ac295693874576a622429c))
* Add a workflow 'security-scan-notify-alerts' that create a linear issue for each critical alerts on Github Code Scanning ([bec6cc9](https://github.com/ZeroGachis/.github/commit/bec6cc96900b92fee8e68eab252a4dc2a7550a25))
* Make create-linear-issue as minimal as possible & use JS to make the script more maintainable ([9cd1671](https://github.com/ZeroGachis/.github/commit/9cd16714975977356243b0dfded49c62fbca3730))


### Bug Fixes

* Move env definition to the step instead of the job ([6dca464](https://github.com/ZeroGachis/.github/commit/6dca464544c1971bd5184fd40d30e8d7bf4301a0))


### Miscellaneous Chores

* **ci:** Add comment as first step line to display them in the GA UI instead of the code itself ([62aced7](https://github.com/ZeroGachis/.github/commit/62aced75cdbb67ae57a743b5bf50371029853876))
* **ide:** Enable syntax highlighting in VSCode for inlined JS ([05a605c](https://github.com/ZeroGachis/.github/commit/05a605cdf821339bdb49cda1b029ee3041ce2365))
* Remove commented trivy steps ([673c356](https://github.com/ZeroGachis/.github/commit/673c35651b0370095135057b5b262554ab976414))

## [7.1.12](https://github.com/ZeroGachis/.github/compare/v7.1.11...v7.1.12) (2026-03-31)


### Miscellaneous Chores

* **ci:** Fix yet another interpolation error ([ca2743a](https://github.com/ZeroGachis/.github/commit/ca2743aa2a5665d2cffa55d5ee1504235a0f4010))

## [7.1.11](https://github.com/ZeroGachis/.github/compare/v7.1.10...v7.1.11) (2026-03-30)


### Miscellaneous Chores

* **ci:** Add proper error handling for HTTP requests ([d1b543c](https://github.com/ZeroGachis/.github/commit/d1b543c62ca706f11eb246cee3c198f8ce82fa0e))
* **ci:** Fix string interpolation when matching the linear team ([0cdff03](https://github.com/ZeroGachis/.github/commit/0cdff03c665fec05dc61c3f272e65e43787222f3))

## [7.1.10](https://github.com/ZeroGachis/.github/compare/v7.1.9...v7.1.10) (2026-03-30)


### Miscellaneous Chores

* **ci:** Fix bash interpolation once again ([ffcb9a9](https://github.com/ZeroGachis/.github/commit/ffcb9a9081ffc6c2d7334d28eaf8d5ed32af6916))

## [7.1.9](https://github.com/ZeroGachis/.github/compare/v7.1.8...v7.1.9) (2026-03-30)


### Miscellaneous Chores

* **ci:** Improve logs + use double quotes to properly expand ([43d0cbf](https://github.com/ZeroGachis/.github/commit/43d0cbf4d004acccd7926fb7ac49aa71febabb23))

## [7.1.8](https://github.com/ZeroGachis/.github/compare/v7.1.7...v7.1.8) (2026-03-30)


### Miscellaneous Chores

* **ci:** Fix shell assignment ([e5817f9](https://github.com/ZeroGachis/.github/commit/e5817f9ed52fcf09b54ea876fef0e519cb329966))

## [7.1.7](https://github.com/ZeroGachis/.github/compare/v7.1.6...v7.1.7) (2026-03-30)


### Bug Fixes

* Fix bash assignments ([6f517de](https://github.com/ZeroGachis/.github/commit/6f517de546ce0aee98f6f0c11973cfa5e8609af6))

## [7.1.6](https://github.com/ZeroGachis/.github/compare/v7.1.5...v7.1.6) (2026-03-30)


### Bug Fixes

* Select the linear team based on the repo's code owner ([70c0c74](https://github.com/ZeroGachis/.github/commit/70c0c7414662e097a1d50f0d3c08bf48190ef442))

## [7.1.5](https://github.com/ZeroGachis/.github/compare/v7.1.4...v7.1.5) (2026-03-26)


### Bug Fixes

* **fetch-terraform-output:** default environment_name to ref_name on push events ([2970504](https://github.com/ZeroGachis/.github/commit/2970504ea6c354275fc8cf752e4c963ec8ebaa07))
* **gh-release-please:** resolve create_gh_release input not evaluated on push trigger ([7009fa3](https://github.com/ZeroGachis/.github/commit/7009fa3183f202ace76e02fd11b920e28fdca545))

## [7.1.4](https://github.com/ZeroGachis/.github/compare/v7.1.3...v7.1.4) (2026-03-24)


### Bug Fixes

* Use action inputs instead of github.events.inputs ([315e49f](https://github.com/ZeroGachis/.github/commit/315e49f11547fb0fdfa803faafc7650753e9dcad))

## [7.1.3](https://github.com/ZeroGachis/.github/compare/v7.1.2...v7.1.3) (2026-03-24)


### Bug Fixes

* Add missing scope when getting linear access token ([f184eda](https://github.com/ZeroGachis/.github/commit/f184eda18e2562a37f5052c572682a5d6f63687b))

## [7.1.2](https://github.com/ZeroGachis/.github/compare/v7.1.1...v7.1.2) (2026-03-24)


### Bug Fixes

* Specify the shell to use in create-linear-issue action ([6a0e4fd](https://github.com/ZeroGachis/.github/commit/6a0e4fd9ee4831e77f5750bdcedf4364892367c6))

## [7.1.1](https://github.com/ZeroGachis/.github/compare/v7.1.0...v7.1.1) (2026-03-24)


### Miscellaneous Chores

* Fix syntax of create-linear-issue action ([d017249](https://github.com/ZeroGachis/.github/commit/d017249aa17fc47a730cdfbcc4fe258b9bce48af))

## [7.1.0](https://github.com/ZeroGachis/.github/compare/v7.0.0...v7.1.0) (2026-03-24)


### Features

* Add a test custom action to create a linear issue ([3af19d7](https://github.com/ZeroGachis/.github/commit/3af19d7c106cf6a30348db3901e6321f9a508d6d))

## [7.0.0](https://github.com/ZeroGachis/.github/compare/v6.2.7...v7.0.0) (2026-03-23)


### ⚠ BREAKING CHANGES

* workspace_key_prefix is now a required input and must match the workspace_key_prefix in the project Terraform backend config. Inputs workdir, terraform_version, and artifact_id have been removed.

### Features

* replace terraform init with direct S3 fetch in fetch-terraform-output ([ce37309](https://github.com/ZeroGachis/.github/commit/ce37309d93ee77ba095cadc3d23921564498e024))

## [6.2.7](https://github.com/ZeroGachis/.github/compare/v6.2.6...v6.2.7) (2026-03-23)


### Miscellaneous Chores

* Revert "fix: tf backend for fetching output" ([4cd6e55](https://github.com/ZeroGachis/.github/commit/4cd6e55498b1ec4bcca0b01eac6a8b04bb499e47))

## [6.2.6](https://github.com/ZeroGachis/.github/compare/v6.2.5...v6.2.6) (2026-03-20)


### Bug Fixes

* temporary disable trivy for build image ([9a6ec81](https://github.com/ZeroGachis/.github/commit/9a6ec8151f778644f5915ee33cc14865b93c8888))

## [6.2.5](https://github.com/ZeroGachis/.github/compare/v6.2.4...v6.2.5) (2026-03-20)


### Miscellaneous Chores

* **deps:** update aquasecurity/trivy-action action to v0.35.0 ([0e1df3b](https://github.com/ZeroGachis/.github/commit/0e1df3bb51214ebeb0f2e38cbefb421eeecdfa3d))

## [6.2.4](https://github.com/ZeroGachis/.github/compare/v6.2.3...v6.2.4) (2026-03-19)


### Miscellaneous Chores

* set test suite as workflow input ([81e9b93](https://github.com/ZeroGachis/.github/commit/81e9b93a42cb0e1336c5fb66fa915697441b4163))

## [6.2.3](https://github.com/ZeroGachis/.github/compare/v6.2.2...v6.2.3) (2026-03-19)


### Bug Fixes

* bad condition 2 ([e28bd16](https://github.com/ZeroGachis/.github/commit/e28bd167199813d87fd34daa85a9d663063c5edf))

## [6.2.2](https://github.com/ZeroGachis/.github/compare/v6.2.1...v6.2.2) (2026-03-19)


### Bug Fixes

* bad condition ([dd273a8](https://github.com/ZeroGachis/.github/commit/dd273a82c3f868b163572209a3e24846e8f390a5))

## [6.2.1](https://github.com/ZeroGachis/.github/compare/v6.2.0...v6.2.1) (2026-03-19)


### Bug Fixes

* tf backend for fetching output ([2d9c6ba](https://github.com/ZeroGachis/.github/commit/2d9c6ba0c6ffc3a49d6ff086f67103e891785b31))

## [6.2.0](https://github.com/ZeroGachis/.github/compare/v6.1.0...v6.2.0) (2026-03-19)


### Features

* add optional gh release to release please ([3bbd8e8](https://github.com/ZeroGachis/.github/commit/3bbd8e8e64fe004859af4fd24afa997200f943c4))


### Bug Fixes

* backward compat for tf fetch output ([6a96693](https://github.com/ZeroGachis/.github/commit/6a966938cbf5d36afec347d6aba53b94176fcbed))

## [6.1.0](https://github.com/ZeroGachis/.github/compare/v6.0.11...v6.1.0) (2026-03-19)


### Features

* update tf output workflow to fetch from state ([05c32e4](https://github.com/ZeroGachis/.github/commit/05c32e49da26e9b4e2039c78326797be004c3e3c))


### Miscellaneous Chores

* **deps:** update aquasecurity/trivy-action action to v0.34.2 ([#449](https://github.com/ZeroGachis/.github/issues/449)) ([f00171a](https://github.com/ZeroGachis/.github/commit/f00171a08c21ae99ed90920319df3cce281fc32d))


### Tests

* **fwms:** Add an suite on end to end tests ([dbdf37c](https://github.com/ZeroGachis/.github/commit/dbdf37c59e55297ac46f5d133bfcf3a9f1544719))
* **fwms:** Add an suite on end to end tests ([e4ca20a](https://github.com/ZeroGachis/.github/commit/e4ca20a0b842cf76d1ec26badbddddbb294acff3))

## [6.0.11](https://github.com/ZeroGachis/.github/compare/v6.0.10...v6.0.11) (2026-03-02)


### Bug Fixes

* update trivy version for build image ([2373e80](https://github.com/ZeroGachis/.github/commit/2373e800b863aedfd043e3d9cbb8a57c3e79e57a))

## [6.0.10](https://github.com/ZeroGachis/.github/compare/v6.0.9...v6.0.10) (2026-03-02)


### Bug Fixes

* update trivy version for missing release ([7b22296](https://github.com/ZeroGachis/.github/commit/7b22296fc7b09ce56bca148ae13051ecdb86bcdf))


### Miscellaneous Chores

* **deps:** update aquasecurity/trivy-action action to v0.34.1 ([8f0945b](https://github.com/ZeroGachis/.github/commit/8f0945b5e80fdd17f47aecc883f9e85678376cd5))

## [6.0.9](https://github.com/ZeroGachis/.github/compare/v6.0.8...v6.0.9) (2026-02-26)


### Bug Fixes

* malformed loop for cold boot emulator ([0a57015](https://github.com/ZeroGachis/.github/commit/0a5701599c9159d91fa3f37078fb1904a077908f))

## [6.0.8](https://github.com/ZeroGachis/.github/compare/v6.0.7...v6.0.8) (2026-02-25)


### Bug Fixes

* bad syntax in gh shell interpretation ([5ba0ef3](https://github.com/ZeroGachis/.github/commit/5ba0ef3588f61c62f46959b09277f0ab7c86bd91))

## [6.0.7](https://github.com/ZeroGachis/.github/compare/v6.0.6...v6.0.7) (2026-02-25)


### Bug Fixes

* bad syntax in gh shell interpretation ([c3cd754](https://github.com/ZeroGachis/.github/commit/c3cd754f184d5a405a894f37a9feee0ff1603875))

## [6.0.6](https://github.com/ZeroGachis/.github/compare/v6.0.5...v6.0.6) (2026-02-25)


### Bug Fixes

* bad comment in loop ([a7b0d08](https://github.com/ZeroGachis/.github/commit/a7b0d0825b22f5477af07347070e489cbd96e28b))

## [6.0.5](https://github.com/ZeroGachis/.github/compare/v6.0.4...v6.0.5) (2026-02-25)


### Bug Fixes

* unstable loop for emulator readiness ([1655481](https://github.com/ZeroGachis/.github/commit/1655481151dbe44292d9f6f6e18be919bb741d7d))

## [6.0.4](https://github.com/ZeroGachis/.github/compare/v6.0.3...v6.0.4) (2026-02-24)


### Bug Fixes

* missing env dbtplatform upload manifest ([487b72d](https://github.com/ZeroGachis/.github/commit/487b72d4f1aac2aef5c533af630d319a1ffdee30))
* missing env dbtplatform upload manifest ([02fb079](https://github.com/ZeroGachis/.github/commit/02fb07918e0aa304bd0cc44c7628e47bb070d576))

## [6.0.3](https://github.com/ZeroGachis/.github/compare/v6.0.2...v6.0.3) (2026-02-23)


### Bug Fixes

* **env:** add env for dbtplatform warehosue ([bda263b](https://github.com/ZeroGachis/.github/commit/bda263b360ea4ea3d92fdea7d1931a34610e2f86))
* **env:** add env for dbtplatform warehosue ([ef67852](https://github.com/ZeroGachis/.github/commit/ef67852f817f717d88f968f08961611cb1c421ce))

## [6.0.2](https://github.com/ZeroGachis/.github/compare/v6.0.1...v6.0.2) (2026-02-20)


### Bug Fixes

* Add missing env var for dbt_fos default warehouse ([#428](https://github.com/ZeroGachis/.github/issues/428)) ([92d4a3a](https://github.com/ZeroGachis/.github/commit/92d4a3a84d03c2f549cc7e4280728efb2dd7ba17))

## [6.0.1](https://github.com/ZeroGachis/.github/compare/v6.0.0...v6.0.1) (2026-02-20)


### Bug Fixes

* Add missing env var for dbt_fos default warehouse ([#426](https://github.com/ZeroGachis/.github/issues/426)) ([c8b03bb](https://github.com/ZeroGachis/.github/commit/c8b03bbac889d1fbbfb59efa45e07c5a545954f1))

## [6.0.0](https://github.com/ZeroGachis/.github/compare/v5.1.2...v6.0.0) (2026-02-18)


### ⚠ BREAKING CHANGES

* use smartway bot token for release please

### Bug Fixes

* add condition on bot secret ([b2d3d5c](https://github.com/ZeroGachis/.github/commit/b2d3d5c75a20bfa931364278e12f9d83e353aafc))
* bad condition on bot key secret ([d4573fb](https://github.com/ZeroGachis/.github/commit/d4573fb7b8d64df9d4d2544ed81672b078c14d4e))
* conditional operator ([8989cf3](https://github.com/ZeroGachis/.github/commit/8989cf3019a2025ee4f3485657c7f9956f239ce0))
* conditional operator ([0fdd509](https://github.com/ZeroGachis/.github/commit/0fdd5097c2f8fcb94ca951a886d626dd917876fa))
* revert breaking changes on release please ([26f4889](https://github.com/ZeroGachis/.github/commit/26f48896430e48a385e8c0e3f895fe3e655bafb7))
* use smartway bot token for release please ([6261dde](https://github.com/ZeroGachis/.github/commit/6261ddec7d2d09eb8df684a498608cf5b73d6304))
* use smartway bot token for release please ([9c18e43](https://github.com/ZeroGachis/.github/commit/9c18e437262a5504a504ba563bdb3a062d0e51c1))


### Documentation

* update release please and gotoprod ([a41a2f0](https://github.com/ZeroGachis/.github/commit/a41a2f09ee9f85e055f45c840aa5121e401e463c))


### Miscellaneous Chores

* add condition for release please ([c92313f](https://github.com/ZeroGachis/.github/commit/c92313f8ecd85eb624aae1759dbc4f20b80dc294))
* **main:** release 5.1.3 ([ece883a](https://github.com/ZeroGachis/.github/commit/ece883a36f34437fa908b9ec555a7a8be4ba570f))
* **main:** release 5.1.4 ([6f59d94](https://github.com/ZeroGachis/.github/commit/6f59d9479051b96461ea9709289d8ec654fc7e7e))

## [5.1.2](https://github.com/ZeroGachis/.github/compare/v5.1.1...v5.1.2) (2026-02-17)


### Bug Fixes

* add missing test suite for fwms ([a58de90](https://github.com/ZeroGachis/.github/commit/a58de908a005c117ec7e8d6d01dc72bf6c1a5c25))

## [5.1.1](https://github.com/ZeroGachis/.github/compare/v5.1.0...v5.1.1) (2026-02-16)


### Bug Fixes

* android home path error ([16326d1](https://github.com/ZeroGachis/.github/commit/16326d17aa95d4990fd15e9aa72257a1f1ab34f5))


### Miscellaneous Chores

* **deps:** update actions/checkout action to v6 ([442ad6f](https://github.com/ZeroGachis/.github/commit/442ad6fb44ac809984aa75889ebed877565919f5))
* **deps:** update helm/chart-testing-action action to v2.8.0 ([aece5f3](https://github.com/ZeroGachis/.github/commit/aece5f33e17b6ecf62812741de28bd60a2f768e6))
* **deps:** update tailscale/github-action action to v4 ([887d61f](https://github.com/ZeroGachis/.github/commit/887d61f5ef4ec5b77030b9a8755fc7c1ca5529b1))
* **deps:** update zerogachis/.github action to v5 ([028841f](https://github.com/ZeroGachis/.github/commit/028841f010848fbc508bf547936945a6f0c17adf))

## [5.1.0](https://github.com/ZeroGachis/.github/compare/v5.0.4...v5.1.0) (2026-02-16)


### Features

* enable android emulator on E2E tests ([273d558](https://github.com/ZeroGachis/.github/commit/273d558d421f4d29c0de508996f6d4fa543f4f9d))
* enable snapshot for emulator ([c3a6364](https://github.com/ZeroGachis/.github/commit/c3a6364ea7d2a372b408499fb3d58fa819d8c546))
* implemant caching for sdk and avd ([3ad6051](https://github.com/ZeroGachis/.github/commit/3ad605126d67e4511cd47c301330b8886ebba71d))


### Bug Fixes

* add cache permissions ([f39c03d](https://github.com/ZeroGachis/.github/commit/f39c03db24b9856128139cab5e493e75fb9c3603))
* add permissions for caches ([a714042](https://github.com/ZeroGachis/.github/commit/a7140424bd0a9ba13adac80268b628636cf71a41))
* emulator healtcheck ([fcf6488](https://github.com/ZeroGachis/.github/commit/fcf64887e56f10e2598a65043cedbffa349fd55a))
* emulator startup script ([ed23164](https://github.com/ZeroGachis/.github/commit/ed23164497c7ccd1d8418d9edab4e25740e97c63))
* use multiple emulators with same AVDs ([fc78075](https://github.com/ZeroGachis/.github/commit/fc78075e3d98e146a97cad3208b33c1c811bcfeb))
* wait for emulator readiness ([53ce31d](https://github.com/ZeroGachis/.github/commit/53ce31d0c426803b2bbc13e85ade384adcce670f))


### Miscellaneous Chores

* add all tests ([f05b75a](https://github.com/ZeroGachis/.github/commit/f05b75ae084e29c7bede9ada0a56669313d25e87))
* add x86 build for e2e apk ([ac17a31](https://github.com/ZeroGachis/.github/commit/ac17a312c805ae370b2a9689efe670e82d1db157))
* pretty ([433089a](https://github.com/ZeroGachis/.github/commit/433089a2e8771cff89db46abf262bd8cefb70f6a))
* test ([fc78075](https://github.com/ZeroGachis/.github/commit/fc78075e3d98e146a97cad3208b33c1c811bcfeb))
* test ([ac17a31](https://github.com/ZeroGachis/.github/commit/ac17a312c805ae370b2a9689efe670e82d1db157))
* tweak caches ([731a7fc](https://github.com/ZeroGachis/.github/commit/731a7fc66fb90e0a2f0f1e3d420216cfc990d791))

## [5.0.4](https://github.com/ZeroGachis/.github/compare/v5.0.3...v5.0.4) (2026-02-12)


### Bug Fixes

* Evaluate boolean input as a string ([240dd56](https://github.com/ZeroGachis/.github/commit/240dd56b457062ee56327a049e989b4319f72145))

## [5.0.3](https://github.com/ZeroGachis/.github/compare/v5.0.2...v5.0.3) (2026-02-11)


### Bug Fixes

* swap conditions ([6f9bdd5](https://github.com/ZeroGachis/.github/commit/6f9bdd51b0fa3c8005450111a4874b8d0ada74a2))

## [5.0.2](https://github.com/ZeroGachis/.github/compare/v5.0.1...v5.0.2) (2026-02-11)


### Code Refactoring

* Allow project with no dependency on private packages to be able to use poetry-install action ([46537ca](https://github.com/ZeroGachis/.github/commit/46537ca198c44798460a49237f47852c8215d294))

## [5.0.1](https://github.com/ZeroGachis/.github/compare/v5.0.0...v5.0.1) (2026-01-30)


### Bug Fixes

* **dbt:** Warn for CustomTopLevelKeyDeprecation errors ([#406](https://github.com/ZeroGachis/.github/issues/406)) ([61f9c3b](https://github.com/ZeroGachis/.github/commit/61f9c3b126b653e8301c3ac5999c6b3813b4e5e1))

## [5.0.0](https://github.com/ZeroGachis/.github/compare/v4.73.0...v5.0.0) (2026-01-26)


### ⚠ BREAKING CHANGES

* use GitHub App token to auto-trigger workflows on PRs.  
  💅 To be able to trigger Security Scans without the reopen trick, you can setup your workflow to *v5* and add `secrets: inherit` in this workflow call like [here](https://github.com/ZeroGachis/pricing-service/compare/57b2a4d553921c2e393f503f820795b362bfc0e9..e233820c4ef3440848222771773021f5ea112c13).

### Bug Fixes

* use GitHub App token to auto-trigger workflows on PRs ([589a24b](https://github.com/ZeroGachis/.github/commit/589a24b5b5e58e5196f6563044e41f804a512be9))


### Miscellaneous Chores

* **deps:** update aquasecurity/setup-trivy action to v0.2.5 ([#403](https://github.com/ZeroGachis/.github/issues/403)) ([a3d3682](https://github.com/ZeroGachis/.github/commit/a3d3682e6152d43c59b046e22dd93d70cddf6ecf))
* **deps:** update reviewdog/action-trivy action to v1.14.0 ([ded4e61](https://github.com/ZeroGachis/.github/commit/ded4e6182fb17b91b25552349e59abaaf09fb675))

## [4.73.0](https://github.com/ZeroGachis/.github/compare/v4.72.5...v4.73.0) (2026-01-12)


### Features

* Add action to install the python dependencies of a project with poetry ([df06a44](https://github.com/ZeroGachis/.github/commit/df06a4404aa5e56c56a5cee4aef9be7dbcff8bd6))
* Add action to install the python dependencies of a project with poetry ([518ee0c](https://github.com/ZeroGachis/.github/commit/518ee0c61b7fab704f3ff59fdb3557f0d1a4db03))

## [4.72.5](https://github.com/ZeroGachis/.github/compare/v4.72.4...v4.72.5) (2025-11-18)


### Miscellaneous Chores

* **deps:** update github/codeql-action action to v4 ([dfbd91c](https://github.com/ZeroGachis/.github/commit/dfbd91c405f9c371bb5de0278fa9d75eaf2068bd))
* **deps:** update github/codeql-action action to v4 ([96bb4e4](https://github.com/ZeroGachis/.github/commit/96bb4e49675a4dccde052100f9363e86c0a5fd66))

## [4.72.4](https://github.com/ZeroGachis/.github/compare/v4.72.3...v4.72.4) (2025-10-29)


### Bug Fixes

* workaround for ct lint bug ([bce90af](https://github.com/ZeroGachis/.github/commit/bce90afa749fc5cc064bd14468ef20b883079da9))

## [4.72.3](https://github.com/ZeroGachis/.github/compare/v4.72.2...v4.72.3) (2025-10-21)


### Bug Fixes

* **dbt:** Select models with associated macros changed ([#386](https://github.com/ZeroGachis/.github/issues/386)) ([7b10cf8](https://github.com/ZeroGachis/.github/commit/7b10cf80f851eea5b37ddeeb19cf2631df11fd39))

## [4.72.2](https://github.com/ZeroGachis/.github/compare/v4.72.1...v4.72.2) (2025-10-20)


### Bug Fixes

* dbt deactivate mise cache ([#384](https://github.com/ZeroGachis/.github/issues/384)) ([c60cfbb](https://github.com/ZeroGachis/.github/commit/c60cfbb188f180ca138c2df0ef69fb6b836be784))

## [4.72.1](https://github.com/ZeroGachis/.github/compare/v4.72.0...v4.72.1) (2025-10-14)


### Bug Fixes

* Use mise tasks for dbt upload-dbt-manifest ([#381](https://github.com/ZeroGachis/.github/issues/381)) ([7406e28](https://github.com/ZeroGachis/.github/commit/7406e28b950de9804e0e466ac4a6fe78258b21fb))

## [4.72.0](https://github.com/ZeroGachis/.github/compare/v4.71.0...v4.72.0) (2025-10-13)


### Features

* Use mise for dbt test workflow ([#379](https://github.com/ZeroGachis/.github/issues/379)) ([c396d1e](https://github.com/ZeroGachis/.github/commit/c396d1e40778ecb107f0c445c007aed5c36336f9))

## [4.71.0](https://github.com/ZeroGachis/.github/compare/v4.70.2...v4.71.0) (2025-09-22)


### Features

* **workflow:** add terraform_save_output input to control output saving ([c173e8e](https://github.com/ZeroGachis/.github/commit/c173e8eb001aabcee42bf132d1fde5d8921562d1))


### Miscellaneous Chores

* **deps:** update actions/checkout action to v5 ([779a25b](https://github.com/ZeroGachis/.github/commit/779a25b6e78a28dce5ffe0b3e7ff35b6e89bab26))
* **deps:** update actions/download-artifact action to v5 ([e172395](https://github.com/ZeroGachis/.github/commit/e17239563468d0c6220468e89d1217247aba60e7))
* **deps:** update actions/github-script action to v8 ([ff8d600](https://github.com/ZeroGachis/.github/commit/ff8d60022a684b76cbb8ed16d60a486d83f30e04))
* **deps:** update actions/setup-java action to v5 ([bba8d8e](https://github.com/ZeroGachis/.github/commit/bba8d8e075cd1cdb058c8c8c9efcb1965f22de36))
* **deps:** update actions/setup-node action to v5 ([f4a7453](https://github.com/ZeroGachis/.github/commit/f4a7453de300cfa31a9747fd8736834aed2381ae))
* **deps:** update actions/setup-python action to v6 ([fad8048](https://github.com/ZeroGachis/.github/commit/fad8048d23f6d92d879044e42e3a573f45222cf2))
* **deps:** update aquasecurity/setup-trivy action to v0.2.4 ([#369](https://github.com/ZeroGachis/.github/issues/369)) ([9e3e113](https://github.com/ZeroGachis/.github/commit/9e3e113f684ea4d78f6b9756700fce85fea588a0))
* **deps:** update aquasecurity/trivy-action action to v0.33.1 ([dcd1498](https://github.com/ZeroGachis/.github/commit/dcd14981195cd44ea6eaf3df524695ea882c510c))
* **deps:** update aws-actions/configure-aws-credentials action to v5 ([a729353](https://github.com/ZeroGachis/.github/commit/a729353696c561aa84d75fb8aea8ee6797df8828))

## [4.70.2](https://github.com/ZeroGachis/.github/compare/v4.70.1...v4.70.2) (2025-09-05)


### Miscellaneous Chores

* **workflow:** update Docker Hub image tagging logic ([477e1e2](https://github.com/ZeroGachis/.github/commit/477e1e2476298031a7ad208c6eb55517c7eff131))

## [4.70.1](https://github.com/ZeroGachis/.github/compare/v4.70.0...v4.70.1) (2025-09-05)


### Bug Fixes

* rollback version of reviewdog-trivy to avoid blocking aspect on Dockerfile ([331ecfa](https://github.com/ZeroGachis/.github/commit/331ecfa67cde4615063a65f5c10884ea7fa36c25))


### Miscellaneous Chores

* update warn option for dbt 1.10 ([d79ef61](https://github.com/ZeroGachis/.github/commit/d79ef6192d3b9468469d14a3219af3226920fa53))
* update warn option for dbt 1.10 ([29685d7](https://github.com/ZeroGachis/.github/commit/29685d7c6fdce2879a97f080368a493b8fd89615))

## [4.70.0](https://github.com/ZeroGachis/.github/compare/v4.69.2...v4.70.0) (2025-08-19)


### Features

* **workflow:** add terraform_version input to setup-terraform action ([8b59751](https://github.com/ZeroGachis/.github/commit/8b59751f87fd0377169c892e66df2ed927bca382))

## [4.69.2](https://github.com/ZeroGachis/.github/compare/v4.69.1...v4.69.2) (2025-07-24)


### Miscellaneous Chores

* **deps:** update aquasecurity/trivy-action action to v0.32.0 ([0e6e6f2](https://github.com/ZeroGachis/.github/commit/0e6e6f26f24c7be22d3f4e2439ac7b319e09c81b))
* **deps:** update dorny/test-reporter action to v2.1.1 ([#358](https://github.com/ZeroGachis/.github/issues/358)) ([2873a40](https://github.com/ZeroGachis/.github/commit/2873a404a970d23129c10427e848b36bd0d43954))

## [4.69.1](https://github.com/ZeroGachis/.github/compare/v4.69.0...v4.69.1) (2025-07-10)


### Miscellaneous Chores

* delete infracost workflow ([38b27a5](https://github.com/ZeroGachis/.github/commit/38b27a52f60638af1e09a3b1c1964bf1a0fe1c1e))
* delete infracost workflow ([84ce067](https://github.com/ZeroGachis/.github/commit/84ce0677d46012490101d51b04058f9badd5b3d0))

## [4.69.0](https://github.com/ZeroGachis/.github/compare/v4.68.0...v4.69.0) (2025-07-04)


### Features

* add security scan workflow ([56df154](https://github.com/ZeroGachis/.github/commit/56df154902f703d0b38039c1517922d07e52406e))
* **dbtdoc:** Send dbtdocs to S3 to be serve on tech-portal ([28801cb](https://github.com/ZeroGachis/.github/commit/28801cbc4a36319cae90d85cdf1c6f47e401cdb6))
* **dbtdoc:** Send dbtdocs to S3 to be serve on tech-portal ([a4327b1](https://github.com/ZeroGachis/.github/commit/a4327b1f210823f7427935366126e6b3e8a1c6f6))


### Miscellaneous Chores

* **workflow:** update security scan workflow to include scheduled runs ([82e5b46](https://github.com/ZeroGachis/.github/commit/82e5b46aadcf283891d6dc7ea27d4dc4701cd32e))

## [4.68.0](https://github.com/ZeroGachis/.github/compare/v4.67.5...v4.68.0) (2025-06-16)


### Features

* **dbt:** remove fail-fast parameter for gotoprod pr ([f31c4ff](https://github.com/ZeroGachis/.github/commit/f31c4ff9508d3e3adba52dc76102e41bdf4eec8b))

## [4.67.5](https://github.com/ZeroGachis/.github/compare/v4.67.4...v4.67.5) (2025-06-16)


### Miscellaneous Chores

* **docker:** run 'run-pytest' container as root to avoid issue with permissions file access on CI ([6dd3a8a](https://github.com/ZeroGachis/.github/commit/6dd3a8a693ce9a4e882f36ae30df43317fa67a71))

## [4.67.4](https://github.com/ZeroGachis/.github/compare/v4.67.3...v4.67.4) (2025-06-16)


### Bug Fixes

* condition on trivy sarif edit job ([5ceb704](https://github.com/ZeroGachis/.github/commit/5ceb7040378736322bd2e7ebb011fddb98d767ee))


### Miscellaneous Chores

* **deps:** update aquasecurity/trivy-action action to v0.31.0 ([9760d22](https://github.com/ZeroGachis/.github/commit/9760d22742b6658fa917167fe00650ce9075e8e1))
* **deps:** update aquasecurity/trivy-action action to v0.31.0 ([0e0518c](https://github.com/ZeroGachis/.github/commit/0e0518c63ae0cf2eb37cd3d5c062169ef7e54c3c))

## [4.67.3](https://github.com/ZeroGachis/.github/compare/v4.67.2...v4.67.3) (2025-06-10)


### Miscellaneous Chores

* **docker:** run container as root to avoid issue with permissions file access on CI ([53a8a73](https://github.com/ZeroGachis/.github/commit/53a8a7383a85af8757569540bcb2fa7aa6436086))

## [4.67.2](https://github.com/ZeroGachis/.github/compare/v4.67.1...v4.67.2) (2025-06-10)


### Miscellaneous Chores

* avoid to scan dockerfile (already done on build stage) ([a3cfa67](https://github.com/ZeroGachis/.github/commit/a3cfa6792e55f6fe509b8fff93eb71e34777eef3))


### Code Refactoring

* enhance security scan workflow to include separate scans for filesystem and configuration ([eb33cde](https://github.com/ZeroGachis/.github/commit/eb33cdea51d29a46d6433f217e61d4df132d5e02))

## [4.67.1](https://github.com/ZeroGachis/.github/compare/v4.67.0...v4.67.1) (2025-06-09)


### Bug Fixes

* update security scan result link format in workflow ([8e82389](https://github.com/ZeroGachis/.github/commit/8e823890ced27955fa1e7c1847d64fef7006b7fa))

## [4.67.0](https://github.com/ZeroGachis/.github/compare/v4.66.0...v4.67.0) (2025-06-09)


### Features

* add security scan workflow of repo files for pull requests ([fcfcecd](https://github.com/ZeroGachis/.github/commit/fcfcecdf29c5555126b3fba4385e2df29a7dee9e))


### Bug Fixes

* correct comment tag syntax in security scan workflow ([0c6d63a](https://github.com/ZeroGachis/.github/commit/0c6d63a0e3b61344ab0634641cd31fe3b36212f0))
* format JSON structure in security_scan_repo.properties.json for consistency ([4c28445](https://github.com/ZeroGachis/.github/commit/4c284454a0c9f157429564f90eb1f56b9dacbcdb))


### Miscellaneous Chores

* add pull request triggers to security scan workflow ([5390069](https://github.com/ZeroGachis/.github/commit/5390069bcee980ed775a1b70d03d0fa19361b2c0))
* add push triggers for additional branches in security scan workflow ([1633378](https://github.com/ZeroGachis/.github/commit/1633378848f86c2bbfd3c5a9053ddb3f120681dc))
* add push triggers for main, master, develop, tools, and release branches in security scan workflow ([43ea621](https://github.com/ZeroGachis/.github/commit/43ea6219ed02d32198f3b0f8338321feaa6e7c61))
* update category in security_scan_repo.properties.json from "Security" to "Code Scanning" ([2e77d70](https://github.com/ZeroGachis/.github/commit/2e77d709ec60740eccc07ed13d83391b1b05b051))
* update permissions in gotoprod-pr workflow to allow write access for contents and pull requests ([e4d2dc0](https://github.com/ZeroGachis/.github/commit/e4d2dc0b42df8762a9b966b3e7e88bcdd6e0bee0))

## [4.66.0](https://github.com/ZeroGachis/.github/compare/v4.65.0...v4.66.0) (2025-06-06)


### Features

* add security scan toggle to build-image workflow ([65681ff](https://github.com/ZeroGachis/.github/commit/65681ff64d7f3ed76eaf54057d00f43f6cbe048c))

## [4.65.0](https://github.com/ZeroGachis/.github/compare/v4.64.4...v4.65.0) (2025-06-06)


### Features

* add image name in trivy report ([82a4402](https://github.com/ZeroGachis/.github/commit/82a4402d7802a6ee78392c5a89e04a4e94995e28))
* add image name in trivy report ([fd058d2](https://github.com/ZeroGachis/.github/commit/fd058d2fa3b9d642a652fafb0f100e9366a42aaa))

## [4.64.4](https://github.com/ZeroGachis/.github/compare/v4.64.3...v4.64.4) (2025-06-02)


### Bug Fixes

* overwrite terraform artifact ([9e5c570](https://github.com/ZeroGachis/.github/commit/9e5c57073e672d1010bbc7467da96a67de6bd268))
* overwrite terraform artifact ([a5985fe](https://github.com/ZeroGachis/.github/commit/a5985fe72155923090e409732821357643a815ce))

## [4.64.3](https://github.com/ZeroGachis/.github/compare/v4.64.2...v4.64.3) (2025-06-02)


### Bug Fixes

* replace action ID by job ID ([cf0090c](https://github.com/ZeroGachis/.github/commit/cf0090ca2ff9b8c906e5860665bd544e700140bf))
* replace action ID by job ID ([7d36dcb](https://github.com/ZeroGachis/.github/commit/7d36dcb14e79e24f9426adec6312b658f77c7a13))

## [4.64.2](https://github.com/ZeroGachis/.github/compare/v4.64.1...v4.64.2) (2025-06-02)


### Bug Fixes

* enable unique id of artifact un mutliple tf run ([7560c7d](https://github.com/ZeroGachis/.github/commit/7560c7d2d8dc570132627bf41a4e2d41391ad591))
* enable unique id ofr artifact un mutliple tf run ([aaa1cc1](https://github.com/ZeroGachis/.github/commit/aaa1cc1c033182bb819dc585195c70a42d82a264))

## [4.64.1](https://github.com/ZeroGachis/.github/compare/v4.64.0...v4.64.1) (2025-05-27)


### Bug Fixes

* remove cache and use artifact ([8c9832e](https://github.com/ZeroGachis/.github/commit/8c9832e3ba6d533b232ecac0cf80744b474bc2f7))

## [4.64.0](https://github.com/ZeroGachis/.github/compare/v4.63.4...v4.64.0) (2025-05-27)


### Features

* create workflow to fetch one var from a tf remote state output ([c44ce2c](https://github.com/ZeroGachis/.github/commit/c44ce2c76f18562d0e2be1956d0f13f9cc730f62))
* upload output cache ([d43220e](https://github.com/ZeroGachis/.github/commit/d43220e37d2930e2bdc6ee016dfb0f877571331f))


### Bug Fixes

* dont print output var ([a3d71bd](https://github.com/ZeroGachis/.github/commit/a3d71bd03f9ac1bc5ac6b441fa30b703e512e0ae))


### Miscellaneous Chores

* better naming ([c8691fd](https://github.com/ZeroGachis/.github/commit/c8691fd9dae7b7bb0152da76b5d0cff5b142e442))
* **deps:** update dorny/test-reporter action to v2.1.0 ([2907b09](https://github.com/ZeroGachis/.github/commit/2907b09a3db57dfea443080c4be000349bd21d84))
* simpler implementation with just cache ([c8691fd](https://github.com/ZeroGachis/.github/commit/c8691fd9dae7b7bb0152da76b5d0cff5b142e442))

## [4.63.4](https://github.com/ZeroGachis/.github/compare/v4.63.3...v4.63.4) (2025-05-21)


### Bug Fixes

* add input var for tf version ([475e09e](https://github.com/ZeroGachis/.github/commit/475e09eef6ef5287281dd4b121c8b969d7f90eb7))
* add input var for tf version ([7e5b204](https://github.com/ZeroGachis/.github/commit/7e5b20440e55e9c711804678c5e0142fda65b3a4))

## [4.63.3](https://github.com/ZeroGachis/.github/compare/v4.63.2...v4.63.3) (2025-05-20)


### Bug Fixes

* fix poetry install dependancies ([a1efa5e](https://github.com/ZeroGachis/.github/commit/a1efa5e0c3ec38586d355aa6daaa6d97afa648c6))
* fix poetry install dependancies ([ef818dc](https://github.com/ZeroGachis/.github/commit/ef818dcfcb32b890b0322ab4ab7be99c7a00fc9e))

## [4.63.2](https://github.com/ZeroGachis/.github/compare/v4.63.1...v4.63.2) (2025-05-19)


### Bug Fixes

* **dbt:** split test and s3 upload workflows ([54ca340](https://github.com/ZeroGachis/.github/commit/54ca3408b52682c36d806b4987731aebee4791df))
* **dbt:** split test and s3 upload workflows ([bab67e9](https://github.com/ZeroGachis/.github/commit/bab67e97bade967778c331690a2c6b44bcd9ea42))


### Miscellaneous Chores

* add docs ([fed7198](https://github.com/ZeroGachis/.github/commit/fed71984169c04d8d74b812fb0cf06068e2227d6))

## [4.63.1](https://github.com/ZeroGachis/.github/compare/v4.63.0...v4.63.1) (2025-05-16)


### Bug Fixes

* **dbt workflow:** add DBT_PROFILES_DIR envvar ([c961240](https://github.com/ZeroGachis/.github/commit/c961240f428f4cd1d698a5d68647fdbde9640da2))
* **dbt workflow:** add DBT_PROFILES_DIR envvar ([3320bb0](https://github.com/ZeroGachis/.github/commit/3320bb01d38ffcf4cc0da707e6427be598d57f4c))

## [4.63.0](https://github.com/ZeroGachis/.github/compare/v4.62.1...v4.63.0) (2025-05-16)


### Features

* remove trivy scan for iac ([4a25dea](https://github.com/ZeroGachis/.github/commit/4a25dea2124086514ac851045529d2e31baf2535))
* remove trivy scan for iac ([6f59db1](https://github.com/ZeroGachis/.github/commit/6f59db18ff7f6a60053cd86e03908cc077ee9e5c))

## [4.62.1](https://github.com/ZeroGachis/.github/compare/v4.62.0...v4.62.1) (2025-05-16)


### Bug Fixes

* **dbt workflow:** remove hardcoded dbt project dir ([e7d5282](https://github.com/ZeroGachis/.github/commit/e7d5282cbe71bff2c7543f0bc820fae277052412))
* **dbt workflow:** remove hardcoded dbt project dir ([078310e](https://github.com/ZeroGachis/.github/commit/078310e6ccd3e8fdecb57318e3a04b8ead1e3371))

## [4.62.0](https://github.com/ZeroGachis/.github/compare/v4.61.0...v4.62.0) (2025-05-16)


### Features

* scan terraform code ([7f2ad35](https://github.com/ZeroGachis/.github/commit/7f2ad3582017503c42c8efab25c970e879ed6e7f))
* scan terraform code ([066f3fe](https://github.com/ZeroGachis/.github/commit/066f3febfba551ac3a02897a00a215ec4bc6ca5c))


### Miscellaneous Chores

* add run-dbt-tests workflow ([#224](https://github.com/ZeroGachis/.github/issues/224)) ([d93dd04](https://github.com/ZeroGachis/.github/commit/d93dd0430645b20472e4b4bc4eb8711238b42f93))
* start by a period of observation ([5528bf0](https://github.com/ZeroGachis/.github/commit/5528bf0f0dbc05b3e2ff09ba742d7d1a4c2ad4b0))

## [4.61.0](https://github.com/ZeroGachis/.github/compare/v4.60.2...v4.61.0) (2025-05-14)


### Features

* block all critical vuln ([a3c017c](https://github.com/ZeroGachis/.github/commit/a3c017ca66a82b670a950682b3409011dd235862))
* block all critical vuln ([cdaae37](https://github.com/ZeroGachis/.github/commit/cdaae37d4a9810cde545f9dd17d35794117bef0c))


### Documentation

* better comment ([e20ce6a](https://github.com/ZeroGachis/.github/commit/e20ce6aa4619ff749a1ca73a45fb92834f845b23))
* explain why format json is chosen ([a26043a](https://github.com/ZeroGachis/.github/commit/a26043ae6ac69b696a2c3b086d22be3ea4f86b28))


### Miscellaneous Chores

* change step name ([e90bb2a](https://github.com/ZeroGachis/.github/commit/e90bb2ad909b7deba45023acf835266de59d0791))
* move the blocking parts at the last position ([59318ae](https://github.com/ZeroGachis/.github/commit/59318aeb7da50b5bea5b1204160e5efb8d4f0052))
* try another output format to force not using sarif ([5dd111e](https://github.com/ZeroGachis/.github/commit/5dd111eb4586494fa332a595935fdd29a096359d))

## [4.60.2](https://github.com/ZeroGachis/.github/compare/v4.60.1...v4.60.2) (2025-05-13)


### Bug Fixes

* revert issue blocking ([797c198](https://github.com/ZeroGachis/.github/commit/797c1981c57705a8c7d8b1c7ce0c1791a5262555))
* revert issue blocking ([b9fbe70](https://github.com/ZeroGachis/.github/commit/b9fbe70842c589fd83c3915540f86d08ad174c0c))

## [4.60.1](https://github.com/ZeroGachis/.github/compare/v4.60.0...v4.60.1) (2025-05-13)


### Bug Fixes

* same id was used twice ([be1793a](https://github.com/ZeroGachis/.github/commit/be1793a7737d452416229bf7ca4bdad6856e2ad6))
* same id was used twice ([ec64ed8](https://github.com/ZeroGachis/.github/commit/ec64ed82e7df50cdcc9166d5f0e6bbe7564e5e7d))

## [4.60.0](https://github.com/ZeroGachis/.github/compare/v4.59.0...v4.60.0) (2025-05-13)


### Features

* block critical issues ([23f7806](https://github.com/ZeroGachis/.github/commit/23f78061cdf20cb071877c343bf57196e4250526))
* block critical issues ([a394490](https://github.com/ZeroGachis/.github/commit/a394490dcb0b4a33144106279478c56c6c4111ad))


### Documentation

* comment why we do 2 scans ([e60cc3f](https://github.com/ZeroGachis/.github/commit/e60cc3fd15eab03763bc79756ee95ebfd5046e4b))

## [4.59.0](https://github.com/ZeroGachis/.github/compare/v4.58.1...v4.59.0) (2025-05-12)


### Features

* add GIT_AUTh_TOKEN secret to ADD private repo in dockerfile ([1c52417](https://github.com/ZeroGachis/.github/commit/1c52417492a50b312953287ae0156ba155a168c1))
* add GIT_AUTh_TOKEN secret to ADD private repo in dockerfile ([c6ca53e](https://github.com/ZeroGachis/.github/commit/c6ca53e812eb1212ec89d323b5a86576daf8eab1))

## [4.58.1](https://github.com/ZeroGachis/.github/compare/v4.58.0...v4.58.1) (2025-05-06)


### Bug Fixes

* **gotoprod:** handle errors when requesting PR reviewers ([c2a2a39](https://github.com/ZeroGachis/.github/commit/c2a2a3916aed125389a2d09345d3c9b7be88e040))

## [4.58.0](https://github.com/ZeroGachis/.github/compare/v4.57.0...v4.58.0) (2025-05-06)


### Features

* **gotoprod:** enhance contributor identification for PR reviews ([522d8b5](https://github.com/ZeroGachis/.github/commit/522d8b5190d4a756edefd5e1edaebd9eb57ad863))

## [4.57.0](https://github.com/ZeroGachis/.github/compare/v4.56.3...v4.57.0) (2025-04-25)


### Features

* **tailscale:** cache binary to avoid issue on downloading package ([b598871](https://github.com/ZeroGachis/.github/commit/b598871b51187635b8d1f93ac8a2a626f3993f23))

## [4.56.3](https://github.com/ZeroGachis/.github/compare/v4.56.2...v4.56.3) (2025-04-21)


### Miscellaneous Chores

* **deps:** update aquasecurity/setup-trivy action to v0.2.3 ([#285](https://github.com/ZeroGachis/.github/issues/285)) ([9505e35](https://github.com/ZeroGachis/.github/commit/9505e35e5c218915405f8f09479fc41fd77847cc))

## [4.56.2](https://github.com/ZeroGachis/.github/compare/v4.56.1...v4.56.2) (2025-04-15)


### Bug Fixes

* correct syntax for disabling version increment check in Helm testing workflow ([effde3c](https://github.com/ZeroGachis/.github/commit/effde3c3a4f881c0e039680b852869c9192988a0))

## [4.56.1](https://github.com/ZeroGachis/.github/compare/v4.56.0...v4.56.1) (2025-04-15)


### Bug Fixes

* update Helm testing workflow to disable version increment check ([af05c01](https://github.com/ZeroGachis/.github/commit/af05c016428efbbd515fd0e813bfb4b91c2cad61))

## [4.56.0](https://github.com/ZeroGachis/.github/compare/v4.55.0...v4.56.0) (2025-04-15)


### Features

* add Helm testing workflow for chart validation ([a3cbc38](https://github.com/ZeroGachis/.github/commit/a3cbc3859dac2e388ed37d5c105311b4c0ec15cc))
* add Helm testing workflow for chart validation ([3c3dcb6](https://github.com/ZeroGachis/.github/commit/3c3dcb6b2afaafb190d49886308ad3e305fe7cfe))

## [4.55.0](https://github.com/ZeroGachis/.github/compare/v4.54.0...v4.55.0) (2025-04-11)


### Features

* active sarif by default ([68c5972](https://github.com/ZeroGachis/.github/commit/68c5972901334a64dc16b832beb73516e39849dd))
* active sarif by default ([e975d3a](https://github.com/ZeroGachis/.github/commit/e975d3a21f0bb1c421e51557e5e8e8353af3e61c))

## [4.54.0](https://github.com/ZeroGachis/.github/compare/v4.53.4...v4.54.0) (2025-04-08)


### Features

* Allow to disable code coverage comment in PR ([e2fe75a](https://github.com/ZeroGachis/.github/commit/e2fe75a830a38c411f9b0df2a4195ae0840759d8))

## [4.53.4](https://github.com/ZeroGachis/.github/compare/v4.53.3...v4.53.4) (2025-03-31)


### Miscellaneous Chores

* **deps:** update dorny/test-reporter action to v2 ([4c751aa](https://github.com/ZeroGachis/.github/commit/4c751aa424327fd3390b9839eb8e3911d08853e7))

## [4.53.3](https://github.com/ZeroGachis/.github/compare/v4.53.2...v4.53.3) (2025-03-31)


### Miscellaneous Chores

* **dotnet:** switch back publish workflow to ubuntu 22 ([18e6c25](https://github.com/ZeroGachis/.github/commit/18e6c25b4328e1b76de57e2ec025f201a87ad3d2))
* **dotnet:** switch back publish workflow to ubuntu 22 ([6ac58fd](https://github.com/ZeroGachis/.github/commit/6ac58fdfa1deae795406247befb433cb24de2da2))

## [4.53.2](https://github.com/ZeroGachis/.github/compare/v4.53.1...v4.53.2) (2025-03-31)


### Code Refactoring

* **workflow:** update NuGet commands to use dotnet CLI for package management ([ced4dea](https://github.com/ZeroGachis/.github/commit/ced4deae0b3b96ed9e1435a79aece0a60147bcb0))
* **workflow:** update NuGet commands to use dotnet CLI for package management ([ce99eb3](https://github.com/ZeroGachis/.github/commit/ce99eb3de35a371f29c93536ca033aa178c1ba44))

## [4.53.1](https://github.com/ZeroGachis/.github/compare/v4.53.0...v4.53.1) (2025-03-31)


### Bug Fixes

* **workflow:** reorder GitHub Packages login step for clarity ([66bed4f](https://github.com/ZeroGachis/.github/commit/66bed4f592010894fa36ac79a803694a964797d7))
* **workflow:** reorder GitHub Packages login step for clarity ([aa1dbde](https://github.com/ZeroGachis/.github/commit/aa1dbde3cc11babd01baa7f1a7c516409eb8f015))

## [4.53.0](https://github.com/ZeroGachis/.github/compare/v4.52.0...v4.53.0) (2025-03-28)


### Features

* **workflow:** add NuGet setup step for package publishing ([1fe8960](https://github.com/ZeroGachis/.github/commit/1fe8960271b038708dfac820dbb97d88a90a6f40))
* **workflow:** add NuGet setup step for package publishing ([2b2f7ae](https://github.com/ZeroGachis/.github/commit/2b2f7aedb1a1a9e10f460b69b90d0a929929d187))

## [4.52.0](https://github.com/ZeroGachis/.github/compare/v4.51.2...v4.52.0) (2025-03-20)


### Features

* **build-image:** enhance linter configuration and add Trivy support ([80a80e6](https://github.com/ZeroGachis/.github/commit/80a80e6f0d19f171c9fe9fa68742e05878bfc905))
* **build-image:** handle docker secret to avoid warning message about ARGs ([6e933d7](https://github.com/ZeroGachis/.github/commit/6e933d7b762c1a76387b087582862af46f0328f9))
* **build-image:** handle docker secret to avoid warning message about ARGs ([9d03a9b](https://github.com/ZeroGachis/.github/commit/9d03a9be6e6208222dfe0da38ce312d266147d1d))

## [4.51.2](https://github.com/ZeroGachis/.github/compare/v4.51.1...v4.51.2) (2025-03-18)


### Continuous Integration

* add perms to upload sarif ([c5ca00f](https://github.com/ZeroGachis/.github/commit/c5ca00f1bd07ab6476976b895c2324189b2bc8ba))

## [4.51.1](https://github.com/ZeroGachis/.github/compare/v4.51.0...v4.51.1) (2025-03-18)


### Miscellaneous Chores

* add permissions that are needed with CODEQL ([9c46c59](https://github.com/ZeroGachis/.github/commit/9c46c599ce39ca72f6401f01346870d3d8b0d98b))

## [4.51.0](https://github.com/ZeroGachis/.github/compare/v4.50.0...v4.51.0) (2025-03-18)


### Features

* add a parameter for trivy severity ([8b96745](https://github.com/ZeroGachis/.github/commit/8b9674545447956539e6f8c10dadcf3293485a58))

## [4.50.0](https://github.com/ZeroGachis/.github/compare/v4.49.0...v4.50.0) (2025-03-17)


### Features

* add high vuln level ([e6271f0](https://github.com/ZeroGachis/.github/commit/e6271f0b047bd110d1eaf3012b3b6d3c00f2bd0c))
* do not exit on error if vuln found (this is obviously temporary) ([899b27b](https://github.com/ZeroGachis/.github/commit/899b27b1d70529caeca215a7a7aaf0448e4bfefa))
* new trivy scanner ([19ea2d8](https://github.com/ZeroGachis/.github/commit/19ea2d8071cf450b5ccf0020466efcd941d8ec71))
* remove grype ([2f6b78b](https://github.com/ZeroGachis/.github/commit/2f6b78b8b048aa12cd7a4a4a073dabc9b3761b9e))
* use 0.3.0 thanks to [@nicolasbriere1](https://github.com/nicolasbriere1) ([00ffe9c](https://github.com/ZeroGachis/.github/commit/00ffe9c36c3a8f49fb45fba16b5012b57cffb721))


### Miscellaneous Chores

* activate sarif upload ([754d176](https://github.com/ZeroGachis/.github/commit/754d17684cba7cf59b7bf42f535846f6511836bd))

## [4.49.0](https://github.com/ZeroGachis/.github/compare/v4.48.2...v4.49.0) (2025-03-14)


### Features

* add parameter file ([9a2189d](https://github.com/ZeroGachis/.github/commit/9a2189d6ff5435a9be12e7cb83d07e6452edab19))
* add parameter file ([f8f5f70](https://github.com/ZeroGachis/.github/commit/f8f5f70b7e134c6a2e53eb4130849358c8e9a2da))

## [4.48.2](https://github.com/ZeroGachis/.github/compare/v4.48.1...v4.48.2) (2025-03-14)


### Miscellaneous Chores

* release 4.48.2 ([eecfa79](https://github.com/ZeroGachis/.github/commit/eecfa79af83b39d6fe5402e8dc58cce0731420ee))
* release 4.48.2 ([9701a06](https://github.com/ZeroGachis/.github/commit/9701a065048b84f1a3348005ce8711c5f474b803))


### Continuous Integration

* clean changelog to trigger the CI ([7b16e9e](https://github.com/ZeroGachis/.github/commit/7b16e9e08da0bb0e05d700f6669b7eebf929b678))
* clean changelog to trigger the CI ([57dcc9d](https://github.com/ZeroGachis/.github/commit/57dcc9dcd10fae84b8ac015ef439ce67c51c24f1))

## [4.48.1](https://github.com/ZeroGachis/.github/compare/v4.48.0...v4.48.1) (2025-03-14)


### Bug Fixes

* remove needs ([42f446f](https://github.com/ZeroGachis/.github/commit/42f446fdf8396e83cce1ba75b332062b9aa08c67))


## [4.48.0](https://github.com/ZeroGachis/.github/compare/v4.47.1...v4.48.0) (2025-03-14)


### Features

* add new parameter file ([46c8327](https://github.com/ZeroGachis/.github/commit/46c8327d80b6dd41de1055a43ebf2cc4ba31fd64))
* add new parameter file ([cf89939](https://github.com/ZeroGachis/.github/commit/cf8993967a06dc8d2b6f46f99105764c1c3c5661))
* make output of security scan configurable ([2b9e9b4](https://github.com/ZeroGachis/.github/commit/2b9e9b4c481a608ff437d8e966cc0a3bffb832af))
* make output of security scan configurable ([968912e](https://github.com/ZeroGachis/.github/commit/968912ea032077f96ed36353e28bd88126e55f32))


### Miscellaneous Chores

* add the upload step here ([1cb6482](https://github.com/ZeroGachis/.github/commit/1cb6482d68c5e9567745132ee387a61b37288c96))
* add the upload step here ([45d2dc9](https://github.com/ZeroGachis/.github/commit/45d2dc9376f76d162f0a3d317a8482fdc53061fd))

## [4.47.1](https://github.com/ZeroGachis/.github/compare/v4.47.0...v4.47.1) (2025-03-06)


### Bug Fixes

* **ci:** docker metadatas tags version ([5cf71e1](https://github.com/ZeroGachis/.github/commit/5cf71e1d51bad0f3db5ef04a58dee481022d80e5))

## [4.47.0](https://github.com/ZeroGachis/.github/compare/v4.46.0...v4.47.0) (2025-03-06)


### Features

* add GitHub Actions workflow for building and pushing Docker images to DockerHub ([af3ca88](https://github.com/ZeroGachis/.github/commit/af3ca88bba054508217a98e3232bb70222e85e8c))
* add GitHub Actions workflow for building and pushing Docker images to DockerHub ([6619358](https://github.com/ZeroGachis/.github/commit/66193587394a8a93db359107e79c23eae784a940))

## [4.46.0](https://github.com/ZeroGachis/.github/compare/v4.45.3...v4.46.0) (2025-02-20)


### Features

* add annotation for tests reports ([7199e80](https://github.com/ZeroGachis/.github/commit/7199e8012a1faf46dc311fd422c16f52d84d6277))
* add composite action for Xamarin build ([179e633](https://github.com/ZeroGachis/.github/commit/179e633c47fd79522d2f4e17e6d3bc8e3ed4ca74))
* add general xamarin build workflow ([76750e1](https://github.com/ZeroGachis/.github/commit/76750e129c68940553423a6638abcf430f7e2388))
* change test report action ([6234a90](https://github.com/ZeroGachis/.github/commit/6234a903f851e7e4915ccfd79e252415041d940f))


### Bug Fixes

* correct bad Github implementation ([d958f4b](https://github.com/ZeroGachis/.github/commit/d958f4b873c3ec98e3f044ef2ed4c8ee587a23fe))
* correct path for composite action ([6191310](https://github.com/ZeroGachis/.github/commit/619131040bddc616a5c3c871f5b848a973d30167))
* disable workflow files for Release Please ([6e229ae](https://github.com/ZeroGachis/.github/commit/6e229ae7605176ac628de6d00396393aaad5d1bc))
* replace checkout action ([e877e03](https://github.com/ZeroGachis/.github/commit/e877e03a49cf1c803b05dd913363a1788b8ae636))


### Miscellaneous Chores

* add condition for publish step ([ca854ad](https://github.com/ZeroGachis/.github/commit/ca854adaba1b360d689fe2d5e88f1c765c9552f3))
* add option to nuget pack cmd ([fe81d12](https://github.com/ZeroGachis/.github/commit/fe81d129aa24e7ffd40a184bb92e73bfea742ed9))
* defautl var for convenience ([916e5c7](https://github.com/ZeroGachis/.github/commit/916e5c75d22bc91984eb65db1e873acda8f5be20))
* update input params ([edec69b](https://github.com/ZeroGachis/.github/commit/edec69b8753a46a92e124d273503a961243fadfa))
* update release please to watch yml file ([a59367a](https://github.com/ZeroGachis/.github/commit/a59367a59f71b326e6bb9c342d7e40be3851a0cb))
* update test reporter version ([f358230](https://github.com/ZeroGachis/.github/commit/f358230b86bd9cce4fb4f314e6701d5a3220a5a7))

## [4.45.3](https://github.com/ZeroGachis/.github/compare/v4.45.2...v4.45.3) (2025-02-20)


### Miscellaneous Chores

* **security-scan:** add cache db ([a5bd3fc](https://github.com/ZeroGachis/.github/commit/a5bd3fcdc52dcc4b937ac30c57bad50002d7d40e))

## [4.45.2](https://github.com/ZeroGachis/.github/compare/v4.45.1...v4.45.2) (2025-02-20)


### Bug Fixes

* **build-image:** GH Token syntax ([9652852](https://github.com/ZeroGachis/.github/commit/9652852560b3e5fe6c61e0bfd8b1264235cc04e2))

## [4.45.1](https://github.com/ZeroGachis/.github/compare/v4.45.0...v4.45.1) (2025-02-20)


### Bug Fixes

* **terraform:** secret ([12fab60](https://github.com/ZeroGachis/.github/commit/12fab60fd78d61f1f314bc09e958b07f41edae24))

## [4.45.0](https://github.com/ZeroGachis/.github/compare/v4.44.1...v4.45.0) (2025-02-19)


### Features

* add image security scan to build image docker ci ([ab0409c](https://github.com/ZeroGachis/.github/commit/ab0409c74a9b1336a9e71d20de784325f66a9e1e))
* init hadolint in Build Image workflow ([02acdb4](https://github.com/ZeroGachis/.github/commit/02acdb42c92018b1743a4b408abce700fd0de53c))
* init slack notif workflow ([40b6ac6](https://github.com/ZeroGachis/.github/commit/40b6ac62fec905c8de114d84d742445baa3eece4))
* **slack:** add a workflow about github status ([8894111](https://github.com/ZeroGachis/.github/commit/88941110208bb9d5b8e738ea96c5b59213608322))


### Bug Fixes

* **dns-resolution:** replace retry step with check dns resolution before starting ([f18ebba](https://github.com/ZeroGachis/.github/commit/f18ebba9f231baaa04f6e5c2deb4228759399735))
* organization readme image ([0283919](https://github.com/ZeroGachis/.github/commit/0283919a11083155015bea37ea2c6bd30b9557b8))
* slack notif versionning issue ([49b84af](https://github.com/ZeroGachis/.github/commit/49b84afcafba3859588d7f7403b1793c9459317f))


### Documentation

* add documentation for all workflows ([ae4fda6](https://github.com/ZeroGachis/.github/commit/ae4fda69473136efa240e931d836c8652b7f61d2))


### Miscellaneous Chores

* delete useless workflows ([8f1b85d](https://github.com/ZeroGachis/.github/commit/8f1b85dfe1c181974327c94927b87a5dc03f3fd8))
* **dns:** improve dns resolution for build-image workflow ([6b93a95](https://github.com/ZeroGachis/.github/commit/6b93a95c68271c20b9b027f40cd9bcacd82f8fa8))
* **docs:** delete useless information on slack gha status doc ([2d4ed9f](https://github.com/ZeroGachis/.github/commit/2d4ed9fa5280d9b079c919a5afc3bdbccc40a9aa))

## [4.44.1](https://github.com/ZeroGachis/.github/compare/v4.44.0...v4.44.1) (2025-01-31)


### Miscellaneous Chores

* **argocd:** add timeout ([7961edc](https://github.com/ZeroGachis/.github/commit/7961edc4d1cd8fe76952ec472a878b92074742c3))

## [4.44.0](https://github.com/ZeroGachis/.github/compare/v4.43.4...v4.44.0) (2025-01-31)


### Features

* **argocd:** prune when sync ([5c2b4cc](https://github.com/ZeroGachis/.github/commit/5c2b4cc6e2cf08dc5abf7ab6f00c5ec7d82b003c))

## [4.43.4](https://github.com/ZeroGachis/.github/compare/v4.43.3...v4.43.4) (2025-01-31)


### Bug Fixes

* **k8s:** add echo of kube enabled var ([877200a](https://github.com/ZeroGachis/.github/commit/877200a5505bb4f3850f2b1d55640b4cc1c53fba))

## [4.43.3](https://github.com/ZeroGachis/.github/compare/v4.43.2...v4.43.3) (2025-01-31)


### Bug Fixes

* **k8s:** kube enable condition ([ad4be0b](https://github.com/ZeroGachis/.github/commit/ad4be0bbf3d1ebdaeeaf5e15fe31db322e4c2c12))

## [4.43.2](https://github.com/ZeroGachis/.github/compare/v4.43.1...v4.43.2) (2025-01-31)


### Miscellaneous Chores

* **dns_issue:** check domain and not url with nslookup ([9de290c](https://github.com/ZeroGachis/.github/commit/9de290c973e09c84e0e85ffbe155f4b59dc5f7c0))

## [4.43.1](https://github.com/ZeroGachis/.github/compare/v4.43.0...v4.43.1) (2025-01-31)


### Miscellaneous Chores

* **dns_issue:** increase dns resolution test to avoid issue ([ecff659](https://github.com/ZeroGachis/.github/commit/ecff6591a3d99af4d2ab8a81b6863924f0a1d7e4))

## [4.43.0](https://github.com/ZeroGachis/.github/compare/v4.42.0...v4.43.0) (2025-01-31)


### Features

* **kube:** create two new workflow to handle Kube in some environment but not other ([4cca859](https://github.com/ZeroGachis/.github/commit/4cca8598815ba431f1f8d9d7eb833d4722e1ae10))

## [4.42.0](https://github.com/ZeroGachis/.github/compare/v4.41.2...v4.42.0) (2025-01-29)


### Features

* **terraform:** load argocd token from vault ([6881d49](https://github.com/ZeroGachis/.github/commit/6881d49c28a9a384f2f29f2a4c11c3696830ec5a))

## [4.41.2](https://github.com/ZeroGachis/.github/compare/v4.41.1...v4.41.2) (2025-01-29)


### Bug Fixes

* **argocd:** simplify Vault retry  sync workflow ([583ba2c](https://github.com/ZeroGachis/.github/commit/583ba2c738cb1b358a756b90e5748e970fb5c888))

## [4.41.1](https://github.com/ZeroGachis/.github/compare/v4.41.0...v4.41.1) (2025-01-29)


### Bug Fixes

* **argocd:** missing vault id token permission in sync workflow ([b1ad76e](https://github.com/ZeroGachis/.github/commit/b1ad76eb4ffc2919e12b7d4f2b626c85fdb41d6f))

## [4.41.0](https://github.com/ZeroGachis/.github/compare/v4.40.8...v4.41.0) (2025-01-28)


### Features

* Add auto definition of ECR url ([b6d454b](https://github.com/ZeroGachis/.github/commit/b6d454b010e9a3bb11baccd6eecb1c1bd59287fb))
* add build args for aws login to docker build workflow ([64d27eb](https://github.com/ZeroGachis/.github/commit/64d27eba797e541ac944618dae3b9156f6356897))
* add capability to build from private ECR base image ([48c5d9e](https://github.com/ZeroGachis/.github/commit/48c5d9e12f0c8d2e63b1bae7c3340e488d731a57))
* add capability to customize ecr repo name ([ddd2ddb](https://github.com/ZeroGachis/.github/commit/ddd2ddb63e442e4fd78d77f33d61aa1a8769a166))
* add capability to handle other tag into push ecr workflow ([dc6fb64](https://github.com/ZeroGachis/.github/commit/dc6fb64a9192c99d55db6eadbfdbc8a6ebf99b9a))
* Add CodePush serverUrl option to use OTA proxy ([9b13631](https://github.com/ZeroGachis/.github/commit/9b13631477bbca57f5b9922b614a69c8cf3c4122))
* Add Configure AWS Credentials optionnal step ([d71fa65](https://github.com/ZeroGachis/.github/commit/d71fa6504f442cb460fae31d32dcc7fc9b31ba97))
* Add Container Structure Tests workflow ([5a6b755](https://github.com/ZeroGachis/.github/commit/5a6b755ea82129f787fcb127ed129ddeab48b06a))
* Add dedicated workflow to run pytest unit tests with coverage and test report ([ca6cee0](https://github.com/ZeroGachis/.github/commit/ca6cee0b6915f089cc5d39b9a163522ac1ac64d2))
* add Dockerfile linter workflow ([8472cf3](https://github.com/ZeroGachis/.github/commit/8472cf34d5bedb79b20f0af448321362f2b99913))
* add github release notes workflow ([5a55469](https://github.com/ZeroGachis/.github/commit/5a554691cae5f2f572a4d77c1b7d29a4e847bd5e))
* add hadolint report to PR comment ([bbfaed3](https://github.com/ZeroGachis/.github/commit/bbfaed3c821c17a6fea02d1c60add86175f05709))
* add latest tag to ECR ([521b2a9](https://github.com/ZeroGachis/.github/commit/521b2a986feba19f33d7b5dca6bb4ca1894ff10b))
* add python publish workflow ([1e67086](https://github.com/ZeroGachis/.github/commit/1e67086be915fed20e831e77427937367b68c4fc))
* add security scan image with Anchore ([1b8a4eb](https://github.com/ZeroGachis/.github/commit/1b8a4eb6d3eb7ac951cc5c2a1858f1bbe54bffd6))
* Allow passing a docker target ([ede6578](https://github.com/ZeroGachis/.github/commit/ede6578fd3095c6f14751d5735566d3dfb187f67))
* avoid some step in build apk in case of PR ([72168bd](https://github.com/ZeroGachis/.github/commit/72168bd41630ace4c42a4e08495036a80ff535bd))
* **build-image:** migrate to Github dynamic vault engine ([f837c5a](https://github.com/ZeroGachis/.github/commit/f837c5abf5873989f780458121e0d7fb98ebd5c4))
* disable Vault usage on ECR Push image flow ([4585ef6](https://github.com/ZeroGachis/.github/commit/4585ef66dc97c5edd22cd7a8be518202b766426e))
* **dotnet:** build workflow - push to github package ([281aa1c](https://github.com/ZeroGachis/.github/commit/281aa1c0248b59167304e38fbe00aa203b8c3ee4))
* **dotnet:** create build workflow ([82848a8](https://github.com/ZeroGachis/.github/commit/82848a8ce1b14c79f67cc287a456fd21f07d565a))
* **dotnet:** create publish workflow ([e67a05d](https://github.com/ZeroGachis/.github/commit/e67a05db717a15ce24f5fa9c26cb55997983c7da))
* **dotnet:** publish to public nuget registry option ([908bf1a](https://github.com/ZeroGachis/.github/commit/908bf1af7b683792e1d6e094506e252e5daeb4c0))
* **infracost:** init workflow ([ded1355](https://github.com/ZeroGachis/.github/commit/ded13554cc449782e0d0fa23b06f557442e55257))
* init argocd workflows ([3ccbfbd](https://github.com/ZeroGachis/.github/commit/3ccbfbd2a8193b6d171bde6f612423eb9b9e702d))
* **realease-please:** allow target branch specification ([84ef417](https://github.com/ZeroGachis/.github/commit/84ef4176012309de0493c986bc89ae1f12b2dcb7))
* **release-please:** add output for version number ([ad11e86](https://github.com/ZeroGachis/.github/commit/ad11e86c285cac9049fea7bf1b1473ff00cdd0b4))
* **release-please:** add output var for release created or not ([7027d1a](https://github.com/ZeroGachis/.github/commit/7027d1ae5cd17d383f7f1fd3ea68e7df2e585025))
* **release-please:** customize config and manifest file ([4219510](https://github.com/ZeroGachis/.github/commit/42195101758e6e1e58dca3d3553539e6f822f68b))
* **release-please:** customize release type ([4977712](https://github.com/ZeroGachis/.github/commit/4977712faf0be5af6c035be341e4bcec0e8ad508))
* **release-please:** make conditionnal major and minor tags ([c51e46e](https://github.com/ZeroGachis/.github/commit/c51e46ee2c25dbcfb728f8bee04d1433bb4d76de))
* **terraform-infracost:** add tfvars to trigger infracost pipeline ([4c38180](https://github.com/ZeroGachis/.github/commit/4c38180864a721178aafdcbe32700bee0243fba5))
* **terraform:** login to github to use private module hosted in ouy org ([7566198](https://github.com/ZeroGachis/.github/commit/7566198a64a08777dcf118d4c8c7e1eb54f13eb5))
* **terraform:** use dynamic token github generation with vault ([e0d4c5b](https://github.com/ZeroGachis/.github/commit/e0d4c5b9d6922935a9160c7291c0624bfca7980c))


### feature

* handle multiple aws region ([17cf4bb](https://github.com/ZeroGachis/.github/commit/17cf4bb076d53e5ceea9441ef721a66a75d99860))


### Bug Fixes

* (release-please): wrong step order to use config file ([017b1fa](https://github.com/ZeroGachis/.github/commit/017b1fa2a101fe9fc51bc32035b56f1d3c7733a1))
* Add missing permission to publish report ([5dd1e53](https://github.com/ZeroGachis/.github/commit/5dd1e532af1c6017de129052137be0a0150c8de8))
* add output for push ecr ([03ae984](https://github.com/ZeroGachis/.github/commit/03ae98424d3f51b34b9ec98c2a9ad8188c7da063))
* argocd typo ([cf68ccc](https://github.com/ZeroGachis/.github/commit/cf68cccb30e7d5c548faa76903fe6a54d9426619))
* argocd typo ([cc19ea4](https://github.com/ZeroGachis/.github/commit/cc19ea4664403a3b2b844bb6fa55dfa2b2cb98e9))
* **argocd:** use homebrew to install cli ([c1a6759](https://github.com/ZeroGachis/.github/commit/c1a6759e6bb38a79f2c09ec26d6f212561bd69c7))
* build failed when vault is disable ([79605a9](https://github.com/ZeroGachis/.github/commit/79605a95fc246d6ed02323443acf1926361fe0ff))
* build image aws only readonly ([b51c996](https://github.com/ZeroGachis/.github/commit/b51c996c394e7b209bda47d1a04b41454134f974))
* build image workflow - add domain owner ([7be8d66](https://github.com/ZeroGachis/.github/commit/7be8d662c31ee71cb6c1f733d45e2eef8573f927))
* build workflow - enable aws creds outputs vars ([00418e3](https://github.com/ZeroGachis/.github/commit/00418e375ae00ec986260318dd2f739fa65cc4dd))
* build x temp version ([1d5bd19](https://github.com/ZeroGachis/.github/commit/1d5bd19efa1132c5b0e8c37ae56e4fe8797e4858))
* catalog info ([f89940d](https://github.com/ZeroGachis/.github/commit/f89940de996ce09be5f540e9447b74d4dc90898c))
* catalog-info yaml ([214b2d4](https://github.com/ZeroGachis/.github/commit/214b2d4ccb7d4efbbe21605a498d4c66134632cf))
* categories of template workflow ([3371390](https://github.com/ZeroGachis/.github/commit/33713908a88d3e452ab9f5aa37f75ade446d4175))
* codepush ci ([c934195](https://github.com/ZeroGachis/.github/commit/c934195501fcdd982b6894b4bb7ecdf85ea8f257))
* create APK if condition issue ([73a9ae1](https://github.com/ZeroGachis/.github/commit/73a9ae18c203c0e7c11001a45e523d6e69723e24))
* delete test-report hadolint ([529e19b](https://github.com/ZeroGachis/.github/commit/529e19b33ffe9d24e12c29e7fd1f658eb2ccff3c))
* disable auto latest label ([2b0cd1e](https://github.com/ZeroGachis/.github/commit/2b0cd1ed871d7173cf740b967ad598a60d8925e6))
* **dotnet:** dotnet pack command without suffix failed ([d7dc944](https://github.com/ZeroGachis/.github/commit/d7dc944513987f4ea3b862ffe0a252a8b4190fa8))
* **dotnet:** dotnet pack command without suffix failed ([846b02e](https://github.com/ZeroGachis/.github/commit/846b02ebbcf0065c8c0acd9a9da777970df8ec03))
* **emergency:** increase retry and timeout. Pray for this :pray: ([c546fb9](https://github.com/ZeroGachis/.github/commit/c546fb90954d7f078b0ae56e706f3c1fedddf615))
* github secret variable interpolation ([a77f150](https://github.com/ZeroGachis/.github/commit/a77f15053533575c45c804c0315021dd48cf0c37))
* hadolint severity level and report trigger ([fa32491](https://github.com/ZeroGachis/.github/commit/fa32491c6a21590da840a2a78f332939efe27a52))
* increase delay and retry count ([950aca7](https://github.com/ZeroGachis/.github/commit/950aca7bd5379a53c5f5115f5bd8a957022be588))
* linter report file issue ([7cde3a6](https://github.com/ZeroGachis/.github/commit/7cde3a62ac86c6a8d85a2e25397e52ab860d7675))
* missing argocd token env var ([4802f67](https://github.com/ZeroGachis/.github/commit/4802f67428d856ddc4834215fa9460444b50ddba))
* missing argocd token secret var ([42c8f87](https://github.com/ZeroGachis/.github/commit/42c8f87c1deb57fa5b4494049b2707c4c7bb28ea))
* missing argocd token secret var ([00ac8f6](https://github.com/ZeroGachis/.github/commit/00ac8f6eb69d9899e69848257760b3fb90e9f12c))
* missing docker tag command ([b30b90e](https://github.com/ZeroGachis/.github/commit/b30b90e89dd0cb717fab4800941ebbab5d7fc986))
* naming of template workflow ([40456ae](https://github.com/ZeroGachis/.github/commit/40456ae22ee50fae6417737b64ee8255c6e59c60))
* **release-please:** add output for version number ([c8c82c0](https://github.com/ZeroGachis/.github/commit/c8c82c054877c80e803f9025084997419d236622))
* **release-please:** add output for version number ([1d2b138](https://github.com/ZeroGachis/.github/commit/1d2b138691ffec85a29c65210b23928fb4f8b53a))
* **release-please:** creation of major tag condition ([bec703b](https://github.com/ZeroGachis/.github/commit/bec703bc3c1b2054f0bad4bd551530a12f541ee1))
* **release-please:** creation of major tag condition  2 ([e99f4b0](https://github.com/ZeroGachis/.github/commit/e99f4b00af4994597ca64025c0fc2905fdc71efd))
* **release-please:** creation of major tag condition  3 ([9f76492](https://github.com/ZeroGachis/.github/commit/9f764922c82f699f56ed11536dc362fe2e21c224))
* **release-please:** creation of major tag condition  4 ([601b27b](https://github.com/ZeroGachis/.github/commit/601b27b0ca1d9c8961b19ff3270d0633f89cbd5a))
* **release-please:** creation of major tag condition  5 ([58fd0e9](https://github.com/ZeroGachis/.github/commit/58fd0e9120fe5625be1c0f98040634c0595797cf))
* **release-please:** creation of major tag condition  6 ([526c641](https://github.com/ZeroGachis/.github/commit/526c641a15ccb8842fc3dbe0bb19100a62cd0b1f))
* **release-please:** don't set terraform_module by default ([6c68bf4](https://github.com/ZeroGachis/.github/commit/6c68bf4202b354a4e8c64eb212689dd9d74bdaf8))
* **release-please:** don't set terraform_module by default  part 2 ([bfad19d](https://github.com/ZeroGachis/.github/commit/bfad19dd7f220a51c06f70af6f8352d19a723ae0))
* **release-please:** fix boolean interpretation inside github workflow ([6e19306](https://github.com/ZeroGachis/.github/commit/6e193069d554deab6e33351de36697a4ac643245))
* **release-please:** fix boolean interpretation inside github workflow  2 ([a0cee5a](https://github.com/ZeroGachis/.github/commit/a0cee5a4497c376403fd19459a448684af4f09ca))
* **release-please:** fix boolean interpretation inside github workflow  3 ([1b2c126](https://github.com/ZeroGachis/.github/commit/1b2c12657be7a48e1e809d0ca1fbfc7df5e24653))
* **release-please:** manifest default filename ([3d8018b](https://github.com/ZeroGachis/.github/commit/3d8018be949f59908a13935bb1499eadae84bc41))
* **run-pytest:** Allow to fetch built docker image from ghcr.io ([a26d453](https://github.com/ZeroGachis/.github/commit/a26d4538f3c20e4af08ee629e234a091d1fc7fb3))
* **run-pytest:** Another try ([0158857](https://github.com/ZeroGachis/.github/commit/015885777a7404fc9853e9032968b6c97fc3e30e))
* **run-pytest:** Do not publish PR comment when build is not triggered from a PR ([00316ed](https://github.com/ZeroGachis/.github/commit/00316edd8d1b9d320daa141f4d199a5e81b14fa0))
* **run-pytest:** Do not use 'github.event.workflow_run.event' which seems never triggered ([7d97719](https://github.com/ZeroGachis/.github/commit/7d97719eedcf2141b20afd77274513b8ee61894b))
* **run-pytest:** Make the code and the .coverage file accessible in the current workdir ([e85b324](https://github.com/ZeroGachis/.github/commit/e85b324d30dcca8e2c9a44f43e1f113eb10079bd))
* **run-pytest:** Provide the correct path to .coverage file ([af57365](https://github.com/ZeroGachis/.github/commit/af57365ea257b21f59a4259ff2cee416878e2f54))
* **run-pytest:** Remove unecessary input 'run_command' ([1ca9210](https://github.com/ZeroGachis/.github/commit/1ca9210139dbbf6d6f2a60b8de6460ad44475a06))
* **run-pytest:** setup python-coverage-comment-action coverage path ([bb87d10](https://github.com/ZeroGachis/.github/commit/bb87d1039e7bf20b4455d1032afe2faad164fc1e))
* **run-pytest:** share code coverage result file between the docker container and the ci host machine ([7440a9a](https://github.com/ZeroGachis/.github/commit/7440a9a9ef3d11f4241bbddd459ddf35d111d0aa))
* set trigger for pr comment ([61333f3](https://github.com/ZeroGachis/.github/commit/61333f3024ebf43cbb1fe9275db2af92732cecc4))
* switch folder of template workflow properties ([39d8006](https://github.com/ZeroGachis/.github/commit/39d80066c4a9f39a268e7bed43a0fe7b19b01eeb))
* syntax issue on create apk artifact workflow ([9202fec](https://github.com/ZeroGachis/.github/commit/9202fec4959e58f50fb03c08c294f12571ad8016))
* **template-workflow:** typo in extension file name ([81dbebd](https://github.com/ZeroGachis/.github/commit/81dbebdaf4233031b0f3909e58b16e4f3cc422c5))
* Temporary fix BuildX version ([1e0af30](https://github.com/ZeroGachis/.github/commit/1e0af3040f856792874186caaa8978ae22f63fc0))
* **terrafom:** syntax issue when input/vault_secrets is not empty ([86268d8](https://github.com/ZeroGachis/.github/commit/86268d86189e4961011385147fb193f43901a90b))
* terraform workflows - duplicate bucket variable ([5234e47](https://github.com/ZeroGachis/.github/commit/5234e47bb8b14cab8024f53cc761a91bf8df3f18))
* **terraform:** condition for login to private github org ([9118e67](https://github.com/ZeroGachis/.github/commit/9118e67c2ae5b5004b6ea0842d0e293666c9cbf6))
* **terraform:** extra step ([b51c3f5](https://github.com/ZeroGachis/.github/commit/b51c3f5bf1063fb94e5950dda9708b8b84407f51))
* **terraform:** inverse validate and workspace step in CI to avoid some resolution issue ([5d22723](https://github.com/ZeroGachis/.github/commit/5d2272394dfdcaf66380902a04740cbdab0340c9))
* **terraform:** issue when workspace doesn't exist ([fb024ca](https://github.com/ZeroGachis/.github/commit/fb024ca47bfaad62a8dae200681f67db3c764979))
* variabilize bucket for keystore ([755d585](https://github.com/ZeroGachis/.github/commit/755d585db531c42e76228e5c5c1ed92a0f4c867a))
* vault action retry to avoid dns issue ([47d2708](https://github.com/ZeroGachis/.github/commit/47d270860e70ceae773b37ecad8a80972779d969))
* vault url not required anymore ([0b47629](https://github.com/ZeroGachis/.github/commit/0b47629814c7656e0a23ddb93cf4a12f77df7722))
* vault url required 2 ([9d05375](https://github.com/ZeroGachis/.github/commit/9d05375d70c3c9058393c8b96a8f8f61ba9243c5))


### Miscellaneous Chores

* add Cache to APK build workflow ([e70ec7d](https://github.com/ZeroGachis/.github/commit/e70ec7dc43240cc21d1edab4acc22a045aba8d34))
* add capability to log to default ecr registry ([99c3b9a](https://github.com/ZeroGachis/.github/commit/99c3b9a7716a30b04a02cd26964ebf9f64c31149))
* add CODEOWNERS file ([7cc5646](https://github.com/ZeroGachis/.github/commit/7cc56468494192ee6bf551d21afa6f2c8a2be505))
* add env input to publish bundle workflow ([8ba08b0](https://github.com/ZeroGachis/.github/commit/8ba08b0f64c4fd269f5b0e7ffa19e9550575bba2))
* add env input to publish s3 workflow ([e7d4d3f](https://github.com/ZeroGachis/.github/commit/e7d4d3f6e0d2ff52ef19ec153dabcd469f5b1fde))
* Add renovate conf ([ba99a03](https://github.com/ZeroGachis/.github/commit/ba99a035d6009d948736823e93c39e88a5cff6b8))
* autorelease .github repo ([99a4b43](https://github.com/ZeroGachis/.github/commit/99a4b4398c97919ad4db1bf48b92c75e2ce5dd5a))
* **config:** migrate config renovate.json ([4e900fa](https://github.com/ZeroGachis/.github/commit/4e900fad3e150ccbda85a8ff5cdffa8eb1819f8c))
* **deps:** bump anchore/scan-action from 3 to 4 ([79cad7b](https://github.com/ZeroGachis/.github/commit/79cad7b5c68b36a602263b02512c6dbd1eace8ed))
* **deps:** bump aws-actions/aws-secretsmanager-get-secrets from 1 to 2 ([0393950](https://github.com/ZeroGachis/.github/commit/03939500b15e097064b06823575497eb47bee924))
* **deps:** bump docker/build-push-action from 5 to 6 ([6f96c62](https://github.com/ZeroGachis/.github/commit/6f96c62d01ca3876c4a3cb013370a4b9922248d9))
* **deps:** bump dorny/test-reporter from 1.8.0 to 1.9.0 ([d774e0e](https://github.com/ZeroGachis/.github/commit/d774e0eb61e277da8dc182a2c8f3702175243fdf))
* **deps:** bump dorny/test-reporter from 1.9.0 to 1.9.1 ([35d13ca](https://github.com/ZeroGachis/.github/commit/35d13ca3c9b5d1213493066d4f515dfb64492ea7))
* **deps:** bump gradle/wrapper-validation-action from 1 to 2 ([f59417c](https://github.com/ZeroGachis/.github/commit/f59417cd0c3a49820b59e3dd7a19faa0ca80b51d))
* **deps:** bump gradle/wrapper-validation-action from 2 to 3 ([3937ec8](https://github.com/ZeroGachis/.github/commit/3937ec84d0bf0a422e853777fb3b98c59d05355a))
* **deps:** bump softprops/action-gh-release from 1 to 2 ([13333b3](https://github.com/ZeroGachis/.github/commit/13333b38900272b4f0c9fae6d9df5a5ad5675da1))
* **deps:** update actions/github-script action to v7 ([6d449af](https://github.com/ZeroGachis/.github/commit/6d449afa1e62acb4f77a2c2274e5b71c41376f65))
* **deps:** update anchore/scan-action action to v5 ([8da2d6d](https://github.com/ZeroGachis/.github/commit/8da2d6d33e8ab12ae209962ace96533087942a46))
* **deps:** update anchore/scan-action action to v6 ([39a7708](https://github.com/ZeroGachis/.github/commit/39a7708933a3de0f90385fb2bbd220d2a508df06))
* **deps:** update tailscale/github-action action to v3 ([cb1e041](https://github.com/ZeroGachis/.github/commit/cb1e041f5600982e8c352f47ca77166df943e30f))
* **deps:** update zerogachis/soti-action-uploader action to v2 ([876dce0](https://github.com/ZeroGachis/.github/commit/876dce038f3f10ba12cde15e00b865237d6c53b1))
* **dotnet:** allow to customize env name for publish workflow ([a80fef7](https://github.com/ZeroGachis/.github/commit/a80fef7c1579434658d0fd4e1e0295969a8e95ea))
* **dotnet:** useless package-to-upload var ([e40362a](https://github.com/ZeroGachis/.github/commit/e40362a66621ebe467a05e641dafff6b8a413d09))
* get last version of buildx ([fb5afc4](https://github.com/ZeroGachis/.github/commit/fb5afc4bc2c80e5ce94ca384488c8a567b280e5a))
* handle multiple regions for terraform backend and aws secrets default ([ebae53b](https://github.com/ZeroGachis/.github/commit/ebae53b26e58c558bd8ee675f0b5878bfdd5dd6e))
* increase sleep time for vault dns issue ([8ba01f1](https://github.com/ZeroGachis/.github/commit/8ba01f158e0fcc964f52835fa6d4c0ce86921e49))
* init catalog-info.yaml ([396111f](https://github.com/ZeroGachis/.github/commit/396111f19337d2f8aa275cb68781a9a5eb587bd3))
* **main:** release 4.25.0 ([f551ee6](https://github.com/ZeroGachis/.github/commit/f551ee6cecb3d7673c8f2ea7726db7ea3a73a612))
* **main:** release 4.26.0 ([2d9d817](https://github.com/ZeroGachis/.github/commit/2d9d8176fd8c4dadf3397fd2375d952b1fde627d))
* **main:** release 4.26.1 ([5320ec1](https://github.com/ZeroGachis/.github/commit/5320ec130c29154acd4f5d5c94ba47c93fe719ad))
* **main:** release 4.26.2 ([1314ea4](https://github.com/ZeroGachis/.github/commit/1314ea41aca18da9f06dbb3ad61e86887e634afd))
* **main:** release 4.27.0 ([5476192](https://github.com/ZeroGachis/.github/commit/5476192ff968730867379755070839b5331a2c21))
* **main:** release 4.27.1 ([898765e](https://github.com/ZeroGachis/.github/commit/898765e357ccda32d700f181ac0bf96636c43952))
* **main:** release 4.27.2 ([d31f7b4](https://github.com/ZeroGachis/.github/commit/d31f7b47990b35c6482d5e875345b6035adc7380))
* **main:** release 4.27.3 ([dcff331](https://github.com/ZeroGachis/.github/commit/dcff33197e35f26cc5715c17913182689dc06200))
* **main:** release 4.28.0 ([c729f17](https://github.com/ZeroGachis/.github/commit/c729f17fd42e645a61f4b2bf71ac4ee5f160a100))
* **main:** release 4.29.0 ([829ce38](https://github.com/ZeroGachis/.github/commit/829ce38c6a2cee1f57e3055476a5ea51dd463bc0))
* **main:** release 4.29.1 ([f74417f](https://github.com/ZeroGachis/.github/commit/f74417f9bf74455da7a3fa8637e9eb32be894e86))
* **main:** release 4.30.0 ([6055b74](https://github.com/ZeroGachis/.github/commit/6055b749a47627d2438a1b247ed734e3c955b314))
* **main:** release 4.31.0 ([42ae178](https://github.com/ZeroGachis/.github/commit/42ae178646fa53af27fe356de694f196bddb5158))
* **main:** release 4.31.1 ([48c3c52](https://github.com/ZeroGachis/.github/commit/48c3c5210528d3cf53b938368d15f87107a5f2e8))
* **main:** release 4.31.10 ([7e9387b](https://github.com/ZeroGachis/.github/commit/7e9387b0ade4bc375794d806f9953ac2bffe817f))
* **main:** release 4.31.2 ([a484213](https://github.com/ZeroGachis/.github/commit/a484213271507cd11059684a77c40e05d6899907))
* **main:** release 4.31.3 ([7e9ce0f](https://github.com/ZeroGachis/.github/commit/7e9ce0f7bf075d96c8973382ac975013b4bd37cd))
* **main:** release 4.31.4 ([c014951](https://github.com/ZeroGachis/.github/commit/c01495163ae89d95f824aaabb0c2a63c54ad1461))
* **main:** release 4.31.5 ([3f0775e](https://github.com/ZeroGachis/.github/commit/3f0775ecd5ab7b9b69854f27367df7de0319cad5))
* **main:** release 4.31.6 ([fc808d0](https://github.com/ZeroGachis/.github/commit/fc808d0221becc4922049fb339892ef0edaa765f))
* **main:** release 4.31.7 ([a45f123](https://github.com/ZeroGachis/.github/commit/a45f123cef20741e4ee7ea650fa2df156d20c688))
* **main:** release 4.31.8 ([1a5d4e4](https://github.com/ZeroGachis/.github/commit/1a5d4e4d61eca5ff24bebaae30b1644cd9324b3c))
* **main:** release 4.31.9 ([ac5f645](https://github.com/ZeroGachis/.github/commit/ac5f64500c615e3b5f8c9ecb7621e3226805ba82))
* **main:** release 4.32.0 ([428bc5e](https://github.com/ZeroGachis/.github/commit/428bc5ea27c63ae8cdd5fb9df84d293a1e8dd5f7))
* **main:** release 4.33.0 ([373f802](https://github.com/ZeroGachis/.github/commit/373f802dc3323a08b8d7106a24b56cb3d0e253c6))
* **main:** release 4.33.1 ([2454c71](https://github.com/ZeroGachis/.github/commit/2454c7191dad250fa263a7798139a3b1e1104014))
* **main:** release 4.33.2 ([9d47a90](https://github.com/ZeroGachis/.github/commit/9d47a906bd70df90daf1f75ffb92da65ed420e8b))
* **main:** release 4.34.0 ([479907d](https://github.com/ZeroGachis/.github/commit/479907df53a30e16d1ae8be3460d57df637e3b7a))
* **main:** release 4.34.1 ([876c372](https://github.com/ZeroGachis/.github/commit/876c372d3d5194c7b7b94fdae8d20dff78b71f6b))
* **main:** release 4.34.2 ([91644fe](https://github.com/ZeroGachis/.github/commit/91644fe8d28f520d701730ddde1cb73265ce2793))
* **main:** release 4.34.3 ([8629233](https://github.com/ZeroGachis/.github/commit/8629233434cc28cb6cb8773cfbaef460d596955a))
* **main:** release 4.34.4 ([0247556](https://github.com/ZeroGachis/.github/commit/0247556bbeccb7a2838ba2c833a2a64908854a02))
* **main:** release 4.35.0 ([87ef67a](https://github.com/ZeroGachis/.github/commit/87ef67aa29f80537670de0c7497c0092beaaa8dd))
* **main:** release 4.35.1 ([a64f5be](https://github.com/ZeroGachis/.github/commit/a64f5bef1e1d5b6d62c3d94b0664e0c1117ad876))
* **main:** release 4.36.0 ([725b588](https://github.com/ZeroGachis/.github/commit/725b58897b7c323d58015094be7d86a8c1164b6e))
* **main:** release 4.36.1 ([c7bd448](https://github.com/ZeroGachis/.github/commit/c7bd448ef4f587352b304c87ca8127cb11473acc))
* **main:** release 4.36.10 ([f405e3e](https://github.com/ZeroGachis/.github/commit/f405e3e4efd3155ad5bee1083f3f2ab50553d79b))
* **main:** release 4.36.11 ([2a877f2](https://github.com/ZeroGachis/.github/commit/2a877f28db10bddcbbbc581816e2632f00efc6eb))
* **main:** release 4.36.2 ([26b0979](https://github.com/ZeroGachis/.github/commit/26b0979c0feb419044f4829a2ac58b0a96d0d4ff))
* **main:** release 4.36.3 ([336608d](https://github.com/ZeroGachis/.github/commit/336608d6b1e445d8b1fb146c557328cbdf48762c))
* **main:** release 4.36.4 ([54c7d06](https://github.com/ZeroGachis/.github/commit/54c7d0633dc151c11b3dd641f7a8b549072ae10e))
* **main:** release 4.36.5 ([f824d3c](https://github.com/ZeroGachis/.github/commit/f824d3c18336a9c0bd774381e560a5df89069679))
* **main:** release 4.36.6 ([f32a97a](https://github.com/ZeroGachis/.github/commit/f32a97a26d8b495c750bc6e58e6f8e4992859580))
* **main:** release 4.36.7 ([6a4cd29](https://github.com/ZeroGachis/.github/commit/6a4cd29eb9864e669469bb64cdfc7be5fd3bd18d))
* **main:** release 4.36.8 ([6a16072](https://github.com/ZeroGachis/.github/commit/6a16072e4673d6ccad972633e8388a0b6a607c89))
* **main:** release 4.36.9 ([063de85](https://github.com/ZeroGachis/.github/commit/063de854219ca32864d47ae609136f596d7e1c8e))
* **main:** release 4.37.0 ([476faef](https://github.com/ZeroGachis/.github/commit/476faef3c22c528084c14b2bd19ef26a36684087))
* **main:** release 4.37.1 ([14fc5a0](https://github.com/ZeroGachis/.github/commit/14fc5a0f4f7018fd337e35cab4628b64751d9901))
* **main:** release 4.38.0 ([cf28276](https://github.com/ZeroGachis/.github/commit/cf2827656931f64d2c3cbe647931534095638d1b))
* **main:** release 4.38.1 ([d9932cc](https://github.com/ZeroGachis/.github/commit/d9932cc12693fe68d2eb3a30a5a48af146f5b424))
* **main:** release 4.38.2 ([fa3b592](https://github.com/ZeroGachis/.github/commit/fa3b59229e2ceb07a1a3c253cac6f8b32f759254))
* **main:** release 4.38.3 ([884d90d](https://github.com/ZeroGachis/.github/commit/884d90db7f4f73236dd5c6631589e2120f1df4b7))
* **main:** release 4.39.0 ([4f7a9aa](https://github.com/ZeroGachis/.github/commit/4f7a9aa7e34748d33f1507d6b39cbf69d466a85b))
* **main:** release 4.39.1 ([50ed905](https://github.com/ZeroGachis/.github/commit/50ed9051a2380da7a0ba9ab9b586dfac9e790231))
* **main:** release 4.39.2 ([7a9c22a](https://github.com/ZeroGachis/.github/commit/7a9c22a0ea2f905795b4ace304604d51f5b08070))
* **main:** release 4.39.3 ([1b672a5](https://github.com/ZeroGachis/.github/commit/1b672a50d3acdf7c2438f3c6079e607e5c76f525))
* **main:** release 4.40.0 ([ed555a2](https://github.com/ZeroGachis/.github/commit/ed555a2bb8d5a6f3ce4ad65f8fac7c812d8aae87))
* **main:** release 4.40.1 ([d2c1454](https://github.com/ZeroGachis/.github/commit/d2c1454c0d37d3868b3412024dd20867a03ab718))
* **main:** release 4.40.2 ([fb9054a](https://github.com/ZeroGachis/.github/commit/fb9054a7d5bae5ebee560ebcd45be316b60b31e6))
* **main:** release 4.40.3 ([718d084](https://github.com/ZeroGachis/.github/commit/718d0844669c5aa5ce3b35480335cc87ddcd4088))
* **main:** release 4.40.4 ([a0a6f77](https://github.com/ZeroGachis/.github/commit/a0a6f7722a80d95e0f593a9a1f221b0cf4f122c1))
* **main:** release 4.40.5 ([e22e64a](https://github.com/ZeroGachis/.github/commit/e22e64a9265d9481ca4d2f7cf5a15f10c08748d4))
* **main:** release 4.40.6 ([6e7bc8b](https://github.com/ZeroGachis/.github/commit/6e7bc8be05b0b303667e5cc01b1c13642423c419))
* **main:** release 4.40.7 ([781d3ef](https://github.com/ZeroGachis/.github/commit/781d3ef920efcc484ac4b51f716eea1804bb55bb))
* **main:** release 4.40.8 ([c5292d6](https://github.com/ZeroGachis/.github/commit/c5292d62aeff78f8be2c843ee4c4adc2b9c3bd8d))
* migrate Release system to ReleasePlease ([473dd97](https://github.com/ZeroGachis/.github/commit/473dd97c1a446a82bcdb97b79e0e3b15b22c2ab0))
* only display failed tests ([16150ba](https://github.com/ZeroGachis/.github/commit/16150ba2402445be8d376aa1bff54334735471a3))
* remove dependabot conf ([c8da77f](https://github.com/ZeroGachis/.github/commit/c8da77ffd320e7d0114a00ad18bac762c013ccbc))
* rename create apk workflow ([13372b1](https://github.com/ZeroGachis/.github/commit/13372b15dd675fd936a472f16287ecaf82ecddcc))
* rename VAULT_URL to be compliant with terraform vault provider ([ed8f9d7](https://github.com/ZeroGachis/.github/commit/ed8f9d79f0ccbbe13d3d83a6a4beac60d5784fd2))
* store argocd token into vault ([a3ac3d5](https://github.com/ZeroGachis/.github/commit/a3ac3d51a196fd335939add25dabf7c235a33ba2))
* terraform - add aditional_aws_secrets ([e746c7a](https://github.com/ZeroGachis/.github/commit/e746c7adf5fd9ab9b15cbf4ff1e30419d8eccb3d))
* Update CI smartapp to respect distributed arch ([b4a7685](https://github.com/ZeroGachis/.github/commit/b4a76851d8a33609c10f0a80c5f90be29cc29584))
* update CODEOWNERS ([24501b8](https://github.com/ZeroGachis/.github/commit/24501b80390e41fb26094cce4b820bcddf9601f9))
* update CODEOWNERS file ([114da92](https://github.com/ZeroGachis/.github/commit/114da926f793944de7cf2ca57dac308782e94032))
* update name of containerstructure test workflow ([b51ba82](https://github.com/ZeroGachis/.github/commit/b51ba82ca5701462ec8ec1c0c5efaa9f18f706f6))
* update release please conf ([93235c4](https://github.com/ZeroGachis/.github/commit/93235c41d176b2b1549230b89667445f3aad07e1))
* update test-reporter action ([ec8c133](https://github.com/ZeroGachis/.github/commit/ec8c13334765f85173b4384493838dbc33292da3))
* update vault action to avoid EAI_ADDR issue ([783be2b](https://github.com/ZeroGachis/.github/commit/783be2b8a38cc3d4d0c1c7c5a07302a7df639c0e))
* Upgrade postgresql image from 12 to 16 ([feafa1f](https://github.com/ZeroGachis/.github/commit/feafa1f12a412a6bfaffa4eb5f95fbb3d5c22b55))
* Upgrade upload-artifact action to v4 ([74d561a](https://github.com/ZeroGachis/.github/commit/74d561a6c4007cf9b87b2a8c79cf02f107ebc9d1))
* Upgrade Vault to V3 ([4a51184](https://github.com/ZeroGachis/.github/commit/4a5118486eaf8d8ed0cb5d61fbbce42005d3938a))


### Code Refactoring

* remove redondant code in create-gotoprod-pr workflow ([3807ea3](https://github.com/ZeroGachis/.github/commit/3807ea304369e7ab53cfde661adfae56997de6db))

## [4.40.8](https://github.com/ZeroGachis/.github/compare/v4.40.7...v4.40.8) (2025-01-27)


### Miscellaneous Chores

* store argocd token into vault ([a3ac3d5](https://github.com/ZeroGachis/.github/commit/a3ac3d51a196fd335939add25dabf7c235a33ba2))

## [4.40.7](https://github.com/ZeroGachis/.github/compare/v4.40.6...v4.40.7) (2025-01-17)


### Bug Fixes

* argocd typo ([cf68ccc](https://github.com/ZeroGachis/.github/commit/cf68cccb30e7d5c548faa76903fe6a54d9426619))

## [4.40.6](https://github.com/ZeroGachis/.github/compare/v4.40.5...v4.40.6) (2025-01-17)


### Bug Fixes

* argocd typo ([cc19ea4](https://github.com/ZeroGachis/.github/commit/cc19ea4664403a3b2b844bb6fa55dfa2b2cb98e9))

## [4.40.5](https://github.com/ZeroGachis/.github/compare/v4.40.4...v4.40.5) (2025-01-17)


### Bug Fixes

* **argocd:** use homebrew to install cli ([c1a6759](https://github.com/ZeroGachis/.github/commit/c1a6759e6bb38a79f2c09ec26d6f212561bd69c7))

## [4.40.4](https://github.com/ZeroGachis/.github/compare/v4.40.3...v4.40.4) (2025-01-16)


### Bug Fixes

* missing argocd token secret var ([42c8f87](https://github.com/ZeroGachis/.github/commit/42c8f87c1deb57fa5b4494049b2707c4c7bb28ea))

## [4.40.3](https://github.com/ZeroGachis/.github/compare/v4.40.2...v4.40.3) (2025-01-16)


### Bug Fixes

* missing argocd token secret var ([00ac8f6](https://github.com/ZeroGachis/.github/commit/00ac8f6eb69d9899e69848257760b3fb90e9f12c))

## [4.40.2](https://github.com/ZeroGachis/.github/compare/v4.40.1...v4.40.2) (2025-01-16)


### Bug Fixes

* missing argocd token env var ([4802f67](https://github.com/ZeroGachis/.github/commit/4802f67428d856ddc4834215fa9460444b50ddba))

## [4.40.1](https://github.com/ZeroGachis/.github/compare/v4.40.0...v4.40.1) (2025-01-16)


### Bug Fixes

* **terraform:** issue when workspace doesn't exist ([fb024ca](https://github.com/ZeroGachis/.github/commit/fb024ca47bfaad62a8dae200681f67db3c764979))

## [4.40.0](https://github.com/ZeroGachis/.github/compare/v4.39.3...v4.40.0) (2025-01-16)


### Features

* init argocd workflows ([3ccbfbd](https://github.com/ZeroGachis/.github/commit/3ccbfbd2a8193b6d171bde6f612423eb9b9e702d))

## [4.39.3](https://github.com/ZeroGachis/.github/compare/v4.39.2...v4.39.3) (2024-12-23)


### Miscellaneous Chores

* **deps:** update anchore/scan-action action to v6 ([39a7708](https://github.com/ZeroGachis/.github/commit/39a7708933a3de0f90385fb2bbd220d2a508df06))
* rename VAULT_URL to be compliant with terraform vault provider ([ed8f9d7](https://github.com/ZeroGachis/.github/commit/ed8f9d79f0ccbbe13d3d83a6a4beac60d5784fd2))

## [4.39.2](https://github.com/ZeroGachis/.github/compare/v4.39.1...v4.39.2) (2024-12-20)


### Miscellaneous Chores

* **deps:** update tailscale/github-action action to v3 ([cb1e041](https://github.com/ZeroGachis/.github/commit/cb1e041f5600982e8c352f47ca77166df943e30f))

## [4.39.1](https://github.com/ZeroGachis/.github/compare/v4.39.0...v4.39.1) (2024-12-16)


### Bug Fixes

* **emergency:** increase retry and timeout. Pray for this :pray: ([c546fb9](https://github.com/ZeroGachis/.github/commit/c546fb90954d7f078b0ae56e706f3c1fedddf615))

## [4.39.0](https://github.com/ZeroGachis/.github/compare/v4.38.3...v4.39.0) (2024-11-20)


### Features

* **realease-please:** allow target branch specification ([84ef417](https://github.com/ZeroGachis/.github/commit/84ef4176012309de0493c986bc89ae1f12b2dcb7))

## [4.38.3](https://github.com/ZeroGachis/.github/compare/v4.38.2...v4.38.3) (2024-11-14)


### Bug Fixes

* **dotnet:** dotnet pack command without suffix failed ([d7dc944](https://github.com/ZeroGachis/.github/commit/d7dc944513987f4ea3b862ffe0a252a8b4190fa8))

## [4.38.2](https://github.com/ZeroGachis/.github/compare/v4.38.1...v4.38.2) (2024-11-14)


### Bug Fixes

* **dotnet:** dotnet pack command without suffix failed ([846b02e](https://github.com/ZeroGachis/.github/commit/846b02ebbcf0065c8c0acd9a9da777970df8ec03))

## [4.38.1](https://github.com/ZeroGachis/.github/compare/v4.38.0...v4.38.1) (2024-11-14)


### Miscellaneous Chores

* **dotnet:** useless package-to-upload var ([e40362a](https://github.com/ZeroGachis/.github/commit/e40362a66621ebe467a05e641dafff6b8a413d09))

## [4.38.0](https://github.com/ZeroGachis/.github/compare/v4.37.1...v4.38.0) (2024-11-14)


### Features

* **dotnet:** build workflow - push to github package ([281aa1c](https://github.com/ZeroGachis/.github/commit/281aa1c0248b59167304e38fbe00aa203b8c3ee4))
* **dotnet:** create build workflow ([82848a8](https://github.com/ZeroGachis/.github/commit/82848a8ce1b14c79f67cc287a456fd21f07d565a))
* **dotnet:** create publish workflow ([e67a05d](https://github.com/ZeroGachis/.github/commit/e67a05db717a15ce24f5fa9c26cb55997983c7da))
* **dotnet:** publish to public nuget registry option ([908bf1a](https://github.com/ZeroGachis/.github/commit/908bf1af7b683792e1d6e094506e252e5daeb4c0))


### Miscellaneous Chores

* **dotnet:** allow to customize env name for publish workflow ([a80fef7](https://github.com/ZeroGachis/.github/commit/a80fef7c1579434658d0fd4e1e0295969a8e95ea))

## [4.37.1](https://github.com/ZeroGachis/.github/compare/v4.37.0...v4.37.1) (2024-11-13)


### Bug Fixes

* **release-please:** add output for version number ([c8c82c0](https://github.com/ZeroGachis/.github/commit/c8c82c054877c80e803f9025084997419d236622))
* **release-please:** add output for version number ([1d2b138](https://github.com/ZeroGachis/.github/commit/1d2b138691ffec85a29c65210b23928fb4f8b53a))

## [4.37.0](https://github.com/ZeroGachis/.github/compare/v4.36.11...v4.37.0) (2024-11-13)


### Features

* **release-please:** add output for version number ([ad11e86](https://github.com/ZeroGachis/.github/commit/ad11e86c285cac9049fea7bf1b1473ff00cdd0b4))

## [4.36.11](https://github.com/ZeroGachis/.github/compare/v4.36.10...v4.36.11) (2024-11-12)


### Bug Fixes

* **terraform:** inverse validate and workspace step in CI to avoid some resolution issue ([5d22723](https://github.com/ZeroGachis/.github/commit/5d2272394dfdcaf66380902a04740cbdab0340c9))

## [4.36.10](https://github.com/ZeroGachis/.github/compare/v4.36.9...v4.36.10) (2024-11-05)


### Miscellaneous Chores

* **deps:** update anchore/scan-action action to v5 ([8da2d6d](https://github.com/ZeroGachis/.github/commit/8da2d6d33e8ab12ae209962ace96533087942a46))

## [4.36.9](https://github.com/ZeroGachis/.github/compare/v4.36.8...v4.36.9) (2024-10-15)


### Bug Fixes

* **run-pytest:** Do not use 'github.event.workflow_run.event' which seems never triggered ([7d97719](https://github.com/ZeroGachis/.github/commit/7d97719eedcf2141b20afd77274513b8ee61894b))

## [4.36.8](https://github.com/ZeroGachis/.github/compare/v4.36.7...v4.36.8) (2024-10-07)


### Bug Fixes

* **run-pytest:** Do not publish PR comment when build is not triggered from a PR ([00316ed](https://github.com/ZeroGachis/.github/commit/00316edd8d1b9d320daa141f4d199a5e81b14fa0))

## [4.36.7](https://github.com/ZeroGachis/.github/compare/v4.36.6...v4.36.7) (2024-10-01)


### Bug Fixes

* **run-pytest:** Make the code and the .coverage file accessible in the current workdir ([e85b324](https://github.com/ZeroGachis/.github/commit/e85b324d30dcca8e2c9a44f43e1f113eb10079bd))

## [4.36.6](https://github.com/ZeroGachis/.github/compare/v4.36.5...v4.36.6) (2024-09-30)


### Bug Fixes

* **run-pytest:** Another try ([0158857](https://github.com/ZeroGachis/.github/commit/015885777a7404fc9853e9032968b6c97fc3e30e))

## [4.36.5](https://github.com/ZeroGachis/.github/compare/v4.36.4...v4.36.5) (2024-09-30)


### Bug Fixes

* **run-pytest:** Provide the correct path to .coverage file ([af57365](https://github.com/ZeroGachis/.github/commit/af57365ea257b21f59a4259ff2cee416878e2f54))

## [4.36.4](https://github.com/ZeroGachis/.github/compare/v4.36.3...v4.36.4) (2024-09-27)


### Bug Fixes

* **run-pytest:** share code coverage result file between the docker container and the ci host machine ([7440a9a](https://github.com/ZeroGachis/.github/commit/7440a9a9ef3d11f4241bbddd459ddf35d111d0aa))

## [4.36.3](https://github.com/ZeroGachis/.github/compare/v4.36.2...v4.36.3) (2024-09-27)


### Bug Fixes

* **run-pytest:** setup python-coverage-comment-action coverage path ([bb87d10](https://github.com/ZeroGachis/.github/commit/bb87d1039e7bf20b4455d1032afe2faad164fc1e))

## [4.36.2](https://github.com/ZeroGachis/.github/compare/v4.36.1...v4.36.2) (2024-09-27)


### Bug Fixes

* **run-pytest:** Allow to fetch built docker image from ghcr.io ([a26d453](https://github.com/ZeroGachis/.github/commit/a26d4538f3c20e4af08ee629e234a091d1fc7fb3))

## [4.36.1](https://github.com/ZeroGachis/.github/compare/v4.36.0...v4.36.1) (2024-09-27)


### Bug Fixes

* **run-pytest:** Remove unecessary input 'run_command' ([1ca9210](https://github.com/ZeroGachis/.github/commit/1ca9210139dbbf6d6f2a60b8de6460ad44475a06))

## [4.36.0](https://github.com/ZeroGachis/.github/compare/v4.35.1...v4.36.0) (2024-09-27)


### Features

* Add dedicated workflow to run pytest unit tests with coverage and test report ([ca6cee0](https://github.com/ZeroGachis/.github/commit/ca6cee0b6915f089cc5d39b9a163522ac1ac64d2))

## [4.35.1](https://github.com/ZeroGachis/.github/compare/v4.35.0...v4.35.1) (2024-09-04)


### Code Refactoring

* remove redondant code in create-gotoprod-pr workflow ([3807ea3](https://github.com/ZeroGachis/.github/commit/3807ea304369e7ab53cfde661adfae56997de6db))

## [4.35.0](https://github.com/ZeroGachis/.github/compare/v4.34.4...v4.35.0) (2024-08-20)


### Features

* Add auto definition of ECR url ([b6d454b](https://github.com/ZeroGachis/.github/commit/b6d454b010e9a3bb11baccd6eecb1c1bd59287fb))
* add build args for aws login to docker build workflow ([64d27eb](https://github.com/ZeroGachis/.github/commit/64d27eba797e541ac944618dae3b9156f6356897))
* add capability to build from private ECR base image ([48c5d9e](https://github.com/ZeroGachis/.github/commit/48c5d9e12f0c8d2e63b1bae7c3340e488d731a57))
* add capability to customize ecr repo name ([ddd2ddb](https://github.com/ZeroGachis/.github/commit/ddd2ddb63e442e4fd78d77f33d61aa1a8769a166))
* add capability to handle other tag into push ecr workflow ([dc6fb64](https://github.com/ZeroGachis/.github/commit/dc6fb64a9192c99d55db6eadbfdbc8a6ebf99b9a))
* Add CodePush serverUrl option to use OTA proxy ([9b13631](https://github.com/ZeroGachis/.github/commit/9b13631477bbca57f5b9922b614a69c8cf3c4122))
* Add Configure AWS Credentials optionnal step ([d71fa65](https://github.com/ZeroGachis/.github/commit/d71fa6504f442cb460fae31d32dcc7fc9b31ba97))
* Add Container Structure Tests workflow ([5a6b755](https://github.com/ZeroGachis/.github/commit/5a6b755ea82129f787fcb127ed129ddeab48b06a))
* add Dockerfile linter workflow ([8472cf3](https://github.com/ZeroGachis/.github/commit/8472cf34d5bedb79b20f0af448321362f2b99913))
* add github release notes workflow ([5a55469](https://github.com/ZeroGachis/.github/commit/5a554691cae5f2f572a4d77c1b7d29a4e847bd5e))
* add hadolint report to PR comment ([bbfaed3](https://github.com/ZeroGachis/.github/commit/bbfaed3c821c17a6fea02d1c60add86175f05709))
* add latest tag to ECR ([521b2a9](https://github.com/ZeroGachis/.github/commit/521b2a986feba19f33d7b5dca6bb4ca1894ff10b))
* add python publish workflow ([1e67086](https://github.com/ZeroGachis/.github/commit/1e67086be915fed20e831e77427937367b68c4fc))
* add security scan image with Anchore ([1b8a4eb](https://github.com/ZeroGachis/.github/commit/1b8a4eb6d3eb7ac951cc5c2a1858f1bbe54bffd6))
* Allow passing a docker target ([ede6578](https://github.com/ZeroGachis/.github/commit/ede6578fd3095c6f14751d5735566d3dfb187f67))
* avoid some step in build apk in case of PR ([72168bd](https://github.com/ZeroGachis/.github/commit/72168bd41630ace4c42a4e08495036a80ff535bd))
* **build-image:** migrate to Github dynamic vault engine ([f837c5a](https://github.com/ZeroGachis/.github/commit/f837c5abf5873989f780458121e0d7fb98ebd5c4))
* disable Vault usage on ECR Push image flow ([4585ef6](https://github.com/ZeroGachis/.github/commit/4585ef66dc97c5edd22cd7a8be518202b766426e))
* **infracost:** init workflow ([ded1355](https://github.com/ZeroGachis/.github/commit/ded13554cc449782e0d0fa23b06f557442e55257))
* **release-please:** add output var for release created or not ([7027d1a](https://github.com/ZeroGachis/.github/commit/7027d1ae5cd17d383f7f1fd3ea68e7df2e585025))
* **release-please:** customize config and manifest file ([4219510](https://github.com/ZeroGachis/.github/commit/42195101758e6e1e58dca3d3553539e6f822f68b))
* **release-please:** customize release type ([4977712](https://github.com/ZeroGachis/.github/commit/4977712faf0be5af6c035be341e4bcec0e8ad508))
* **release-please:** make conditionnal major and minor tags ([c51e46e](https://github.com/ZeroGachis/.github/commit/c51e46ee2c25dbcfb728f8bee04d1433bb4d76de))
* **terraform-infracost:** add tfvars to trigger infracost pipeline ([4c38180](https://github.com/ZeroGachis/.github/commit/4c38180864a721178aafdcbe32700bee0243fba5))
* **terraform:** login to github to use private module hosted in ouy org ([7566198](https://github.com/ZeroGachis/.github/commit/7566198a64a08777dcf118d4c8c7e1eb54f13eb5))
* **terraform:** use dynamic token github generation with vault ([e0d4c5b](https://github.com/ZeroGachis/.github/commit/e0d4c5b9d6922935a9160c7291c0624bfca7980c))


### feature

* handle multiple aws region ([17cf4bb](https://github.com/ZeroGachis/.github/commit/17cf4bb076d53e5ceea9441ef721a66a75d99860))


### Bug Fixes

* (release-please): wrong step order to use config file ([017b1fa](https://github.com/ZeroGachis/.github/commit/017b1fa2a101fe9fc51bc32035b56f1d3c7733a1))
* Add missing permission to publish report ([5dd1e53](https://github.com/ZeroGachis/.github/commit/5dd1e532af1c6017de129052137be0a0150c8de8))
* add output for push ecr ([03ae984](https://github.com/ZeroGachis/.github/commit/03ae98424d3f51b34b9ec98c2a9ad8188c7da063))
* build failed when vault is disable ([79605a9](https://github.com/ZeroGachis/.github/commit/79605a95fc246d6ed02323443acf1926361fe0ff))
* build image aws only readonly ([b51c996](https://github.com/ZeroGachis/.github/commit/b51c996c394e7b209bda47d1a04b41454134f974))
* build image workflow - add domain owner ([7be8d66](https://github.com/ZeroGachis/.github/commit/7be8d662c31ee71cb6c1f733d45e2eef8573f927))
* build workflow - enable aws creds outputs vars ([00418e3](https://github.com/ZeroGachis/.github/commit/00418e375ae00ec986260318dd2f739fa65cc4dd))
* build x temp version ([1d5bd19](https://github.com/ZeroGachis/.github/commit/1d5bd19efa1132c5b0e8c37ae56e4fe8797e4858))
* catalog info ([f89940d](https://github.com/ZeroGachis/.github/commit/f89940de996ce09be5f540e9447b74d4dc90898c))
* catalog-info yaml ([214b2d4](https://github.com/ZeroGachis/.github/commit/214b2d4ccb7d4efbbe21605a498d4c66134632cf))
* categories of template workflow ([3371390](https://github.com/ZeroGachis/.github/commit/33713908a88d3e452ab9f5aa37f75ade446d4175))
* codepush ci ([c934195](https://github.com/ZeroGachis/.github/commit/c934195501fcdd982b6894b4bb7ecdf85ea8f257))
* create APK if condition issue ([73a9ae1](https://github.com/ZeroGachis/.github/commit/73a9ae18c203c0e7c11001a45e523d6e69723e24))
* delete test-report hadolint ([529e19b](https://github.com/ZeroGachis/.github/commit/529e19b33ffe9d24e12c29e7fd1f658eb2ccff3c))
* disable auto latest label ([2b0cd1e](https://github.com/ZeroGachis/.github/commit/2b0cd1ed871d7173cf740b967ad598a60d8925e6))
* github secret variable interpolation ([a77f150](https://github.com/ZeroGachis/.github/commit/a77f15053533575c45c804c0315021dd48cf0c37))
* hadolint severity level and report trigger ([fa32491](https://github.com/ZeroGachis/.github/commit/fa32491c6a21590da840a2a78f332939efe27a52))
* increase delay and retry count ([950aca7](https://github.com/ZeroGachis/.github/commit/950aca7bd5379a53c5f5115f5bd8a957022be588))
* linter report file issue ([7cde3a6](https://github.com/ZeroGachis/.github/commit/7cde3a62ac86c6a8d85a2e25397e52ab860d7675))
* missing docker tag command ([b30b90e](https://github.com/ZeroGachis/.github/commit/b30b90e89dd0cb717fab4800941ebbab5d7fc986))
* naming of template workflow ([40456ae](https://github.com/ZeroGachis/.github/commit/40456ae22ee50fae6417737b64ee8255c6e59c60))
* **release-please:** creation of major tag condition ([bec703b](https://github.com/ZeroGachis/.github/commit/bec703bc3c1b2054f0bad4bd551530a12f541ee1))
* **release-please:** creation of major tag condition  2 ([e99f4b0](https://github.com/ZeroGachis/.github/commit/e99f4b00af4994597ca64025c0fc2905fdc71efd))
* **release-please:** creation of major tag condition  3 ([9f76492](https://github.com/ZeroGachis/.github/commit/9f764922c82f699f56ed11536dc362fe2e21c224))
* **release-please:** creation of major tag condition  4 ([601b27b](https://github.com/ZeroGachis/.github/commit/601b27b0ca1d9c8961b19ff3270d0633f89cbd5a))
* **release-please:** creation of major tag condition  5 ([58fd0e9](https://github.com/ZeroGachis/.github/commit/58fd0e9120fe5625be1c0f98040634c0595797cf))
* **release-please:** creation of major tag condition  6 ([526c641](https://github.com/ZeroGachis/.github/commit/526c641a15ccb8842fc3dbe0bb19100a62cd0b1f))
* **release-please:** don't set terraform_module by default ([6c68bf4](https://github.com/ZeroGachis/.github/commit/6c68bf4202b354a4e8c64eb212689dd9d74bdaf8))
* **release-please:** don't set terraform_module by default  part 2 ([bfad19d](https://github.com/ZeroGachis/.github/commit/bfad19dd7f220a51c06f70af6f8352d19a723ae0))
* **release-please:** fix boolean interpretation inside github workflow ([6e19306](https://github.com/ZeroGachis/.github/commit/6e193069d554deab6e33351de36697a4ac643245))
* **release-please:** fix boolean interpretation inside github workflow  2 ([a0cee5a](https://github.com/ZeroGachis/.github/commit/a0cee5a4497c376403fd19459a448684af4f09ca))
* **release-please:** fix boolean interpretation inside github workflow  3 ([1b2c126](https://github.com/ZeroGachis/.github/commit/1b2c12657be7a48e1e809d0ca1fbfc7df5e24653))
* **release-please:** manifest default filename ([3d8018b](https://github.com/ZeroGachis/.github/commit/3d8018be949f59908a13935bb1499eadae84bc41))
* set trigger for pr comment ([61333f3](https://github.com/ZeroGachis/.github/commit/61333f3024ebf43cbb1fe9275db2af92732cecc4))
* switch folder of template workflow properties ([39d8006](https://github.com/ZeroGachis/.github/commit/39d80066c4a9f39a268e7bed43a0fe7b19b01eeb))
* syntax issue on create apk artifact workflow ([9202fec](https://github.com/ZeroGachis/.github/commit/9202fec4959e58f50fb03c08c294f12571ad8016))
* **template-workflow:** typo in extension file name ([81dbebd](https://github.com/ZeroGachis/.github/commit/81dbebdaf4233031b0f3909e58b16e4f3cc422c5))
* Temporary fix BuildX version ([1e0af30](https://github.com/ZeroGachis/.github/commit/1e0af3040f856792874186caaa8978ae22f63fc0))
* **terrafom:** syntax issue when input/vault_secrets is not empty ([86268d8](https://github.com/ZeroGachis/.github/commit/86268d86189e4961011385147fb193f43901a90b))
* terraform workflows - duplicate bucket variable ([5234e47](https://github.com/ZeroGachis/.github/commit/5234e47bb8b14cab8024f53cc761a91bf8df3f18))
* **terraform:** condition for login to private github org ([9118e67](https://github.com/ZeroGachis/.github/commit/9118e67c2ae5b5004b6ea0842d0e293666c9cbf6))
* **terraform:** extra step ([b51c3f5](https://github.com/ZeroGachis/.github/commit/b51c3f5bf1063fb94e5950dda9708b8b84407f51))
* variabilize bucket for keystore ([755d585](https://github.com/ZeroGachis/.github/commit/755d585db531c42e76228e5c5c1ed92a0f4c867a))
* vault action retry to avoid dns issue ([47d2708](https://github.com/ZeroGachis/.github/commit/47d270860e70ceae773b37ecad8a80972779d969))
* vault url not required anymore ([0b47629](https://github.com/ZeroGachis/.github/commit/0b47629814c7656e0a23ddb93cf4a12f77df7722))
* vault url required 2 ([9d05375](https://github.com/ZeroGachis/.github/commit/9d05375d70c3c9058393c8b96a8f8f61ba9243c5))


### Miscellaneous Chores

* add Cache to APK build workflow ([e70ec7d](https://github.com/ZeroGachis/.github/commit/e70ec7dc43240cc21d1edab4acc22a045aba8d34))
* add capability to log to default ecr registry ([99c3b9a](https://github.com/ZeroGachis/.github/commit/99c3b9a7716a30b04a02cd26964ebf9f64c31149))
* add CODEOWNERS file ([7cc5646](https://github.com/ZeroGachis/.github/commit/7cc56468494192ee6bf551d21afa6f2c8a2be505))
* add env input to publish bundle workflow ([8ba08b0](https://github.com/ZeroGachis/.github/commit/8ba08b0f64c4fd269f5b0e7ffa19e9550575bba2))
* add env input to publish s3 workflow ([e7d4d3f](https://github.com/ZeroGachis/.github/commit/e7d4d3f6e0d2ff52ef19ec153dabcd469f5b1fde))
* Add renovate conf ([ba99a03](https://github.com/ZeroGachis/.github/commit/ba99a035d6009d948736823e93c39e88a5cff6b8))
* autorelease .github repo ([99a4b43](https://github.com/ZeroGachis/.github/commit/99a4b4398c97919ad4db1bf48b92c75e2ce5dd5a))
* **config:** migrate config renovate.json ([4e900fa](https://github.com/ZeroGachis/.github/commit/4e900fad3e150ccbda85a8ff5cdffa8eb1819f8c))
* **deps:** bump anchore/scan-action from 3 to 4 ([79cad7b](https://github.com/ZeroGachis/.github/commit/79cad7b5c68b36a602263b02512c6dbd1eace8ed))
* **deps:** bump aws-actions/aws-secretsmanager-get-secrets from 1 to 2 ([0393950](https://github.com/ZeroGachis/.github/commit/03939500b15e097064b06823575497eb47bee924))
* **deps:** bump docker/build-push-action from 5 to 6 ([6f96c62](https://github.com/ZeroGachis/.github/commit/6f96c62d01ca3876c4a3cb013370a4b9922248d9))
* **deps:** bump dorny/test-reporter from 1.8.0 to 1.9.0 ([d774e0e](https://github.com/ZeroGachis/.github/commit/d774e0eb61e277da8dc182a2c8f3702175243fdf))
* **deps:** bump dorny/test-reporter from 1.9.0 to 1.9.1 ([35d13ca](https://github.com/ZeroGachis/.github/commit/35d13ca3c9b5d1213493066d4f515dfb64492ea7))
* **deps:** bump gradle/wrapper-validation-action from 1 to 2 ([f59417c](https://github.com/ZeroGachis/.github/commit/f59417cd0c3a49820b59e3dd7a19faa0ca80b51d))
* **deps:** bump gradle/wrapper-validation-action from 2 to 3 ([3937ec8](https://github.com/ZeroGachis/.github/commit/3937ec84d0bf0a422e853777fb3b98c59d05355a))
* **deps:** bump softprops/action-gh-release from 1 to 2 ([13333b3](https://github.com/ZeroGachis/.github/commit/13333b38900272b4f0c9fae6d9df5a5ad5675da1))
* **deps:** update actions/github-script action to v7 ([6d449af](https://github.com/ZeroGachis/.github/commit/6d449afa1e62acb4f77a2c2274e5b71c41376f65))
* get last version of buildx ([fb5afc4](https://github.com/ZeroGachis/.github/commit/fb5afc4bc2c80e5ce94ca384488c8a567b280e5a))
* handle multiple regions for terraform backend and aws secrets default ([ebae53b](https://github.com/ZeroGachis/.github/commit/ebae53b26e58c558bd8ee675f0b5878bfdd5dd6e))
* increase sleep time for vault dns issue ([8ba01f1](https://github.com/ZeroGachis/.github/commit/8ba01f158e0fcc964f52835fa6d4c0ce86921e49))
* init catalog-info.yaml ([396111f](https://github.com/ZeroGachis/.github/commit/396111f19337d2f8aa275cb68781a9a5eb587bd3))
* **main:** release 4.25.0 ([f551ee6](https://github.com/ZeroGachis/.github/commit/f551ee6cecb3d7673c8f2ea7726db7ea3a73a612))
* **main:** release 4.26.0 ([2d9d817](https://github.com/ZeroGachis/.github/commit/2d9d8176fd8c4dadf3397fd2375d952b1fde627d))
* **main:** release 4.26.1 ([5320ec1](https://github.com/ZeroGachis/.github/commit/5320ec130c29154acd4f5d5c94ba47c93fe719ad))
* **main:** release 4.26.2 ([1314ea4](https://github.com/ZeroGachis/.github/commit/1314ea41aca18da9f06dbb3ad61e86887e634afd))
* **main:** release 4.27.0 ([5476192](https://github.com/ZeroGachis/.github/commit/5476192ff968730867379755070839b5331a2c21))
* **main:** release 4.27.1 ([898765e](https://github.com/ZeroGachis/.github/commit/898765e357ccda32d700f181ac0bf96636c43952))
* **main:** release 4.27.2 ([d31f7b4](https://github.com/ZeroGachis/.github/commit/d31f7b47990b35c6482d5e875345b6035adc7380))
* **main:** release 4.27.3 ([dcff331](https://github.com/ZeroGachis/.github/commit/dcff33197e35f26cc5715c17913182689dc06200))
* **main:** release 4.28.0 ([c729f17](https://github.com/ZeroGachis/.github/commit/c729f17fd42e645a61f4b2bf71ac4ee5f160a100))
* **main:** release 4.29.0 ([829ce38](https://github.com/ZeroGachis/.github/commit/829ce38c6a2cee1f57e3055476a5ea51dd463bc0))
* **main:** release 4.29.1 ([f74417f](https://github.com/ZeroGachis/.github/commit/f74417f9bf74455da7a3fa8637e9eb32be894e86))
* **main:** release 4.30.0 ([6055b74](https://github.com/ZeroGachis/.github/commit/6055b749a47627d2438a1b247ed734e3c955b314))
* **main:** release 4.31.0 ([42ae178](https://github.com/ZeroGachis/.github/commit/42ae178646fa53af27fe356de694f196bddb5158))
* **main:** release 4.31.1 ([48c3c52](https://github.com/ZeroGachis/.github/commit/48c3c5210528d3cf53b938368d15f87107a5f2e8))
* **main:** release 4.31.10 ([7e9387b](https://github.com/ZeroGachis/.github/commit/7e9387b0ade4bc375794d806f9953ac2bffe817f))
* **main:** release 4.31.2 ([a484213](https://github.com/ZeroGachis/.github/commit/a484213271507cd11059684a77c40e05d6899907))
* **main:** release 4.31.3 ([7e9ce0f](https://github.com/ZeroGachis/.github/commit/7e9ce0f7bf075d96c8973382ac975013b4bd37cd))
* **main:** release 4.31.4 ([c014951](https://github.com/ZeroGachis/.github/commit/c01495163ae89d95f824aaabb0c2a63c54ad1461))
* **main:** release 4.31.5 ([3f0775e](https://github.com/ZeroGachis/.github/commit/3f0775ecd5ab7b9b69854f27367df7de0319cad5))
* **main:** release 4.31.6 ([fc808d0](https://github.com/ZeroGachis/.github/commit/fc808d0221becc4922049fb339892ef0edaa765f))
* **main:** release 4.31.7 ([a45f123](https://github.com/ZeroGachis/.github/commit/a45f123cef20741e4ee7ea650fa2df156d20c688))
* **main:** release 4.31.8 ([1a5d4e4](https://github.com/ZeroGachis/.github/commit/1a5d4e4d61eca5ff24bebaae30b1644cd9324b3c))
* **main:** release 4.31.9 ([ac5f645](https://github.com/ZeroGachis/.github/commit/ac5f64500c615e3b5f8c9ecb7621e3226805ba82))
* **main:** release 4.32.0 ([428bc5e](https://github.com/ZeroGachis/.github/commit/428bc5ea27c63ae8cdd5fb9df84d293a1e8dd5f7))
* **main:** release 4.33.0 ([373f802](https://github.com/ZeroGachis/.github/commit/373f802dc3323a08b8d7106a24b56cb3d0e253c6))
* **main:** release 4.33.1 ([2454c71](https://github.com/ZeroGachis/.github/commit/2454c7191dad250fa263a7798139a3b1e1104014))
* **main:** release 4.33.2 ([9d47a90](https://github.com/ZeroGachis/.github/commit/9d47a906bd70df90daf1f75ffb92da65ed420e8b))
* **main:** release 4.34.0 ([479907d](https://github.com/ZeroGachis/.github/commit/479907df53a30e16d1ae8be3460d57df637e3b7a))
* **main:** release 4.34.1 ([876c372](https://github.com/ZeroGachis/.github/commit/876c372d3d5194c7b7b94fdae8d20dff78b71f6b))
* **main:** release 4.34.2 ([91644fe](https://github.com/ZeroGachis/.github/commit/91644fe8d28f520d701730ddde1cb73265ce2793))
* **main:** release 4.34.3 ([8629233](https://github.com/ZeroGachis/.github/commit/8629233434cc28cb6cb8773cfbaef460d596955a))
* **main:** release 4.34.4 ([0247556](https://github.com/ZeroGachis/.github/commit/0247556bbeccb7a2838ba2c833a2a64908854a02))
* migrate Release system to ReleasePlease ([473dd97](https://github.com/ZeroGachis/.github/commit/473dd97c1a446a82bcdb97b79e0e3b15b22c2ab0))
* only display failed tests ([16150ba](https://github.com/ZeroGachis/.github/commit/16150ba2402445be8d376aa1bff54334735471a3))
* remove dependabot conf ([c8da77f](https://github.com/ZeroGachis/.github/commit/c8da77ffd320e7d0114a00ad18bac762c013ccbc))
* rename create apk workflow ([13372b1](https://github.com/ZeroGachis/.github/commit/13372b15dd675fd936a472f16287ecaf82ecddcc))
* terraform - add aditional_aws_secrets ([e746c7a](https://github.com/ZeroGachis/.github/commit/e746c7adf5fd9ab9b15cbf4ff1e30419d8eccb3d))
* Update CI smartapp to respect distributed arch ([b4a7685](https://github.com/ZeroGachis/.github/commit/b4a76851d8a33609c10f0a80c5f90be29cc29584))
* update CODEOWNERS ([24501b8](https://github.com/ZeroGachis/.github/commit/24501b80390e41fb26094cce4b820bcddf9601f9))
* update CODEOWNERS file ([114da92](https://github.com/ZeroGachis/.github/commit/114da926f793944de7cf2ca57dac308782e94032))
* update name of containerstructure test workflow ([b51ba82](https://github.com/ZeroGachis/.github/commit/b51ba82ca5701462ec8ec1c0c5efaa9f18f706f6))
* update release please conf ([93235c4](https://github.com/ZeroGachis/.github/commit/93235c41d176b2b1549230b89667445f3aad07e1))
* update test-reporter action ([ec8c133](https://github.com/ZeroGachis/.github/commit/ec8c13334765f85173b4384493838dbc33292da3))
* update vault action to avoid EAI_ADDR issue ([783be2b](https://github.com/ZeroGachis/.github/commit/783be2b8a38cc3d4d0c1c7c5a07302a7df639c0e))
* Upgrade postgresql image from 12 to 16 ([feafa1f](https://github.com/ZeroGachis/.github/commit/feafa1f12a412a6bfaffa4eb5f95fbb3d5c22b55))
* Upgrade upload-artifact action to v4 ([74d561a](https://github.com/ZeroGachis/.github/commit/74d561a6c4007cf9b87b2a8c79cf02f107ebc9d1))
* Upgrade Vault to V3 ([4a51184](https://github.com/ZeroGachis/.github/commit/4a5118486eaf8d8ed0cb5d61fbbce42005d3938a))

## [4.34.4](https://github.com/ZeroGachis/.github/compare/v4.34.3...v4.34.4) (2024-08-19)


### Bug Fixes

* switch folder of template workflow properties ([39d8006](https://github.com/ZeroGachis/.github/commit/39d80066c4a9f39a268e7bed43a0fe7b19b01eeb))

## [4.34.3](https://github.com/ZeroGachis/.github/compare/v4.34.2...v4.34.3) (2024-08-19)


### Bug Fixes

* categories of template workflow ([3371390](https://github.com/ZeroGachis/.github/commit/33713908a88d3e452ab9f5aa37f75ade446d4175))

## [4.34.2](https://github.com/ZeroGachis/.github/compare/v4.34.1...v4.34.2) (2024-08-19)


### Bug Fixes

* naming of template workflow ([40456ae](https://github.com/ZeroGachis/.github/commit/40456ae22ee50fae6417737b64ee8255c6e59c60))

## [4.34.1](https://github.com/ZeroGachis/.github/compare/v4.34.0...v4.34.1) (2024-08-19)


### Bug Fixes

* **template-workflow:** typo in extension file name ([81dbebd](https://github.com/ZeroGachis/.github/commit/81dbebdaf4233031b0f3909e58b16e4f3cc422c5))

## [4.34.0](https://github.com/ZeroGachis/.github/compare/v4.33.2...v4.34.0) (2024-08-19)


### Features

* Add auto definition of ECR url ([b6d454b](https://github.com/ZeroGachis/.github/commit/b6d454b010e9a3bb11baccd6eecb1c1bd59287fb))
* add build args for aws login to docker build workflow ([64d27eb](https://github.com/ZeroGachis/.github/commit/64d27eba797e541ac944618dae3b9156f6356897))
* add capability to build from private ECR base image ([48c5d9e](https://github.com/ZeroGachis/.github/commit/48c5d9e12f0c8d2e63b1bae7c3340e488d731a57))
* add capability to customize ecr repo name ([ddd2ddb](https://github.com/ZeroGachis/.github/commit/ddd2ddb63e442e4fd78d77f33d61aa1a8769a166))
* add capability to handle other tag into push ecr workflow ([dc6fb64](https://github.com/ZeroGachis/.github/commit/dc6fb64a9192c99d55db6eadbfdbc8a6ebf99b9a))
* Add CodePush serverUrl option to use OTA proxy ([9b13631](https://github.com/ZeroGachis/.github/commit/9b13631477bbca57f5b9922b614a69c8cf3c4122))
* Add Configure AWS Credentials optionnal step ([d71fa65](https://github.com/ZeroGachis/.github/commit/d71fa6504f442cb460fae31d32dcc7fc9b31ba97))
* Add Container Structure Tests workflow ([5a6b755](https://github.com/ZeroGachis/.github/commit/5a6b755ea82129f787fcb127ed129ddeab48b06a))
* add Dockerfile linter workflow ([8472cf3](https://github.com/ZeroGachis/.github/commit/8472cf34d5bedb79b20f0af448321362f2b99913))
* add github release notes workflow ([5a55469](https://github.com/ZeroGachis/.github/commit/5a554691cae5f2f572a4d77c1b7d29a4e847bd5e))
* add hadolint report to PR comment ([bbfaed3](https://github.com/ZeroGachis/.github/commit/bbfaed3c821c17a6fea02d1c60add86175f05709))
* add latest tag to ECR ([521b2a9](https://github.com/ZeroGachis/.github/commit/521b2a986feba19f33d7b5dca6bb4ca1894ff10b))
* add python publish workflow ([1e67086](https://github.com/ZeroGachis/.github/commit/1e67086be915fed20e831e77427937367b68c4fc))
* add security scan image with Anchore ([1b8a4eb](https://github.com/ZeroGachis/.github/commit/1b8a4eb6d3eb7ac951cc5c2a1858f1bbe54bffd6))
* Allow passing a docker target ([ede6578](https://github.com/ZeroGachis/.github/commit/ede6578fd3095c6f14751d5735566d3dfb187f67))
* avoid some step in build apk in case of PR ([72168bd](https://github.com/ZeroGachis/.github/commit/72168bd41630ace4c42a4e08495036a80ff535bd))
* disable Vault usage on ECR Push image flow ([4585ef6](https://github.com/ZeroGachis/.github/commit/4585ef66dc97c5edd22cd7a8be518202b766426e))
* **infracost:** init workflow ([ded1355](https://github.com/ZeroGachis/.github/commit/ded13554cc449782e0d0fa23b06f557442e55257))
* **release-please:** add output var for release created or not ([7027d1a](https://github.com/ZeroGachis/.github/commit/7027d1ae5cd17d383f7f1fd3ea68e7df2e585025))
* **release-please:** customize config and manifest file ([4219510](https://github.com/ZeroGachis/.github/commit/42195101758e6e1e58dca3d3553539e6f822f68b))
* **release-please:** customize release type ([4977712](https://github.com/ZeroGachis/.github/commit/4977712faf0be5af6c035be341e4bcec0e8ad508))
* **release-please:** make conditionnal major and minor tags ([c51e46e](https://github.com/ZeroGachis/.github/commit/c51e46ee2c25dbcfb728f8bee04d1433bb4d76de))
* **terraform-infracost:** add tfvars to trigger infracost pipeline ([4c38180](https://github.com/ZeroGachis/.github/commit/4c38180864a721178aafdcbe32700bee0243fba5))
* **terraform:** login to github to use private module hosted in ouy org ([7566198](https://github.com/ZeroGachis/.github/commit/7566198a64a08777dcf118d4c8c7e1eb54f13eb5))
* **terraform:** use dynamic token github generation with vault ([e0d4c5b](https://github.com/ZeroGachis/.github/commit/e0d4c5b9d6922935a9160c7291c0624bfca7980c))


### feature

* handle multiple aws region ([17cf4bb](https://github.com/ZeroGachis/.github/commit/17cf4bb076d53e5ceea9441ef721a66a75d99860))


### Bug Fixes

* (release-please): wrong step order to use config file ([017b1fa](https://github.com/ZeroGachis/.github/commit/017b1fa2a101fe9fc51bc32035b56f1d3c7733a1))
* Add missing permission to publish report ([5dd1e53](https://github.com/ZeroGachis/.github/commit/5dd1e532af1c6017de129052137be0a0150c8de8))
* add output for push ecr ([03ae984](https://github.com/ZeroGachis/.github/commit/03ae98424d3f51b34b9ec98c2a9ad8188c7da063))
* build failed when vault is disable ([79605a9](https://github.com/ZeroGachis/.github/commit/79605a95fc246d6ed02323443acf1926361fe0ff))
* build image aws only readonly ([b51c996](https://github.com/ZeroGachis/.github/commit/b51c996c394e7b209bda47d1a04b41454134f974))
* build image workflow - add domain owner ([7be8d66](https://github.com/ZeroGachis/.github/commit/7be8d662c31ee71cb6c1f733d45e2eef8573f927))
* build workflow - enable aws creds outputs vars ([00418e3](https://github.com/ZeroGachis/.github/commit/00418e375ae00ec986260318dd2f739fa65cc4dd))
* build x temp version ([1d5bd19](https://github.com/ZeroGachis/.github/commit/1d5bd19efa1132c5b0e8c37ae56e4fe8797e4858))
* catalog info ([f89940d](https://github.com/ZeroGachis/.github/commit/f89940de996ce09be5f540e9447b74d4dc90898c))
* catalog-info yaml ([214b2d4](https://github.com/ZeroGachis/.github/commit/214b2d4ccb7d4efbbe21605a498d4c66134632cf))
* codepush ci ([c934195](https://github.com/ZeroGachis/.github/commit/c934195501fcdd982b6894b4bb7ecdf85ea8f257))
* create APK if condition issue ([73a9ae1](https://github.com/ZeroGachis/.github/commit/73a9ae18c203c0e7c11001a45e523d6e69723e24))
* delete test-report hadolint ([529e19b](https://github.com/ZeroGachis/.github/commit/529e19b33ffe9d24e12c29e7fd1f658eb2ccff3c))
* disable auto latest label ([2b0cd1e](https://github.com/ZeroGachis/.github/commit/2b0cd1ed871d7173cf740b967ad598a60d8925e6))
* github secret variable interpolation ([a77f150](https://github.com/ZeroGachis/.github/commit/a77f15053533575c45c804c0315021dd48cf0c37))
* hadolint severity level and report trigger ([fa32491](https://github.com/ZeroGachis/.github/commit/fa32491c6a21590da840a2a78f332939efe27a52))
* increase delay and retry count ([950aca7](https://github.com/ZeroGachis/.github/commit/950aca7bd5379a53c5f5115f5bd8a957022be588))
* linter report file issue ([7cde3a6](https://github.com/ZeroGachis/.github/commit/7cde3a62ac86c6a8d85a2e25397e52ab860d7675))
* missing docker tag command ([b30b90e](https://github.com/ZeroGachis/.github/commit/b30b90e89dd0cb717fab4800941ebbab5d7fc986))
* **release-please:** creation of major tag condition ([bec703b](https://github.com/ZeroGachis/.github/commit/bec703bc3c1b2054f0bad4bd551530a12f541ee1))
* **release-please:** creation of major tag condition  2 ([e99f4b0](https://github.com/ZeroGachis/.github/commit/e99f4b00af4994597ca64025c0fc2905fdc71efd))
* **release-please:** creation of major tag condition  3 ([9f76492](https://github.com/ZeroGachis/.github/commit/9f764922c82f699f56ed11536dc362fe2e21c224))
* **release-please:** creation of major tag condition  4 ([601b27b](https://github.com/ZeroGachis/.github/commit/601b27b0ca1d9c8961b19ff3270d0633f89cbd5a))
* **release-please:** creation of major tag condition  5 ([58fd0e9](https://github.com/ZeroGachis/.github/commit/58fd0e9120fe5625be1c0f98040634c0595797cf))
* **release-please:** creation of major tag condition  6 ([526c641](https://github.com/ZeroGachis/.github/commit/526c641a15ccb8842fc3dbe0bb19100a62cd0b1f))
* **release-please:** don't set terraform_module by default ([6c68bf4](https://github.com/ZeroGachis/.github/commit/6c68bf4202b354a4e8c64eb212689dd9d74bdaf8))
* **release-please:** don't set terraform_module by default  part 2 ([bfad19d](https://github.com/ZeroGachis/.github/commit/bfad19dd7f220a51c06f70af6f8352d19a723ae0))
* **release-please:** fix boolean interpretation inside github workflow ([6e19306](https://github.com/ZeroGachis/.github/commit/6e193069d554deab6e33351de36697a4ac643245))
* **release-please:** fix boolean interpretation inside github workflow  2 ([a0cee5a](https://github.com/ZeroGachis/.github/commit/a0cee5a4497c376403fd19459a448684af4f09ca))
* **release-please:** fix boolean interpretation inside github workflow  3 ([1b2c126](https://github.com/ZeroGachis/.github/commit/1b2c12657be7a48e1e809d0ca1fbfc7df5e24653))
* **release-please:** manifest default filename ([3d8018b](https://github.com/ZeroGachis/.github/commit/3d8018be949f59908a13935bb1499eadae84bc41))
* set trigger for pr comment ([61333f3](https://github.com/ZeroGachis/.github/commit/61333f3024ebf43cbb1fe9275db2af92732cecc4))
* syntax issue on create apk artifact workflow ([9202fec](https://github.com/ZeroGachis/.github/commit/9202fec4959e58f50fb03c08c294f12571ad8016))
* Temporary fix BuildX version ([1e0af30](https://github.com/ZeroGachis/.github/commit/1e0af3040f856792874186caaa8978ae22f63fc0))
* **terrafom:** syntax issue when input/vault_secrets is not empty ([86268d8](https://github.com/ZeroGachis/.github/commit/86268d86189e4961011385147fb193f43901a90b))
* terraform workflows - duplicate bucket variable ([5234e47](https://github.com/ZeroGachis/.github/commit/5234e47bb8b14cab8024f53cc761a91bf8df3f18))
* **terraform:** condition for login to private github org ([9118e67](https://github.com/ZeroGachis/.github/commit/9118e67c2ae5b5004b6ea0842d0e293666c9cbf6))
* **terraform:** extra step ([b51c3f5](https://github.com/ZeroGachis/.github/commit/b51c3f5bf1063fb94e5950dda9708b8b84407f51))
* variabilize bucket for keystore ([755d585](https://github.com/ZeroGachis/.github/commit/755d585db531c42e76228e5c5c1ed92a0f4c867a))
* vault action retry to avoid dns issue ([47d2708](https://github.com/ZeroGachis/.github/commit/47d270860e70ceae773b37ecad8a80972779d969))
* vault url not required anymore ([0b47629](https://github.com/ZeroGachis/.github/commit/0b47629814c7656e0a23ddb93cf4a12f77df7722))
* vault url required 2 ([9d05375](https://github.com/ZeroGachis/.github/commit/9d05375d70c3c9058393c8b96a8f8f61ba9243c5))


### Miscellaneous Chores

* add Cache to APK build workflow ([e70ec7d](https://github.com/ZeroGachis/.github/commit/e70ec7dc43240cc21d1edab4acc22a045aba8d34))
* add capability to log to default ecr registry ([99c3b9a](https://github.com/ZeroGachis/.github/commit/99c3b9a7716a30b04a02cd26964ebf9f64c31149))
* add CODEOWNERS file ([7cc5646](https://github.com/ZeroGachis/.github/commit/7cc56468494192ee6bf551d21afa6f2c8a2be505))
* add env input to publish bundle workflow ([8ba08b0](https://github.com/ZeroGachis/.github/commit/8ba08b0f64c4fd269f5b0e7ffa19e9550575bba2))
* add env input to publish s3 workflow ([e7d4d3f](https://github.com/ZeroGachis/.github/commit/e7d4d3f6e0d2ff52ef19ec153dabcd469f5b1fde))
* Add renovate conf ([ba99a03](https://github.com/ZeroGachis/.github/commit/ba99a035d6009d948736823e93c39e88a5cff6b8))
* autorelease .github repo ([99a4b43](https://github.com/ZeroGachis/.github/commit/99a4b4398c97919ad4db1bf48b92c75e2ce5dd5a))
* **config:** migrate config renovate.json ([4e900fa](https://github.com/ZeroGachis/.github/commit/4e900fad3e150ccbda85a8ff5cdffa8eb1819f8c))
* **deps:** bump anchore/scan-action from 3 to 4 ([79cad7b](https://github.com/ZeroGachis/.github/commit/79cad7b5c68b36a602263b02512c6dbd1eace8ed))
* **deps:** bump aws-actions/aws-secretsmanager-get-secrets from 1 to 2 ([0393950](https://github.com/ZeroGachis/.github/commit/03939500b15e097064b06823575497eb47bee924))
* **deps:** bump docker/build-push-action from 5 to 6 ([6f96c62](https://github.com/ZeroGachis/.github/commit/6f96c62d01ca3876c4a3cb013370a4b9922248d9))
* **deps:** bump dorny/test-reporter from 1.8.0 to 1.9.0 ([d774e0e](https://github.com/ZeroGachis/.github/commit/d774e0eb61e277da8dc182a2c8f3702175243fdf))
* **deps:** bump dorny/test-reporter from 1.9.0 to 1.9.1 ([35d13ca](https://github.com/ZeroGachis/.github/commit/35d13ca3c9b5d1213493066d4f515dfb64492ea7))
* **deps:** bump gradle/wrapper-validation-action from 1 to 2 ([f59417c](https://github.com/ZeroGachis/.github/commit/f59417cd0c3a49820b59e3dd7a19faa0ca80b51d))
* **deps:** bump gradle/wrapper-validation-action from 2 to 3 ([3937ec8](https://github.com/ZeroGachis/.github/commit/3937ec84d0bf0a422e853777fb3b98c59d05355a))
* **deps:** bump softprops/action-gh-release from 1 to 2 ([13333b3](https://github.com/ZeroGachis/.github/commit/13333b38900272b4f0c9fae6d9df5a5ad5675da1))
* **deps:** update actions/github-script action to v7 ([6d449af](https://github.com/ZeroGachis/.github/commit/6d449afa1e62acb4f77a2c2274e5b71c41376f65))
* get last version of buildx ([fb5afc4](https://github.com/ZeroGachis/.github/commit/fb5afc4bc2c80e5ce94ca384488c8a567b280e5a))
* handle multiple regions for terraform backend and aws secrets default ([ebae53b](https://github.com/ZeroGachis/.github/commit/ebae53b26e58c558bd8ee675f0b5878bfdd5dd6e))
* increase sleep time for vault dns issue ([8ba01f1](https://github.com/ZeroGachis/.github/commit/8ba01f158e0fcc964f52835fa6d4c0ce86921e49))
* init catalog-info.yaml ([396111f](https://github.com/ZeroGachis/.github/commit/396111f19337d2f8aa275cb68781a9a5eb587bd3))
* **main:** release 4.25.0 ([f551ee6](https://github.com/ZeroGachis/.github/commit/f551ee6cecb3d7673c8f2ea7726db7ea3a73a612))
* **main:** release 4.26.0 ([2d9d817](https://github.com/ZeroGachis/.github/commit/2d9d8176fd8c4dadf3397fd2375d952b1fde627d))
* **main:** release 4.26.1 ([5320ec1](https://github.com/ZeroGachis/.github/commit/5320ec130c29154acd4f5d5c94ba47c93fe719ad))
* **main:** release 4.26.2 ([1314ea4](https://github.com/ZeroGachis/.github/commit/1314ea41aca18da9f06dbb3ad61e86887e634afd))
* **main:** release 4.27.0 ([5476192](https://github.com/ZeroGachis/.github/commit/5476192ff968730867379755070839b5331a2c21))
* **main:** release 4.27.1 ([898765e](https://github.com/ZeroGachis/.github/commit/898765e357ccda32d700f181ac0bf96636c43952))
* **main:** release 4.27.2 ([d31f7b4](https://github.com/ZeroGachis/.github/commit/d31f7b47990b35c6482d5e875345b6035adc7380))
* **main:** release 4.27.3 ([dcff331](https://github.com/ZeroGachis/.github/commit/dcff33197e35f26cc5715c17913182689dc06200))
* **main:** release 4.28.0 ([c729f17](https://github.com/ZeroGachis/.github/commit/c729f17fd42e645a61f4b2bf71ac4ee5f160a100))
* **main:** release 4.29.0 ([829ce38](https://github.com/ZeroGachis/.github/commit/829ce38c6a2cee1f57e3055476a5ea51dd463bc0))
* **main:** release 4.29.1 ([f74417f](https://github.com/ZeroGachis/.github/commit/f74417f9bf74455da7a3fa8637e9eb32be894e86))
* **main:** release 4.30.0 ([6055b74](https://github.com/ZeroGachis/.github/commit/6055b749a47627d2438a1b247ed734e3c955b314))
* **main:** release 4.31.0 ([42ae178](https://github.com/ZeroGachis/.github/commit/42ae178646fa53af27fe356de694f196bddb5158))
* **main:** release 4.31.1 ([48c3c52](https://github.com/ZeroGachis/.github/commit/48c3c5210528d3cf53b938368d15f87107a5f2e8))
* **main:** release 4.31.10 ([7e9387b](https://github.com/ZeroGachis/.github/commit/7e9387b0ade4bc375794d806f9953ac2bffe817f))
* **main:** release 4.31.2 ([a484213](https://github.com/ZeroGachis/.github/commit/a484213271507cd11059684a77c40e05d6899907))
* **main:** release 4.31.3 ([7e9ce0f](https://github.com/ZeroGachis/.github/commit/7e9ce0f7bf075d96c8973382ac975013b4bd37cd))
* **main:** release 4.31.4 ([c014951](https://github.com/ZeroGachis/.github/commit/c01495163ae89d95f824aaabb0c2a63c54ad1461))
* **main:** release 4.31.5 ([3f0775e](https://github.com/ZeroGachis/.github/commit/3f0775ecd5ab7b9b69854f27367df7de0319cad5))
* **main:** release 4.31.6 ([fc808d0](https://github.com/ZeroGachis/.github/commit/fc808d0221becc4922049fb339892ef0edaa765f))
* **main:** release 4.31.7 ([a45f123](https://github.com/ZeroGachis/.github/commit/a45f123cef20741e4ee7ea650fa2df156d20c688))
* **main:** release 4.31.8 ([1a5d4e4](https://github.com/ZeroGachis/.github/commit/1a5d4e4d61eca5ff24bebaae30b1644cd9324b3c))
* **main:** release 4.31.9 ([ac5f645](https://github.com/ZeroGachis/.github/commit/ac5f64500c615e3b5f8c9ecb7621e3226805ba82))
* **main:** release 4.32.0 ([428bc5e](https://github.com/ZeroGachis/.github/commit/428bc5ea27c63ae8cdd5fb9df84d293a1e8dd5f7))
* **main:** release 4.33.0 ([373f802](https://github.com/ZeroGachis/.github/commit/373f802dc3323a08b8d7106a24b56cb3d0e253c6))
* **main:** release 4.33.1 ([2454c71](https://github.com/ZeroGachis/.github/commit/2454c7191dad250fa263a7798139a3b1e1104014))
* **main:** release 4.33.2 ([9d47a90](https://github.com/ZeroGachis/.github/commit/9d47a906bd70df90daf1f75ffb92da65ed420e8b))
* migrate Release system to ReleasePlease ([473dd97](https://github.com/ZeroGachis/.github/commit/473dd97c1a446a82bcdb97b79e0e3b15b22c2ab0))
* only display failed tests ([16150ba](https://github.com/ZeroGachis/.github/commit/16150ba2402445be8d376aa1bff54334735471a3))
* remove dependabot conf ([c8da77f](https://github.com/ZeroGachis/.github/commit/c8da77ffd320e7d0114a00ad18bac762c013ccbc))
* rename create apk workflow ([13372b1](https://github.com/ZeroGachis/.github/commit/13372b15dd675fd936a472f16287ecaf82ecddcc))
* terraform - add aditional_aws_secrets ([e746c7a](https://github.com/ZeroGachis/.github/commit/e746c7adf5fd9ab9b15cbf4ff1e30419d8eccb3d))
* Update CI smartapp to respect distributed arch ([b4a7685](https://github.com/ZeroGachis/.github/commit/b4a76851d8a33609c10f0a80c5f90be29cc29584))
* update CODEOWNERS ([24501b8](https://github.com/ZeroGachis/.github/commit/24501b80390e41fb26094cce4b820bcddf9601f9))
* update CODEOWNERS file ([114da92](https://github.com/ZeroGachis/.github/commit/114da926f793944de7cf2ca57dac308782e94032))
* update name of containerstructure test workflow ([b51ba82](https://github.com/ZeroGachis/.github/commit/b51ba82ca5701462ec8ec1c0c5efaa9f18f706f6))
* update release please conf ([93235c4](https://github.com/ZeroGachis/.github/commit/93235c41d176b2b1549230b89667445f3aad07e1))
* update test-reporter action ([ec8c133](https://github.com/ZeroGachis/.github/commit/ec8c13334765f85173b4384493838dbc33292da3))
* update vault action to avoid EAI_ADDR issue ([783be2b](https://github.com/ZeroGachis/.github/commit/783be2b8a38cc3d4d0c1c7c5a07302a7df639c0e))
* Upgrade postgresql image from 12 to 16 ([feafa1f](https://github.com/ZeroGachis/.github/commit/feafa1f12a412a6bfaffa4eb5f95fbb3d5c22b55))
* Upgrade upload-artifact action to v4 ([74d561a](https://github.com/ZeroGachis/.github/commit/74d561a6c4007cf9b87b2a8c79cf02f107ebc9d1))
* Upgrade Vault to V3 ([4a51184](https://github.com/ZeroGachis/.github/commit/4a5118486eaf8d8ed0cb5d61fbbce42005d3938a))

## [4.33.2](https://github.com/ZeroGachis/.github/compare/v4.33.1...v4.33.2) (2024-08-14)


### Bug Fixes

* hadolint severity level and report trigger ([fa32491](https://github.com/ZeroGachis/.github/commit/fa32491c6a21590da840a2a78f332939efe27a52))

## [4.33.1](https://github.com/ZeroGachis/.github/compare/v4.33.0...v4.33.1) (2024-08-14)


### Bug Fixes

* set trigger for pr comment ([61333f3](https://github.com/ZeroGachis/.github/commit/61333f3024ebf43cbb1fe9275db2af92732cecc4))

## [4.33.0](https://github.com/ZeroGachis/.github/compare/v4.32.0...v4.33.0) (2024-08-14)


### Features

* add hadolint report to PR comment ([bbfaed3](https://github.com/ZeroGachis/.github/commit/bbfaed3c821c17a6fea02d1c60add86175f05709))

## [4.32.0](https://github.com/ZeroGachis/.github/compare/v4.31.10...v4.32.0) (2024-08-07)


### Features

* **release-please:** add output var for release created or not ([7027d1a](https://github.com/ZeroGachis/.github/commit/7027d1ae5cd17d383f7f1fd3ea68e7df2e585025))

## [4.31.10](https://github.com/ZeroGachis/.github/compare/v4.31.9...v4.31.10) (2024-08-07)


### Bug Fixes

* **release-please:** creation of major tag condition  6 ([526c641](https://github.com/ZeroGachis/.github/commit/526c641a15ccb8842fc3dbe0bb19100a62cd0b1f))

## [4.31.9](https://github.com/ZeroGachis/.github/compare/v4.31.8...v4.31.9) (2024-08-07)


### Bug Fixes

* **release-please:** creation of major tag condition  5 ([58fd0e9](https://github.com/ZeroGachis/.github/commit/58fd0e9120fe5625be1c0f98040634c0595797cf))

## [4.31.8](https://github.com/ZeroGachis/.github/compare/v4.31.7...v4.31.8) (2024-08-07)


### Bug Fixes

* **release-please:** creation of major tag condition  4 ([601b27b](https://github.com/ZeroGachis/.github/commit/601b27b0ca1d9c8961b19ff3270d0633f89cbd5a))

## [4.31.7](https://github.com/ZeroGachis/.github/compare/v4.31.6...v4.31.7) (2024-08-07)


### Bug Fixes

* **release-please:** creation of major tag condition  3 ([9f76492](https://github.com/ZeroGachis/.github/commit/9f764922c82f699f56ed11536dc362fe2e21c224))

## [4.31.6](https://github.com/ZeroGachis/.github/compare/v4.31.5...v4.31.6) (2024-08-07)


### Bug Fixes

* **release-please:** creation of major tag condition  2 ([e99f4b0](https://github.com/ZeroGachis/.github/commit/e99f4b00af4994597ca64025c0fc2905fdc71efd))

## [4.31.5](https://github.com/ZeroGachis/.github/compare/v4.31.4...v4.31.5) (2024-08-07)


### Bug Fixes

* **release-please:** creation of major tag condition ([bec703b](https://github.com/ZeroGachis/.github/commit/bec703bc3c1b2054f0bad4bd551530a12f541ee1))


### Miscellaneous Chores

* update release please conf ([93235c4](https://github.com/ZeroGachis/.github/commit/93235c41d176b2b1549230b89667445f3aad07e1))

## 4.31.4 (2024-08-07)

**Full Changelog**: https://github.com/ZeroGachis/.github/compare/v4.31.3...v4.31.4

## 4.31.3 (2024-08-07)

**Full Changelog**: https://github.com/ZeroGachis/.github/compare/v4.31.2...v4.31.3

## [4.31.2](https://github.com/ZeroGachis/.github/compare/v4.31.1...v4.31.2) (2024-08-07)


### Bug Fixes

* **release-please:** don't set terraform_module by default ([6c68bf4](https://github.com/ZeroGachis/.github/commit/6c68bf4202b354a4e8c64eb212689dd9d74bdaf8))

## [4.31.1](https://github.com/ZeroGachis/.github/compare/v4.31.0...v4.31.1) (2024-08-07)


### Bug Fixes

* (release-please): wrong step order to use config file ([017b1fa](https://github.com/ZeroGachis/.github/commit/017b1fa2a101fe9fc51bc32035b56f1d3c7733a1))

## [4.31.0](https://github.com/ZeroGachis/.github/compare/v4.30.0...v4.31.0) (2024-08-07)


### Features

* **release-please:** customize config and manifest file ([4219510](https://github.com/ZeroGachis/.github/commit/42195101758e6e1e58dca3d3553539e6f822f68b))

## [4.30.0](https://github.com/ZeroGachis/.github/compare/v4.29.1...v4.30.0) (2024-08-07)


### Features

* **terraform-infracost:** add tfvars to trigger infracost pipeline ([4c38180](https://github.com/ZeroGachis/.github/commit/4c38180864a721178aafdcbe32700bee0243fba5))

## [4.29.1](https://github.com/ZeroGachis/.github/compare/v4.29.0...v4.29.1) (2024-08-06)


### Bug Fixes

* **terraform:** extra step ([b51c3f5](https://github.com/ZeroGachis/.github/commit/b51c3f5bf1063fb94e5950dda9708b8b84407f51))

## [4.29.0](https://github.com/ZeroGachis/.github/compare/v4.28.0...v4.29.0) (2024-08-06)


### Features

* **infracost:** init workflow ([ded1355](https://github.com/ZeroGachis/.github/commit/ded13554cc449782e0d0fa23b06f557442e55257))

## [4.28.0](https://github.com/ZeroGachis/.github/compare/v4.27.3...v4.28.0) (2024-07-31)


### Features

* Add auto definition of ECR url ([b6d454b](https://github.com/ZeroGachis/.github/commit/b6d454b010e9a3bb11baccd6eecb1c1bd59287fb))
* add build args for aws login to docker build workflow ([64d27eb](https://github.com/ZeroGachis/.github/commit/64d27eba797e541ac944618dae3b9156f6356897))
* add capability to build from private ECR base image ([48c5d9e](https://github.com/ZeroGachis/.github/commit/48c5d9e12f0c8d2e63b1bae7c3340e488d731a57))
* add capability to customize ecr repo name ([ddd2ddb](https://github.com/ZeroGachis/.github/commit/ddd2ddb63e442e4fd78d77f33d61aa1a8769a166))
* add capability to handle other tag into push ecr workflow ([dc6fb64](https://github.com/ZeroGachis/.github/commit/dc6fb64a9192c99d55db6eadbfdbc8a6ebf99b9a))
* Add CodePush serverUrl option to use OTA proxy ([9b13631](https://github.com/ZeroGachis/.github/commit/9b13631477bbca57f5b9922b614a69c8cf3c4122))
* Add Configure AWS Credentials optionnal step ([d71fa65](https://github.com/ZeroGachis/.github/commit/d71fa6504f442cb460fae31d32dcc7fc9b31ba97))
* Add Container Structure Tests workflow ([5a6b755](https://github.com/ZeroGachis/.github/commit/5a6b755ea82129f787fcb127ed129ddeab48b06a))
* add Dockerfile linter workflow ([8472cf3](https://github.com/ZeroGachis/.github/commit/8472cf34d5bedb79b20f0af448321362f2b99913))
* add github release notes workflow ([5a55469](https://github.com/ZeroGachis/.github/commit/5a554691cae5f2f572a4d77c1b7d29a4e847bd5e))
* add latest tag to ECR ([521b2a9](https://github.com/ZeroGachis/.github/commit/521b2a986feba19f33d7b5dca6bb4ca1894ff10b))
* add python publish workflow ([1e67086](https://github.com/ZeroGachis/.github/commit/1e67086be915fed20e831e77427937367b68c4fc))
* add security scan image with Anchore ([1b8a4eb](https://github.com/ZeroGachis/.github/commit/1b8a4eb6d3eb7ac951cc5c2a1858f1bbe54bffd6))
* Allow passing a docker target ([ede6578](https://github.com/ZeroGachis/.github/commit/ede6578fd3095c6f14751d5735566d3dfb187f67))
* avoid some step in build apk in case of PR ([72168bd](https://github.com/ZeroGachis/.github/commit/72168bd41630ace4c42a4e08495036a80ff535bd))
* disable Vault usage on ECR Push image flow ([4585ef6](https://github.com/ZeroGachis/.github/commit/4585ef66dc97c5edd22cd7a8be518202b766426e))
* handle multiple aws region ([17cf4bb](https://github.com/ZeroGachis/.github/commit/17cf4bb076d53e5ceea9441ef721a66a75d99860))
* **release-please:** customize release type ([4977712](https://github.com/ZeroGachis/.github/commit/4977712faf0be5af6c035be341e4bcec0e8ad508))
* **release-please:** make conditionnal major and minor tags ([c51e46e](https://github.com/ZeroGachis/.github/commit/c51e46ee2c25dbcfb728f8bee04d1433bb4d76de))
* **terraform:** login to github to use private module hosted in ouy org ([7566198](https://github.com/ZeroGachis/.github/commit/7566198a64a08777dcf118d4c8c7e1eb54f13eb5))
* **terraform:** use dynamic token github generation with vault ([e0d4c5b](https://github.com/ZeroGachis/.github/commit/e0d4c5b9d6922935a9160c7291c0624bfca7980c))


### Bug Fixes

* Add missing permission to publish report ([5dd1e53](https://github.com/ZeroGachis/.github/commit/5dd1e532af1c6017de129052137be0a0150c8de8))
* add output for push ecr ([03ae984](https://github.com/ZeroGachis/.github/commit/03ae98424d3f51b34b9ec98c2a9ad8188c7da063))
* build failed when vault is disable ([79605a9](https://github.com/ZeroGachis/.github/commit/79605a95fc246d6ed02323443acf1926361fe0ff))
* build image aws only readonly ([b51c996](https://github.com/ZeroGachis/.github/commit/b51c996c394e7b209bda47d1a04b41454134f974))
* build image workflow - add domain owner ([7be8d66](https://github.com/ZeroGachis/.github/commit/7be8d662c31ee71cb6c1f733d45e2eef8573f927))
* build workflow - enable aws creds outputs vars ([00418e3](https://github.com/ZeroGachis/.github/commit/00418e375ae00ec986260318dd2f739fa65cc4dd))
* build x temp version ([1d5bd19](https://github.com/ZeroGachis/.github/commit/1d5bd19efa1132c5b0e8c37ae56e4fe8797e4858))
* catalog info ([f89940d](https://github.com/ZeroGachis/.github/commit/f89940de996ce09be5f540e9447b74d4dc90898c))
* catalog-info yaml ([214b2d4](https://github.com/ZeroGachis/.github/commit/214b2d4ccb7d4efbbe21605a498d4c66134632cf))
* codepush ci ([c934195](https://github.com/ZeroGachis/.github/commit/c934195501fcdd982b6894b4bb7ecdf85ea8f257))
* create APK if condition issue ([73a9ae1](https://github.com/ZeroGachis/.github/commit/73a9ae18c203c0e7c11001a45e523d6e69723e24))
* delete test-report hadolint ([529e19b](https://github.com/ZeroGachis/.github/commit/529e19b33ffe9d24e12c29e7fd1f658eb2ccff3c))
* disable auto latest label ([2b0cd1e](https://github.com/ZeroGachis/.github/commit/2b0cd1ed871d7173cf740b967ad598a60d8925e6))
* github secret variable interpolation ([a77f150](https://github.com/ZeroGachis/.github/commit/a77f15053533575c45c804c0315021dd48cf0c37))
* increase delay and retry count ([950aca7](https://github.com/ZeroGachis/.github/commit/950aca7bd5379a53c5f5115f5bd8a957022be588))
* linter report file issue ([7cde3a6](https://github.com/ZeroGachis/.github/commit/7cde3a62ac86c6a8d85a2e25397e52ab860d7675))
* missing docker tag command ([b30b90e](https://github.com/ZeroGachis/.github/commit/b30b90e89dd0cb717fab4800941ebbab5d7fc986))
* **release-please:** fix boolean interpretation inside github workflow ([6e19306](https://github.com/ZeroGachis/.github/commit/6e193069d554deab6e33351de36697a4ac643245))
* **release-please:** fix boolean interpretation inside github workflow  2 ([a0cee5a](https://github.com/ZeroGachis/.github/commit/a0cee5a4497c376403fd19459a448684af4f09ca))
* **release-please:** fix boolean interpretation inside github workflow  3 ([1b2c126](https://github.com/ZeroGachis/.github/commit/1b2c12657be7a48e1e809d0ca1fbfc7df5e24653))
* syntax issue on create apk artifact workflow ([9202fec](https://github.com/ZeroGachis/.github/commit/9202fec4959e58f50fb03c08c294f12571ad8016))
* Temporary fix BuildX version ([1e0af30](https://github.com/ZeroGachis/.github/commit/1e0af3040f856792874186caaa8978ae22f63fc0))
* **terrafom:** syntax issue when input/vault_secrets is not empty ([86268d8](https://github.com/ZeroGachis/.github/commit/86268d86189e4961011385147fb193f43901a90b))
* terraform workflows - duplicate bucket variable ([5234e47](https://github.com/ZeroGachis/.github/commit/5234e47bb8b14cab8024f53cc761a91bf8df3f18))
* **terraform:** condition for login to private github org ([9118e67](https://github.com/ZeroGachis/.github/commit/9118e67c2ae5b5004b6ea0842d0e293666c9cbf6))
* variabilize bucket for keystore ([755d585](https://github.com/ZeroGachis/.github/commit/755d585db531c42e76228e5c5c1ed92a0f4c867a))
* vault action retry to avoid dns issue ([47d2708](https://github.com/ZeroGachis/.github/commit/47d270860e70ceae773b37ecad8a80972779d969))
* vault url not required anymore ([0b47629](https://github.com/ZeroGachis/.github/commit/0b47629814c7656e0a23ddb93cf4a12f77df7722))
* vault url required 2 ([9d05375](https://github.com/ZeroGachis/.github/commit/9d05375d70c3c9058393c8b96a8f8f61ba9243c5))

## [4.27.3](https://github.com/ZeroGachis/.github/compare/v4.27.2...v4.27.3) (2024-07-31)


### Bug Fixes

* **release-please:** fix boolean interpretation inside github workflow  3 ([1b2c126](https://github.com/ZeroGachis/.github/commit/1b2c12657be7a48e1e809d0ca1fbfc7df5e24653))

## [4.27.2](https://github.com/ZeroGachis/.github/compare/v4.27.1...v4.27.2) (2024-07-31)


### Bug Fixes

* **release-please:** fix boolean interpretation inside github workflow  2 ([a0cee5a](https://github.com/ZeroGachis/.github/commit/a0cee5a4497c376403fd19459a448684af4f09ca))

## [4.27.1](https://github.com/ZeroGachis/.github/compare/v4.27.0...v4.27.1) (2024-07-31)


### Bug Fixes

* **release-please:** fix boolean interpretation inside github workflow ([6e19306](https://github.com/ZeroGachis/.github/commit/6e193069d554deab6e33351de36697a4ac643245))

## [4.27.0](https://github.com/ZeroGachis/.github/compare/v4.26.2...v4.27.0) (2024-07-31)


### Features

* Add auto definition of ECR url ([b6d454b](https://github.com/ZeroGachis/.github/commit/b6d454b010e9a3bb11baccd6eecb1c1bd59287fb))
* add build args for aws login to docker build workflow ([64d27eb](https://github.com/ZeroGachis/.github/commit/64d27eba797e541ac944618dae3b9156f6356897))
* add capability to build from private ECR base image ([48c5d9e](https://github.com/ZeroGachis/.github/commit/48c5d9e12f0c8d2e63b1bae7c3340e488d731a57))
* add capability to customize ecr repo name ([ddd2ddb](https://github.com/ZeroGachis/.github/commit/ddd2ddb63e442e4fd78d77f33d61aa1a8769a166))
* add capability to handle other tag into push ecr workflow ([dc6fb64](https://github.com/ZeroGachis/.github/commit/dc6fb64a9192c99d55db6eadbfdbc8a6ebf99b9a))
* Add CodePush serverUrl option to use OTA proxy ([9b13631](https://github.com/ZeroGachis/.github/commit/9b13631477bbca57f5b9922b614a69c8cf3c4122))
* Add Configure AWS Credentials optionnal step ([d71fa65](https://github.com/ZeroGachis/.github/commit/d71fa6504f442cb460fae31d32dcc7fc9b31ba97))
* Add Container Structure Tests workflow ([5a6b755](https://github.com/ZeroGachis/.github/commit/5a6b755ea82129f787fcb127ed129ddeab48b06a))
* add Dockerfile linter workflow ([8472cf3](https://github.com/ZeroGachis/.github/commit/8472cf34d5bedb79b20f0af448321362f2b99913))
* add github release notes workflow ([5a55469](https://github.com/ZeroGachis/.github/commit/5a554691cae5f2f572a4d77c1b7d29a4e847bd5e))
* add latest tag to ECR ([521b2a9](https://github.com/ZeroGachis/.github/commit/521b2a986feba19f33d7b5dca6bb4ca1894ff10b))
* add python publish workflow ([1e67086](https://github.com/ZeroGachis/.github/commit/1e67086be915fed20e831e77427937367b68c4fc))
* add security scan image with Anchore ([1b8a4eb](https://github.com/ZeroGachis/.github/commit/1b8a4eb6d3eb7ac951cc5c2a1858f1bbe54bffd6))
* Allow passing a docker target ([ede6578](https://github.com/ZeroGachis/.github/commit/ede6578fd3095c6f14751d5735566d3dfb187f67))
* avoid some step in build apk in case of PR ([72168bd](https://github.com/ZeroGachis/.github/commit/72168bd41630ace4c42a4e08495036a80ff535bd))
* disable Vault usage on ECR Push image flow ([4585ef6](https://github.com/ZeroGachis/.github/commit/4585ef66dc97c5edd22cd7a8be518202b766426e))
* handle multiple aws region ([17cf4bb](https://github.com/ZeroGachis/.github/commit/17cf4bb076d53e5ceea9441ef721a66a75d99860))
* **release-please:** make conditionnal major and minor tags ([c51e46e](https://github.com/ZeroGachis/.github/commit/c51e46ee2c25dbcfb728f8bee04d1433bb4d76de))
* **terraform:** login to github to use private module hosted in ouy org ([7566198](https://github.com/ZeroGachis/.github/commit/7566198a64a08777dcf118d4c8c7e1eb54f13eb5))
* **terraform:** use dynamic token github generation with vault ([e0d4c5b](https://github.com/ZeroGachis/.github/commit/e0d4c5b9d6922935a9160c7291c0624bfca7980c))


### Bug Fixes

* Add missing permission to publish report ([5dd1e53](https://github.com/ZeroGachis/.github/commit/5dd1e532af1c6017de129052137be0a0150c8de8))
* add output for push ecr ([03ae984](https://github.com/ZeroGachis/.github/commit/03ae98424d3f51b34b9ec98c2a9ad8188c7da063))
* build failed when vault is disable ([79605a9](https://github.com/ZeroGachis/.github/commit/79605a95fc246d6ed02323443acf1926361fe0ff))
* build image aws only readonly ([b51c996](https://github.com/ZeroGachis/.github/commit/b51c996c394e7b209bda47d1a04b41454134f974))
* build image workflow - add domain owner ([7be8d66](https://github.com/ZeroGachis/.github/commit/7be8d662c31ee71cb6c1f733d45e2eef8573f927))
* build workflow - enable aws creds outputs vars ([00418e3](https://github.com/ZeroGachis/.github/commit/00418e375ae00ec986260318dd2f739fa65cc4dd))
* build x temp version ([1d5bd19](https://github.com/ZeroGachis/.github/commit/1d5bd19efa1132c5b0e8c37ae56e4fe8797e4858))
* catalog info ([f89940d](https://github.com/ZeroGachis/.github/commit/f89940de996ce09be5f540e9447b74d4dc90898c))
* catalog-info yaml ([214b2d4](https://github.com/ZeroGachis/.github/commit/214b2d4ccb7d4efbbe21605a498d4c66134632cf))
* codepush ci ([c934195](https://github.com/ZeroGachis/.github/commit/c934195501fcdd982b6894b4bb7ecdf85ea8f257))
* create APK if condition issue ([73a9ae1](https://github.com/ZeroGachis/.github/commit/73a9ae18c203c0e7c11001a45e523d6e69723e24))
* delete test-report hadolint ([529e19b](https://github.com/ZeroGachis/.github/commit/529e19b33ffe9d24e12c29e7fd1f658eb2ccff3c))
* disable auto latest label ([2b0cd1e](https://github.com/ZeroGachis/.github/commit/2b0cd1ed871d7173cf740b967ad598a60d8925e6))
* github secret variable interpolation ([a77f150](https://github.com/ZeroGachis/.github/commit/a77f15053533575c45c804c0315021dd48cf0c37))
* increase delay and retry count ([950aca7](https://github.com/ZeroGachis/.github/commit/950aca7bd5379a53c5f5115f5bd8a957022be588))
* linter report file issue ([7cde3a6](https://github.com/ZeroGachis/.github/commit/7cde3a62ac86c6a8d85a2e25397e52ab860d7675))
* missing docker tag command ([b30b90e](https://github.com/ZeroGachis/.github/commit/b30b90e89dd0cb717fab4800941ebbab5d7fc986))
* syntax issue on create apk artifact workflow ([9202fec](https://github.com/ZeroGachis/.github/commit/9202fec4959e58f50fb03c08c294f12571ad8016))
* Temporary fix BuildX version ([1e0af30](https://github.com/ZeroGachis/.github/commit/1e0af3040f856792874186caaa8978ae22f63fc0))
* **terrafom:** syntax issue when input/vault_secrets is not empty ([86268d8](https://github.com/ZeroGachis/.github/commit/86268d86189e4961011385147fb193f43901a90b))
* terraform workflows - duplicate bucket variable ([5234e47](https://github.com/ZeroGachis/.github/commit/5234e47bb8b14cab8024f53cc761a91bf8df3f18))
* **terraform:** condition for login to private github org ([9118e67](https://github.com/ZeroGachis/.github/commit/9118e67c2ae5b5004b6ea0842d0e293666c9cbf6))
* variabilize bucket for keystore ([755d585](https://github.com/ZeroGachis/.github/commit/755d585db531c42e76228e5c5c1ed92a0f4c867a))
* vault action retry to avoid dns issue ([47d2708](https://github.com/ZeroGachis/.github/commit/47d270860e70ceae773b37ecad8a80972779d969))
* vault url not required anymore ([0b47629](https://github.com/ZeroGachis/.github/commit/0b47629814c7656e0a23ddb93cf4a12f77df7722))
* vault url required 2 ([9d05375](https://github.com/ZeroGachis/.github/commit/9d05375d70c3c9058393c8b96a8f8f61ba9243c5))

## [4.26.2](https://github.com/ZeroGachis/.github/compare/v4.26.1...v4.26.2) (2024-07-24)


### Bug Fixes

* **terraform:** condition for login to private github org ([9118e67](https://github.com/ZeroGachis/.github/commit/9118e67c2ae5b5004b6ea0842d0e293666c9cbf6))

## [4.26.1](https://github.com/ZeroGachis/.github/compare/v4.26.0...v4.26.1) (2024-07-24)


### Bug Fixes

* **terrafom:** syntax issue when input/vault_secrets is not empty ([86268d8](https://github.com/ZeroGachis/.github/commit/86268d86189e4961011385147fb193f43901a90b))

## [4.26.0](https://github.com/ZeroGachis/.github/compare/v4.25.0...v4.26.0) (2024-07-24)


### Features

* Add auto definition of ECR url ([b6d454b](https://github.com/ZeroGachis/.github/commit/b6d454b010e9a3bb11baccd6eecb1c1bd59287fb))
* add build args for aws login to docker build workflow ([64d27eb](https://github.com/ZeroGachis/.github/commit/64d27eba797e541ac944618dae3b9156f6356897))
* add capability to build from private ECR base image ([48c5d9e](https://github.com/ZeroGachis/.github/commit/48c5d9e12f0c8d2e63b1bae7c3340e488d731a57))
* add capability to customize ecr repo name ([ddd2ddb](https://github.com/ZeroGachis/.github/commit/ddd2ddb63e442e4fd78d77f33d61aa1a8769a166))
* add capability to handle other tag into push ecr workflow ([dc6fb64](https://github.com/ZeroGachis/.github/commit/dc6fb64a9192c99d55db6eadbfdbc8a6ebf99b9a))
* Add CodePush serverUrl option to use OTA proxy ([9b13631](https://github.com/ZeroGachis/.github/commit/9b13631477bbca57f5b9922b614a69c8cf3c4122))
* Add Configure AWS Credentials optionnal step ([d71fa65](https://github.com/ZeroGachis/.github/commit/d71fa6504f442cb460fae31d32dcc7fc9b31ba97))
* Add Container Structure Tests workflow ([5a6b755](https://github.com/ZeroGachis/.github/commit/5a6b755ea82129f787fcb127ed129ddeab48b06a))
* add Dockerfile linter workflow ([8472cf3](https://github.com/ZeroGachis/.github/commit/8472cf34d5bedb79b20f0af448321362f2b99913))
* add github release notes workflow ([5a55469](https://github.com/ZeroGachis/.github/commit/5a554691cae5f2f572a4d77c1b7d29a4e847bd5e))
* add latest tag to ECR ([521b2a9](https://github.com/ZeroGachis/.github/commit/521b2a986feba19f33d7b5dca6bb4ca1894ff10b))
* add python publish workflow ([1e67086](https://github.com/ZeroGachis/.github/commit/1e67086be915fed20e831e77427937367b68c4fc))
* add security scan image with Anchore ([1b8a4eb](https://github.com/ZeroGachis/.github/commit/1b8a4eb6d3eb7ac951cc5c2a1858f1bbe54bffd6))
* Allow passing a docker target ([ede6578](https://github.com/ZeroGachis/.github/commit/ede6578fd3095c6f14751d5735566d3dfb187f67))
* avoid some step in build apk in case of PR ([72168bd](https://github.com/ZeroGachis/.github/commit/72168bd41630ace4c42a4e08495036a80ff535bd))
* disable Vault usage on ECR Push image flow ([4585ef6](https://github.com/ZeroGachis/.github/commit/4585ef66dc97c5edd22cd7a8be518202b766426e))
* handle multiple aws region ([17cf4bb](https://github.com/ZeroGachis/.github/commit/17cf4bb076d53e5ceea9441ef721a66a75d99860))
* **terraform:** login to github to use private module hosted in ouy org ([7566198](https://github.com/ZeroGachis/.github/commit/7566198a64a08777dcf118d4c8c7e1eb54f13eb5))
* **terraform:** use dynamic token github generation with vault ([e0d4c5b](https://github.com/ZeroGachis/.github/commit/e0d4c5b9d6922935a9160c7291c0624bfca7980c))


### Bug Fixes

* Add missing permission to publish report ([5dd1e53](https://github.com/ZeroGachis/.github/commit/5dd1e532af1c6017de129052137be0a0150c8de8))
* add output for push ecr ([03ae984](https://github.com/ZeroGachis/.github/commit/03ae98424d3f51b34b9ec98c2a9ad8188c7da063))
* build failed when vault is disable ([79605a9](https://github.com/ZeroGachis/.github/commit/79605a95fc246d6ed02323443acf1926361fe0ff))
* build image aws only readonly ([b51c996](https://github.com/ZeroGachis/.github/commit/b51c996c394e7b209bda47d1a04b41454134f974))
* build image workflow - add domain owner ([7be8d66](https://github.com/ZeroGachis/.github/commit/7be8d662c31ee71cb6c1f733d45e2eef8573f927))
* build workflow - enable aws creds outputs vars ([00418e3](https://github.com/ZeroGachis/.github/commit/00418e375ae00ec986260318dd2f739fa65cc4dd))
* build x temp version ([1d5bd19](https://github.com/ZeroGachis/.github/commit/1d5bd19efa1132c5b0e8c37ae56e4fe8797e4858))
* catalog info ([f89940d](https://github.com/ZeroGachis/.github/commit/f89940de996ce09be5f540e9447b74d4dc90898c))
* catalog-info yaml ([214b2d4](https://github.com/ZeroGachis/.github/commit/214b2d4ccb7d4efbbe21605a498d4c66134632cf))
* codepush ci ([c934195](https://github.com/ZeroGachis/.github/commit/c934195501fcdd982b6894b4bb7ecdf85ea8f257))
* create APK if condition issue ([73a9ae1](https://github.com/ZeroGachis/.github/commit/73a9ae18c203c0e7c11001a45e523d6e69723e24))
* delete test-report hadolint ([529e19b](https://github.com/ZeroGachis/.github/commit/529e19b33ffe9d24e12c29e7fd1f658eb2ccff3c))
* disable auto latest label ([2b0cd1e](https://github.com/ZeroGachis/.github/commit/2b0cd1ed871d7173cf740b967ad598a60d8925e6))
* github secret variable interpolation ([a77f150](https://github.com/ZeroGachis/.github/commit/a77f15053533575c45c804c0315021dd48cf0c37))
* increase delay and retry count ([950aca7](https://github.com/ZeroGachis/.github/commit/950aca7bd5379a53c5f5115f5bd8a957022be588))
* linter report file issue ([7cde3a6](https://github.com/ZeroGachis/.github/commit/7cde3a62ac86c6a8d85a2e25397e52ab860d7675))
* missing docker tag command ([b30b90e](https://github.com/ZeroGachis/.github/commit/b30b90e89dd0cb717fab4800941ebbab5d7fc986))
* syntax issue on create apk artifact workflow ([9202fec](https://github.com/ZeroGachis/.github/commit/9202fec4959e58f50fb03c08c294f12571ad8016))
* Temporary fix BuildX version ([1e0af30](https://github.com/ZeroGachis/.github/commit/1e0af3040f856792874186caaa8978ae22f63fc0))
* terraform workflows - duplicate bucket variable ([5234e47](https://github.com/ZeroGachis/.github/commit/5234e47bb8b14cab8024f53cc761a91bf8df3f18))
* variabilize bucket for keystore ([755d585](https://github.com/ZeroGachis/.github/commit/755d585db531c42e76228e5c5c1ed92a0f4c867a))
* vault action retry to avoid dns issue ([47d2708](https://github.com/ZeroGachis/.github/commit/47d270860e70ceae773b37ecad8a80972779d969))
* vault url not required anymore ([0b47629](https://github.com/ZeroGachis/.github/commit/0b47629814c7656e0a23ddb93cf4a12f77df7722))
* vault url required 2 ([9d05375](https://github.com/ZeroGachis/.github/commit/9d05375d70c3c9058393c8b96a8f8f61ba9243c5))

## [4.25.0](https://github.com/ZeroGachis/.github/compare/4.24.0...v4.25.0) (2024-07-23)


### Features

* **terraform:** login to github to use private module hosted in ouy org ([7566198](https://github.com/ZeroGachis/.github/commit/7566198a64a08777dcf118d4c8c7e1eb54f13eb5))

## [1.0.0] - 2022-11-30

### Added
- Init Github Action template for Terraform and Docker steps

## [1.0.1] - 2022-12-05

### Fixed
- Variabilize repo for ECR push github template

## [1.1.0] - 2022-12-08

### Added
- Create template workflow to run docker command and upload artifact

## [1.2.0] - 2022-12-12

### Added
- Add capability to enable test report to docker workflows

## [1.3.0] - 2022-12-13

### Added
- Add capability to disable github checkout for docker workflows

## [1.3.1] - 2022-12-14

### Fixed
- Test Report actions issue with git repository

## [1.3.2] - 2022-12-14

### Fixed
- Test Report actions issue with git repository - workdir
- Terraform summary issue in some usecase

## [1.4.0] - 2022-12-15

### Fixed
- Use legacy Test report plugin to disable git ls command

## [2.0.0] - 2023-02-03

### Added
- Use Hashicorp Vault to store AWS secret for Terraform workflow

## [2.1.0] - 2023-02-07

### Added
- Add Terraform substep name input
- Add working dir in terraform workflow

## [2.2.0] - 2023-02-16

### Added
- Add Vault secrets handle to all workflows

## [2.3.0] - 2023-02-17

### Added
- Generic new workflows : Run python command and Run aws command
- Simplify Terraform workflow (AWS Key as Env variable)

## [2.4.0] - 2023-05-17
### Fixed
- Dependabot bump versions

## [2.5.0] - 2023-05-24
### Fixed
- Terraform status

## [2.6.0] - 2023-06-07
### Added
- Vault custom secret for Docker upload artifact workflow

## [2.7.0] - 2023-07-24
### Added
- Customize capability for terraform parallelism


## [2.8.0] - 2023-08-11
### Updated
- Tailscale v1 to v2


## [3.0.0] - 2023-08-11

### Breaking Change
- AWS auth change, be careful to declare all needed vars as inputs or envs vars to use this version
### Updated
- Github OIDC auth for AWS and multiaccount
- Support for multi account on Datadog and AWS

## [3.1.0] - 2023-09-12

### Added
- Terraform workflow have capabity to work on subdirectory
- Terraform workflow - Variabilize AWS Secrets to be override

## [3.2.0] - 2023-09-12

### Added
- Terraform backend configuration customization

## [3.7.0] - 2023-11-15

### Added
-  Vault custom secret for Datadog client API key entry for Vault
