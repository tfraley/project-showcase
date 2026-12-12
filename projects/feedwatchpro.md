# FeedWatchPro

**Picture, signal and audio confidence for a video operator.**

FeedWatchPro is a monitoring product for iPad and iPhone, including adaptive layouts for different screen postures. Its purpose is to help an operator assess incoming feeds rather than simply display video.

## The problem

A picture on screen does not establish that the signal is healthy. Operators need useful layouts, exposure/signal tools, audio confidence and clear source status. Those tools also need to agree: a false-color overlay and its legend cannot disagree about the same input value.

## My role

Product requirements, broadcast workflow decisions, interface review and coordination of AI-assisted implementation and validation. The product translates practical monitoring needs into software behavior and explicit compatibility gates.

## Implementation focus

- Mixed-source monitoring layouts, with single, dual, quad and focused views.
- False color, waveform, histogram, framing guides and source status.
- Audio confidence where a media path exposes the required samples.
- A release scope covering NDI, HLS, RTMP, SRT, YouTube and a specifically tested capture-hardware path. Compatibility remains path-specific, not a claim of universal support.

```mermaid
flowchart LR
  Inputs[Media inputs] --> Decode[Decode and source adapters]
  Decode --> Picture[Picture and layout]
  Decode --> Signal[Normalized signal samples]
  Signal --> Scopes[Scopes and false color]
  Palette[Shared palette thresholds] --> Scopes
  Palette --> Legend[Visible legend]
```

## A concrete engineering lesson

A false-color repair separated encoded-video signal measurement from ordinary color-managed picture display. The sampler, renderer and legend needed a common contract. Applying a display-oriented transfer conversion before measuring the encoded signal could put a known gray patch into the wrong band.

The repair normalized supported legal/full-range input formats, kept measurement rendering separate, and shared palette thresholds with the visible legend. Unsupported pixel layouts were rejected explicitly rather than silently treated as another format.

## Recorded verification

The November 12, 2026 calibration record reports 23 focused/regression checks passed and one unsupported runtime-format skip. A controlled SDR NDI input on an actual device matched all 12 known gray patches to the expected false-color bands. Screenshot-based waveform positions agreed within 0.73 screen pixel.

Those measurements establish a bounded signal-calibration result. They do not certify HDR exposure, all camera transfer modes, all hardware or audio listening quality. The source record describes a local development release; final product release and remaining device/media gates are separate.

The portfolio includes the technical explanation, not raw capture logs, source addresses, device screenshots or proprietary media SDKs.

[Back to projects](../README.md)
