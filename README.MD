# Multiplayer Snake IO
 
A real-time, browser-based multiplayer snake game for 2–4 players, built with no HTML canvas. Every snake segment, food pellet, power-up, and effect is a positioned DOM element. Players steer continuously (slither.io-style free movement, not a grid) and compete to survive and outscore each other before the timer runs out.
 
**Live demo:** https://dom-multiplayer-game.onrender.com
 
> The demo is hosted on a free tier with limited compute and a distant region, so you may see minor frame stutter online. Locally the game runs smoothly. Because it's multiplayer, the host can only start a game once at least 2 players (browser tabs/windows, on any network) have joined.
 
---
 
## Features
 
**Core gameplay**
- Real-time multiplayer for 2 to 4 players over Socket.IO.
- Continuous free-angle steering — turn left/right to rotate your heading.
- Eat food to grow and raise your score; survive longer than your opponents.
- Server-authoritative 2-minute countdown, identical on every player's screen.
- Live scoreboard with every player's color, name, and current score, updated in real time.
- End-of-round winner detection with a win/lose starburst animation for each player.
**Power-up**
- A glowing, pulsing cyan orb spawns periodically (about every 10 seconds).
- Grabbing it grants a **5-second speed boost** (double movement speed), with its own sound cue — a high-risk, high-reward grab.
**Lobby & session control**
- Type a player name; duplicate names and full lobbies are rejected with a clear on-screen reason.
- Host starts the game once 2–4 players are present.
- Pause, resume, and quit at any time — the acting player's name is flashed to everyone via on-screen notifications.
**Presentation**
- Retro neon arcade aesthetic with glowing elements.
- A full audio suite: start, eat, death, game-over, victory, background music, and power-up effects, with overlap handling so cues don't clash.
---
 
## Tech Stack
 
| Layer  | Technology |
|--------|-----------|
| Server | Node.js, Express, Socket.IO |
| Client | Vanilla JavaScript, ES modules, DOM-only rendering |
 
No frontend framework, no bundler, and — by design — **no HTML canvas**.
 
---
 
## How It Works
 
The game uses an **authoritative server** model. The server owns the true game state and advances it on a fixed tick (20 Hz / every 50 ms): it moves snakes, resolves collisions, spawns food and power-ups, and broadcasts a snapshot of the world to all clients each tick.
 
The client never simulates the game itself. Instead, each client runs a continuous `requestAnimationFrame` loop that **interpolates** between the two most recent server snapshots, smoothing 20 snapshots per second into 60 rendered frames. Because this render loop is fully decoupled from the network tick, it keeps painting smoothly even while the game is paused (the server stops ticking, but the RAF loop keeps running) — so pausing never drops frames.
 
Input is event-driven: key presses are tracked in a set and the resulting turn intent (`left` / `right`) is sent to the server, which clamps the turn rate so all players steer fairly and identically.
 
---
 
## Controls
 
| Action      | Keys                  |
|-------------|-----------------------|
| Turn left   | `Arrow Left` or `A`   |
| Turn right  | `Arrow Right` or `D`  |
 
Steering is **relative** — you rotate your current heading rather than choosing an absolute compass direction. Pause and mute are available as on-screen buttons during play.
 
---
 
## Setup & Installation
 
**Prerequisites:** Node.js 18 or newer.
 
1. Clone the repository:
```
   git clone https://gitea.kood.tech/markpenjam/multi-player.git
```
2. Install dependencies:
```
   npm install
```
3. Start the server:
```
   npm start
```
4. Open the game at `http://localhost:3000`. To test multiplayer locally, open several browser tabs and join under different names.
Useful scripts: `npm run lint` (ESLint) and `npm run format` (Prettier).
 
---
 
## Project Structure
 
```
multi-player/
├── client/
│   ├── index.html
│   ├── ui.js              # Router / view manager, socket lifecycle
│   ├── renderer.js        # RAF loop, snapshot interpolation, DOM painting
│   ├── input.js           # Keyboard input → turn intent
│   ├── sounds.js          # Audio engine
│   ├── starBurst.js       # End-of-game win/lose animation
│   ├── style.css
│   ├── views/
│   │   ├── lobby.js        # Join screen, name entry, error handling
│   │   └── game.js         # In-game HUD, pause/notifications, end-game flow
│   └── assets/sounds/
└── server/
    ├── server.js          # Express + Socket.IO, connection & event handling
    └── gameEngine.js      # Authoritative game loop, movement, collisions, power-ups
```
 
---
 
## Credits
 
A three-person team project, split as:
 
- **Server & game logic** — *Johannes Kristjan Konks*
- **Renderer & input** — *Jörgen Sinka*
- **UI, lobby, sounds & deployment** — *Mark Penjam*
