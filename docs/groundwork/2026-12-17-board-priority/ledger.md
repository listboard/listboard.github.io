stage: landed

- 2026-12-17: plan written (plan.md). Priority shown is position within the
  current filtered view; underlying order is one global list per lane.
- 2026-12-17: tasks 1-5 built. Verified in the browser preview with real
  pointer drags: legacy per-project orders migrate to one dense list per lane;
  the lower half of a card now drops after it (previously resolved to the
  drop line and sent the card to the end); project-filtered ranks read 1..N
  for the project; Ctrl+A then switching to All keeps the selection; a group
  drag keeps its internal order and the selection; selected cards hidden by
  the view move with the block; filtered single drags leave hidden cards in
  place; quick add, the selection bar's lane buttons and reopen all land at
  the bottom; orders survive a reload; no console errors.
- Not covered: touch long-press drag (same endDrag path as mouse).
