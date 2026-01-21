# Real-Time Collaborative Drawing Canvas

A multi-user drawing app where multiple people can draw at the same time on a shared canvas with real-time sync, user cursors, and global undo/redo.

## Features

- **Drawing tools**: Brush, eraser, rectangle, line, circle, ellipse, text
- **Stroke options**: Color picker, stroke width
- **Real-time sync**: See other users’ strokes as they draw: brush/eraser stream per segment; rect, line, circle, ellipse show a live preview while the other user drags, then the final stroke on release
- **User indicators**: Live cursor positions for other users
- **Global undo/redo**: Undo/redo works across all users; last logical stroke is undone/redone
- **User list**: Sidebar shows who is online with assigned colors
- **Touch support**: Basic touch drawing on supported devices

## Setup

```bash
npm install
npm start
```

`npm start` runs `npm run build` (TypeScript compile) then starts the server. Open `http://localhost:3000` in your browser.

(Port: `PORT=3001 npm start`.)

## How to test with multiple users

1. Run `npm start` and open `http://localhost:3000` in one tab (User A).
2. Open the same URL in another tab or another device on the same network (User B).
3. Draw with User A: brush, shapes, etc. User B should see strokes in real time.
4. Draw with User B: User A should see them as well.
5. Move the mouse: each user should see the other’s cursor.
6. Use **Undo**: it removes the last logical stroke for everyone.
7. Use **Redo**: it restores the last undone stroke for everyone.
8. Use **Clear**: it clears the canvas for everyone.

## Project structure

```
collaborative-canvas/
├── client/
│   ├── index.html
│   ├── style.css
│   ├── canvas.js       # Canvas drawing, scheduleRedraw (rAF), tools
│   ├── websocket.js    # Socket.io client, connectionStatus, isValidStroke
│   └── main.js         # App init, history, UI, handlers with try-catch
├── server/
│   ├── server.ts       # Express + Socket.io, validateStroke, rate limit
│   ├── rooms.ts        # Room and user management
│   └── drawing-state.ts# Stroke history and undo/redo
├── dist/               # Compiled server (from tsc)
├── tsconfig.json
├── package.json
├── README.md
└── ARCHITECTURE.md     # Data flow, protocol, undo/redo, errors, performance
```

## Error handling and network

- **Server**: Payload validation (`validateStroke`), rate limit (80 draws/s per socket), try-catch in all socket handlers. Malformed or invalid messages are ignored; the process does not crash.
- **Client**: `isValidStroke` before applying remote `draw`; try-catch in draw/undo/clear/user/cursor handlers. **Connection status** in the header: Connected / Reconnecting… / Disconnected. Socket.io reconnection is enabled; on reconnect, `user:join` resyncs full `history`. Local draws while disconnected are overwritten on resync.

## Known limitations / bugs

- **No rooms**: A single default room; no room IDs or room picker.
- **No persistence**: Refreshing or closing clears the canvas; no save/load.
- **Resolution**: Canvas is fixed 1000×500; no responsive resize or high-DPI.
- **Text tool**: Committed on `mouseup`; no rich editing.
- **Eraser**: `destination-out`; very dense strokes can leave minor artifacts.

## Time spent

Roughly 4–6 hours for restructuring, implementing brush/eraser, user list, cursors, global undo/redo, and documentation.

## License

MIT
