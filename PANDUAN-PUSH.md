# Panduan Aktifkan Push Notifikasi TENX (Median + OneSignal)

## 1. OneSignal
1. Buat akun di onesignal.com → New App → pilih **Google Android (FCM)** (dan Apple iOS bila perlu).
2. Untuk Android, upload **Service Account JSON** Firebase (Firebase Console → Project settings → Service accounts → Generate new private key).
3. Catat **App ID** dan **REST API Key** (Settings → Keys & IDs).

## 2. Median App Studio
1. Buka app di median.co → **Native Plugins → OneSignal** → aktifkan, isi **OneSignal App ID**.
2. Biarkan "Automatic registration" mati (aplikasi meminta izin sendiri setelah login), atau nyalakan—keduanya aman.
3. **Rebuild APK** lalu instal ulang di HP karyawan.

## 3. Upload aplikasi
Ganti `index.html` lama di hosting dengan file baru ini.

## 4. Cloud Functions (pengirim notifikasi)
Butuh paket **Blaze** (pay as you go; pemakaian TENX hampir pasti masuk kuota gratis).

```bash
npm i -g firebase-tools
firebase login
# di folder yang berisi firebase.json dan functions/
cd functions && npm install && cd ..
firebase functions:secrets:set ONESIGNAL_REST_KEY      # tempel REST API Key
firebase deploy --only functions                       # akan ditanya ONESIGNAL_APP_ID
```
Ubah `REGION` di `functions/index.js` bila database Firestore Anda bukan di `asia-southeast2` (Jakarta).


## 4b. Deploy lewat GitHub (tanpa terminal di komputer)
Paket Firebase tetap harus **Blaze**. GitHub Pages hanya menyimpan `index.html`; server notifikasi berjalan di Firebase dan dikirim ke sana oleh GitHub Actions.

1. Salin ke repo GitHub Anda (di folder paling atas, sejajar dengan index.html):
   `functions/` (termasuk file `.env`), `firebase.json`, `.firebaserc`, `.github/workflows/deploy-functions.yml`.
2. Buat service account: Google Cloud Console (project workflow-1602d) → IAM & Admin → Service Accounts → Create.
   Beri role: Firebase Admin, Cloud Functions Admin, Service Account User, Secret Manager Admin,
   Cloud Scheduler Admin, Artifact Registry Administrator, Cloud Build Editor.
   Lalu Keys → Add key → JSON → unduh.
3. Di repo GitHub: Settings → Secrets and variables → Actions → New repository secret:
   - `FIREBASE_SERVICE_ACCOUNT` = seluruh isi file JSON tadi
   - `ONESIGNAL_REST_KEY` = REST API Key OneSignal
4. Tab **Actions** → "Deploy push server" → **Run workflow**. Tunggu centang hijau.
5. File JSON service account JANGAN di-commit ke repo. Hapus dari komputer setelah ditempel ke Secrets.

## 5. Aturan Firestore
Tambahkan koleksi baru ke rules (samakan dengan pola koleksi lain di project Anda):
```
match /pushQueue/{id}   { allow create, read: if true; allow update, delete: if false; }
match /pushDevices/{id} { allow read, write: if true; }
```

## 6. Uji
Buka APK → masuk → izinkan notifikasi → **Pusat Bisnis → Ringkasan → Kirim notifikasi uji**.

## Notifikasi yang dikirim
| Kejadian | Penerima |
|---|---|
| Order / pesanan reseller baru | Owner + karyawan |
| Status project berubah | Owner (+ reseller pemilik pesanan) |
| Status jadi Diproses Desainer / Produksi, atau nama desainer/produksi diisi | Karyawan dengan nama itu |
| Pembayaran nota bertambah | Owner |
| Pendaftaran / minta kirim ulang kode | Owner |
| Pesanan reseller diterima | Reseller tsb |
| Ringkasan pagi 08:00 WIB (deadline & piutang) | Owner |
| Pengumuman manual (Workspace → OWNER / ADMIN → Notifikasi) | Semua tim, semua karyawan, atau satu orang |

Penerima bisa diubah di objek `ATURAN` pada `functions/index.js`.
Penugasan cocok berdasarkan **nama**: nama di kode akses karyawan harus sama dengan nama desainer/produksi yang dipilih di project (huruf besar/kecil & tanda baca diabaikan).
