# Codex CLI + Git + Quest APK showcase

This public, source-only Android project demonstrates a complete development
and version-control loop performed directly on a Meta Quest through Termux:

1. pull updated source from GitHub;
2. compile and sign an APK locally on the Quest;
3. install and launch that APK through an explicitly authorized ADB shell
   target;
4. use Codex CLI on the Quest to make a bounded source change;
5. review the Git diff and bump the application version;
6. commit, rebuild, and verify the candidate on the Quest; and
7. push the feature branch and create a draft pull request from the Quest.

The resulting on-device pull request is
[`spatial-codex-quest-apk-showcase#1`](https://github.com/MesmerPrism/spatial-codex-quest-apk-showcase/pull/1).

## What was proven

For the inbound Git path, the remote `main` branch was updated and the Quest
ran a fast-forward-only pull. The Quest then compiled, signed, installed, and
launched version `1.0.0`. Installed package metadata matched the source
version, the process remained running, and a bounded package log check found
no fatal error.

For the outbound Git path, Codex CLI edited `MainActivity.java` on the Quest.
After review, the Quest changed `version.properties` to version code `11` and
version name `1.0.1`, committed exactly those two files, rebuilt and verified
the candidate, pushed `codex/quest-apk-showcase-v1`, and created the draft pull
request linked above. The Quest then installed and launched `1.0.1`; installed
metadata matched, the process remained running, and the bounded fatal count
was zero.

No APK, debug keystore, signing output, device identifier, ADB endpoint,
credential, private path, or raw device log is committed.

## Project shape

The application deliberately avoids Gradle so its complete build can run with
the compact Android toolchain available in Termux:

- OpenJDK compiles the Java source;
- AAPT2 compiles and links resources;
- D8 creates the DEX payload;
- zipalign is used when available; and
- apksigner signs and verifies the APK.

`MainActivity.java` is the bounded Codex-edit surface.
`version.properties` is the version authority. `build.sh` creates generated
state only under the selected output directory.

## Build on Quest

Provide a compatible Android platform jar and a private debug keystore outside
Git, then run:

```sh
export ANDROID_JAR="$HOME/quest-lab/android-sdk/platforms/android-33/android.jar"
export OUT_DIR="$HOME/codex-workspaces/artifacts/showcase-build"
sh ./build.sh
apksigner verify --verbose --print-certs \
  "$OUT_DIR/spatial-codex-demo-v1.0.1.apk"
sha256sum "$OUT_DIR/spatial-codex-demo-v1.0.1.apk"
```

Before deployment, inspect `adb devices`, select exactly one operator-approved
target, and require `adb -s "$ADB_TARGET" shell id` to report Android shell UID
`2000`. Recheck the candidate hash immediately before `adb install`, then
verify launch status, installed version, process state, and a bounded package
log window.

## Authentication boundary

Codex CLI used the visible ChatGPT subscription device-login flow. GitHub CLI
used a separate visible browser login and HTTPS Git transport. Termux may not
have a system credential store, so GitHub CLI can keep its token in a
mode-`600` plaintext file in Termux-private storage. Processes running as the
Termux application identity can read it; use an account and repository scope
appropriate to that lab boundary.

## Complete reproducible workflow

The comprehensive architecture, authority model, exact command sequence,
automated tests, and sanitized acceptance evidence live in
[`quest-termux-lab/examples/spatial-codex-workbench`](https://github.com/MesmerPrism/quest-termux-lab/tree/codex/spatial-desktop-panel/examples/spatial-codex-workbench).

In particular:

- [Quest CLI round-trip runbook](https://github.com/MesmerPrism/quest-termux-lab/blob/codex/spatial-desktop-panel/examples/spatial-codex-workbench/CLI_SHOWCASE.md)
- [sanitized GitHub round-trip result](https://github.com/MesmerPrism/quest-termux-lab/blob/codex/spatial-desktop-panel/examples/spatial-codex-workbench/fixtures/github-round-trip-acceptance.synthetic.json)
- [comprehensive implementation plan](https://github.com/MesmerPrism/quest-termux-lab/blob/codex/spatial-desktop-panel/docs/spatial-codex-workbench-implementation-plan.md)

This repository is an MIT-licensed demonstration. It proves one bounded
source project and does not claim general Android build compatibility,
unattended deployment, ADB authorization bypass, root access, or production
credential custody.
