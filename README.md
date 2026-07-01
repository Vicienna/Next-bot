# Project Structure: Discord Bot Powerhouse (Hybrid & Dynamic DB)

## 🛠 Tech Stack
- **Bot Core:** `discord.js v14`
- **Database:** `better-sqlite3` (Fast, synchronous, perfect for SQLite)
- **Backend API:** `Express.js` (Bridge between Bot DB and Dashboard)
- **Frontend Dashboard:** `React.js` (Vite)
- **Language:** JavaScript (CommonJS)
- **Deployment:** Termux / Pterodactyl (Ubuntu-based)

---

## 📂 Folder Structure
```text
discord-bot-system/
├── bot/                        # Bot Core Logic
│   ├── src/
│   │   ├── core/               # Core System
│   │   │   ├── handlers/        # Command & Event Loaders
│   │   │   │   ├── commandHandler.js
│   │   │   │   └── eventHandler.js
│   │   │   └── database/         # DB Wrapper & Schema Registry
│   │   │       ├── dbManager.js  # Main DB Logic (The "Brain")
│   │   │       └── registry.js   # Variable Definitions & Defaults
│   │   ├── commands/            # Command Categories
│   │   │   ├── admin/           # Admin Commands (e.g., add-var, set-money)
│   │   │   ├── general/         # General Commands (e.g., ping, help)
│   │   │   └── economy/         # Economy Commands (e.g., balance, shop)
│   │   ├── events/              # Discord Events
│   │   │   ├── client/           # Client-level events (ready.js, interactionCreate.js)
│   │   │   └── guild/            # Guild-level events (guildMemberAdd.js)
│   │   └── index.js             # Bot Entry Point
│   ├── data/                    # SQLite Database Files
│   │   └── bot_database.db
│   └── config.json              # Bot Tokens & Prefix
│
├── api/                        # Backend REST API
│   ├── src/
│   │   ├── controllers/         # Logic for each endpoint
│   │   │   ├── varController.js # Manage Schema Registry
│   │   │   ├── shopController.js # Manage Shop Items
│   │   │   └── codeController.js # Manage Redeem Codes
│   │   ├── routes/              # API Endpoints
│   │   │   └── apiRoutes.js
│   │   └── server.js            # Express Entry Point
│   └── package.json
│
├── dashboard/                  # Frontend React App
│   ├── src/
│   │   ├── components/          # UI Components (Table, Button, Modal)
│   │   ├── pages/               # Dashboard Pages (Variables, Shop, Redeem)
│   │   ├── services/            # API Call functions (Axios)
│   │   └── App.jsx
│   ├── index.html
│   └── package.json
│
└── package.json                # Root Workspace
```

---

## ⚙️ Detailed Specifications

### 1. Database Registry System (The Core Feature)
Sistem ini mencegah `undefined` dan typo.
- **Tabel `schema_registry`**: Menyimpan `var_name`, `default_value`, `category` (user/guild/global), dan `type` (number/string/boolean).
- **Logic `dbManager.js`**:
    - `getVar(targetId, varName)`:
        1. Cek apakah `varName` ada di `schema_registry`. Jika tidak $\rightarrow$ Throw Error/Warning.
        2. Cek apakah `targetId` punya value tersebut. Jika tidak $\rightarrow$ Ambil `default_value` dari registry dan simpan ke DB $\rightarrow$ Return value.
    - `setVar(targetId, varName, value)`: Validasi `varName` di registry sebelum update.

### 2. Hybrid Command System
- **Slash Commands**: Terdaftar via `REST` API Discord.
- **Prefix Commands**: Handle via `messageCreate` event.
- **Shared Logic**: File command akan mengekspor objek yang berisi logic untuk keduanya agar tidak menulis kode dua kali.

### 3. Admin Dashboard (React + Express)
- **Variable Manager**: CRUD untuk tabel `schema_registry`. Mengubah default value secara real-time.
- **Shop Manager**: CRUD untuk tabel `shop_items` (Item Name, Price, Effect).
- **Redeem System**: Generate random string $\rightarrow$ Simpan di `redeem_codes` $\rightarrow$ Link ke reward (misal: `money: 1000`).

### 4. Deployment Strategy
- **Termux**: Jalankan `bot/` dan `api/` menggunakan `pm2` agar tetap running di background.
- **Pterodactyl**: Gunakan Docker image Node.js. Port `api/` harus dibuka (exposed) agar Dashboard React bisa akses.

---

## 📦 Dependency Research (Latest)
- **Bot:** `discord.js@14.x`, `better-sqlite3`, `dotenv`
- **API:** `express`, `cors`, `better-sqlite3`
- **Frontend:** `react`, `vite`, `axios`, `tailwindcss` (for styling)

## 🚀 Execution Flow
1. `bot/index.js` $\rightarrow$ Load Handlers $\rightarrow$ Init DB $\rightarrow$ Connect Discord.
2. `api/server.js` $\rightarrow$ Connect to `bot_database.db` $\rightarrow$ Listen Requests.
3. `dashboard/` $\rightarrow$ Request to `api/` $\rightarrow$ Update `schema_registry` $\rightarrow$ Bot automatically uses new defaults.
