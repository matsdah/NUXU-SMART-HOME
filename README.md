# NUXU

A web app to run a smart home from one place: control ten kinds of devices, organize them by home and room, and automate them with routines.

![NUXU landing page](docs/landing.png)

Built with Vue 3 and TypeScript for the **Human-Computer Interaction** course at [ITBA](https://www.itba.edu.ar/). There is also a [native Android version](https://github.com/matsdah/SMART-HOME-ANDROID).

## Features

- **Device Control** — manage lights, AC, blinds, alarms, speakers, ovens, fridges, doors, taps, and vacuums with device-specific control panels
- **Homes & Rooms** — organize devices across multiple homes and rooms with drag-and-drop reordering
- **Routines** — combine actions on several devices and run them on demand or on a schedule (schedules run while the Routines page is open)
- **Activity Logs** — browse and filter the event history
- **Live Updates** — device changes arrive over Socket.IO, when a WebSocket URL is configured
- **Authentication** — register, login, email verification, and password recovery
- **Settings** — user preferences and home configuration
- **Responsive Design** — works on desktop and mobile

## Tech Stack

| Layer            | Technology                  |
| ---------------- | --------------------------- |
| Framework        | Vue 3 (Composition API)     |
| Language         | TypeScript                  |
| Build Tool       | Vite                        |
| State Management | Pinia                       |
| Routing          | Vue Router                  |
| Real-time        | Socket.IO                   |
| Email            | EmailJS                     |
| Linting          | Stylelint, html-validate    |

## Prerequisites

- Node.js `^20.19.0` or `>=22.12.0`
- npm

## Getting Started

1. **Clone the repository**

   ```bash
   git clone https://github.com/matsdah/NUXU-SMART-HOME.git
   cd NUXU-SMART-HOME/frontend
   ```

2. **Install dependencies**

   ```bash
   npm install
   ```

3. **Configure environment variables**

   ```bash
   cp .env.example .env
   ```

   | Variable | Required | Purpose |
   | --- | --- | --- |
   | `VITE_API_BASE_URL` | Yes | Course API base URL |
   | `VITE_API_KEY` | Yes | Your API key |
   | `VITE_WS_URL` | No | Socket.IO server; live updates are off without it |
   | `VITE_EMAILJS_*` | For emails | Verification and password recovery emails |

4. **Start the development server**

   ```bash
   npm run dev
   ```

## Available Scripts

| Command                  | Description                          |
| ------------------------ | ------------------------------------ |
| `npm run dev`            | Start Vite dev server                |
| `npm run build`          | Type-check and build for production  |
| `npm run preview`        | Preview production build             |
| `npm run type-check`     | Run TypeScript type checking         |
| `npm run validate:html`  | Validate HTML in Vue templates       |
| `npm run validate:css`   | Lint CSS with Stylelint              |

## Project Structure

```text
frontend/src/
├── app/                  # App-level config (router, stores)
├── modules/
│   ├── auth/             # Login, register, recovery, verification
│   ├── devices/          # Device cards and control panels
│   ├── homes/            # Home management dashboard
│   ├── logs/             # Activity log viewer
│   ├── rooms/            # Room management
│   ├── routines/         # Routine creation and scheduling
│   └── settings/         # User and home settings
├── services/             # API client, WebSocket, email
└── shared/               # Reusable components, composables, styles
```

## Authors

Mateo Andrioli, Santino Giambelluca, Carolina Goldbaum and Santiago Fraga. ITBA, 2026.

## License

[MIT](LICENSE.md)
