# Architecture: Real-Time Collaborative Drawing Canvas

## Data Flow Diagram

```
┌─────────────────┐     draw/undo/redo/clear/cursor      ┌─────────────────┐
│                 │ ──────────────────────────────────►  │                 │
│   Client A      │                                      │     Server      │
│  (canvas.js,    │  ◄──────────────────────────────────  │  (Express +     │
│   websocket.js, │     broadcast to other clients        │   Socket.io)    │
│   main.js)      │                                      │                 │
└─────────────────┘                                      └────────┬────────┘
        │                                                         │
        │ 1. User draws → tool produces stroke                    │
        │ 2. main.js: history.push(stroke), redrawAll(history),   │
        │    emitDraw(stroke)                                     │
        │ 3. Server: drawing-state.addStroke(), broadcast 'draw'  │
        │ 4. Other clients: on('draw') → history.push, redrawAll  │
        │                                                         │
        │ 5. Cursor: mousemove → emitCursor(normalized x,y)       │
        │    Server: setCursor(), broadcast 'cursor'              │
        │    Others: draw cursor indicator on overlay canvas      │
        ▼                                                         │
┌─────────────────┐     rooms.js, drawing-state.js               │
│   Client B      │ ◄────────────────────────────────────────────┘
│   (same flow)   │
└─────────────────┘
```

### Drawing event flow (user → canvas)

1. **Input**: Mouse/touch on temp canvas → `evCanvas` normalizes `_x`, `_y` and calls `currentTool[ev.type](ev)`.
2. **Tool (canvas.js)**: On `mousedown`/`mousemove`/`mouseup`, draws to **temp** context (preview). On commit (e.g. `mouseup` for shapes, or each segment for pencil/eraser), calls `onCommit(stroke)`.
3. **main.js `onCommit`**: `history.push(stroke)`, `CanvasModule.redrawAll(history)`, `CanvasModule.clearTemp()`, `WebSocketModule.emitDraw(stroke)`.
4. **redrawAll**: Clears main, fills white, then for each `s` in `history` runs `drawOneStroke(mainCtx, s)` (no temp; this is the persistent layer).
5. **Server**: `drawing-state.addStroke(stroke)`, `socket.to(roomId).emit('draw', stroke)`.
6. **Other clients**: `on('draw')` → `history.push(stroke)`, `redrawAll(history)`.

All coordinates in strokes are **normalized** (0–1) so canvas size changes can be supported later.

---

## WebSocket Protocol

### Client → Server

| Event   | Payload                    | Description                                      |
|---------|----------------------------|--------------------------------------------------|
| `draw`  | `{ strokeId, type, data, userId? }` | One stroke; `type`: pencil, erase, rect, line, circle, ellipse, text |
| `undo`  | `{ strokeId }`             | Remove all strokes with `strokeId` from history  |
| `redo`  | `{}`                       | Pop from redo stack and re-add to history        |
| `clear` | -                          | Clear history and redo stack                     |
| `cursor`| `{ x, y }` or `{ x: null, y: null }` | Cursor position (normalized 0–1) or “hide”   |

### Server → Client

| Event       | Payload                          | Description                                      |
|-------------|----------------------------------|--------------------------------------------------|
| `user:join` | `{ user, users, history }`       | On connect: self, full user list, full history   |
| `user:list` | `{ users }`                      | User list update (join/leave)                    |
| `user:left` | `{ userId }`                     | User disconnected                                |
| `draw`      | stroke object                    | New stroke (from another user or redo)           |
| `undo`      | `{ strokeId }`                   | Strokes with `strokeId` must be removed          |
| `clear`     | -                                | Clear local history and canvas                   |
| `cursor`    | `{ userId, x, y }`               | Other user’s cursor (normalized)                 |

### Stroke `data` shapes (normalized 0–1 where relevant)

- **pencil**: `{ segments: [[x0,y0,x1,y1],...], color, lineWidth }`
- **erase**: `{ segments: [[x0,y0,x1,y1],...], lineWidth }`
- **rect**: `{ min_x, min_y, abs_x, abs_y, color, lineWidth }`
- **line**: `{ x0, y0, x1, y1, color, lineWidth }`
- **circle**: `{ x1, y1, x2, y2, color, lineWidth }`
- **ellipse**: `{ x, y, w, h, color, lineWidth }`
- **text**: `{ fsize, ffamily, colorVal, textPosLeft, textPosTop, processed_linesArray }`

---

## Undo/Redo Strategy

- **Storage**: `drawing-state.js` keeps `history[]` and `redoStack[]` per room.
- **Undo**:
  - Client: “Undo” sends `undo(strokeId)` where `strokeId` is `history[history.length-1].strokeId` (the last logical stroke; pencils use one `strokeId` for many segments).
  - Server: `undo(strokeId)` removes **all** strokes with that `strokeId`, appends that batch to `redoStack`, broadcasts `{ strokeId }`.
  - All clients (including sender): `history = history.filter(s => s.strokeId !== strokeId)`, then `redrawAll(history)`, `clearTemp()`.
- **Redo**:
  - Client: “Redo” sends `redo`.
  - Server: `redo()` pops the last batch from `redoStack`, pushes each stroke back into `history`, emits `draw` for each.
  - Clients: each `draw` is applied as usual (`history.push`, `redrawAll`).
- **New draw**: Any new `draw` clears `redoStack` on the server.
- **Conflict (e.g. A undoes B’s action)**: Undo is global; any user can undo the last logical stroke. Order is defined by the shared `history` on the server. No extra conflict resolution beyond “last undo wins” for that `strokeId`.

---

## Performance Decisions

1. **Path optimization (pencil/eraser)**  
   - Segments are batched under one `strokeId` for undo.  
   - Each segment is emitted and drawn immediately for **real-time** appearance; we do not wait for `mouseup`.

2. **Shape preview (rect, line, circle, ellipse)**  
   - During `mousemove` the tool calls `onPreview({ type, data })`, which emits `preview` to the server. Others receive `preview` and draw it on a **preview overlay** (between main and cursor). When the final `draw` arrives, we remove that user's preview and the stroke appears in `history`/main. On `user:left` or `clear`, we drop previews. Server rate-limits `preview` at 60/sec per socket.

2. **Redraw strategy**  
   - Persistent layer: **main** canvas only. We do not draw directly to main; we always `redrawAll(history)`.  
   - In-progress: **temp** canvas; cleared on commit or tool change.  
   - This keeps a single source of truth (`history`) and makes undo/redo and join-state simple.

4. **Batching / throttling**  
   - `mousemove` is throttled (~16 ms) to limit events.  
   - Each segment is sent as its own `draw`; server accepts batch `{ strokes: [...] }` for future use.  
   - **Server rate limit**: max 80 `draw` events per second per socket to handle high activity and abuse.

5. **Redraw coalescing (smoothness under load)**  
   - Remote `draw`/`undo`/`user:join` use `scheduleRedraw(history)` which coalesces with `requestAnimationFrame`. Multiple updates in one frame cause a single redraw.  
   - Local `onCommit` uses immediate `redrawAll` so the user sees their stroke without one-frame delay.

6. **Cursor**  
   - Sent as normalized (0–1) so all clients can map to their main canvas size.  
   - Dedicated overlay canvas, `pointer-events: none`, redrawn on each `cursor` event.

7. **Libraries**  
   - No drawing libraries; only raw Canvas 2D API.  
   - Socket.io for transport; could be swapped for native WebSockets with an adapter.

---

## Conflict Resolution

- **Overlapping draws**: No pixel-level locking. Strokes are appended in server order. Last draw in a region simply draws on top (canvas composite and order in `history`). This is “last write wins” by stroke order.
- **Simultaneous undo**: Two users undoing at once both send `undo(strokeId)`. The server processes one at a time. The second may find no matching `strokeId` (already removed) and does nothing; no broadcast. Clients stay consistent with server.
- **Join during draw**: New joiner receives full `history` in `user:join` and replaces local `history`, then `scheduleRedraw`. They see a consistent snapshot.

---

## Error Handling and Network Issues

- **Server**: All socket handlers (`draw`, `undo`, `redo`, `clear`, `cursor`, `disconnect`) are wrapped in try-catch; errors are logged and do not crash the process. `validateStroke` rejects malformed payloads; invalid `undo` payloads are ignored. Rate limiting drops excess `draw` events.
- **Client**: `draw`/`undo`/`clear`/`user:join`/`user:list`/`user:left`/`cursor` handlers are wrapped in try-catch. Incoming `draw` is checked with `isValidStroke` before `history.push`. `onCommit` only emits when `isConnected()`; local drawing still applies when offline (overwritten on reconnect).
- **Reconnection**: Socket.io `reconnection: true` with limited attempts. UI shows `connectionStatus` (Connected / Reconnecting… / Disconnected / Connection error). On reconnect, the client gets a new socket and `user:join` with full `history` resyncs state.

---

## File Roles

- **client/canvas.js**: Drawing only. `init`, `redrawAll`, `scheduleRedraw` (rAF coalescing), `clearTemp`, `clearAll`, `setConfig`, `getTools`. Tools call `onCommit(stroke)`. No IO.
- **client/websocket.js**: Socket.io connect, `emitDraw`/`emitUndo`/`emitRedo`/`emitClear`/`emitCursor`, `isValidStroke`, `on('draw'|'undo'|'clear'|'user:join'|'user:list'|'user:left'|'cursor'|'connectionStatus')`. No canvas.
- **client/main.js**: Wires canvas and websocket, keeps `history`, implements `onCommit`, handles all socket events with validation and try-catch, connection-status UI, tool buttons and config.
- **server/server.ts**: Express static (client/), Socket.io, `validateStroke`, rate limiting, try-catch in all handlers. Serves `dist`-agnostic; static path `../client`.
- **server/rooms.ts**: Room map, `addUser`/`removeUser`/`getUsers`/`setCursor`, `getDrawingState(roomId)`. TypeScript.
- **server/drawing-state.ts**: `history`, `redoStack`, `addStroke`, `undo(strokeId)`, `redo()`, `clear()`, `getHistory()`. TypeScript; validates in `addStroke`.
