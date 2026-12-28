# COMPASS — Smart Composting Dashboard

COMPASS (**Compost Process Automation and Sensor System**) is an IoT-based organic waste composting platform. The frontend provides a public product landing page and a web dashboard for viewing composting conditions collected by connected sensors.

The system is designed to help users monitor the composting process through real-time environmental readings, historical trends, and an AI-powered composting assistant.

## Key Features

### Public Landing Page
- Introduction to the COMPASS composting system.
- Explanation of the platform's benefits and how the system works.
- Frequently asked questions and calls to action.

### Monitoring Dashboard
- Displays the latest sensor readings:
  - Temperature
  - Humidity
  - Gas measurement
  - Carbon dioxide (CO₂)
  - Composting duration
  - Compost volume
- Shows the latest data update time.
- Displays changes in readings compared with the previous received data.
- Provides an interactive statistics chart with selectable sensor metrics and recent historical readings.

### AI Composting Assistant
- Chatbot popup embedded in the dashboard.
- Dedicated chatbot page for asking questions related to composting.

### User Interface
- Sign-in and sign-up pages.
- User profile page.
- Responsive dashboard layout with sidebar navigation.
- Light and dark theme support.

## Technology Stack

| Technology | Purpose |
| --- | --- |
| [Next.js 15](https://nextjs.org/) | React framework and application routing |
| [React 19](https://react.dev/) | User interface |
| [TypeScript](https://www.typescriptlang.org/) | Type-safe application code |
| [Tailwind CSS 4](https://tailwindcss.com/) | Styling and responsive layouts |
| [ApexCharts](https://apexcharts.com/) | Sensor statistics visualization |
| [Pusher JS](https://pusher.com/) | Receiving live sensor updates |
| [FullCalendar](https://fullcalendar.io/) | Calendar UI components |
| [Framer Motion](https://www.framer.com/motion/) | UI animation |
| [Dify](https://dify.ai/) | Embedded AI chatbot interface |

## Getting Started

### Prerequisites

- Node.js 18 or later (Node.js 20 or later recommended).
- npm.
- Access to the sensor data service and Pusher configuration for live dashboard data.

### 1. Clone the repository

```bash
git clone https://github.com/Herurafki/compass-frontend.git
cd compass-frontend
```

### 2. Install dependencies

```bash
npm install
```

### 3. Start the development server

```bash
npm run dev
```

Open [http://localhost:5000](http://localhost:5000) in your browser.

The development script runs Next.js on port **5000**.

### 4. Create a production build

```bash
npm run build
npm run start
```

## Sensor Data Integration

The dashboard currently retrieves sensor data from the following endpoint:

```text
http://localhost:3000/raw/filtered
```

Live updates are received through Pusher using the `sensor-channel` channel and the `new-data` event.

The frontend expects sensor records with the following fields:

| Field | Description |
| --- | --- |
| `temperature` | Compost temperature |
| `humidity` | Compost moisture/humidity reading |
| `gm` | Gas measurement |
| `co2` | Carbon dioxide measurement |
| `tm` | Composting duration in minutes |
| `vol` | Compost volume in liters |
| `timestamp` | Time the sensor record was captured |

**Deployment note:** The sensor API URL, Pusher credentials, and Dify chatbot URL are currently defined directly in the source code. Update these integration settings to match your environment before deploying. In particular, replace local development URLs such as `localhost:3000` with the reachable sensor service address. Do not commit private credentials or secrets to the repository.

## Project Structure

```text
compass-frontend/
├── public/                  # Static assets
├── src/
│   ├── app/                 # Next.js App Router pages and layouts
│   │   ├── (landing)/       # Public landing page
│   │   ├── (admin)/         # Dashboard and authenticated-area pages
│   │   └── (full-width-pages)/ # Sign-in, sign-up, and full-width pages
│   ├── components/          # Reusable UI and feature components
│   │   ├── auth/            # Authentication forms
│   │   ├── chatbot/         # Chatbot popup
│   │   ├── ecommerce/       # Sensor metrics and statistics chart
│   │   └── user-profile/    # Profile components
│   ├── context/             # Sidebar and theme contexts
│   ├── data/                # Landing page content and FAQ data
│   ├── layout/              # Dashboard header, sidebar, and layout
│   └── types/               # Shared TypeScript types
├── package.json
└── next.config.ts
```

## Available Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start the development server on port 5000 |
| `npm run build` | Build the application for production |
| `npm run start` | Run the production server |
| `npm run lint` | Run the configured lint command |

## License

This repository includes code based on the [TailAdmin Next.js Free Dashboard](https://github.com/TailAdmin/free-nextjs-admin-dashboard) template. Refer to the repository's [MIT License](./LICENSE) and the upstream project's license and attribution terms.

---

**COMPASS — Smart Composting for a Greener Tomorrow.**
