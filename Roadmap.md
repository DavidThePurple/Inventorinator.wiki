# Inventorinator v0.2 Roadmap

> Planned features and improvements. Scope may change during development and testing.

## Reliable local and remote changes

- Prevent delayed saves or Remote Sync responses from undoing newer local edits.
- Save only the record and fields that actually changed.
- Preserve pending local changes until their exact revision is confirmed.
- Add multi-device tests for delayed and out-of-order updates.
- Show lightweight pending/saved indicators where useful.

## Filament and spool management

- Track individual spool weight, length, percentage remaining, tare, refills, and usage history.
- Attribute filament usage to printers, builds, and projects.
- Support multiple colors per filament, including gradients and coextrusions.
- Detect color names, hex values, and other color codes during URL import.
- Add searchable filament-purpose tags such as Support Only, Prototype, Engineering, Beauty Prints Only, and Use First.
- Distinguish decorative carbon-fiber appearance from verified reinforced materials.

## Metrics and inventory controls

- Add filterable metrics for quantity, value, consumption, age, moisture, low stock, and movement.
- Add sorting by Added Date and ascending/descending sort controls.
- Save sorting and **Hide quantity 0** preferences per device.
- Show colors and storage locations in the New Items window.

## Personalization and notifications

- Add detailed controls for animations, effects, duration, and intensity.
- Configure notification types individually.
- Select sounds, volume, recurrence, or silent visual alerts.
- Keep appearance and notification preferences device-specific.

## Attachments and storage

- Add optional Nextcloud/WebDAV integration for attachment and backup storage.
- Attach STL files to Printed Parts using local or integrated storage.
- Generate lightweight STL thumbnails.
- Preview models with rotate and zoom controls.

## Compatibility and onboarding

- Add a simple, skippable first-run guide.
- Improve Windows camera diagnostics, fallback formats, recovery, and device selection.
- Investigate the blank front-camera preview on the ROG Flow Z13 Kojima Edition.

