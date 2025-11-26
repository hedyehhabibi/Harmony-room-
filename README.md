# Harmony-room-HarmonyRoom-Prototype/
├── # اطلاعات پروژه خود را از Agora.io دریافت کرده و اینجا قرار دهید
AGORA_APP_ID=
AGORA_APP_CERTIFICATE=
├── # Dependencies
node_modules

# Environment variables
.env

# Logs
logs
*.log
npm-debug.log*
├── {
  "name": "harmonyroom-prototype",
  "version": "1.0.0",
  "description": "A prototype for an advanced virtual classroom and webinar platform.",
  "main": "server.js",
  "scripts": {
    "start": "node server.js",
    "dev": "nodemon server.js"
  },
  "keywords": [
    "webrtc",
    "video-conference",
    "education",
    "nodejs",
    "agora",
    "socket.io"
  ],
  "author": "Your Name",
  "license": "MIT",
  "dependencies": {
    "agora-rtc-sdk-ng": "^4.17.2",
    "agora-token": "^2.0.3",
    "dotenv": "^16.3.1",
    "express": "^4.18.2",
    "socket.io": "^4.7.2"
  },
  "devDependencies": {
    "nodemon": "^3.0.1"
  }
}
├── README.md
├── server.js
└── public/
    ├── client.js
    └── index.html