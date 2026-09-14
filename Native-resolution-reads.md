# Optional native resolution reads

The bounded increment in [#83](https://github.com/jwh3times/vcs-lab/issues/83)
adds five in-process reads through an optional Rust/gitoxide binding. Git stays
the default engine; JavaScript validates resolution records and Git performs
mutations. Missing or incompatible bindings, unsupported profiles, and native
errors use complete-operation Git fallback.

The implementation landed in [PR #85](https://github.com/jwh3times/vcs-lab/pull/85).
The issue retains the three Windows latency checks and full platform qualification.

For build prerequisites, supported layouts, packaging, license notices, and the
qualification procedure, use the maintained
[native-engine guide](https://github.com/jwh3times/vcs-lab/blob/main/docs/native-engine.md).
Windows x64 MSVC and Ubuntu x64 GNU are the prebuild targets. Installations never
download a binding or compile automatically.

With the reviewed Rust toolchain available, build and check the optional binding:

```sh
npm run build:native
node bin/vlab.js doctor --engine native
node bin/vlab.js resolve list --json --engine native
```

The doctor must report an available binding and the five supported operations
for native execution. `nativeReads` metrics count executed operations; a selected
`native` engine alone does not prove native execution. Removing the prebuild
leaves commands functional through Git.

Latency qualification remains Windows-only on `lab-windows-a`, with the
unchanged Git acquisition floor and three independent nine-sample comparisons.
Functional Windows/Ubuntu and Node 20 qualification remains mandatory. Evidence
belongs on #83 or CI artifacts, not in a second benchmark baseline.

This increment does not open the wider native program, native mutations, a
canonical store, or Gate B. The resolved owner decision remains recorded in
[Human action 18](Human-action-18).
