# Order in the House Buzzer

Start with `npm start` using Node.js 20 or newer. Open `http://localhost:3000` to host on the server computer. For other devices on the same network, open the server computer's LAN address on port 3000, if that network allows device-to-device traffic.

For a shareable link, deploy this folder as a Node web service with `npm start` as the start command. The server uses the hosting provider's `PORT` variable. Host and players open the same deployed URL. Static-only hosting cannot run the room server.

Rooms live in memory on one server instance and reset on restart. Keep the host tab open during play. The host reads questions aloud.
