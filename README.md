# Mission Tiles – native Blood layout core

Pure in-memory layout and input state for two normalized workspaces. Blood 0.0.22; no display or network integration, no models, no dependency beyond the Blood standard library. Supports up to 32 stable tile IDs total. Rectangles are integer thousandths of a workspace's usable area. Each screen (0 or 1) has separate normalized bounds. Overlap is allowed; z-order is deterministic.

## Integrate

Library source: `lib.blood`, namespace `mission_tiles`. The standalone package's `bench.blood` is only a deterministic fixture entry point and benchmark; consumers need only the layout library. Use the library according to the approved outgoing license in a published snapshot.

- `mission_tiles.new_layout()` creates empty in-memory state.
- `add(mut layout, id, screen, Rect { x, y, w, h })` rejects duplicate ID, invalid screen and capacity overflow. Coordinates/clamps are safe even for extreme integers.
- `layout.tiles` is renderer data (read-only by convention), ordered back to front. Tile fields: id, screen, target, visual. Render visual, not target. Rect has x/y/w/h signed integers. MIN_W=180, MIN_H=120 and EXTENT=1000. Tile is affine; borrow fields or explicitly clone.
- `hit(layout, screen, x, y)` returns topmost tile's stable ID, using current rendered rectangle and half-open bounds.
- `begin_drag(mut layout, screen, x, y)` accepts a pointer down on the topmost tile's header (65 normalized units), or its bottom-right resize handle (45 units). Content area leaves input unconsumed for the game/apps. Captures stable tile ID and raises it.
- `drag_to(mut layout, screen, x, y)` applies move or resize from the initial pointer offset. Resize preserves top left and does not change screen. Move can cross to screen 0 or 1; it snaps to its new coordinate system, preserving the grab offset. Invalid monitor IDs, repeated release and invalid drag are refused.
- `end_drag(mut layout)` clears capture; `tick(mut layout)` is a bounded easing step, ideal on each 60Hz render tick. The latest optimized implementation exits immediately if no tile is animating. No direct changes to the public tiles vector or its target fields; use the provided operations so the active-animation state remains valid.
- `transfer(mut layout,id,screen)` is explicit transfer preserving the normalized target, snapping visual and canceling any capture of that tile.

A renderer maps pixels within its content viewport to normalized coordinates and maps the visual rectangle back to pixels. Render only tiles belonging to the viewport's screen ID. Native pointer capture/window placement/output routing and visual affordances are integration responsibilities. This package neither opens nor switches any desktop window. Cross-screen data semantics are tested, not actual multi-monitor operation.

## Build, test and run the deterministic fixture

```sh
blood --version
blood test
blood check
blood lint
blood build -o build/mission-tiles
./build/mission-tiles
blood bench --samples 16 --warmup-ms 300 --min-ms 80
```

The native CLI performs 600,000 ticks on eight tiles with drag, resize, transfer and easing, printing normalized geometry and a deterministic checksum. The allocation-counter test requires native execution; it is not a VM test. Its benchmark measures the in-memory layout workload, not compositor frame rate, real window switching, display latency or overall dashboard resource use. No model calls, file/network effects or real monitor manipulation by the module.

Fresh isolated Linux/Blood 0.0.22 check: 10/10 native tests, 9/9 pure VM tests (one native allocator-counter test not runnable in VM), check and scoped lint clean. The 600,000-tick fixture digest is 1165960977. No claims about other OSes, native windows or display FPS.
