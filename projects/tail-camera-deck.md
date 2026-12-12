# Tail Camera Deck

**Recording and media-import controls on Stream Deck.**

Tail Camera Deck is a studio Stream Deck plugin for OBSBOT cameras. It combines power control, card-recording status and import of original camera clips into production take folders.

## The problem

Camera control spans different transports and applications, while recordings need to remain associated with the right production take. A power action must also avoid interrupting an active card recording.

## Engineering focus

The working design uses a native helper for hardware-specific operations and Stream Deck actions for the operator interface. It distinguishes wake, shutdown, recording and import rather than hiding them behind one ambiguous toggle. Shutdown is checked against recording state, and network observations are used to verify power transitions.

The import workflow organizes originals into matching take folders and preserves an unmatched route when association is uncertain.

## Recorded state

The repository documents the installed studio workflow. This portfolio preparation did not operate cameras, rerun imports or retest hardware. No camera addresses, paired identifiers, vendor libraries, media files or production folder paths are published.

[Back to the full catalog](../README.md)
