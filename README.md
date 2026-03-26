# RentFlow Uganda 🇺🇬

RentFlow Uganda is a lightweight, easy-to-use Progressive Web Application (PWA) designed specifically for real estate, property management, and hostel owners in Uganda. It provides a simple system to track rent payments, manage tenants, and automate reminders.

## Features

- **Property & Tenant Management**: Easily track properties, rooms, and tenant details.
- **Rent Tracking**: Keep records of paid and unpaid rent.
- **WhatsApp Reminders**: Send automated rent reminders directly to tenants via WhatsApp.
- **Offline Support**: Built as a PWA with service worker support (`sw.js`).
- **Mobile-First Design**: Optimized for use on mobile devices by landlords on the go.

## Quick Start

The complete application is contained within this package:
- `index.html` — The main PWA application interface and logic.
- `sw.js` — Service Worker for offline functionality.
- `manifest.json` — PWA manifest to make the app installable on mobile devices.
- `GUIDE.md` — Detailed setup, deployment, and business guide.

You can simply open `index.html` in your web browser to test the local frontend.

## Deployment

Deploying the application is quick and free. We recommend using Vercel, Netlify, or GitHub Pages.

**Using Vercel (Recommended):**
1. Create a free account at [Vercel](https://vercel.com).
2. Click "Add New Project".
3. Drag and drop the entire project folder onto the dashboard.
4. Click **Deploy**.

For detailed deployment instructions, custom domain setup, and other hosting options, please read the [GUIDE.md](./GUIDE.md).

## Advanced Integrations

You can expand RentFlow's capabilities by adding backend services as outlined in the [GUIDE.md](./GUIDE.md):

- **Database & Authentication**: Integrate with [Supabase](https://supabase.com/) for cloud synchronization, secure authentication, and managing multiple landlords.
- **Payments**: Add subscription payments using [Flutterwave](https://flutterwave.com/) (supports MTN Mobile Money and Airtel Money).
- **SMS**: Send automatic SMS rent reminders via [Africa's Talking](https://africastalking.com/).

## Documentation & Business Guide

For a complete walkthrough on setting up the database schema, integrating payment gateways, and a step-by-step business plan on how to acquire your first clients, please refer to the comprehensive [GUIDE.md](./GUIDE.md) included in this repository.

---
*Built in Kampala. For Kampala. Scale across East Africa.*
