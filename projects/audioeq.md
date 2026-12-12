# AudioEQ research

**Audio measurement and virtual-device feasibility.**

AudioEQ is a native macOS prototype for audio-coaching and monitoring workflows. It includes a permission-free demonstration/test lab, a deterministic measurement kernel and an experimental virtual-audio-device slice.

## The problem

Useful audio coaching depends on trustworthy measurements and a reliable signal path. A running driver that produces nonzero samples is not equivalent to continuous usable audio.

## Engineering focus

The project separates source-only measurement/state work from attended hardware and driver proofs. A recorded live diagnostic localized a continuity mismatch between fixed writer callbacks and variable driver operations. That result narrowed the cause without pretending the signal path was ready.

## Recorded state

The reviewed README explicitly says strict continuity fails and driver iteration is frozen. This is included as transparent engineering R&D, not a shipping audio utility or a successful driver product. No driver installation, audio-system restart or hardware operation was performed for the portfolio.

No driver binaries, private device configuration, recordings or diagnostic logs are distributed.

[Back to the full catalog](../README.md)
