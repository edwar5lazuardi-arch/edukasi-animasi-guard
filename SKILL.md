---
name: edukasi-animasi-guard
description: Standar wajib untuk naskah, akurasi fakta, metafora visual, sinkronisasi Whisper, dan QA safe zone video animasi edukasi vertikal 9:16 (1080x1920) sebelum dan sesudah render dengan HeyGen Hyper Frame, Whisper, dan FFmpeg. Gunakan setiap kali user meminta membuat, merevisi, atau merender animasi, naskah narasi, atau storyboard edukasi.
---

# Standar Produksi Animasi Edukasi 9:16

Ikuti seluruh tahapan di bawah ini secara berurutan setiap kali memproses permintaan video edukasi—meskipun user hanya mengirim topik singkat atau naskah mentah.

## 1. Akurasi Fakta & Naskah Edukasi (Sebelum VO / Coding)
- **Cek fakta dulu:** Verifikasi konsep, mekanisme, dan angka lewat pencarian/sumber tepercaya jika tersedia. Jika tidak bisa diverifikasi saat itu juga, hindari klaim pasti dan tandai bagian yang perlu dicek manual oleh user sebelum render final.
- **Larang klaim absolut/lebay:** Jangan menyederhanakan konsep ilmiah sampai melenceng.
  - *Contoh benar (psikologi/neurosains):* bedakan **dorongan mencari/antisipasi** (*wanting* / *reward prediction error*) dari sekadar "rasa senang" pada dopamin; jangan bilang dopamin *selalu* paling tinggi di kondisi *near-miss*.
- **Kenalkan istilah resmi secara ringan:** Jika relevan, selipkan istilah ilmiah singkat beserta padanan sederhananya (mis. *variable reward*, *near-miss effect*, *loss chasing*, *gambler's fallacy*).
- **Kejujuran grafik & data:** Grafik ilustratif tanpa data asli (seperti kurva saldo turun atau bar perbandingan) **wajib** diberi label kecil `"Ilustrasi"` dan tidak boleh memakai sumbu/angka seolah-olah hasil riset riil.
- **Penutup harus *actionable*:** Hindari ending motivasi klise (seperti *"semua tergantung niat/kendali kamu"*). Tutup dengan langkah praktis/hambatan lingkungan yang konkret (contoh untuk topik adiksi: blokir akses, pisahkan kontrol keuangan, cari dukungan orang dekat atau profesional).
- **Kunci 1 gaya sapaan:** Default channel gunakan **`lu`** (konsisten di VO, judul, subtitle, dan penutup). Jangan mencampur `lu`, `kita`, `kamu`, dan akhiran `-mu` dalam satu video. *(Ubah baris ini jika user meminta sapaan berbeda.)*

## 2. Storyboard, Metafora Visual & Ritme
- **Validasi metafora (anti salah tafsir):** Visual wajib mencerminkan cara kerja asli konsepnya.
  - **Dilarang** memakai *progress bar* yang naik mendekati 100% untuk kejadian acak yang tiap putarannya independen (memicu *gambler's fallacy*). Gunakan metafora yang benar, misalnya deretan simbol slot yang 2 sama + 1 meleset tipis, atau roda/indikator yang selalu kembali ke nol.
  - Jika sebuah nilai/bar reset turun secara mendadak, tampilkan penanda visual yang jelas (mis. teks `"Reset"` / `"Gagal"`) agar tidak terlihat seperti *bug*.
- **Hook 0–3 detik:** Wajib ada pergerakan visual/elemen baru sejak awal video. Hindari karakter diam statis menatap layar lebih dari 2–3 detik.
- **Kontras ekspresi & warna di momen *twist*:** Saat narasi masuk ke pengungkapan jebakan, konflik, atau dampak negatif, ubah ekspresi karakter (jangan tetap tersenyum) dan turunkan suhu/keceriaan warna agar sesuai emosi kalimat.
- **1 *beat* = 1 ide utama:** Pecah konsep padat jadi adegan pendek agar layar tidak penuh teks.
- **Arah audio (jika memakai BGM & VO):** Sesuaikan nuansa musik dengan babak cerita (lebih tegang/berat saat konflik & dampak, lebih terbuka/hangat saat solusi) dan jaga volume VO selalu jelas di atas musik.

## 3. Sinkronisasi Whisper & Safe Zone 9:16 (1080x1920)
Gunakan margin konservatif lintas platform (Reels / TikTok / Shorts) agar elemen penting tidak tertutup tombol *Like/Comment/Share*, nama akun, maupun caption:
- **Batas atas (`top`):** minimal `200 px` dari tepi atas (termasuk pill judul babak).
- **Batas bawah (`bottom`):** minimal `360 px` dari tepi bawah (kotak subtitle tidak boleh mepet bawah atau melebar penuh sampai pojok).
- **Batas kanan (`right`):** minimal `150 px` dari tepi kanan (kartu, ikon piala/bohlam, dan angka penting wajib di dalam batas ini).
- **Batas kiri (`left`):** minimal `70 px` dari tepi kiri.
- **Review transkrip Whisper Bahasa Indonesia:** Koreksi manual angka, persentase, nama istilah asing/ilmiah, dan singkatan sebelum dicetak jadi subtitle.
- **Urutan elemen = urutan VO:** Jika VO menyebut *A → B → C*, kartu atau ikon di layar **wajib** muncul berurutan *A → B → C* sesuai *timestamp* Whisper.
- **Watermark halus (`edlaz`):** Tambahkan watermark teks **`edlaz`** yang tidak mencolok—ukuran kecil, huruf tipis/sederhana, opasitas rendah (~25%–40%), warna netral menyesuaikan latar—di dalam area aman (misalnya sudut kiri atas tepat di dalam batas `top`/`left` atau area bawah dekat batas `bottom` yang tidak menabrak subtitle) agar tidak mengganggu fokus materi.
- **Outro ringkas:** Jangan menahan *frame* akhir diam lebih dari 2 detik. Tutup singkat dengan identitas kecil **`edlaz`** (plus sumber singkat jika perlu) di dalam area aman.

## 4. QA Pasca-Render (Wajib Sebelum Hasil Diserahkan)
Setelah render video selesai dengan HeyGen Hyper Frame dan FFmpeg:
1. Ekstrak sampel *frame* untuk inspeksi visual cepat (hapus folder sementara setelah selesai dicek):
   ```bash
   mkdir -p qa_frames && ffmpeg -y -i output.mp4 -vf "fps=1/4,scale=540:-1" qa_frames/f_%02d.jpg
   ```
2. Periksa minimal:
   - Ada teks, judul, subtitle, atau ikon yang melewati margin safe zone 9:16 atau terpotong?
   - Watermark **`edlaz`** sudah terpasang rapi, terlihat samar/enggak mencolok, dan tidak menabrak subtitle atau tombol UI?
   - Metafora visual di layar berpotensi menyesatkan logika penonton?
   - Urutan munculnya kartu/elemen sudah cocok persis dengan urutan kalimat VO?
   - Sapaan (`lu`) konsisten di seluruh teks, judul, subtitle, dan ending?
   - Jika memakai grafik tanpa data asli, label `"Ilustrasi"` sudah muncul?
   - Ekspresi karakter dan suasana warna berubah saat masuk babak *twist* / dampak negatif?
3. Perbaiki dulu poin yang gagal sebelum menyerahkan file video final ke user.
