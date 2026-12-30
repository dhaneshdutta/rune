- **`--tree` and `--inspect-socket` element JSON now exposes `effectiveFill`.** The new optional field carries
  `ElementInfo::effective_fill` (the resolved surface fill, including `hover_fill` / `press_fill` / focus overlays,
  prior to element opacity) using the same colour encoding as `fill`, and is omitted when no surface fill resolves.
  `fill` and `borderColor` keep their existing semantics for compatibility, so external tools can verify hover and
  press feedback from the tree alone instead of sampling pixels.
