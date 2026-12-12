# ShowNow

**A native media experience across Apple TV, iPhone, Mac and Vision Pro.**

ShowNow brings discovery, library tracking and playback into interfaces adapted to each device. It is a personal product variant of ShowNext, with its own private development and internal TestFlight distribution.

## The problem

The same media library appears on very different surfaces: remote-controlled television, touch input, desktop windows and spatial interfaces. Sharing the library should not force every device to use the same interaction model. Provider changes, large libraries and local state also make synchronization a product concern rather than an invisible background task.

## My role

Product direction, interface review, workflow definition and coordination of AI-assisted implementation across the Apple apps. The work includes deciding which behavior should be shared, where native adaptations are necessary, and what evidence is needed before treating a change as complete.

## Technical decisions

- Share domain and synchronization behavior while adapting focus, navigation and presentation for each platform.
- Keep provider-backed library behavior distinct from private iCloud preferences. Each piece of state needs an explicit owner.
- Plan incremental updates using the provider's activity snapshot and the locally stored snapshot, rather than treating every refresh as a full import.
- Use injectable storage, provider clients and time sources so synchronization decisions can be examined independently of a live account.

```mermaid
flowchart LR
  Provider[Media provider] --> Sync[Shared sync layer]
  Sync --> Library[Local library]
  Library --> TV[Apple TV]
  Library --> Phone[iPhone]
  Library --> Mac[Mac]
  Library --> Vision[Vision Pro]
  Preferences[Private iCloud preferences] --> TV
  Preferences --> Phone
  Preferences --> Mac
  Preferences --> Vision
```

The diagram summarizes responsibilities; it is not a deployment diagram or a promise that every platform path has equivalent verification.

## A concrete example

The incremental refresh planner compares the current provider activity with the previous stored snapshot. A first import selects the initial domains; subsequent runs select changed domains. The plan also reports request and retry counts. This makes refresh behavior explainable and testable without hiding the cost behind a generic loading indicator.

## Status and evidence

The December 9, 2026 project baseline records Build 61 as available through internal TestFlight on the four platforms. It records compact audio/caption timing controls and an Apple TV Apply/Undo/Keep check, with other device, layout and visual acceptance checks still open. This portfolio does not claim every feature has been accepted on every physical device.

ShowNow is distinct from the publicly released ShowNext product. Neither a public ShowNow installer nor access to its private beta is offered here.

The public material intentionally excludes account histories, provider setup, playback addresses, private beta records and third-party title artwork. A fictional-data demonstration would be a separate addition.

[Project overview](https://lifewithtech.net/shownow/) · [Back to projects](../README.md)
