# Game PJOK Kelas 2

Game edukatif untuk latihan persiapan ujian anak kelas 2, disusun dari
kisi-kisi **PJOK Sumatif Akhir Semester (SAS) I Kelas II / Fase A**:
gerak manipulatif, kombinasi gerak, aturan dan sportivitas, serta
kebiasaan sehat berolahraga.

## Fitur

- 5 level: Gerak Manipulatif (10 soal), Kombinasi Gerak & Permainan
  (8 soal), Aturan & Sportivitas (12 soal), Sehat Berolahraga (4 soal),
  dan Ujian Campuran (12 soal, 6 soal sendiri + 6 acak dari bank soal)
  — total bank soal 40 (25 PG + 10 Isian + 5 Uraian)
- Soal **Isian** dibuat ramah anak kelas 2: pilih kata yang tepat dari
  bank kata, bukan mengetik bebas
- Soal **Uraian** dibuat sebagai latihan menjelaskan: pilih kalimat
  yang paling tepat, lalu tampil jawaban model yang benar
- Mode **Belajar Dulu**: 8 kartu yang bisa dibalik (gerak manipulatif,
  kombinasi gerak, sepak bola, bola tangan, suit game, aturan
  permainan, sportivitas, sehat berolahraga)
- Maskot Si Garuda, skor, jawaban benar beruntun, bintang, confetti,
  bunyi benar/salah, dan layar **Prestasiku** (skor terbaik tiap level,
  tersimpan di HP)
- Pilihan jawaban hanya kata — tanpa gambar di tombol jawaban, supaya
  anak mengingat jawabannya, bukan menebak dari gambar
- Gambar di area soal digambar sesuai label dan pernyataan soal
  (bola sepak, raket, kiper, peluit, kartu merah, air putih, dan
  lain-lain)
- Bisa dipakai tanpa internet setelah dibuka sekali (web) atau setelah
  diinstal (APK)

## Cara memakai

| Bentuk | Cara mendapatkan |
|---|---|
| **Web app** (semua perangkat) | Buka `https://elhakim45.github.io/game-pjok-kelas-2/`, lalu pilih *Tambahkan ke layar utama* / *Instal aplikasi* di browser |
| **APK Android** | Unduh `GamePJOKKelas2-v1.0.x.apk` dari halaman [Releases](../../releases), buka di ponsel, izinkan instalasi dari sumber tidak dikenal |

## Struktur

```
www/                  aplikasi web (index.html, tanpa backend; skor di localStorage)
scripts/              sign-apk.sh (menandatangani APK rilis)
capacitor.config.json konfigurasi aplikasi Android (Capacitor 7)
.github/workflows/    pages.yml (web) dan android.yml (APK)
```

Setiap *push* ke `main` otomatis menerbitkan ulang web app dan membuat rilis APK baru.

## Menerbitkan web app (sekali saja)

Di GitHub buka **Settings → Pages → Build and deployment → Source: GitHub Actions**.
Setelah itu push berikutnya (atau *Run workflow* pada "Terbitkan web app")
akan menayangkan situs.

## APK rilis bertanda tangan

Tanpa pengaturan tambahan, workflow menghasilkan APK **debug**. Untuk APK
**rilis** yang bertanda tangan:

1. Buat kunci keystore, lalu simpan salinan base64-nya.
2. Di GitHub buka **Settings → Secrets and variables → Actions** dan tambahkan
   `KEYSTORE_BASE64`, `KEYSTORE_PASSWORD`, `KEY_ALIAS`, `KEY_PASSWORD`.
3. Push ke `main`. Workflow akan membangun APK rilis, menandatanganinya,
   dan menerbitkannya di Releases.

APK debug dan APK rilis memakai tanda tangan berbeda, sehingga Android
tidak mau menimpa yang satu dengan yang lain. Pengguna yang beralih ke APK
rilis perlu menghapus aplikasi lama terlebih dahulu.

## Build lokal (opsional)

Butuh Node.js 20+, JDK 21, dan Android SDK.

```bash
npm install
npx cap add android
npm run icons
npx cap sync android
npm run apk   # hasil: android/app/build/outputs/apk/debug/app-debug.apk
```
