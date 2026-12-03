# Driver Saheb — Admin Dashboard

A web-based administration dashboard for the **Bihar Bus Tracking System**. Driver Saheb gives authorized administrators a central place to monitor fleet activity, manage operational records, review trip analytics, and configure system settings.

> This repository contains the administrative web application. It is built with Next.js and Firebase Realtime Database.

## Overview

The application uses Firebase Authentication for administrator sign-in and Firebase Realtime Database for live operational data.

### Dashboard areas

| Area | Purpose |
|---|---|
| Dashboard | Fleet overview, active trips, driver duty status, bus activity, alerts, and live tracking information |
| Buses | Manage and review bus records |
| Drivers | Manage driver records and duty information |
| Routes | View and manage route information and route segments |
| Stops | Maintain stop information used by routes |
| Trips | Review trip records and operational status |
| Analytics | Explore trip trends, route activity, delays, bus utilization, and driver performance |
| Settings | Configure system options, maintenance mode, tracking interval, geofence radius, ETA display, and SOS helpline |

The dashboard subscribes to Firebase Realtime Database paths and updates when data changes.

## Tech stack

- **Framework:** Next.js 15 (App Router)
- **Language:** TypeScript / React 19
- **Styling:** Tailwind CSS 4
- **Backend services:** Firebase Authentication and Firebase Realtime Database
- **UI:** Radix UI, shadcn-style components, Lucide icons, Sonner
- **Charts:** Recharts
- **Maps:** Leaflet and React Leaflet
- **Date utilities:** date-fns

## Getting started

### Prerequisites

- Node.js (LTS recommended)
- npm
- A Firebase project with Authentication and Realtime Database enabled
- An administrator account provisioned in Firebase Authentication and authorized in the database

### 1. Clone the repository

```bash
git clone https://github.com/zastixx/orchids-project-genesis.git
cd orchids-project-genesis
```

### 2. Install dependencies

```bash
npm install
```

### 3. Configure environment variables

Create a local `.env.local` file in the project root. Do not commit this file.

```env
NEXT_PUBLIC_FIREBASE_API_KEY=your_firebase_web_api_key
NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN=your_project.firebaseapp.com
NEXT_PUBLIC_FIREBASE_DATABASE_URL=https://your_project-default-rtdb.firebaseio.com
NEXT_PUBLIC_FIREBASE_PROJECT_ID=your_project_id
NEXT_PUBLIC_FIREBASE_STORAGE_BUCKET=your_project.firebasestorage.app
NEXT_PUBLIC_FIREBASE_MESSAGING_SENDER_ID=your_sender_id
NEXT_PUBLIC_FIREBASE_APP_ID=your_firebase_app_id
```

Use the values from your Firebase project's Web App configuration. The `NEXT_PUBLIC_` prefix means these Firebase web configuration values are included in the browser bundle; they are not server-side secrets. Protect the project with Firebase Authentication, restrictive Realtime Database Security Rules, and appropriate API-key restrictions.

### 4. Configure administrator access

The application checks the signed-in user's record at:

```text
/users/{firebaseAuthUid}
```

The account must have `role: "admin"` to access the admin dashboard. The admin name is read from the same record when available.

Example database record (use the actual Firebase Authentication UID):

```json
{
  "users": {
    "FIREBASE_AUTH_UID": {
      "name": "Administrator",
      "role": "admin"
    }
  }
}
```

Create the account through Firebase Authentication, then provision the matching database record securely. Do not expose admin credentials or grant admin roles from an untrusted client.

### 5. Start the development server

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000). The root page redirects authenticated administrators to `/dashboard` and other visitors to `/login`.

### 6. Build for production

```bash
npm run build
npm run start
```

Run the linter with:

```bash
npm run lint
```

## Firebase Realtime Database structure

The application reads and writes operational data using these top-level paths:

| Database path | Usage |
|---|---|
| `/users` | User profiles and administrator roles |
| `/drivers` | Driver records and duty status |
| `/buses` | Bus records and current trip references |
| `/routes` | Routes and route segments |
| `/stops` | Stop records |
| `/trips` | Trip history and trip metrics |
| `/live_tracking` | Live driver/bus location and trip progress |
| `/config` | System-wide settings |

The exact record fields should follow the TypeScript definitions in `src/types` and the data already used by your Firebase project. Back up the database before changing its structure.

## Project structure

```text
src/
├── app/
│   ├── analytics/       # Analytics dashboard
│   ├── buses/           # Bus management
│   ├── dashboard/       # Fleet overview and live tracking
│   ├── drivers/         # Driver management
│   ├── login/           # Administrator sign-in
│   ├── routes/          # Route management
│   ├── settings/        # System configuration
│   ├── stops/           # Stop management
│   ├── trips/           # Trip management
│   ├── globals.css
│   ├── layout.tsx
│   └── page.tsx         # Authentication-based redirect
├── components/
│   ├── layout/          # Shared application layout
│   ├── stops/           # Stop-related components
│   ├── ui/              # Reusable UI components
│   └── BusMapModal.tsx
├── contexts/
│   └── AuthContext.tsx  # Firebase admin authentication state
├── hooks/
│   └── useRealtimeData.ts
├── lib/
│   ├── firebase.ts      # Firebase initialization
│   ├── firebaseHelpers.ts
│   └── utils.ts
└── types/               # Shared TypeScript data types
```

## Security notes

- Never commit `.env.local`, service-account JSON files, private keys, access tokens, passwords, or debug logs containing sensitive data.
- Keep local environment files out of version control.
- Rotate any credential that has previously been committed to a public repository. Deleting a file in a later commit does not invalidate the old credential or remove it from Git history.
- Firebase web configuration is not a substitute for database authorization. Enforce least-privilege access with Firebase Realtime Database Security Rules.
- Ensure only trusted administrators can create or modify records under `/users` that grant the `admin` role.
- Do not put Firebase Admin SDK credentials or other privileged secrets in `NEXT_PUBLIC_*` variables.
- Review deployment logs and any third-party browser logging integrations before enabling them in production.

## Deployment

This is a standard Next.js application and can be deployed to a platform that supports Next.js (for example, Vercel).

1. Import the repository into your deployment provider.
2. Add the Firebase environment variables from the configuration section.
3. Deploy the application.
4. Confirm Firebase Authentication authorized domains include your production domain.
5. Verify Realtime Database Security Rules and administrator access before sharing the URL.

See the [Next.js deployment documentation](https://nextjs.org/docs/app/building-your-application/deploying) for platform-specific instructions.

## Contributing

Contributions, bug reports, and improvements are welcome. For substantial changes, open an issue first to discuss the proposed implementation.

## License

No license file is currently declared in this repository. Unless a license is added, the project is not explicitly offered for reuse, modification, or redistribution.
