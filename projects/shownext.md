# ShowNext

**A local-first movie and TV tracker.**

ShowNext organizes shows, movies, upcoming releases and viewing progress in an Apple-native experience. It is distinct from the private ShowNow playback variant and the earlier visionOS poster experiment.

## The problem

A large viewing library needs responsive local access and complete synchronization. A single apparently successful API response is not enough when the provider paginates its results.

## Engineering focus

The project uses shared domain/sync components, local storage and explicit watched-action workflows. The design separates reading the library, queuing a change, confirming the provider result and updating the local view. The public development companion uses fictional state rather than exposing a personal library.

## Recorded state

The November 6, 2026 release record describes released iPhone and Apple TV builds. The live product page currently offers App Store and TestFlight paths. Store installation and present beta eligibility were not retested for this portfolio. Some Apps-directory copy still describes an earlier development state.

[Public product page](https://lifewithtech.net/shownext/)

[Back to the full catalog](../README.md)
