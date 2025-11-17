# Geometry Plugin (gplug-geometry)

A lightweight geometry plugin library for whiteboards. Includes a precise geometry core (points, lines, circles), standard constructions (perpendicular, angle bisector, segment bisector), and optional React UI components (toolbar + SVG rendering layer).

## Install

```
npm install
npm run build
```

## Usage (React)

```tsx
import React from "react";
import { GeometryStore, GeometryLayer, GeometryToolbar } from "gplug-geometry";

export function Example() {
  const [store] = React.useState(() => new GeometryStore());
  const [tool, setTool] = React.useState<"select" | "point" | "line" | "segment" | "circle" | "perpendicular" | "angle-bisector" | "segment-bisector">("select");
  const state = store.getState();
  return (
    <div>
      <GeometryToolbar activeTool={tool} onChange={setTool} />
      <GeometryLayer state={state} width={800} height={600} />
    </div>
  );
}
```

## Integration Guide (Whiteboard)

You can embed only the parts you need:

- Core engine only: Use `GeometryStore`, constructions, and wire to your own canvas.
- React UI: Use `GeometryToolbar` and `GeometryLayer` on top of your canvas or as a separate layer.

Recommended integration steps:
1. Mount `GeometryLayer` as a top-most SVG overlay in your whiteboard.
2. Route pointer events to either your whiteboard or the geometry tools depending on active mode.
3. Use store API to create points/lines/circles; update store on drags to keep constructions live.
4. Persist `store.getState()` into your session model; restore by re-adding objects on load.

## API Surface

- `GeometryStore`:
  - `createPoint(x, y)`
  - `createLineThroughPoints(p1Id, p2Id)`
  - `createSegment(p1Id, p2Id)`
  - `createCircle(centerId, radius)`
  - `updatePoint(id, x, y)`
  - `getState()`
- Constructions:
  - `constructPerpendicular(state, lineId, pointId)`
  - `constructAngleBisector(state, aId, vId, bId)`
  - `constructSegmentBisector(state, aId, bId)`
- React:
  - `GeometryToolbar`
  - `GeometryLayer`

## Roadmap
- Snapping, selection, drag interactions
- Undo/redo history
- Export/import (JSON), PNG/SVG export
- Additional tools: parallel line, circle through 2 points, compass-based workflows


"# gplug" 
