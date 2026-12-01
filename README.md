# Taylor-Smart-Calendar-Manager

# 🧵 Priya Taylor — Smart Stitching & Calendar Manager (PWA)

A lightweight, **zero-backend Progressive Web App (PWA)** built for boutique tailoring shops to replace paper registers with an interactive **Day / Month / Year** order calendar, completed-only income tracking, and automated 1-day-before WhatsApp delivery reminders.

---

## ✨ Key Features

- **📅 Calendar-First Order Workflow (Day / Month / Year):** Every customer order automatically pins itself to both the **Order Date** (daily customer footfall) and **Delivery Due Date** (pending workload), with year selection locked to `2027–2029`.
- **⚡ 10-Second Counter Entry:** Mobile-first UI optimized for one-handed thumb usage on entry-level Android devices, featuring quick-tap `+` / `-` steppers for common services (*Astar Blouse*, *Without Astar Blouse*, *Fall Bidding*, *Bidding*, *Fitting*).
- **💰 Completed-Only Live Revenue:** Top-right income badge dynamically calculates earnings strictly from orders marked **Completed** for the active Day, Month, or Year.
- **📲 1-Day-Before WhatsApp Delivery Alerts:** Automatically detects pending orders due tomorrow and generates either a single-order reminder (**Draft A**) or a combined daily checklist (**Draft B**) via WhatsApp deep-linking (`wa.me`).
- **🔐 Zero-Hardcoded-Credentials Security:** First-time onboarding captures the owner's User ID, Password, and registered WhatsApp number, hashing the password client-side via the **Web Crypto API (`SHA-256`)** with WhatsApp-verified password recovery.
- **💾 100% Offline & Zero Database Cost:** Persists all data locally via `localStorage` + Service Worker caching (`sw.js`), complete with 1-click `.json` Backup & Restore.

---

## 🛠️ Tech Stack & Architecture

| Layer | Technology | Purpose |
| :--- | :--- | :--- |
| **Frontend & UI** | HTML5, Tailwind CSS, Vanilla JS | Ultra-fast, zero-dependency mobile-first interface |
| **PWA & Offline** | Web App Manifest (`manifest.json`), Service Worker (`sw.js`) | Installable standalone Android APK / home-screen app |
| **Persistence** | Browser `localStorage` + JSON Export/Import | Zero-cost offline storage and portable backups |
| **Security** | Web Crypto API (`SHA-256`) + `sessionStorage` | Client-side password hashing without exposed credentials |
| **Notifications** | WhatsApp `wa.me` Deep-Link API | Zero-cost delivery reminders & credential recovery |

---

## 📂 Project Structure

```text
priya-taylor-app/
├── index.html      # Main application UI, calendar engine, auth & WhatsApp logic
├── manifest.json   # PWA metadata for standalone Android installation
├── sw.js           # Service worker for offline asset caching
└── README.md       # Project documentation
