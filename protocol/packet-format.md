# SOS Protocol — Work In Progress

> **Status: not yet defined.** The firmware is still in development, so the
> packet format and relay logic below are **not** finalized. This file is a
> placeholder describing intent, not a specification. Do not implement against it.

## Intent

Maxwell SOS aims for the simplest protocol that can reliably carry an SOS with
GPS coordinates across a multi-hop LoRa mesh, operated by a single button press
on a non-technical user's device.

Design direction (subject to change):

- Keep the number of packet types to a minimum — ideally one.
- Use a lightweight flood-style relay so nodes pass messages onward without
  per-node routing configuration.
- Include whatever is needed to avoid broadcast storms and loops.

## Open questions

- Exact packet fields and encoding.
- Relay / forwarding mechanism and loop suppression.
- Acknowledgement / delivery confirmation (if any).
- Final SOS destination (GSM gateway, satellite, or base station).

This document will be replaced with a real specification once the firmware and
protocol are defined.
