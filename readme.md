# Cubox

A multiplayer top-down 3D shooter. Players join a room and shoot waves of enemies together. The game client is made in Unity, and the server is written in Kotlin with Spring Boot.

This is a hobby project and it isn't finished. See [Known issues](#known-issues) before running it anywhere public.

## How it works

The server runs the game. Clients send their inputs over a WebSocket, and 20 times a second the server:

1. moves players and bullets
2. handles shooting, ammo and reloading
3. spawns enemies and moves them towards a player
4. checks collisions, using a grid so each object is only compared with enemies near it
5. sends the new state of the room to everyone in it

The Unity client draws that state and smooths the movement between updates.

## Running it

**Server** (needs JDK 21):

```
cd Backend
./gradlew bootRun
```

It listens on `ws://localhost:8080/game`. There is also a Dockerfile in `Backend/`.

**Client:** open the `Game/` folder in Unity 6000.3.6f1 and play the `Level 1` scene. It connects to the local server by default.

## Known issues

- A player disconnecting at the wrong moment can stop the game loop, which freezes every room until the server is restarted.
- The server creates 7-character room codes, but the client only accepts 6, so joining a room by code doesn't work yet.
- The server trusts the player ID sent by the client, so one player can control another.
- Enemies chase players but don't damage them yet.
- Empty rooms are never removed.
- There are no accounts, no saved data and no real tests.

## Use of AI

I wrote most of this project myself. Some of the most recent commits were made with the help of AI tools.
