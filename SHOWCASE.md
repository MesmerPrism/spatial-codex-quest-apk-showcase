# Codex CLI + Git + Quest APK showcase

This source-only Android project is the smallest reproducible target for an
on-headset development loop:

1. create a Git feature branch;
2. ask Codex CLI for one bounded source change;
3. inspect the Git diff;
4. bump `version.properties` and commit the reviewed source;
5. compile, sign, and hash an APK in Termux;
6. push the feature branch and open a draft pull request;
7. require an authorized ADB shell target before install and launch;
8. read back the installed version and check a bounded crash window.

Generated APKs, build intermediates, debug keys, device identifiers, raw logs,
and authentication material are intentionally excluded from Git.

The orchestration implementation and full safety model live in the public
`MesmerPrism/quest-termux-lab` Spatial Codex Workbench example.
