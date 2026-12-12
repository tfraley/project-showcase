# Studio Lights

**One lighting workflow, several familiar controls.**

Studio Lights connects macOS, Stream Deck and Siri/Shortcuts to a shared local control layer. The working studio integration uses vendor-managed presets and a Bluetooth command path; the public sample replaces hardware with fictional in-memory presets.

## The problem

Lighting is part of preparing a recording, but opening a separate vendor app for repeated actions interrupts that workflow. Giving every control surface its own Bluetooth implementation would also duplicate hardware state and permission handling.

## My role

Define the production actions, choose the shared control architecture, evaluate the controls in the studio and direct AI-assisted implementation.

## The design

```mermaid
flowchart TD
  Menu[Mac menu] --> Helper[Shared local helper]
  Siri[Siri and Shortcuts] --> Helper
  Deck[Stream Deck] --> Helper
  Helper --> Scripts[Local command adapter]
  Scripts --> Lights[Studio lights]
```

One helper owns commands and visible status. The vendor app remains the source for pairing and saved presets. Each control surface requests a narrow action instead of duplicating the hardware stack.

The original project contains Swift/App Intents, Stream Deck TypeScript and Python command adapters. Its recorded workflow includes a working Bluetooth path and local helper integration. The public sample is narrower and does not operate that hardware.

## Read and run the sample

[studio-lights-sample](https://github.com/tfraley/studio-lights-sample) is a standalone Swift package adapted from the original command-state pattern. It demonstrates preset discovery, single-command ownership, overlapping-action rejection and recovery after a backend failure.

It has no Bluetooth calls, network listener, shell execution, account access or third-party package dependency. Presets are fictional. The sample can demonstrate the control logic without requiring access to a private studio or its configuration.

This is a portfolio adaptation, not a complete release of the Godox integration, Stream Deck plugin or Siri extension. The README identifies what was retained, changed and omitted.

[Back to projects](../README.md)
