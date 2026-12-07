# Debug Recorder integration

[Dxcufgb's Debug Recorder](https://github.com/dxcufgb/FoundryVTT-debug-recorder) is a GM tool that records debug data into one file you can attach to a bug report. This page lists what this module adds to that file.

This integration is optional. If Dxcufgb's Debug Recorder is installed, Screen Effects adds its state to the recording and leaves a trail of its steps; without it nothing changes. Nothing recorded contains an actor, token or user name or id. Only this module's effect and status ids and the actor's document type are recorded; any other status is only counted.

**Snapshot**

- `overlay`: `built`, `inDom`, `placement`, `afterBoard`, `sidebarInsetPx`, `sidebarObserved`, `calmClass`
- `motion`: `reducedMotion`, `osPrefersReduced`, `loopRunning`, `loopStarts`, `canvasSize`, `rebuildsAfterResize`
- `watched`: `source` (`gmOff` / `lastControlled` / `controlled` / `characterToken` / `character` / `none`), `lastRefreshSource` (the same values, or `disabled` when **Show screen effects** is off), `found`, `type`, `tokenActor`, `controlledTokens`, `lastControlledSet`, `hasAssignedCharacter`, `isGM`
- `conditions`: `statuses`, `otherStatuses`, `hasHp`, `hpFraction`, `deathFailures`, `exhaustion`, `exhaustionLevels`, `dnd5eConfig`, `computed`
- `shown`
- `canvases`: per effect, `on`, `fadingOut`, `hasContext`, `initialised`, `level`, `variant`, `step`
- `previews`
- `refreshes`

**Breadcrumbs** (left only when something changes, never every frame): `overlay.build`, `actor.watch`, `effects.change` (on / added / removed effect ids), `loop.start`, `loop.stop` (`idle` / `reducedMotion`), `canvas.resize`, `preview.start`, `preview.fallback` (`unknownEffect`), `menu.render`, `menu.save`
