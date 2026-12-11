# Smart RFID Dorm IoT System

An ESP32 door and lighting controller that reports RFID scans over MQTT to a Node.js backend, which logs them, emails a parent on check-in, and mirrors the door on a live web page.

[Portfolio](https://von-mendres-portfolio.vercel.app/#work) · [Firmware](ESP32_code/IoT_Final_Project/IoT_Final_Project.ino) · [Backend](dorm-iot-backend/server.js)

![Three phone screens: the lighting and voice control panel, the virtual door unlocked by an RFID scan, and the live access log](docs/dorm-iot.jpg)

## Context

I built this solo as my final project for Introduction to IoT (物聯網概論與應用). The scenario is a dorm room: a student taps an RFID card at the door, the latch opens or the card is flagged, a parent gets a check-in email, and a web dashboard shows the door state and controls the room lighting by button or browser voice command.

It is a course prototype. It ran on a breadboard with one reader, one servo, and one LED ring, talking to a public MQTT broker.

## How it works

```mermaid
flowchart LR
    subgraph ESP32
        RFID[MFRC522 reader] --> FW[Firmware]
        FW --> SERVO[SG90 latch]
        FW --> LED[WS2812B ring]
    end
    FW -- "home/door/rfid" --> BROKER[(HiveMQ public broker)]
    BROKER -- "home/room/lights/set" --> FW
    BROKER <--> API[Express server]
    API --> DB[(MongoDB Atlas)]
    API --> MAIL[Nodemailer / Gmail]
    API -- SSE --> DOOR[door.html]
    UI[index.html<br/>buttons + voice] -- POST /api/lights --> API
    FEED[feed.html] -- GET /api/logs --> API
    DOOR -- POST /api/simulate-scan --> API
```

**Door scan.** The ESP32 reads the card UID, publishes it to `home/door/rfid`, and then decides locally whether to open the latch. An authorized card turns the LEDs green and swings the servo to 90 degrees for 4 seconds; an unknown card flashes red three times. On the server, Express receives the same UID, looks it up in the MongoDB `Student` collection, writes an entry to the activity log, sends the parent email for known students, and pushes an `UNLOCKED` or `DENIED` event to every open virtual door page over Server-Sent Events.

**Lighting.** `index.html` sends scene, brightness, color, and effect to `POST /api/lights`. The server publishes that as JSON to `home/room/lights/set` and logs whether it came from a button or a voice command. The firmware parses the JSON with ArduinoJson and runs one of its modes: solid color, rainbow, party strobe, warm bedtime, or aurora.

**Voice commands.** The dashboard uses the browser's Web Speech API (`en-US`) and matches the transcript against a short list of phrases: "goodnight", "bedtime", or "night mode" sets the warm low bedtime scene, "sleepy" turns the lights off, "I'm home" sets white, "party", "rainbow", and "aurora" switch modes, and eight color names set a solid color.

**Simulated scans.** `door.html` has a simulator that lists the seeded students and posts a UID to `POST /api/simulate-scan`. This runs the same database check, logs the event as `Simulated Scan`, and updates the virtual door, so the web side can be demoed without the hardware. It does not send email, publish to MQTT, or move the real servo.

**Access log.** `feed.html` polls `GET /api/logs` every 3 seconds for the 20 most recent events.

## Engineering notes

- **Two whitelists, not one.** The ESP32 checks the card against UIDs compiled in from `secrets.h` and moves the servo itself. It never waits for the server. The server checks MongoDB for logging, email, and the virtual door. This kept the latch working when Wi-Fi or the broker dropped, at the cost of keeping two lists in sync by hand.
- **MQTT QoS is asymmetric.** The backend (`mqtt` v5) subscribes and publishes at QoS 1. On the ESP32, PubSubClient subscribes to the lighting topic at QoS 1 but can only publish at QoS 0, so a scan sent during a brief disconnect can be lost. Scans are published non-retained so the broker does not replay an old UID when a client reconnects; the server also ignores any packet flagged as retained.
- **SSE on Cloud Run.** The door stream sends a comment line every 20 seconds so idle connections are not closed, sets `X-Accel-Buffering: no`, and replays the last door event to new clients with `replayed: true` so the page shows the current state without replaying the unlock animation. If the stream fails, `door.html` falls back to polling `GET /api/door-status`.
- **LED power cap.** `MAX_BRIGHTNESS` is 85 on FastLED's 0 to 255 scale, about a third of full drive, so the 12-LED ring can run from USB power. The app slider tops out at the same value.
- **One dimming layer.** Aurora mode originally scaled each pixel by the brightness and then applied global brightness again, which made the ring look off at low settings. Pixels now stay in a fixed bright range and `FastLED.setBrightness()` is the only dimmer.
- **Broker status in the UI.** Both dashboards poll `GET /api/mqtt-status` and offer a reconnect button backed by `POST /api/mqtt-reconnect`, which waits up to 8 seconds for the client to come back.

## Project layout

```
dorm-iot/
├── ESP32_code/IoT_Final_Project/
│   ├── IoT_Final_Project.ino     # Firmware: RFID, servo, LEDs, MQTT
│   └── secrets.example.h         # Template for Wi-Fi and card UIDs
├── dorm-iot-backend/
│   ├── server.js                 # Express routes, MQTT client, SSE, email
│   ├── student.js                # Student model (uid, name, room, parentEmail)
│   ├── activity.js               # Access and lighting log model
│   ├── seed.js                   # Resets students to two samples
│   ├── test-publish.js           # Publishes a fake scan to the broker
│   ├── test-publish-roommate.js  # Same, for the second sample card
│   ├── test-subscribe.js         # Prints messages on a topic
│   ├── Dockerfile                # Container image used for Cloud Run
│   └── public/
│       ├── index.html            # Lighting and voice control
│       ├── door.html             # Virtual door and scan simulator
│       ├── feed.html             # Live access log
│       └── manifest.json, sw.js  # PWA install support
└── docs/dorm-iot.jpg
```

## Running locally & hardware setup

### Backend

Requires Node.js 20 and a MongoDB Atlas cluster. Email needs a Gmail account with an app password.

```bash
cd dorm-iot-backend
npm install
cp .env.example .env     # set MONGO_URI, MQTT_BROKER, EMAIL_USER, EMAIL_PASS, PORT
npm run seed             # replaces the Student collection with two samples
npm start                # http://localhost:8080
```

Open `/` for lighting, `/door.html` for the virtual door, and `/feed.html` for the log. Without hardware, use the simulator on the door page or run `node test-publish.js` to send a scan through the broker.

With Docker:

```bash
docker build -t dorm-iot-backend dorm-iot-backend
docker run --env-file dorm-iot-backend/.env -p 8080:8080 dorm-iot-backend
```

### ESP32

1. Copy `secrets.example.h` to `secrets.h` in the same folder (it is gitignored) and fill in the Wi-Fi credentials and card UIDs.
2. In the Arduino IDE, install FastLED, PubSubClient, ESP32Servo, MFRC522, and ArduinoJson 6.x from the Library Manager.
3. Flash `IoT_Final_Project.ino` and open the serial monitor at 115200 baud to read scanned UIDs.

| Part | Signal | ESP32 pin |
| --- | --- | --- |
| MFRC522 | SDA (SS) | 32 |
| MFRC522 | SCK | 33 |
| MFRC522 | MOSI | 25 |
| MFRC522 | MISO | 26 |
| MFRC522 | RST | 22 |
| SG90 servo | Signal | 13 |
| WS2812B (12 LEDs) | Data | 21 |

The firmware connects to `broker.hivemq.com:1883`. Set `MQTT_BROKER=mqtt://broker.hivemq.com` in the backend `.env` so both sides share it. A card's UID must be in both `secrets.h` and the `Student` collection to unlock the latch and also show up as a known student on the dashboard.

## Status & boundaries

This was built for a course demo and is not maintained. Known limits:

- The public HiveMQ broker has no authentication, and the topic names are generic, so anyone can publish to them.
- The Express API has no authentication.
- Authorized UIDs live in two places and must be updated in both.
- The servo is open-loop. There is no sensor confirming the latch actually moved.
- Scans from the ESP32 are QoS 0, so one sent during a reconnect can be dropped.
- Voice control depends on the browser's Web Speech API, which is missing in some browsers (notably Firefox) and may send audio to a cloud service.
