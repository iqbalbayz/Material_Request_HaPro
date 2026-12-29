# Pengajuan Material Haruman Property

Frontend: GitHub Pages (`index.html`). Backend + database: Google Apps Script + Google Sheets (`Code.js`).

## 1. Pasang backend (Apps Script)
1. Buka Google Sheets Anda → **Extensions → Apps Script**.
2. Ganti isi `Code.gs` dengan isi `Code.js` dari repo ini → **Save**.
3. **Deploy → New deployment → Web app**
   - Execute as: **Me**
   - Who has access: **Anyone**
4. Salin URL Web App (berakhiran `/exec`). Buka URL itu di browser: harus tampil `{"ok":true,...}`.
5. Setiap kali `Code.js` diubah: **Deploy → Manage deployments → Edit → New version**.

## 2. Pasang frontend (GitHub Pages)
1. Buka `index.html`, ganti `GANTI_DENGAN_URL_WEB_APP_ANDA` dengan URL `/exec` tadi.
2. Upload `index.html`, `.nojekyll`, `README.md`, dan folder `vendor/` (berisi pustaka PDF jsPDF dan AutoTable) ke repo GitHub. Tanpa folder `vendor/`, tombol Unduh PDF tidak berfungsi.
3. **Settings → Pages → Build and deployment → Deploy from a branch → `main` / `(root)` → Save**.
4. Buka `https://USERNAME.github.io/NAMA-REPO/`.
