# Ned Kelly: Future Killer — Multiplayer (v1.8.0, peer-to-peer)

**Co-op multiplayer, honestly: WebRTC peer-to-peer. No game server, no matchmaking, no ranked play, no voice chat, no console play.**

## What it is

- **2–4 players**, co-op against the robot waves in the same city
- **Shared score** — when a teammate tags a robot, the shared score is shown in your game message
- **Revive a downed teammate** — in multiplayer, losing all your health first puts you DOWN for 20 seconds instead of costing a life straight away. A teammate presses **Revive teammate** (or the game receives a revive message) and you are back with full health. If nobody revives you in 20 seconds, you lose a life as normal
- **Lobby player list** — who is in the lobby, who is host
- **Lobby chat** — short text messages over the peer connection
- **Player joined / left notices** in the lobby chat log
- **Other players on your screen** — teammates appear as green robots with their name above them, and as green dots on the mini-map
- Single-player still works fully offline, with 0 external requests

## How to host / join (copy-paste signalling)

There is no server to find each other through, so the two browsers swap connection details by hand. It takes about a minute:

**Host:**
1. Open the game, go to the **Multiplayer** page, type your name.
2. Press **Create Lobby (host)**. A room code (4 letters) appears.
3. Press **Copy code** to copy the offer text, and text / message it to your friend (out-of-band — SMS, WhatsApp, Discord, whatever you already use).
4. Your friend will text you back an answer. Paste it into the same box and press **Connect (host)**.
5. When it says "Connected — co-op live!", press **Start Co-op game**.

**Joiner:**
1. Open the game, go to the **Multiplayer** page, type your name.
2. Paste the host's offer text into the Offer / Answer box.
3. Press **Join Lobby** (or **Create Answer**). An answer appears in the same box.
4. Copy the answer and text it back to the host.
5. Wait for the host to connect, then press **Start Co-op game** when they say go.

**Chat:** type in the lobby chat box and press Send. Messages go over the peer connection when connected; before that they show in your lobby only.

**Leave:** press **Leave / disconnect**. The other player gets a "left the lobby" notice and keeps playing single-player.

## What needs internet

- Both players must be **online at the same time**
- Both need **internet** for the peer connection itself (the game file itself is still local/offline)
- A **STUN server** (`stun:stun.l.google.com:19302`) is used only to help the two browsers find each other — it does not run the game, store anything, or see your gameplay. No game data goes through a Xgo server, because there is not one
- If you are both behind strict firewalls / school / work networks, the peer connection may fail — that is a WebRTC limitation, not a bug in the game. Try again on a home network

## What is real peer-to-peer vs what still needs a server

**Real in this starter:**
- WebRTC `RTCPeerConnection` + data channel named `garland`, created in code in `fps-game.html`
- Messages actually sent: `hello` (join), `pos` (position x/y, angle, health, score), `tag` (shared score), `down` (teammate down), `revive`, `chat`, `bye` (left)
- Teammate positions render in the world and on the mini-map; down/revive works over the channel
- Lobby UI, room code, player list, chat, joined/left notices — all in the game file

**NOT in this starter — do not claim it:**
- No hosted game server, no matchmaking, no lobbies list, no ranked play
- No voice chat, no cross-platform console play (PlayStation / Xbox)
- No accounts, no friends list, no saved multiplayer progress
- No anti-cheat — a player can edit the file and change their score; this is a starter, not a competitive game
- No reconnection if a peer drops mid-game (press Leave and re-join)
- Robot positions are **not** synchronised between players yet — each player's robots are their own; shared score and teammate position/revive are synchronised. A full synchronised world needs a server

## What a real hosted server would need next

If a buyer wants real hosted multiplayer, they need to build (or buy) it separately — it is not in this file:
1. A signalling + game server they run (for example Node.js + WebSocket), with hosting costs
2. Accounts / login, friends, and a lobby list
3. Server-authoritative game state (robot positions, hits, score) so players cannot cheat by editing the file
4. Anti-cheat, rate limiting, and moderation / reporting for chat
5. Voice chat via a separate service, if wanted
6. Store / platform review for online play, privacy policy updates for online data, and age / safety rules for playing with strangers

## Honest limits

- Peer-to-peer only, 2–4 players, both online at the same time, manual copy-paste to connect
- No server, no matchmaking, no ranked play, no voice chat, no console play
- Robot waves are per-player, not fully synchronised — shared score, position and revive are synchronised
- No anti-cheat, no reconnection, no accounts
- Single-player is the tested, complete game; multiplayer is a working starter on top of it
