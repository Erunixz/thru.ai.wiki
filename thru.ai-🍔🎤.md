<html><head></head><body><h1>thru.ai 🍔🎤</h1>
<p><strong>AI-powered drive-through ordering system built for the 2026 Mac-a-Thon.</strong></p>
<p>thru.ai is a complete drive-through ordering solution featuring real-time voice AI ordering, a modern touch-screen kiosk interface, and a kitchen display system. Built with ElevenLabs' Conversational AI Agent for natural voice interactions and a React-based frontend.</p>
<hr>
<h2>Table of Contents</h2>
<ul>
<li><a href="https://claude.ai/chat/4fec5e42-50e4-4f67-a391-19f87b9f2314#overview">Overview</a></li>
<li><a href="https://claude.ai/chat/4fec5e42-50e4-4f67-a391-19f87b9f2314#features">Features</a></li>
<li><a href="https://claude.ai/chat/4fec5e42-50e4-4f67-a391-19f87b9f2314#architecture">Architecture</a></li>
<li><a href="https://claude.ai/chat/4fec5e42-50e4-4f67-a391-19f87b9f2314#getting-started">Getting Started</a></li>
<li><a href="https://claude.ai/chat/4fec5e42-50e4-4f67-a391-19f87b9f2314#project-structure">Project Structure</a></li>
<li><a href="https://claude.ai/chat/4fec5e42-50e4-4f67-a391-19f87b9f2314#environment-variables">Environment Variables</a></li>
<li><a href="https://claude.ai/chat/4fec5e42-50e4-4f67-a391-19f87b9f2314#usage-guide">Usage Guide</a>
<ul>
<li><a href="https://claude.ai/chat/4fec5e42-50e4-4f67-a391-19f87b9f2314#customer-kiosk">Customer Kiosk</a></li>
<li><a href="https://claude.ai/chat/4fec5e42-50e4-4f67-a391-19f87b9f2314#kitchen-display-system">Kitchen Display System</a></li>
</ul>
</li>
<li><a href="https://claude.ai/chat/4fec5e42-50e4-4f67-a391-19f87b9f2314#api-reference">API Reference</a>
<ul>
<li><a href="https://claude.ai/chat/4fec5e42-50e4-4f67-a391-19f87b9f2314#customerkiosk-endpoints">Customer/Kiosk Endpoints</a></li>
<li><a href="https://claude.ai/chat/4fec5e42-50e4-4f67-a391-19f87b9f2314#kitchen-display-endpoints">Kitchen Display Endpoints</a></li>
<li><a href="https://claude.ai/chat/4fec5e42-50e4-4f67-a391-19f87b9f2314#admin-endpoints">Admin Endpoints</a></li>
<li><a href="https://claude.ai/chat/4fec5e42-50e4-4f67-a391-19f87b9f2314#socketio-events">Socket.IO Events</a></li>
</ul>
</li>
<li><a href="https://claude.ai/chat/4fec5e42-50e4-4f67-a391-19f87b9f2314#menu-configuration">Menu Configuration</a></li>
<li><a href="https://claude.ai/chat/4fec5e42-50e4-4f67-a391-19f87b9f2314#scripts">Scripts</a></li>
<li><a href="https://claude.ai/chat/4fec5e42-50e4-4f67-a391-19f87b9f2314#tech-stack">Tech Stack</a></li>
<li><a href="https://claude.ai/chat/4fec5e42-50e4-4f67-a391-19f87b9f2314#support">Support</a></li>
</ul>
<hr>
<h2>Overview</h2>
<p>thru.ai combines several technologies to create a seamless, hands-free drive-through experience:</p>
<ol>
<li><strong>Voice AI</strong> — Customers place orders through natural speech using ElevenLabs Conversational AI, with real-time speech-to-speech processing.</li>
<li><strong>Computer Vision</strong> — TensorFlow.js with COCO-SSD detects when a customer approaches, automatically starting and stopping the voice conversation.</li>
<li><strong>Kiosk Interface</strong> — A React-based touch-screen UI shows the menu, live order summary, and totals in real time.</li>
<li><strong>Kitchen Display</strong> — An employee-facing Kanban board tracks orders from intake through completion, synced across all displays via Socket.IO.</li>
</ol>
<hr>
<h2>Features</h2>
<h3>🎤 Voice AI Ordering</h3>
<ul>
<li>Natural voice conversations powered by ElevenLabs Conversational AI</li>
<li>Real-time speech-to-speech with automatic order processing</li>
<li>Supports modifications, sizes, and special requests</li>
</ul>
<h3>📹 Camera-Based Auto-Start</h3>
<ul>
<li>Automatically detects when a customer approaches using TensorFlow.js and COCO-SSD</li>
<li>Auto-starts voice conversation after 1 second of detection</li>
<li>Auto-stops conversation 3.5 seconds after customer leaves</li>
<li>Performance-based FPS auto-tuning (1–5 FPS)</li>
<li>Graceful fallback to manual mode if camera is unavailable</li>
<li>Smooth return to welcome screen on conversation end (no page refresh)</li>
</ul>
<h3>🔊 Sound Effects</h3>
<ul>
<li>Modern UI sound effects using Web Audio API (no audio files required)</li>
<li>Welcome chime when conversation starts</li>
<li>Confirmation beep when items are added to order</li>
<li>Success sound on order completion</li>
<li>Goodbye tone when conversation ends</li>
<li>Subtle and non-intrusive (30% volume)</li>
<li>Automatically initializes on first user interaction</li>
</ul>
<h3>🖥️ Modern Kiosk Interface</h3>
<ul>
<li>React-based touch-screen ordering interface</li>
<li>Real-time order updates and live totals</li>
<li>Displays menu items, prices, and modifiers</li>
<li>Optimized layout — all menu items visible on one page</li>
<li>Manual "Start Order" button as backup</li>
</ul>
<h3>👨‍🍳 Kitchen Display System</h3>
<ul>
<li>Dedicated employee-facing order management at <code>/kitchen</code></li>
<li>Four-column Kanban layout: <strong>New → Preparing → Ready → Completed</strong></li>
<li>Real-time order updates via Socket.IO</li>
<li>Live timer showing order age with color coding (🟢 &lt; 3 min, 🟡 3–5 min, 🔴 &gt; 5 min)</li>
<li>One-click status advancement buttons</li>
<li>Order modifiers and customizations clearly displayed (70% opacity)</li>
<li>Delete button with 5-second undo window</li>
<li>Auto-hide completed orders after 1 hour</li>
<li>Syncs across all connected kitchen displays</li>
</ul>
<h3>⚡ Real-Time Updates</h3>
<ul>
<li>Socket.IO for instant order synchronization</li>
<li>Live order tracking across kiosk and kitchen displays</li>
<li>Real-time status changes broadcast to all clients</li>
</ul>
<hr>
<h2>Architecture</h2>

Layer | Technology | Role
-- | -- | --
Backend | Node.js, Express.js | Server, API, WebSocket support, order management
Frontend | React, Vite, Tailwind CSS | Kiosk UI, kitchen display, responsive layouts
AI | ElevenLabs Conversational AI | Voice interactions, natural language order processing, speech-to-speech
Computer Vision | TensorFlow.js, COCO-SSD | Real-time person detection, adaptive FPS tuning
Real-Time | Socket.IO | Instant sync across all connected clients


<hr>
<h2>Tech Stack</h2>
<ul>
<li><strong>Runtime:</strong> Node.js</li>
<li><strong>Backend:</strong> Express.js</li>
<li><strong>Frontend:</strong> React + Vite</li>
<li><strong>Styling:</strong> Tailwind CSS</li>
<li><strong>AI:</strong> ElevenLabs Conversational AI Agent</li>
<li><strong>Computer Vision:</strong> TensorFlow.js + COCO-SSD</li>
<li><strong>Real-Time:</strong> Socket.IO (WebSocket)</li>
</ul>
<hr>
<h2>Support</h2>
<ul>
<li>Check the <a href="https://elevenlabs.io/docs">ElevenLabs documentation</a></li>
<li>Review server logs for error messages</li>
<li>Ensure all environment variables are set correctly</li>
<li>Open an <a href="https://github.com/Erunixz/thru.ai/issues">issue on GitHub</a> for bugs or questions</li>
</ul>
<hr>
<p><em>Built with ❤️ for the 2026 Mac-a-Thon — MIT License</em></p></body></html># thru.ai 🍔🎤

**AI-powered drive-through ordering system built for the 2026 Mac-a-Thon.**

thru.ai is a complete drive-through ordering solution featuring real-time voice AI ordering, a modern touch-screen kiosk interface, and a kitchen display system. Built with ElevenLabs' Conversational AI Agent for natural voice interactions and a React-based frontend.

---

## Table of Contents

- [[Overview](https://claude.ai/chat/4fec5e42-50e4-4f67-a391-19f87b9f2314#overview)](#overview)
- [[Features](https://claude.ai/chat/4fec5e42-50e4-4f67-a391-19f87b9f2314#features)](#features)
- [[Architecture](https://claude.ai/chat/4fec5e42-50e4-4f67-a391-19f87b9f2314#architecture)](#architecture)
- [[Getting Started](https://claude.ai/chat/4fec5e42-50e4-4f67-a391-19f87b9f2314#getting-started)](#getting-started)
- [[Project Structure](https://claude.ai/chat/4fec5e42-50e4-4f67-a391-19f87b9f2314#project-structure)](#project-structure)
- [[Environment Variables](https://claude.ai/chat/4fec5e42-50e4-4f67-a391-19f87b9f2314#environment-variables)](#environment-variables)
- [[Usage Guide](https://claude.ai/chat/4fec5e42-50e4-4f67-a391-19f87b9f2314#usage-guide)](#usage-guide)
  - [[Customer Kiosk](https://claude.ai/chat/4fec5e42-50e4-4f67-a391-19f87b9f2314#customer-kiosk)](#customer-kiosk)
  - [[Kitchen Display System](https://claude.ai/chat/4fec5e42-50e4-4f67-a391-19f87b9f2314#kitchen-display-system)](#kitchen-display-system)
- [[API Reference](https://claude.ai/chat/4fec5e42-50e4-4f67-a391-19f87b9f2314#api-reference)](#api-reference)
  - [[Customer/Kiosk Endpoints](https://claude.ai/chat/4fec5e42-50e4-4f67-a391-19f87b9f2314#customerkiosk-endpoints)](#customerkiosk-endpoints)
  - [[Kitchen Display Endpoints](https://claude.ai/chat/4fec5e42-50e4-4f67-a391-19f87b9f2314#kitchen-display-endpoints)](#kitchen-display-endpoints)
  - [[Admin Endpoints](https://claude.ai/chat/4fec5e42-50e4-4f67-a391-19f87b9f2314#admin-endpoints)](#admin-endpoints)
  - [[Socket.IO Events](https://claude.ai/chat/4fec5e42-50e4-4f67-a391-19f87b9f2314#socketio-events)](#socketio-events)
- [[Menu Configuration](https://claude.ai/chat/4fec5e42-50e4-4f67-a391-19f87b9f2314#menu-configuration)](#menu-configuration)
- [[Scripts](https://claude.ai/chat/4fec5e42-50e4-4f67-a391-19f87b9f2314#scripts)](#scripts)
- [[Tech Stack](https://claude.ai/chat/4fec5e42-50e4-4f67-a391-19f87b9f2314#tech-stack)](#tech-stack)
- [[Support](https://claude.ai/chat/4fec5e42-50e4-4f67-a391-19f87b9f2314#support)](#support)

---

## Overview

thru.ai combines several technologies to create a seamless, hands-free drive-through experience:

1. **Voice AI** — Customers place orders through natural speech using ElevenLabs Conversational AI, with real-time speech-to-speech processing.
2. **Computer Vision** — TensorFlow.js with COCO-SSD detects when a customer approaches, automatically starting and stopping the voice conversation.
3. **Kiosk Interface** — A React-based touch-screen UI shows the menu, live order summary, and totals in real time.
4. **Kitchen Display** — An employee-facing Kanban board tracks orders from intake through completion, synced across all displays via Socket.IO.

---

## Features

### 🎤 Voice AI Ordering
- Natural voice conversations powered by ElevenLabs Conversational AI
- Real-time speech-to-speech with automatic order processing
- Supports modifications, sizes, and special requests

### 📹 Camera-Based Auto-Start
- Automatically detects when a customer approaches using TensorFlow.js and COCO-SSD
- Auto-starts voice conversation after 1 second of detection
- Auto-stops conversation 3.5 seconds after customer leaves
- Performance-based FPS auto-tuning (1–5 FPS)
- Graceful fallback to manual mode if camera is unavailable
- Smooth return to welcome screen on conversation end (no page refresh)

### 🔊 Sound Effects
- Modern UI sound effects using Web Audio API (no audio files required)
- Welcome chime when conversation starts
- Confirmation beep when items are added to order
- Success sound on order completion
- Goodbye tone when conversation ends
- Subtle and non-intrusive (30% volume)
- Automatically initializes on first user interaction

### 🖥️ Modern Kiosk Interface
- React-based touch-screen ordering interface
- Real-time order updates and live totals
- Displays menu items, prices, and modifiers
- Optimized layout — all menu items visible on one page
- Manual "Start Order" button as backup

### 👨‍🍳 Kitchen Display System
- Dedicated employee-facing order management at `/kitchen`
- Four-column Kanban layout: **New → Preparing → Ready → Completed**
- Real-time order updates via Socket.IO
- Live timer showing order age with color coding (🟢 < 3 min, 🟡 3–5 min, 🔴 > 5 min)
- One-click status advancement buttons
- Order modifiers and customizations clearly displayed (70% opacity)
- Delete button with 5-second undo window
- Auto-hide completed orders after 1 hour
- Syncs across all connected kitchen displays

### ⚡ Real-Time Updates
- Socket.IO for instant order synchronization
- Live order tracking across kiosk and kitchen displays
- Real-time status changes broadcast to all clients

---

## Architecture

| Layer | Technology | Role |
|-------|-----------|------|
| **Backend** | Node.js, Express.js | Server, API, WebSocket support, order management |
| **Frontend** | React, Vite, Tailwind CSS | Kiosk UI, kitchen display, responsive layouts |
| **AI** | [ElevenLabs](https://elevenlabs.io/) Conversational AI | Voice interactions, natural language order processing, speech-to-speech |
| **Computer Vision** | TensorFlow.js, COCO-SSD | Real-time person detection, adaptive FPS tuning |
| **Real-Time** | Socket.IO | Instant sync across all connected clients |

---

## Getting Started

### Prerequisites
- Node.js installed
- An [ElevenLabs](https://elevenlabs.io/) account with a Conversational AI Agent created

### 1. Install Dependencies

```bash
# Install root dependencies
npm install

# Install client dependencies
cd client
npm install
cd ..
```

### 2. Configure Environment Variables

```bash
cp .env.example .env
```

Edit `.env` and set your credentials:
- `ELEVENLABS_API_KEY` — Your ElevenLabs API key
- `ELEVENLABS_AGENT_ID` — Your Conversational AI Agent ID
- `ELEVENLABS_VOICE_ID` — Voice ID for TTS (optional, defaults to Rachel)
- `PORT` — Server port (default: 3001)
- `NODE_ENV` — Environment mode (development/production)

> **Getting credentials:** Sign up at [[elevenlabs.io](https://elevenlabs.io/)](https://elevenlabs.io/), create a Conversational AI Agent, and copy your API key and Agent ID.

### 3. Build the Client

```bash
npm run build
```

This builds the React frontend and outputs to `/client/dist/`.

### 4. Start the Server

```bash
npm start
```

The server starts at `http://localhost:3001`.

### Development Mode

```bash
npm run dev
```

Runs both the Express server and Vite dev server concurrently with hot reload.

- **Frontend (Vite):** `http://localhost:5173`
- **Backend API:** `http://localhost:3001`

---

## Project Structure

```
thru.ai/
├── server/                              # Express.js backend
│   ├── index.js                         # Main server + Socket.IO setup
│   ├── config.js                        # Server configuration
│   └── services/
│       ├── orderManager.js              # Order state management + kitchen status
│       └── menuService.js               # ElevenLabs menu synchronization
├── client/                              # React frontend
│   ├── src/
│   │   ├── pages/
│   │   │   ├── CustomerKiosk.jsx        # Customer ordering interface
│   │   │   └── KitchenDisplay.jsx       # Kitchen order management
│   │   ├── components/
│   │   │   ├── OrderPanel.jsx           # Order summary display
│   │   │   ├── MenuDisplay.jsx          # Menu items grid
│   │   │   ├── DetectionStatusIndicator.jsx
│   │   │   └── CameraPreview.jsx        # Optional camera preview
│   │   ├── hooks/
│   │   │   └── usePersonDetection.js    # TensorFlow.js person detection
│   │   └── utils/
│   │       └── personDetectionHelper.js # Detection config & helpers
│   ├── public/                          # Static assets
│   ├── dist/                            # Built frontend (generated)
│   ├── vite.config.js
│   └── package.json
├── menu.json                            # Menu data
├── .env.example                         # Environment variables template
├── package.json                         # Root project configuration
└── README.md
```

---

## Environment Variables

| Variable | Description | Required | Default |
|----------|-------------|----------|---------|
| `ELEVENLABS_API_KEY` | Your ElevenLabs API key | ✅ Yes | — |
| `ELEVENLABS_AGENT_ID` | Your Conversational AI Agent ID | ✅ Yes | — |
| `ELEVENLABS_VOICE_ID` | Voice ID for TTS responses | No | Rachel |
| `PORT` | Server port number | No | 3001 |
| `NODE_ENV` | Environment mode | No | development |

---

## Usage Guide

### Customer Kiosk

**URL:** `http://localhost:3001` (production) or `http://localhost:5173` (development)

#### Auto-Detection Mode
1. Grant camera permissions when prompted
2. Approach the kiosk — voice conversation starts automatically after 1 second (welcome chime plays)
3. Speak your order naturally (e.g., *"I'd like a cheeseburger with no pickles and a medium Coke"*)
4. AI confirms items and modifications (confirmation beep on each item)
5. Complete your order (success sound plays)
6. Move away — conversation ends automatically after 3.5 seconds (goodbye tone plays)

#### Manual Mode
1. Click **"Start Order"** button
2. Speak or type your order
3. View order summary on the right panel
4. Click **"End Conversation"** when done

#### Camera Detection Settings
- Toggle auto-detection on/off via the status indicator
- Optional camera preview (click "Show Camera Preview")
- Detection runs at 3 FPS by default and auto-adjusts for performance

---

### Kitchen Display System

**URL:** `http://localhost:3001/kitchen`

#### Order Workflow

Orders flow through four columns:

**New** → **Preparing** → **Ready** → **Completed**

Each column has a one-click button to advance the order to the next status.

#### Order Cards Display
- Order number (e.g., #001, #002)
- All items with quantities and prices
- Modifiers (no pickles, extra cheese, etc.) shown at reduced opacity
- Size information for drinks
- Order total
- Live timer with color coding:
  - 🟢 **Green:** < 3 minutes
  - 🟡 **Yellow:** 3–5 minutes
  - 🔴 **Red:** > 5 minutes

#### Deleting Orders
1. Click the trash icon on any order card
2. Order is removed immediately with a 5-second undo window
3. A toast appears: *"Order deleted — will be permanently deleted in 5 seconds"*
4. Click **"Undo"** to restore if accidental
5. After 5 seconds, the order is permanently deleted

#### Multi-Display Support
- Open multiple kitchen displays on different devices
- All displays sync in real-time via Socket.IO
- Status changes broadcast instantly to all connected clients

---

## API Reference

### Customer/Kiosk Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/api/agent/signed-url` | Get ElevenLabs agent session URL |
| `POST` | `/api/orders/update` | Update order from AI agent |
| `GET` | `/api/orders` | Get all active orders |
| `GET` | `/api/menu` | Get menu data |

### Kitchen Display Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/api/kitchen/orders` | Get all kitchen orders |
| `POST` | `/api/kitchen/status` | Update order kitchen status |
| `DELETE` | `/api/kitchen/order/:orderId` | Delete an order |
| `POST` | `/api/kitchen/restore` | Restore a deleted order |

**`POST /api/kitchen/status` body:**
```json
{
  "orderId": "string",
  "kitchenStatus": "new" | "preparing" | "ready" | "completed"
}
```

**`POST /api/kitchen/restore` body:**
```json
{
  "order": { ... }
}
```

### Admin Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/api/admin/refresh-menu` | Sync menu to ElevenLabs agent |

### Socket.IO Events

Events emitted by the server:

| Event | Description |
|-------|-------------|
| `orders:init` | Initial orders sent on client connect |
| `kitchen:init` | Initial kitchen orders sent on connect |
| `order:new` | New order created |
| `order:update` | Order items/total updated |
| `order:complete` | Order marked complete |
| `kitchen:status` | Kitchen status changed |
| `kitchen:delete` | Order deleted |
| `kitchen:restore` | Order restored |

---

## Menu Configuration

Edit `menu.json` to customize the menu. The structure supports:

- **Categories** — Burgers, Combos, Sides, Drinks, etc.
- **Items** — Each with a name, price, and description
- **Customization options** — Item modifiers and variations

After editing the menu, use the `POST /api/admin/refresh-menu` endpoint to sync changes to the ElevenLabs agent.

---

## Scripts

| Command | Description |
|---------|-------------|
| `npm start` | Start the production server |
| `npm run dev` | Start development mode with hot reload |
| `npm run build` | Build React frontend for production |
| `npm run preview` | Preview the production build locally |

---

## Tech Stack

- **Runtime:** Node.js
- **Backend:** Express.js
- **Frontend:** React + Vite
- **Styling:** Tailwind CSS
- **AI:** ElevenLabs Conversational AI Agent
- **Computer Vision:** TensorFlow.js + COCO-SSD
- **Real-Time:** Socket.IO (WebSocket)

---

## Support

- Check the [[ElevenLabs documentation](https://elevenlabs.io/docs)](https://elevenlabs.io/docs)
- Review server logs for error messages
- Ensure all environment variables are set correctly
- Open an [[issue on GitHub](https://github.com/Erunixz/thru.ai/issues)](https://github.com/Erunixz/thru.ai/issues) for bugs or questions

---

*Built with ❤️ for the 2026 Mac-a-Thon — MIT License*