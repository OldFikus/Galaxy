# Galaxy — development updates

## 2026-12-18 — Satellite systems

Status: scoped managed tests passed on Android (ARM64, .NET 8).

- Implemented satellite ranking and quick equip while preserving positions of the best already equipped satellites.
- Added derived ship damage, fleet damage and credit bonuses.
- Prepared a renderer-independent presentation model for the constellation tree, satellite slots, observatory and zenith.
- Validated 11,951 managed checks, including 2,730 three-slot arrangements, 110 stars, 15 satellites and 386 simulated observatory collections.
- Full Unity interface and combat integration are pending. Native source review is not an executable parity test.

No APK releases or original game resources were uploaded in this update.

## 2026-12-18 — Satellite workshop interface

Status: shared-save managed tests passed on Android; Unity acceptance pending.

- Connected satellite fleet, constellation tree and observatory screens in Unity source, including explicit slot-purchase confirmation and live collection quotes.
- Routed satellite transactions through the mining inventory owner to prevent stale writes and preserve the shared wallet.
- Passed 25 shared-owner checks and all 7,312 existing drone campaign regression checks on Android.
- Seven changed C# files passed syntax parsing. Prepared a separate Unity editor acceptance scenario, not yet executed.
- Original artwork, visual acceptance, exact unlock timing and satellite combat integration remain pending.

No APK release or original game assets were uploaded.

## 2026-12-18 — Satellite combat and orbit

Status: scoped Android combat tests and native scalar comparison passed; Unity acceptance pending.

- Implemented orbital movement, radial targeting, Drill and Nova strike planning, and Bomber shell timing and crater planning.
- Passed 20,124 managed checks, including 1,024 bit-identical comparisons against the original ARM64 damage-budget method and 1,080 strike plans.
- Ran 2,400 detached combat frames and 1,200 additional frames through the ordinary campaign simulation. All three weapon kinds fired; 89 campaign destruction events matched 89 reward events.
- Prepared an opt-in Unity combat adapter. It remains disabled by default until original art, native timing and Unity rendering are accepted.
- Four changed C# files passed syntax parsing. Full native trajectory and visual parity remain pending.

No APK release, original binaries, assets or saves were uploaded.
