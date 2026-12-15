# 🍄 Mushroom Kingdom

I started this to see if a few friends could jump into the same little 3D world without installing anything. It’s a multiplayer woodland playground: wander through the grass, watch the sky change, and wave at whoever turns up.

**[Play the live game](https://mushroom-kingdom-test.onrender.com/)** · [Project write-up and expandable demo](https://attackingpixels.com/projects/mushroom-kingdom/)

[![Mushroom Kingdom’s woodland clearing](https://attackingpixels.com/media/mushroom-kingdom-woodland.webp)](https://mushroom-kingdom-test.onrender.com/)

The live server can take a minute to wake up if nobody’s been on for a while.

## Give it a go

- Move with **WASD** or the **arrow keys**. On a phone, use the on-screen joystick.
- Walk through the grass and look back at the trail. Press **6** to wave or **1** to dance.
- Open the game in two tabs with different names to see each player move and try the room chat. Messages appear in the chat log and briefly above the player who sent them. For voice, open the game directly and allow microphone access.

## How it works

The client uses React Three Fiber, Three.js and Vite. One Node.js process serves the app and handles multiplayer over WebSockets using Express and `ws`.

| Feature | What’s going on | Start here |
| --- | --- | --- |
| Grass | Instanced near and far blades sway in the shader. Footsteps from you and nearby players stamp into a small texture that follows you. The stamps fade, so the grass springs back without tracking every blade individually. Density backs off when rendering slows. | [Grass](src/Environment/Grass.tsx) · [Footstep texture](src/Environment/TrampleField.ts) |
| Day and night | The server sends the time on join and at each heartbeat. The browser advances from that estimate using its monotonic clock. A fixed UTC epoch keeps the ten-minute cycle running across restarts, and the same sun and moon positions drive the sky, lighting and shadows. | [Cycle maths](shared/dayNightCycle.js) · [Client clock](src/Environment/dayNightState.ts) |
| Player sync | The server batches movement on a 20 Hz tick and sends changed fields as MessagePack. Movement and less frequent updates like names or mic state use separate batches. | [Broadcast loop](server/websockets/broadcastLoops.js) · [Player updates](server/clients/clientUpdates.js) |
| Chat and voice | The last 50 text messages are kept in memory and cleared when the room empties. WebSockets handle the signalling for voice; WebRTC carries the audio directly where possible, or through a TURN relay when needed. | [Room chat](server/chat/chat.js) · [Voice signalling](server/voice/voice.js) |
| Collisions | A Rapier character controller lets players slide along scenery and the map boundary rather than stopping dead. | [Scenery physics](src/Utils/sceneryPhysics.js) |

## Run it locally

Use Node.js **20.19 or newer**.

```bash
git clone https://github.com/adamistheanswer/Mushroom-Kingdom.git
cd Mushroom-Kingdom
npm ci
npm run dev
```

Open [localhost:8080](http://localhost:8080). Express starts the WebSocket server and runs Vite as middleware, so you don’t need to start a separate frontend. Use two tabs to test multiplayer locally.

- `node --test` runs the tests, including the day/night cycle and scenery physics.
- `npm run preview` builds the client and runs it through the production server.
- For hosting, run `npm run build` then `npm start`. Use a Node host that supports WebSockets. The server uses `PORT` if set and otherwise listens on 8080.

### Voice chat on your own deployment

The game and text chat run without any secrets. For reliable voice across different networks, set up a Cloudflare TURN relay and copy the variable names from [`.env.example`](.env.example). Set `TURN_TOKEN_ID` and `TURN_API_TOKEN` in your host’s environment (or an untracked `.env` locally), never in the frontend.

The server exchanges those values for short-lived relay credentials via `/ice-servers`. If TURN isn’t configured or can’t be reached, it falls back to STUN; some player pairs then won’t be able to connect for voice. Use HTTPS on a hosted deployment so browsers can request microphone access.

## Contributing

Pull requests are welcome. If you’re thinking of a bigger change, open an issue first. I’m particularly interested in ideas for the server and WebSocket flow.

## Credits and licence

Some of the 3D scenery is from the [Quaternius Nature Pack](https://quaternius.com/). The project uses the [MIT licence](https://choosealicense.com/licenses/mit/).
