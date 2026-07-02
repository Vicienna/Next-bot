# Project Structure: Omnipotent v2.0 (Enterprise DBMS Edition)

## 🛠 Tech Stack
- **Bot Core:** `discord.js v14`
- **Database:** `Custom JSON Engine` (Surgical Path-based Storage)
- **Backend API:** `Express.js` + `Passport.js` + `JWT Bearer Token`
- **Frontend Dashboard:** `Vanilla JS` (High-Performance) + `Tailwind CSS`
- **Auth:** Discord OAuth2 (JWT-based)

---

## 📂 Folder Structure
```text
discord-bot-system/
├── bot/
│   ├── src/
│   │   ├── core/
│   │   │   ├── handlers/        # Command & Event Loaders
│   │   │   ├── database/         # New Structured DB Engine
│   │   │   │   ├── dbManager.js  # Core Logic (Global, Server, Message, Users)
│   │   │   │   └── registry.js   # Variable Definitions & Types
│   │   │   └── logger/           # Centralized Error & Audit Logs
│   │   ├── commands/            # Modular Commands (Admin, General, Economy)
│   │   ├── events/              # Discord Event Listeners
│   │   └── index.js             # Bot Entry Point
│   └── data/                    # JSON Database Storage
│
├── api/
│   ├── src/
│   │   ├── auth/               # JWT & RBAC Middleware
│   │   ├── controllers/        # Business Logic for API
│   │   ├── routes/              # API Endpoints (Auth, User, Admin, Shop)
│   │   └── server.js            # Express Entry Point
│
├── dashboard/                  # Vanilla JS Enterprise Dashboard
│   ├── index.html              # Single Page Application (SPA) Entry

checklist:
│   ├── assets/                  # CSS, Images, Icons
│   └── scripts/                # Modular JS (Auth, UI, API Services)
│
└── package.json                # Root Workspace
```

---

## ⚙️ Detailed Specifications

### 1. New Database Architecture (The 4-Layer System)
Sistem penyimpanan data dibagi menjadi 4 kategori utama untuk efisiensi dan skalabilitas:

| Category | Key Identifier | Use Case | Example Data |
| :--- | :--- | :--- | :--- |
| **Global** | `None` | Bot Config, Shop, Redeem | `maintenance: false`, `shop_items: [...]` |
| **Server** | `guildId` | Server Settings | `prefix: '!', welcome_msg: 'Hello!'` |
| **Message** | `authorId` | Message Stats/Tracking | `total_sent: 500, last_msg: '...'` |
| **Users** | `userId` | User Economy & Progress | `money: 1000, gems: 50, rank: 'Elite'` |

**Variable Registry:** Setiap variabel harus terdaftar di `registry.js` dengan properti `{ default, type }`. Tipe yang didukung: `string`, `number`, `boolean`, `array`, `object`.

### 2. Admin Dashboard: Variable Management System (VMS)
Fitur utama untuk kontrol penuh atas database tanpa menyentuh kode:

- **Global Manager:** Edit variabel global yang berdampak pada seluruh bot.
- **User Manager:**
    - Input `userId` $\rightarrow$ Load semua variabel user tersebut.
    - Edit/Hapus/Tambah variabel spesifik untuk user tersebut.
- **Server Manager:**
    - Input `guildId` $\rightarrow$ Load semua setting server.
    - Ubah prefix atau pesan welcome secara instan.
- **Message Manager:**
    - Input `authorId` $\rightarrow$ Pantau statistik pesan user.
- **Registry Editor:**
    - Menambah variabel baru ke dalam sistem.
    - Pilih Kategori (`Global`, `Server`, `Message`, `Users`).
    - Tentukan Tipe Data dan Nilai Default.

### 3. Security & RBAC (Role-Based Access Control)
- **SuperAdmin:** Akses penuh ke semua fitur, termasuk mengelola tim admin dan mengubah Registry.
- **Manager:** Akses ke Variable Manager dan Shop Manager.
- **Support:** Akses terbatas untuk melihat data user dan membantu masalah teknis.
- **User:** Hanya bisa mengakses Profil, Shop, dan Redeem.

### 4. Centralized Logging (Sentry-Style)
- **Error Logs:** Menangkap crash dari Bot, API, dan Web $\rightarrow$ Kirim ke Discord (Embed + File).
- **Audit Logs:** Mencatat setiap perubahan data yang dilakukan Admin (Siapa, Apa, Kapan).

---

## 🗺️ Roadmap Pengembangan (Tahap Akhir)

- [ ] **Phase 1:** Bot Core & Basic DB (Selesai)
- [ ] **Phase 2:** API & OAuth2 JWT (Selesai)
- [ ] **Phase 3:** Vanilla JS Dashboard Base (Selesai)
- [ ] **Phase 4:** Implementation of 4-Layer DB Logic (Sedang Berjalan)
- [ ] **Phase 5:** Full VMS (Variable Management System) UI
- [ ] **Phase 6:** Shop & Redeem System Integration
- [ ] **Phase 7:** Final Polish & Deployment Ready

---

## 📦 Dependency Research
- **Backend:** `express`, `passport-discord`, `jsonwebtoken`, `cors`
- **Frontend:** `tailwindcss` (CDN), `axios` (CDN)
