# Changelog

## [0.9.4](https://github.com/java-loader/jlo/compare/jlo-bin-v0.9.3...jlo-bin-v0.9.4) (2026-12-13)


### Bug Fixes

* give up on a server that stops answering ([75a2ae5](https://github.com/java-loader/jlo/commit/75a2ae513237dc82507e3c769ca37c8c787bdbbf))
* **list:** offer early-access builds only up to the newest major built ([85dc245](https://github.com/java-loader/jlo/commit/85dc2454fa304054a3dde7f153dd764d3894d6a2))
* **selfupdate:** drop the hint to a script the repository does not have ([1db439d](https://github.com/java-loader/jlo/commit/1db439d8e82ae46ace214c08cd5c4956cc65fcf5))

## [0.9.3](https://github.com/java-loader/jlo/compare/jlo-bin-v0.9.2...jlo-bin-v0.9.3) (2026-11-22)


### Bug Fixes

* **homebrew:** keep the rendered formula within brew style's line limit ([ec3fddd](https://github.com/java-loader/jlo/commit/ec3fddd3831f7469c8e3af54c7f0d5feba9b07ac))

## [0.9.2](https://github.com/java-loader/jlo/compare/jlo-bin-v0.9.1...jlo-bin-v0.9.2) (2026-11-22)


### Bug Fixes

* **cli:** name default.jlorc in the version help and share repeated paragraphs ([719c19c](https://github.com/java-loader/jlo/commit/719c19c17efa0e3ef7370dd15579d0cbea112949))

## [0.9.1](https://github.com/java-loader/jlo/compare/jlo-bin-v0.9.0...jlo-bin-v0.9.1) (2026-11-01)


### Bug Fixes

* **progress:** show a package once when it unpacks with no download in progress ([77d0a64](https://github.com/java-loader/jlo/commit/77d0a6489f08ab8e0ebe546443b906ad59125f06))
* **deps:** update webpki-root-certs to 1.0.11, which drops the distrusted emSign roots (RUSTSEC-2025-0141) ([8cd51d0](https://github.com/java-loader/jlo/commit/8cd51d00a54c5d9e7e94f2a6ea604f4eb9e15f42))

## [0.9.0](https://github.com/java-loader/jlo/compare/jlo-bin-v0.8.0...jlo-bin-v0.9.0) (2026-10-19)


### ⚠ BREAKING CHANGES

* **install:** a failed name no longer stops `jlo install`/`jlo update` with several names; the names after it are installed and replaced too, and the run exits 1. A run stopped by SIGINT or SIGTERM now cleans up and exits 130 or 143 instead of dying of the signal.
* **install:** report a store diff under one progress bar for the run
* **list:** name each state in words and drop the section headings

### Features

* **current:** add --json, sharing list's vocabulary ([8212871](https://github.com/java-loader/jlo/commit/82128712f0b3516f9f025656bb1b6a0001167a61))
* **install:** download the next JDK while the previous one unpacks ([8c6829e](https://github.com/java-loader/jlo/commit/8c6829e79426acd87aa7d62aba6840f83d445fd1))
* **install:** report a store diff under one progress bar for the run ([ebb2af6](https://github.com/java-loader/jlo/commit/ebb2af62b1f5e7990c360621b2ac90d2736505d5))
* **list:** add --json, one document per listing ([c489d3f](https://github.com/java-loader/jlo/commit/c489d3f79194d6b06cd9d5a5411ba33c13275090))
* **list:** name each state in words and drop the section headings ([9f648ae](https://github.com/java-loader/jlo/commit/9f648aedcc47dd421c470f3249368b1abbbba99f))
* **progress:** show the download in progress and the package unpacking ([29cbf58](https://github.com/java-loader/jlo/commit/29cbf5854c312f46ea4a04cc5cb3830073bca15b))
* **ui:** bold the commands a hint quotes ([de38d98](https://github.com/java-loader/jlo/commit/de38d98f07d3fb5ad6113b1196ca5f91f88ec360))


### Bug Fixes

* **homebrew:** caveats print both profile lines as one block ([313bfe5](https://github.com/java-loader/jlo/commit/313bfe556f45fbd1191ea8a761fe9ce5fcb1b3ea))
* **progress:** count downloads in the order they begin and fit 80 columns ([c1fb4f0](https://github.com/java-loader/jlo/commit/c1fb4f0c1669724df32a78c9f165a2e0c611fa2c))

## [0.8.0](https://github.com/java-loader/jlo/compare/jlo-bin-v0.7.0...jlo-bin-v0.8.0) (2026-09-29)


### ⚠ BREAKING CHANGES

* **env:** refuse on a terminal, naming the missing profile line

### Features

* **env:** refuse on a terminal, naming the missing profile line ([8af3e30](https://github.com/java-loader/jlo/commit/8af3e30efae4d971282261d6978a4fb5f17bde1d))


### Bug Fixes

* **env:** name the profile line of a custom JLO_HOME the shell does not export ([ad1d914](https://github.com/java-loader/jlo/commit/ad1d9146e7a1404a45c49ce118abfd21a64dff9b))
* **env:** the refusal names bash's login files and echoes only a valid version ([ef4f4d2](https://github.com/java-loader/jlo/commit/ef4f4d216a46129c629b40c11845429e828c695f))
* **homebrew:** caveats print the profile lines copyable, in the installer's form ([a9f5bd9](https://github.com/java-loader/jlo/commit/a9f5bd951733ebb39f9cb303e5f0e5f36e7bd77b))

## [0.7.0](https://github.com/java-loader/jlo/compare/jlo-bin-v0.6.0...jlo-bin-v0.7.0) (2026-09-29)


### ⚠ BREAKING CHANGES

* **store:** JDKs installed by jlo 0.6.0 or earlier (directories named by bare version, e.g. 21.0.3+9) are no longer recognised: not used, updated or deleted. jlo list shows them under "Not managed by jlo"; delete them and their .jlo-managed files by hand, and run jlo install for the versions you need.

### Features

* **install:** keg mode for the install verb ([a01e4cf](https://github.com/java-loader/jlo/commit/a01e4cf42813a77329f7bf49ef6136286070bf1d))
* **list:** say why the directories under "Not managed by jlo" are left alone ([f218519](https://github.com/java-loader/jlo/commit/f2185198699b064620acf696809705ec46111644))
* **shell:** the wrapper runs the binary jlo.sh names ([258049d](https://github.com/java-loader/jlo/commit/258049d35e0a19258adb72c2345e9430e7412c72))
* **store:** ownership is the directory name jlo-temurin-&lt;semver&gt; ([bccc45e](https://github.com/java-loader/jlo/commit/bccc45e12a57bce4d98399f09a327d0cec0285f6))


### Bug Fixes

* **homebrew:** profile lines that end a set -e profile cleanly after an uninstall ([0ad106c](https://github.com/java-loader/jlo/commit/0ad106cb994023008c703f5ab3b92da9637d143d))
* **list:** drop the bare-version upgrade line ([4e40c95](https://github.com/java-loader/jlo/commit/4e40c95e60499a0197556e28e21ca396de660f0a))

## [0.6.0](https://github.com/java-loader/jlo/compare/jlo-bin-v0.5.0...jlo-bin-v0.6.0) (2026-09-27)


### ⚠ BREAKING CHANGES

* **ui:** keep only the output lines a user would be lost without
* drop pre-1.0 compatibility code
* **install:** drop the receipt, self-heal and the publication lock
* **selfupdate:** run the newest release's install.sh instead of a Rust updater
* **install.sh:** refuse a release without a checksum or a hashing tool
* **init:** `jlo init` and `jlo init --global` no longer default to the latest release; name the version, e.g. `jlo init 25`.

### Features

* **init:** require a version ([7004d9a](https://github.com/java-loader/jlo/commit/7004d9aba123f7699f16d707b2e6e111ecfd2a02))
* **install:** print one fixed activation text instead of guessing the profile ([51c4db6](https://github.com/java-loader/jlo/commit/51c4db65ef25fbba9c3918a9addb23ed440b711a))
* **selfupdate:** run the newest release's install.sh instead of a Rust updater ([74a6d4e](https://github.com/java-loader/jlo/commit/74a6d4ee05e8636b7f3a51e33d445d9496e393cb))
* **update:** say when a newer J'Lo exists ([cd79c97](https://github.com/java-loader/jlo/commit/cd79c9725107dc767e7d133c058133b6f041f48c))


### Bug Fixes

* **conf:** offline dry-run message no longer claims no JDK is installed ([54cd44e](https://github.com/java-loader/jlo/commit/54cd44e4b1372e7a7b2ab5fbdacb58e4d615a594))
* **install.sh:** refuse a release without a checksum or a hashing tool ([c0e2d1c](https://github.com/java-loader/jlo/commit/c0e2d1c90bbb471c3031e298aa4b884ee0218ddd))
* **install:** name the file the PATH hint belongs in ([948ea7a](https://github.com/java-loader/jlo/commit/948ea7a05bdffb3aba14e683c5e3d800a6e55b51))
* **install:** never sweep the staging directory the running binary came from ([99f8beb](https://github.com/java-loader/jlo/commit/99f8bebea9ea3fa61ef4a696b84a9f7cc107069f))
* **install:** stop switching off an existing ~/.profile for bash on macOS ([5733a74](https://github.com/java-loader/jlo/commit/5733a7424449c7db7e7301ec92dd578425ae39a9))
* pass the CI's ShellCheck and clippy 1.98 ([f62041f](https://github.com/java-loader/jlo/commit/f62041f6b50260b7168bfa2c7bc9bea3e2d59479))
* **selfupdate:** name the install line when the installer cannot be downloaded ([92237f9](https://github.com/java-loader/jlo/commit/92237f9b09774fd3b4ab59040a68760629340eb8))
* **selfupdate:** point the recovery hint at the released install.sh ([cf06c63](https://github.com/java-loader/jlo/commit/cf06c638800f4e6f3b8b7e62d91941dd47591c2f))
* **shell:** find jlo-bin when a host replays the wrapper without JLO_HOME ([ae06224](https://github.com/java-loader/jlo/commit/ae0622421ef353fee5bf0ef67c0750fced1f1b77))
* **store:** keep a staging directory whose age cannot be read ([8f6e816](https://github.com/java-loader/jlo/commit/8f6e8164583397391030b75bfb857f8d5bafe42f))
* **store:** order names the way `jlo list` does, everywhere ([bb3e81e](https://github.com/java-loader/jlo/commit/bb3e81ecf42c1c03bde96f74c131b813700429df))
* **store:** pass over vendor-named JDKs in silence on remove --superseded ([639b2a6](https://github.com/java-loader/jlo/commit/639b2a6a69515c257fc5129959431511e076e4d2))
* **store:** take the JDK back out when its marker cannot be written ([b1eb6df](https://github.com/java-loader/jlo/commit/b1eb6df5777acfb76209394362a240c94f304083))
* **update:** read a missing JDK store as nothing to update ([f8a4d63](https://github.com/java-loader/jlo/commit/f8a4d63f6ebca3737fb4dada36c3f1f7ba9d5b3a))


### Performance Improvements

* **resolve:** list the store for cascade stage 3 only when no config answers ([c4b8958](https://github.com/java-loader/jlo/commit/c4b8958bdd52e52ecf7924f315a54230dc385fb4))


### Code Refactoring

* drop pre-1.0 compatibility code ([f18dffa](https://github.com/java-loader/jlo/commit/f18dffa27d10dbc7ae467a044398c9fad9f75272))
* **install:** drop the receipt, self-heal and the publication lock ([a6d932a](https://github.com/java-loader/jlo/commit/a6d932ae93aade722acb46911f87271446a9ed8d))
* **ui:** keep only the output lines a user would be lost without ([55be43d](https://github.com/java-loader/jlo/commit/55be43ddd36863c887d5ac697327a0195e2ee2f2))

## [0.5.0](https://github.com/java-loader/jlo/compare/jlo-bin-v0.4.0...jlo-bin-v0.5.0) (2026-09-24)


### ⚠ BREAKING CHANGES

* **list:** installed and available sections with a glyph gutter
* **list:** the `jlo list` row format changes.
* the wrapper evaluates only a marked payload; live build replaced only when wrapped
* `jlo update --all` is removed; a bare `jlo update` does what it did. `jlo update` without a version no longer resolves through .jlorc / default.jlorc / the newest install. `jlo install` now deletes the builds it supersedes and its stdout is evaluated by the shell wrapper.

### Features

* **adoptium:** fetch early-access metadata from the feature-releases endpoint ([7a2b925](https://github.com/java-loader/jlo/commit/7a2b9259b7801526a934317f88724eec87ad9d3c))
* **cli:** add 'jlo install', a deliberate install that leaves the shell alone ([6da0c9d](https://github.com/java-loader/jlo/commit/6da0c9ded5b9ae0a91eb9e50e6c04a91f890f113))
* **conf:** resolve an omitted version through a four-stage cascade ([f9e09e4](https://github.com/java-loader/jlo/commit/f9e09e49c3150bda12eac30068e1f119226c5aa7))
* **help:** short -h, full --help, styled sections ([81fb61c](https://github.com/java-loader/jlo/commit/81fb61c7ef92641c5fe6aa4cbe0eb5ffdfc02ab9))
* install and update share one operation; bare update means every installed name ([7e83d9c](https://github.com/java-loader/jlo/commit/7e83d9c556705402c8979c4d4f677c7febc5ae55))
* **list:** installed and available sections with a glyph gutter ([a75d1bb](https://github.com/java-loader/jlo/commit/a75d1bb7f14d0c1f0fd4d07e35478ebad1aead4f))
* **list:** mark installed pre-release builds ([e380a73](https://github.com/java-loader/jlo/commit/e380a73d0128635a3aad767161ec44775d9aef80))
* **list:** offer the pre-release stream of every unreleased major ([62627fc](https://github.com/java-loader/jlo/commit/62627fc1e9c007458d79c4b2998672d3942301d4))
* **list:** one row per major, named as the user types it ([4b98cc5](https://github.com/java-loader/jlo/commit/4b98cc5e071db3ad2fbd472f1b5587c4074c7bca))
* **request:** accept '&lt;major&gt;-ea' as a version name ([47e7320](https://github.com/java-loader/jlo/commit/47e7320f67b478307a315567c70d02d0a7570f9c))
* **resolve:** a pre-release is only ever handed out when it was named ([e288e51](https://github.com/java-loader/jlo/commit/e288e51bf606dd782f6b954fb7e0753db7ec4ace))
* **store:** group installs by name rather than by major ([63b1b64](https://github.com/java-loader/jlo/commit/63b1b64903b489d1cb6dcf9322bfefe8dd70386c))
* the wrapper evaluates only a marked payload; live build replaced only when wrapped ([7de0f80](https://github.com/java-loader/jlo/commit/7de0f807636928ce9e550eb3332ce3fe6b3e266c))
* **ui:** one vocabulary for colour, one paste for the installer ([1f2105d](https://github.com/java-loader/jlo/commit/1f2105d8bb7b514f8908003dd2b8e20326fd0b87))
* **update:** replace the superseded build instead of accumulating it ([2acd145](https://github.com/java-loader/jlo/commit/2acd145ff72089a754f21189521dde1447feccda))
* **update:** say when a -ea name's major has been released ([b32d4dd](https://github.com/java-loader/jlo/commit/b32d4dd8f52f577cc19b85a7c9c4967198ae2fae))


### Bug Fixes

* **install:** print the repair hint once when several optional files fail ([5662910](https://github.com/java-loader/jlo/commit/56629100fa858ee5af792ef25b579116c8b2c2ec))
* **install:** publish the binary under the lock, not before it ([9c3696a](https://github.com/java-loader/jlo/commit/9c3696a21c43e79663cee81eacf92631e6129786))
* **install:** say J'Lo was not changed when publishing the binary fails ([b5ce855](https://github.com/java-loader/jlo/commit/b5ce855c3b88b0a3e9097351724c359a590fc8b8))
* **install:** skip a name Adoptium does not offer instead of stopping ([f63b6f9](https://github.com/java-loader/jlo/commit/f63b6f99e3348302b78fb009f06200be80211878))
* **list:** show an offered build that differs from the install ([a6cec1b](https://github.com/java-loader/jlo/commit/a6cec1bb91d97b4dabc074e4ffbd320e385490e1))
* **macos:** keep the JDK bundle so java_home can see the install ([4934512](https://github.com/java-loader/jlo/commit/4934512dc020f74ae2f8da8eab6adbd5475951ed))
* **prune:** stop deleting a JDK by directory order ([aa385eb](https://github.com/java-loader/jlo/commit/aa385eb1130d6ed7aa7d9279339ec71f1eef7f6c))
* **selfupdate:** sweep staging directories an earlier run abandoned ([12280bd](https://github.com/java-loader/jlo/commit/12280bd44ac1a67e1e31a2c1cb408514838a52b7))
* **shell:** clear every ShellCheck finding in the shipped scripts ([e50505d](https://github.com/java-loader/jlo/commit/e50505d98ad1ae4016bdc927cff1d2e98e640269))
* **shell:** cut the end marker off before evaluating the payload ([e142494](https://github.com/java-loader/jlo/commit/e1424948608e3c7077876f30834f1d5ab10a9a86))
* **shell:** stubs return the status of what they load ([5f9f485](https://github.com/java-loader/jlo/commit/5f9f485d73afa49e05055cbd966321f4ac8850b2))
* **store:** find the extracted JDK by looking, not by name ([16d7e63](https://github.com/java-loader/jlo/commit/16d7e632c46906f3360ecf357ff83e0fa60d1512))
* **store:** move the managed marker out of the JDK bundle ([a881862](https://github.com/java-loader/jlo/commit/a881862df711fd55060421b59e4798256a136d9f))
* **store:** replace only builds older than the one this run installed ([8500497](https://github.com/java-loader/jlo/commit/8500497bd37b6dc252b52df59854abc9d6c30761))
* the defects a two-model quality review turned up ([b1e5baa](https://github.com/java-loader/jlo/commit/b1e5baa02644b4b12519ebc2f13f33348f5cfa07))
* the fourth review round, against the EA branch ([7cf773a](https://github.com/java-loader/jlo/commit/7cf773ae360d108f49bb0e073b6a75d7b589c13c))
* the third review round, mostly against the second ([d4431b9](https://github.com/java-loader/jlo/commit/d4431b97285f8069401464573852d6fc03b3edfc))
* **update:** never move a name back to an older offered build ([a3389b6](https://github.com/java-loader/jlo/commit/a3389b60ff7cd164093b658fbea0177d2a915d6f))
* what the second review round found ([375a114](https://github.com/java-loader/jlo/commit/375a1147378392cc9c436c28d05ca44e7589e58f))


### Reverts

* **shell:** one complete file per dialect again ([08d98aa](https://github.com/java-loader/jlo/commit/08d98aa3af79235b9c7193a202742d01f89ee810))

## [0.4.0](https://github.com/java-loader/jlo/compare/jlo-bin-v0.3.0...jlo-bin-v0.4.0) (2026-09-21)


### ⚠ BREAKING CHANGES

* **selfupdate:** `jlo selfupdate` no longer runs install.sh. Upgrading from 0.3.x still works through the old wrapper's curl path; restart the shell once afterwards (or run `. ~/.jlo/jlo.sh`). A pre-0.4.0 profile block keeps working through compatibility shims, which are removed in 1.0.0: replace it with the lines the installer prints.
* **shell:** the release tarball no longer contains jlo-init.sh or jlo-autoload.sh, and $JLO_HOME/bin/jlo-init.sh is replaced by jlo-init.{bash,zsh}. The three profile lines are unchanged.
* **cli:** drop the 'version' transition shim

### Features

* **cli:** drop the 'version' transition shim ([39f4c8f](https://github.com/java-loader/jlo/commit/39f4c8fb4e5c4beec4cc34317faac7153c948a02))
* **current:** add 'jlo current', which says what is active and why ([08159af](https://github.com/java-loader/jlo/commit/08159af688f74ef98901b17456cb2c31abcda950))
* **env:** add 'jlo env --verbose', which says what it set and why ([5b1ad63](https://github.com/java-loader/jlo/commit/5b1ad638f80065409bcdbd979ad111a89e34311b))
* **install:** generate profile entry files instead of a twelve-line paste ([2ed0998](https://github.com/java-loader/jlo/commit/2ed0998ed904e8b106e8ce43ee2b9542cdc82daa))
* **selfupdate:** update J'Lo from the binary, not from curl | bash ([f582780](https://github.com/java-loader/jlo/commit/f582780a0b482274f4e5fb945089ea43780a5a47))
* **shell:** generate the shell layout from the binary ([3220955](https://github.com/java-loader/jlo/commit/3220955c0dcbcecadcc1b5e4cf2f9a065c9b1729))


### Bug Fixes

* **adoptium:** require API path fields to be plain names ([61f2efd](https://github.com/java-loader/jlo/commit/61f2efd08e03ebd51e05a477440f4ca3311a30f1))
* **env:** stop 'jlo env' crashing when the reader closes the pipe ([06f8ebd](https://github.com/java-loader/jlo/commit/06f8ebd9ca5acef175ce0c8a49a8dc946760e955))
* **install:** keep published installs from loading the old wrapper forever ([ae091b1](https://github.com/java-loader/jlo/commit/ae091b194a1353665b432c9da22d56984625cfa2))
* **install:** stop handing tar a path it reinterprets ([6e00601](https://github.com/java-loader/jlo/commit/6e006012fb872d7d3ba4a0e1ad83f40a84adfb3d))
* **selfupdate:** report failure instead of reporting success ([bace452](https://github.com/java-loader/jlo/commit/bace45206289dd78bca4baf1175a393f3ae79ed8))


### Performance Improvements

* **completions:** autoload the zsh completion from $fpath ([4ba3963](https://github.com/java-loader/jlo/commit/4ba39634a95303573074ca2c532be62940378612))

## [0.3.0](https://github.com/java-loader/jlo/compare/jlo-bin-v0.2.0...jlo-bin-v0.3.0) (2026-09-21)


### ⚠ BREAKING CHANGES

* **env:** jlo env and jlo use now emit export lines quoted with single quotes rather than double quotes. Anything parsing that output must expect `export PATH='...'`.
* **shell:** jlo env and jlo use now exit with the binary's status instead of always 0. jlo_after_cd already ended in an explicit `return 0`; the fresh-shell call at the tail of jlo-autoload.sh gained a `|| :` so a failing --offline lookup cannot abort a profile under `set -e`.
* **env:** add --offline, and stop cd from downloading a JDK
* **list:** `jlo list` rows are indented by a four-character gutter and no longer start with the major version. `outdated (<version>)` is replaced by `update` on the offered build's row, the parenthetical being redundant once the installed build has a row of its own. The `TIP:` line now covers pruning as well as updating and is capped at one line.
* **cli:** jlo clean is now jlo prune, with no alias left behind - the old name is a usage error. The pair remove (the versions you chose) / prune (whatever a rule leaves over) is a familiar division where remove / clean was not, and clean promised regenerable build output - cargo clean, gradle clean
    - while this command deletes real JDKs. Keeping the old name alive, even
    unadvertised, would have kept that misreading available to exactly the people
    the rename is meant to protect. The internal names moved with it
    (JdkStore::prune, PruneReport, ui::prune_report, cmd_prune) so the code does
    not argue with its own help. The jlo update hint now names prune.
* **cli:** jlo version no longer works; use jlo --version or jlo -V.

### Features

* add 'jlo home' and 'jlo exec' commands ([b3b89ac](https://github.com/java-loader/jlo/commit/b3b89ac26c94259b0dccd91b8649d2212e66a3e3))
* add 'jlo list' showing available and installed JDKs ([f54ed82](https://github.com/java-loader/jlo/commit/f54ed82fa7d192496ec18c9a789e72258d807ab1))
* **cli:** add 'jlo completions' for bash, zsh and fish ([810839d](https://github.com/java-loader/jlo/commit/810839db6aa2242a3765dd06bccbe27b1663ecba))
* **cli:** add remove and home --offline, rename clean to prune ([a7036f8](https://github.com/java-loader/jlo/commit/a7036f859e1ddcc89199d031a4514f171d170ce4))
* **cli:** collapse install output into one live line ([66ce995](https://github.com/java-loader/jlo/commit/66ce99564b0fb3156a6bfe50dc9bfbc53307c846))
* **cli:** generate help from the command definitions ([f3b9fdc](https://github.com/java-loader/jlo/commit/f3b9fdc2fb74503ddfc00cacc84088769094d1b3))
* **cli:** remove the version subcommand, keep -V/--version ([aeb43f6](https://github.com/java-loader/jlo/commit/aeb43f6e0a8d6249d4fe3b4a5bff72625e2961ef))
* **deps:** replace reqwest with ureq, bump remaining major versions ([0258b23](https://github.com/java-loader/jlo/commit/0258b2331009d641683fc6b2b4c152dd212d0d5d))
* **env:** add --offline, and stop cd from downloading a JDK ([06d6ec6](https://github.com/java-loader/jlo/commit/06d6ec6667e630d05ca70e11fbac29d0ff46eea8))
* **env:** warn when jlo env's exports go nowhere ([c207aaa](https://github.com/java-loader/jlo/commit/c207aaa3df670b4017f6e685d7047c95847bb652))
* install 'jlo' on PATH and document non-interactive usage ([aeb75a8](https://github.com/java-loader/jlo/commit/aeb75a8037c061df286b8743b7b581e8f0620616))
* **install:** generate and wire up shell completions ([59f0433](https://github.com/java-loader/jlo/commit/59f04334c8a83aeaf29a19286c7aac77bcf35c23))
* **list:** give every installed build its own row, and mark the active one ([d14c0da](https://github.com/java-loader/jlo/commit/d14c0da47abf0fb9de187936ff9a4abb0e19bd78))
* **update:** make --all a flag instead of a magic "all" argument ([3ced004](https://github.com/java-loader/jlo/commit/3ced004b77c82250a89c43d781461a03fbd8fe26))
* **update:** point at jlo clean when an update supersedes a minor ([003ae9a](https://github.com/java-loader/jlo/commit/003ae9a4b3e1608efd2c9ced7499692fa241aa96))


### Bug Fixes

* check HTTP status in latest_major and download, propagate read errors ([afe0b0b](https://github.com/java-loader/jlo/commit/afe0b0b977caf8fd1ed222948b7e51b85f5df13f))
* **cli:** colour errors, warnings and hints ([3c49cb1](https://github.com/java-loader/jlo/commit/3c49cb1795a3d8de949e4557ce6e0b2655059d26))
* **cli:** fix exec separator/help handling, alias and wording from review ([a895ea2](https://github.com/java-loader/jlo/commit/a895ea2452d45028ddeb469f4d7ba97d15b5c670))
* **cli:** give diagnostics one voice ([67babbb](https://github.com/java-loader/jlo/commit/67babbbc60bbc68314006446bb8a039a5dfa24a0))
* **cli:** shell-guard completion snippet, selfupdate transition shim, help polish ([ad8ea5c](https://github.com/java-loader/jlo/commit/ad8ea5c092639113ab83ae7844c1826b4e291d17))
* **cli:** stop leaking the sing easter egg via completions and typos ([0654a71](https://github.com/java-loader/jlo/commit/0654a71254d17f98518fc759aaac7afbae8fa39e))
* **config:** match versions on the parsed major, and name the accepted form ([4d9bbcc](https://github.com/java-loader/jlo/commit/4d9bbccc23c770ea1ef38f8a48548a9b2b6c383b))
* **config:** resolve .jlorc from parent directories ([3bb53e6](https://github.com/java-loader/jlo/commit/3bb53e6bee4d99f6175c1809b8bbd17748f980a3))
* **config:** resolve default.jlorc under $HOME/.jlo, not bare $HOME ([487d081](https://github.com/java-loader/jlo/commit/487d081d20af98ba781a716dc5b2458136a41bb4))
* **deps:** patch two advisories, trim zip codecs, enforce lints in CI ([20c6120](https://github.com/java-loader/jlo/commit/20c6120f38a908da8c0414b462f1214278a7b215))
* **env:** shell-quote the values jlo env exports ([0417219](https://github.com/java-loader/jlo/commit/0417219f6b0c3effcda65d5808e9c7403c38f3ca))
* filter PATH on the JDK install dir, not JLO_HOME ([a00372f](https://github.com/java-loader/jlo/commit/a00372f5eaf850ab966ed9c7315da94b748360bf))
* harden install symlink and jlo exec per review ([f477f11](https://github.com/java-loader/jlo/commit/f477f11c2d2b03717a0f157ecc7bb5358a8aafe8))
* **install:** correct zsh completion setup and drop fish ([8ced9a9](https://github.com/java-loader/jlo/commit/8ced9a90b5f86820efa425f1bbd9740bfa6e20a6))
* **install:** make zsh completion instructions order-independent ([95c964e](https://github.com/java-loader/jlo/commit/95c964eda6ec3eeff7b2a2a6eb98f98174967771))
* make bash autoload hook registration idempotent and array-safe ([2751b0d](https://github.com/java-loader/jlo/commit/2751b0d2412cc607770cb96eee478067d4ed9d33))
* **shell:** make jlo env work under macOS's bash 3.2 ([bfda43b](https://github.com/java-loader/jlo/commit/bfda43bc6fa4955e6de021708439c72584f18b62))
* **shell:** never source jlo's help output ([907686b](https://github.com/java-loader/jlo/commit/907686b9158e13a20e813b4b5100d62faf4730b8))

## [0.2.0](https://github.com/java-loader/jlo/compare/jlo-bin-v0.1.0...jlo-bin-v0.2.0) (2026-03-11)


### Features

* add conditional environment setup for fresh shells ([22de6aa](https://github.com/java-loader/jlo/commit/22de6aa8de5c3bd50a9a9fa85e9dae050884b76e))
* add default command ([55d6ccb](https://github.com/java-loader/jlo/commit/55d6ccbe7bcab8b3c824a291275dc7ece2e030f8))


### Bug Fixes

* eliminate remaining unwraps and panics in error handling ([3985a7c](https://github.com/java-loader/jlo/commit/3985a7cc22626724f18d576fd5f85a0d5388988c))
* improve installation message clarity ([81f2594](https://github.com/java-loader/jlo/commit/81f2594bd609e8feac2be315578f9144bc37ccfa))
* prevent duplicate autoload triggers in bash ([7a3bb7d](https://github.com/java-loader/jlo/commit/7a3bb7da439f3c416c3640b7638cd8fef0b5b789))
* remove duplicate call ([4fb3e6a](https://github.com/java-loader/jlo/commit/4fb3e6a9698d3d16dd9f43c9926824b7dc01e7b3))
