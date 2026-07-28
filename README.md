# Neverending Story Pointer

A free planning-poker room for teams that need to move from private estimates
to a useful conversation without turning the ceremony into the work.

[Open the application](https://neverendingstorypointer.com) ·
[View the product case study](https://www.williambratz.com/projects)

![A Neverending Story Pointer room with story details, a timer, estimation choices, a participant, sharing controls, and history.](https://www.williambratz.com/projects/neverending-story-pointer-800.webp)

## What it does

- Creates a shareable voting room without accounts or setup
- Keeps estimates private until the facilitator reveals them
- Synchronizes the active story, participant state, and timer
- Preserves voting history for the current session
- Supports deliberate reset and reveal controls
- Works from a simple link on desktop or mobile

## Product decisions

The application keeps facilitation intentionally narrow: one room, one story,
one reveal. Participants should be able to join and vote immediately, while the
facilitator retains enough control to guide the discussion.

Private voting helps prevent anchoring. Deliberate reveal turns the estimate
spread into a prompt for conversation rather than a score to accept
automatically.

## Implementation

The real-time experience uses a Blazor WebAssembly client and streamed updates
to keep room state synchronized across participants. The application is
delivered as a hosted web product so teams can use it without installing a
client.

This repository is the public project home. Product behavior and the live
experience are available through the links above.
