# FORKAL — Dashboard Publik (GitHub + Netlify + PWA)

Versi standalone **Dashboard Publik FORKAL (Forklift & Kalmar Monitoring - CKB Logistik)** yang siap di-upload ke GitHub, di-deploy ke Netlify, dan **bisa diinstal ke HP (Android & iPhone)** sebagai aplikasi full-screen dengan logo **FORKAL**.

## Isi Folder
- `index.html` — Halaman Dashboard Publik (terhubung live ke Google Apps Script via `fetch()`, dilengkapi PWA meta tags, Service Worker, Export PDF, dan tombol **Pasang**).
- `manifest.json` — Konfigurasi PWA (`standalone`, nama `FORKAL`, warna tema hijau CKB `#06604b`, dan ikon).
- `sw.js` — Service Worker ringan (mode *network-first*, tidak meng-cache data live Apps Script maupun `config.js`).
- `icons/` — Logo aplikasi **FORKAL** (`icon-192.png`, `icon-512.png`, `icon-512-maskable.png`).
- `config.js` — Konfigurasi URL Web App Google Apps Script (`/exec`).
- `netlify.toml` — Konfigurasi publish directory & cache header untuk Netlify.

---

## Cara Deploy (3 Langkah)

### 1. Update & Deploy Ulang Google Apps Script
1. Ganti isi `Code.gs` di proyek Apps Script Forklift & Kalmar Anda dengan **`Code_FORKAL_Terbaru.js`** (sudah ditambahkan handler `?api=publicDashboard` di `doGet(e)` tanpa mengubah fungsi Operator maupun Admin).
2. Klik **Simpan (Ctrl+S)**.
3. Klik **Deploy > Manage deployments > ikon Pensil (Edit)** > pilih **Version: New version** > **Deploy** (*Execute as: Me*, *Who has access: Anyone*).
4. Tes URL `/exec?api=publicDashboard` di tab Incognito — pastikan muncul JSON `{"ok":true,"data":{...}}`.

### 2. Isi URL di `config.js`
Buka `config.js` dan tempel URL `/exec` Anda pada `GAS_WEB_APP_URL`.

### 3. Upload ke GitHub & Deploy ke Netlify
1. Upload seluruh isi folder `forkal-dashboard-publik` (termasuk folder `icons/`, `manifest.json`, `sw.js`, `index.html`, `config.js`, `netlify.toml`) ke root repository GitHub.
2. Import ke Netlify (**Build command** kosong, **Publish directory** `.`).
3. Setelah live, buka dari HP:
   - **Android (Chrome):** Ketuk tombol **Pasang** di pojok kanan atas dashboard, atau menu **⋮ > Instal aplikasi**.
   - **iPhone (Safari):** Ketuk **Share** > **Tambah ke Layar Utama**.
