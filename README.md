# PrintFast — Standalone Online Print Store & Order-Receiving Web App

A complete, self-hosted online print store inspired by the Blinkit Print Store layout — built for **your own shop website only**, with both:
1. **Customer Print Booking Storefront** (`/`) — Upload PDF/JPG/PNG/WEBP files, auto-detect PDF page counts, customize print settings (B&W/Colour, Single/Double-sided, Portrait/Landscape, Page range, Copies, Staple/Spiral Binding/Lamination), calculate live ₹ price, and book for **Self Pickup** or **Home Delivery** (Cash/Counter or UPI).
2. **Live Customer Order Tracking** (`/track`) — Real-time order status timeline (`Order Received → Printing Now → Ready → Completed`) with automatic SSE updates.
3. **Shop Owner / Admin Order-Receiving Dashboard** (`/admin`) — Password-protected live dashboard with instant order notifications & sound chime, preview/download uploaded files, printable job ticket slip, status & payment updates, one-click/auto privacy file deletion, CSV export, and live Store Settings editor.

---

## Quick Start (Local)

```bash
npm install
npm run build
npm start
```

Open in your browser:
- Customer Storefront: http://localhost:3000/
- Order Tracking: http://localhost:3000/track
- Admin Dashboard: http://localhost:3000/admin

Default admin password (local): **`admin123`**

---

## Configuration (`.env`)

Copy `.env.example` to `.env` before deploying publicly:

```env
PORT=3000
NODE_ENV=production
ADMIN_PASSWORD=your-strong-password-here
SESSION_SECRET=generate-a-long-random-secret
```

*(Optional)* If running behind HTTPS in production, add `COOKIE_SECURE=true`.

Shop name, address, phone, WhatsApp, UPI ID, pricing (B&W, Colour, Double-sided discount, Spiral Binding, Lamination, Staple), delivery fee, and auto-delete privacy setting can all be edited right inside **Admin → Store Settings**.

---

## Deploy Your Website

Because a single Node server serves both the built React frontend and the Express API + file storage (`data/`), you can deploy it easily on:

- **Render / Railway / Fly.io**:
  - Build command: `npm install && npm run build`
  - Start command: `npm start`
  - Attach a persistent disk/volume mounted at `/app/data` so orders and uploaded files persist across restarts.
  - Set `ADMIN_PASSWORD` and `SESSION_SECRET` environment variables.
- **Docker**:
  ```bash
  docker build -t printstore .
  docker run -d -p 3000:3000 -e ADMIN_PASSWORD=StrongPassword -e SESSION_SECRET=LongRandomSecret -v $(pwd)/data:/app/data printstore
  ```
- **VPS (Ubuntu + PM2 + Nginx)**:
  - Upload project, run `npm install && npm run build`, start with `pm2 start server/index.js --name printstore`, and reverse-proxy Nginx (with `client_max_body_size 60M;`).

---

## Project Structure

```
PrintStore/
├── server/
│   ├── index.js        # Express API, Multer uploads, PDF page count verification, SSE
│   ├── store.js        # Atomic JSON persistence, pricing engine, privacy file purge
│   └── auth.js         # Scrypt password check, signed HttpOnly cookies, rate limiting
├── src/
│   ├── components/
│   │   ├── Navbar.tsx
│   │   ├── LandingPage.tsx       # Blinkit Print Store style layout
│   │   ├── PrintBookingModal.tsx # Upload customization & booking studio
│   │   ├── TrackOrderPage.tsx    # Real-time customer tracking
│   │   └── AdminDashboard.tsx    # Order-receiving desk + Store Settings
│   ├── utils/
│   │   ├── pricing.ts
│   │   └── format.ts
│   ├── App.tsx
│   ├── types.ts
│   └── index.css
├── public/images/
│   ├── hero_printer.jpg
│   └── about_print.jpg
├── data/               # Created automatically (db.json + uploads/)
├── Dockerfile
└── .env.example
```
