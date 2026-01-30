# Tank Bot Upgrade Plan

## Overview

Transform the current keyboard-controlled tank bot into a fully autonomous, cloud-connected robot with camera turret, onboard display, and web-based control console.

### Current State
- Raspberry Pi mounted externally in a case on top
- L298N motor driver controlling two DC motors
- 6x AA batteries for motors + separate USB power for Pi
- Python-based keyboard control via USB
- No sensors, camera, or remote connectivity

### Target State
- Raspberry Pi mounted inside the chassis
- Single LiPo battery powering everything
- Pan/tilt camera turret
- Onboard display for status/diagnostics
- Cloud-connected with web console for remote control
- JavaScript/Node.js software stack

---

## Phase 1: Power System Consolidation

### Goals
- Single rechargeable power source
- Clean power delivery to Pi and motors
- Easy charging without disassembly

### Components

| Item | Description | Estimated Cost |
|------|-------------|----------------|
| 3S LiPo Battery (11.1V 2200-3000mAh) | Main power source, 30C+ discharge rate | $20-30 |
| 5V 5A Buck Converter (UBEC) | Powers Raspberry Pi (needs 3A, 5A gives headroom) | $8-12 |
| XT60 Connectors (pair) | Standard LiPo connector for easy disconnect | $5 |
| LiPo Battery Alarm/Monitor | Low voltage warning to prevent battery damage | $5 |
| Balance Charger (if you don't have one) | For charging LiPo safely | $25-40 |
| Power Distribution Board (optional) | Clean power splitting | $8 |
| 18-16 AWG Silicone Wire (red/black) | Power wiring | $8 |

### Wiring Plan
```
                    ┌─────────────────────────────┐
                    │   3S LiPo (11.1V)           │
                    │   2200-3000mAh              │
                    └──────────┬──────────────────┘
                               │
                         XT60 Connector
                               │
                    ┌──────────┴──────────┐
                    │                     │
                    ▼                     ▼
          ┌─────────────────┐   ┌─────────────────┐
          │  Buck Converter │   │    L298N        │
          │  11.1V → 5V 5A  │   │  Motor Driver   │
          └────────┬────────┘   │  (12V input)    │
                   │            └─────────────────┘
                   │
                   ▼
          ┌─────────────────┐
          │  Raspberry Pi   │
          │  5V via GPIO    │
          │  Pin 2(+) Pin 6(-)│
          └─────────────────┘
```

### Notes
- Remove the 5V jumper on L298N when using external logic power
- 3S LiPo provides 11.1V nominal (12.6V full, 9.9V empty)
- Set low-voltage alarm to 10.5V (3.5V per cell)

---

## Phase 2: Chassis Integration

### Goals
- Move Raspberry Pi inside the chassis
- Clean cable management
- Maintain access for SD card and ports

### Components

| Item | Description | Estimated Cost |
|------|-------------|----------------|
| Raspberry Pi 4 Model B (4GB+) | If upgrading from older Pi | $55-75 |
| Raspberry Pi Heatsink + Fan | Active cooling for enclosed space | $10 |
| M2.5 Standoffs/Spacers Kit | Mounting Pi inside chassis | $8 |
| Panel Mount USB-C Extension | External charging/power access | $8 |
| Panel Mount HDMI Extension (optional) | External display access | $10 |
| Nylon Cable Ties & Mounts | Cable management | $6 |

### Layout Considerations
- Mount Pi near the top of chassis for WiFi signal
- Position away from motors to reduce electrical noise
- Ensure airflow for cooling
- Route GPIO ribbon cable or use longer jumper wires

---

## Phase 3: Camera Turret System

### Goals
- 2-axis pan/tilt camera mount
- Smooth servo control
- Wide field of view camera

### Components

| Item | Description | Estimated Cost |
|------|-------------|----------------|
| Pan/Tilt Servo Bracket Kit | 2-axis mount for camera | $10-15 |
| 2x MG90S Metal Gear Servos | Pan and tilt servos (more torque than SG90) | $12 |
| Raspberry Pi Camera Module 3 | 12MP, autofocus, wide angle option available | $25-35 |
| Pi Camera Ribbon Cable (longer) | 30cm or 60cm for routing to turret | $6 |
| PCA9685 16-Channel PWM Driver | I2C servo controller (cleaner than GPIO PWM) | $8 |

### Turret Wiring
```
Raspberry Pi
    │
    │ I2C (GPIO 2 SDA, GPIO 3 SCL)
    ▼
┌─────────────────┐
│   PCA9685       │
│   PWM Driver    │
└───┬─────────┬───┘
    │         │
    ▼         ▼
  Pan       Tilt
  Servo     Servo
  (MG90S)   (MG90S)
```

### Notes
- PCA9685 uses I2C, freeing GPIO pins
- 12-bit resolution = smooth servo movement
- Can control up to 16 servos for future expansion

---

## Phase 4: Onboard Display

### Goals
- Show status, IP address, battery level
- Display camera feed locally (optional)
- Touch input for local control (optional)

### Components

| Item | Description | Estimated Cost |
|------|-------------|----------------|
| 3.5" TFT LCD (SPI) | Basic status display, low power | $15-20 |
| **OR** 5" HDMI Touch Display | Full GUI capability, touch control | $35-45 |
| **OR** 7" HDMI Touch Display | Larger viewing, better for camera feed | $50-65 |
| Display Mount/Bracket | Custom or 3D printed | $5-15 |

### Recommendation
- **3.5" SPI LCD** for status-only (IP, battery, mode)
- **5" HDMI Touch** if you want local camera preview and touch control

---

## Phase 5: Software Architecture (JavaScript/Node.js)

### Goals
- Rewrite control software in JavaScript
- Real-time WebSocket communication
- Cloud connectivity
- Web-based control console

### Software Stack

```
┌─────────────────────────────────────────────────────────────────┐
│                        CLOUD LAYER                               │
│  ┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐  │
│  │   Web Console   │  │  Video Stream   │  │   Data Store    │  │
│  │   (React/Vue)   │  │  (WebRTC/HLS)   │  │  (Firebase/     │  │
│  │                 │  │                 │  │   Supabase)     │  │
│  └────────┬────────┘  └────────┬────────┘  └────────┬────────┘  │
│           │                    │                    │           │
│           └────────────────────┼────────────────────┘           │
│                                │                                │
│                         WebSocket/HTTPS                         │
└────────────────────────────────┼────────────────────────────────┘
                                 │
                            [Internet]
                                 │
┌────────────────────────────────┼────────────────────────────────┐
│                     TANK BOT (Raspberry Pi)                      │
│                                │                                │
│  ┌─────────────────────────────┴─────────────────────────────┐  │
│  │                    Node.js Server                          │  │
│  │   ┌─────────────┐ ┌─────────────┐ ┌─────────────────────┐ │  │
│  │   │  WebSocket  │ │   Express   │ │  Cloud Sync Client  │ │  │
│  │   │   Server    │ │   REST API  │ │  (Socket.io-client) │ │  │
│  │   └──────┬──────┘ └──────┬──────┘ └──────────┬──────────┘ │  │
│  │          └───────────────┼───────────────────┘            │  │
│  │                          │                                │  │
│  │   ┌──────────────────────┴──────────────────────────┐    │  │
│  │   │              Core Robot Controller               │    │  │
│  │   └──────┬────────────┬────────────┬───────────┬────┘    │  │
│  └──────────┼────────────┼────────────┼───────────┼─────────┘  │
│             │            │            │           │             │
│    ┌────────▼───┐ ┌──────▼─────┐ ┌────▼────┐ ┌───▼─────────┐  │
│    │   Motor    │ │   Servo    │ │ Camera  │ │   Display   │  │
│    │  Driver    │ │  Control   │ │ Stream  │ │   Manager   │  │
│    │ (onoff/    │ │ (pca9685)  │ │(raspivid│ │  (framebuf) │  │
│    │ pigpio)    │ │            │ │ /ffmpeg)│ │             │  │
│    └────────────┘ └────────────┘ └─────────┘ └─────────────┘  │
│             │            │            │           │             │
│             ▼            ▼            ▼           ▼             │
│          [GPIO]      [I2C Bus]    [Camera]    [Display]        │
│             │            │         Module        SPI/HDMI       │
│             ▼            ▼                                      │
│          [L298N]     [PCA9685]                                  │
│          Motors       Servos                                    │
└─────────────────────────────────────────────────────────────────┘
```

### Node.js Libraries

| Library | Purpose |
|---------|---------|
| `onoff` | GPIO control for motors |
| `pigpio` | Hardware PWM for speed control |
| `i2c-bus` | I2C communication |
| `pca9685` | Servo driver control |
| `socket.io` | Real-time WebSocket communication |
| `express` | REST API server |
| `node-raspistill` / `raspivid` | Camera capture |
| `fluent-ffmpeg` | Video encoding/streaming |

### Project Structure
```
tankbot/
├── package.json
├── src/
│   ├── index.js              # Main entry point
│   ├── config/
│   │   └── pins.js           # GPIO pin configuration
│   ├── hardware/
│   │   ├── motors.js         # L298N motor control
│   │   ├── servos.js         # PCA9685 servo control
│   │   ├── camera.js         # Camera streaming
│   │   └── display.js        # LCD/screen control
│   ├── server/
│   │   ├── websocket.js      # Socket.io server
│   │   ├── api.js            # REST endpoints
│   │   └── stream.js         # Video stream handler
│   ├── cloud/
│   │   └── sync.js           # Cloud service connection
│   └── utils/
│       └── logger.js         # Logging utility
├── web/                      # Web console (served by Pi or cloud)
│   ├── index.html
│   ├── css/
│   └── js/
│       └── controller.js     # Gamepad/keyboard input
└── scripts/
    └── start.sh              # Startup script
```

---

## Phase 6: Cloud Service & Web Console

### Goals
- Control robot from anywhere via web browser
- Live video streaming
- Command history and telemetry logging
- Multi-user support (optional)

### Cloud Options

| Service | Pros | Cons | Cost |
|---------|------|------|------|
| **Firebase** | Real-time DB, easy auth, hosting | Google ecosystem lock-in | Free tier available |
| **Supabase** | Open source, PostgreSQL, real-time | Newer, smaller community | Free tier available |
| **AWS IoT** | Enterprise grade, MQTT native | Complex setup | Pay per use |
| **Cloudflare Tunnel** | Free, secure, no port forwarding | Just tunneling, no data store | Free |
| **Custom VPS** | Full control | Must manage everything | $5-20/mo |

### Recommended: Cloudflare Tunnel + Supabase

1. **Cloudflare Tunnel** - Free secure tunnel to your Pi (no port forwarding needed)
2. **Supabase** - Store telemetry, user auth, command history
3. **Vercel/Netlify** - Host the web console static site (free)

### Web Console Features
- Live camera feed (WebRTC or MJPEG)
- Virtual joystick for mobile
- Keyboard/gamepad support for desktop
- Turret pan/tilt control
- Battery level indicator
- Connection status
- Recording/playback of routes
- Map view (if GPS added later)

### Web Console Mockup
```
┌─────────────────────────────────────────────────────────────┐
│  Tank Bot Control                    [Connected] [Batt: 78%]│
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   ┌─────────────────────────────────────────────────────┐   │
│   │                                                     │   │
│   │                                                     │   │
│   │               LIVE CAMERA FEED                      │   │
│   │                                                     │   │
│   │                                                     │   │
│   └─────────────────────────────────────────────────────┘   │
│                                                             │
│   ┌─────────────┐                       ┌─────────────┐     │
│   │             │    [Record] [Play]    │             │     │
│   │   D-PAD     │                       │   TURRET    │     │
│   │   MOVE      │    [W][A][S][D]       │   PAN/TILT  │     │
│   │             │                       │             │     │
│   └─────────────┘                       └─────────────┘     │
│                                                             │
│   Speed: [====|======] 50%                                  │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## Complete Shopping List

### Power System
| Item | Qty | Est. Cost |
|------|-----|-----------|
| 3S LiPo Battery 11.1V 2200mAh 30C | 1 | $25 |
| 5V 5A Buck Converter (UBEC) | 1 | $10 |
| XT60 Connectors (male+female) | 2 pairs | $6 |
| LiPo Voltage Alarm | 1 | $5 |
| LiPo Balance Charger | 1 | $30 |
| Silicone Wire 16AWG (red+black) | 1 set | $8 |
| **Subtotal** | | **$84** |

### Chassis & Mounting
| Item | Qty | Est. Cost |
|------|-----|-----------|
| Raspberry Pi 4 (4GB) - if upgrading | 1 | $55 |
| Pi Heatsink + Fan Kit | 1 | $10 |
| M2.5 Standoff Kit | 1 | $8 |
| Panel Mount USB-C Extension | 1 | $8 |
| Nylon Zip Ties + Mounts | 1 pack | $6 |
| **Subtotal** | | **$87** |

### Camera Turret
| Item | Qty | Est. Cost |
|------|-----|-----------|
| Pan/Tilt Bracket Kit | 1 | $12 |
| MG90S Metal Gear Servo | 2 | $12 |
| Raspberry Pi Camera Module 3 | 1 | $30 |
| Pi Camera Cable 30cm | 1 | $6 |
| PCA9685 PWM Driver Board | 1 | $8 |
| **Subtotal** | | **$68** |

### Display
| Item | Qty | Est. Cost |
|------|-----|-----------|
| 3.5" SPI TFT LCD | 1 | $18 |
| **OR** 5" HDMI Touch Display | 1 | $40 |
| **Subtotal** | | **$18-40** |

### Misc & Extras
| Item | Qty | Est. Cost |
|------|-----|-----------|
| Jumper Wires (M-F, F-F assorted) | 1 pack | $6 |
| Breadboard (small, optional) | 1 | $4 |
| Electrical Tape | 1 roll | $3 |
| Heat Shrink Tubing Kit | 1 | $6 |
| **Subtotal** | | **$19** |

---

## Total Estimated Cost

| Category | Cost |
|----------|------|
| Power System | $84 |
| Chassis & Mounting | $87 (or $32 if keeping current Pi) |
| Camera Turret | $68 |
| Display | $18-40 |
| Misc | $19 |
| **TOTAL** | **$276-353** |

*Note: Prices are estimates and may vary. Check Amazon, Adafruit, SparkFun, or AliExpress for best deals.*

---

## Implementation Order

1. **Phase 1: Power** - Get single battery system working first
2. **Phase 2: Chassis** - Move Pi inside, clean up wiring
3. **Phase 5: Software** - Port to JavaScript while hardware is accessible
4. **Phase 3: Turret** - Add camera and servos
5. **Phase 4: Display** - Add screen last (nice-to-have)
6. **Phase 6: Cloud** - Connect to cloud services

---

## Recommended Suppliers

- **Adafruit** - Quality components, great tutorials
- **SparkFun** - Good selection, US-based
- **Amazon** - Fast shipping, variable quality
- **AliExpress** - Cheapest, slow shipping (2-4 weeks)
- **Pimoroni** - UK-based, great Pi accessories

---

## Future Expansion Ideas

- **Ultrasonic sensors** for obstacle avoidance
- **GPS module** for outdoor navigation
- **IMU (accelerometer/gyro)** for orientation
- **Speaker** for audio feedback
- **Microphone** for voice commands
- **Gripper arm** for object manipulation
- **LED strip** for status indicators
- **Solar panel** for extended outdoor operation

---

*Document created: January 2026*
*Project: Tank Bot Upgrade*
