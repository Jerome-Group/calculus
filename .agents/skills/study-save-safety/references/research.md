# Why use TLC for this queue

Research checked on 2026-10-23. The [upstream create-formal-verification-skill](https://github.com/cursor/plugins/blob/main/pstack/skills/create-formal-verification-skill/SKILL.md) selects high-harm promises, requires a correspondence to actual atomic code steps, preserves genuine failures, and asks for real-code mutation controls and upkeep. It recommends TLA+ for scheduling and state-machine questions. The installed pstack 0.9.102 maintenance skill supplies the Codex location and tool mapping used for this post-audit review.

The [mirrored account feed](https://twiscan.com/en/x/poteto) contains the formal-verification announcement and the [21 October statechart follow-up](https://twiscan.com/en/x/poteto/2113398433977659654). The announcement describes a meta-skill that selects a tool for the program's promises. The follow-up pairs statecharts with formal checking to expose flow bugs. These are mirrored texts. Direct access to the [announcement on X](https://x.com/poteto/status/2111926622278521253) and [follow-up on X](https://x.com/poteto/status/2113398433977659654) returned HTTP403 during this task. The upstream skill is the primary workflow source. Neither an X image nor a statechart supplies correctness evidence for this implementation.

[Official TLC documentation](https://docs.tlapl.us/using:tlc:start) describes an explicit-state checker for finite TLA+ systems, its Java requirement, command-line configuration, and JSON counterexample export. A finite queue model can enumerate response ordering, failure, retry, and another writer without sampling. Separating account reads keeps the checked graphs small. That is why TLC fits this question. It does not verify TypeScript execution directly.

The toolchain pins the [official TLA+ v1.8.0 release](https://github.com/tlaplus/tlaplus/releases/tag/v1.8.0).
GitHub replaced the named release asset again on 3 December 2026. The verified bytes match the SHA-256 in the
[official asset metadata](https://api.github.com/repos/tlaplus/tlaplus/releases/assets/827905782), the release-page SHA-1, and
the digest in `scripts/toolchain.json`. A mismatch stops execution before any model runs.

[Adoptium archive instructions](https://adoptium.net/installation/archives/) document local extraction and checksum verification. The harness pins Eclipse Temurin JRE 21.0.9+10 and four platform archives from the [official release](https://github.com/adoptium/temurin21-binaries/releases/tag/jdk-21.0.9%2B10). Bootstrap checks the archive digest before extraction and checks Java's reported version. It does not change the machine's Java configuration.

The result combines an exhaustive finite-model check, selected real-code schedules, exact queue counterexample replays, and source mutation controls. These are distinct evidence. There is no full implementation refinement proof and no claim about native sign-in or learning gains.

The recorded run used macOS arm64 and Node.js 26.10.0. The other pinned platform archives were not executed during this run.

Maintenance reviewed every covered file from `935db25f263c2195da917db9b48eb2aeed382823` through `d395c70fb9a7c67c1938ad66a3af1b405230adbc`. No covered-file changes or moved writers altered the models. The toolchain update changes neither properties nor bounds. A fresh attempt against the requested X posts again returned HTTP403. The mirrored account feed exposes the 21 October statechart post and 22 October companion-skill follow-up. The upstream skill remains the primary workflow source.
