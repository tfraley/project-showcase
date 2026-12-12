# StreamCoach

**Practical camera coaching before a livestream.**

StreamCoach is a native macOS camera-coaching app. It connects a real camera frame, monitoring tools and setup context to practical guidance about improving the shot.

## The problem

A creator can see that the picture feels wrong without knowing whether to change exposure, color, framing or lighting. Advice needs to relate to the actual image and available controls.

## Engineering focus

The documented native implementation includes AVFoundation preview, camera profiles, calibration references, scopes, comparison tools and a studio map. Local monitoring remains useful independently of optional AI analysis. Analyze Shot sends a selected still frame rather than continuously uploading video.

Camera capture, vendor control and advice for a streaming application are separate capabilities; a visible camera feed does not prove its controls work.

## Recorded state

The public website provides a product tour and describes the Mac app. The latest reviewed handoff keeps iPhone/Duo adaptation at research scope; this case study does not claim an implemented phone version or a completed public release.

[Product and tour](https://www.getstreamcoach.com/)

[Back to the full catalog](../README.md)
