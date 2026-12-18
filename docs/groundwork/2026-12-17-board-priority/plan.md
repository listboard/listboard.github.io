# Board priority and persistent multi-select: plan

## Design

- **One priority list per lane, across every project.** `task.order` becomes a
  single global ranking within its status (today it is numbered per project, so
  orders from different projects collide on the All projects board). A project
  view is a subsequence of that list, so "priority within the project" and
  "priority across everything" are both just the card's position in the view.
- **Priority badge.** Each board card shows `Priority i of N` at the bottom,
  where i is its position among the cards the lane is currently showing (after
  the project, tag and text filters).
- **New arrivals go last.** A task created (quick add, drop, examples), moved
  into a lane by a button, reopened from the archive, or moved to another
  project lands at the bottom of its lane. Only a drag picks an exact spot.
- **Reorder by drag inside a filtered view.** A drop lands relative to the
  visible neighbour (before the card under the line, or after the last visible
  card), so cards hidden by the filter keep their place.
- **Group drag.** Dragging a selected card moves the whole selection as one
  block, in its existing order, to the drop point. Selected cards hidden by the
  current filter come along. The selection survives the drop.
- **Selection survives filter changes.** Project pills, tag pills, the filter
  box and the board's project picker no longer clear it. The selection bar
  says how many selected cards the current view is hiding. Ctrl/Cmd+A and a
  "Select all shown" button add every visible card.

## Tasks

1. Data: global ordering helpers (`globalLane`, `bottomOrder`, `densifyOrders`),
   migrate on load and after import. Check: load sample data, every lane's
   orders are unique and dense.
2. Moves: `moveGroup` (anchor before/after, block insert), `moveTask` and
   `moveMany` route through it; creation, button moves, reopen, project change,
   lane removal and examples go to the bottom. Check in console.
3. Board: priority badge, drop anchor fix (the "after" half of a card used to
   resolve to the drop line itself and land the card at the end), after-anchor
   for drops past the last visible card. Check by dragging.
4. Selection: unscope from the board, keep through filters and drags, hidden
   count in the bar, select-all. Check the user's example end to end.
5. README, PR.
