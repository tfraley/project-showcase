# Local transcription pipeline

**Watch-folder audio processing with useful outputs.**

This Python tool watches for incoming audio and prepares transcript artifacts using a local WhisperX workflow. Its source includes readable text, structured output and SRT formatting.

## The problem

Repeated transcription tasks need a consistent input/output relationship, useful timestamps and a predictable place for the original media after processing.

## Engineering focus

The project combines filesystem events, dependency checks, an external transcription process, output conversion and archiving. Word-level timing and speaker-processing integration support later editorial work instead of producing only a block of text.

It is workflow integration around an existing transcription engine, not an original speech-recognition model.

## Recorded state

The private repository contains the watcher and setup scripts. A new model installation, isolated media run, current dependency review and file-readiness/error-recovery checks were not performed for this portfolio. Older setup instructions contain machine-specific assumptions and are not offered as a portable installer here.

No audio, transcripts, speaker identities, model tokens or private folder configuration are included.

[Back to the full catalog](../README.md)
