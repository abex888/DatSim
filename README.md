# 🎮 DYNAMIC VISUAL NOVEL

**AI Interactive Storytelling — Your Choices, Your World.**

Dynamic Visual Novel adalah permainan cerita interaktif berbasis AI yang memungkinkan pemain membangun dan menjalani cerita sesuai imajinasi mereka. Dunia, karakter, konflik, dan perkembangan cerita akan dibuat serta dikembangkan secara dinamis oleh AI berdasarkan premis dan tindakan pemain.

Tidak ada alur cerita yang sepenuhnya tetap. Setiap keputusan dapat membawa cerita ke arah yang berbeda.

---

## 🚀 Cara Memulai Permainan

### 1. Siapkan Gemini API Key

Permainan membutuhkan Gemini API Key agar AI dapat menghasilkan dan melanjutkan cerita.

1. Kunjungi [Google AI Studio](https://aistudio.google.com/app/apikey).
2. Buat atau salin Gemini API Key milikmu.
3. Buka Dynamic Visual Novel.
4. Masukkan API Key pada kolom yang tersedia.

**Catatan:** API Key disimpan sementara dalam sesi tab browser. Jangan membagikannya kepada orang lain.

### 2. Buat Permainan Baru

Pada jendela awal permainan, isi:

- **Nama Karakter:** Nama yang akan digunakan oleh karakter utama.
- **Gemini API Key:** Kunci API untuk menghubungkan permainan dengan AI.
- **Cerita Awal / Premis Dunia:** Gambaran awal dunia atau cerita yang ingin kamu mainkan.

Setelah semuanya terisi, tekan tombol **Hubungkan API & Mulai**.

AI akan membangun dunia cerita berdasarkan premis yang kamu tuliskan, termasuk adegan pembuka, lokasi, karakter yang ditemui, dan statistik awal pemain.

---

## 🕹️ Cara Bermain

### 1. Baca Narasi Cerita

Semua perkembangan cerita akan ditampilkan pada bagian **Cerita**.

Narasi dapat mencakup:
- Deskripsi lingkungan dan suasana.
- Peristiwa yang sedang berlangsung.
- Dialog antar karakter.
- Konflik dan tantangan.
- Konsekuensi dari tindakan sebelumnya.

Cerita akan terus berkembang berdasarkan keputusanmu.

### 2. Pilih Rekomendasi Aksi

Setelah AI menyelesaikan narasi, akan muncul beberapa rekomendasi tindakan pada bagian **Rekomendasi Aksi**.

Klik salah satu rekomendasi untuk melakukannya.

Rekomendasi tersebut dibuat secara otomatis oleh AI berdasarkan situasi dan kondisi cerita saat ini.

### 3. Tulis Tindakanmu Sendiri

Kamu tidak harus mengikuti rekomendasi AI.

Gunakan kolom **Tulis tindakan atau dialogmu sendiri** untuk menentukan tindakan secara bebas.

Contoh tindakan:

- `Aku mencoba mencari jalan keluar dari ruangan ini.`
- `Aku mendekati penjaga dan menanyakan informasi tentang kerajaan.`
- `Aku berlatih menggunakan pedang selama beberapa jam.`
- `Aku memeriksa benda misterius yang kutemukan.`
- `Aku mencoba meyakinkan mereka untuk bekerja sama denganku.`

Tekan tombol **Kirim Aksi** untuk melanjutkan cerita.

Kamu juga dapat menggunakan kombinasi **Ctrl + Enter** untuk mengirim tindakan.

**Penting:** Tindakan yang kamu tulis merupakan percobaan, bukan keberhasilan otomatis. AI akan menentukan hasilnya berdasarkan situasi, kemampuan karakter, dan konsekuensi yang masuk akal.

---

## 👤 Informasi Karakter Pemain

Pada panel sebelah kiri terdapat informasi mengenai karakter utama.

Karakter pemain memiliki empat statistik utama:

| Statistik | Fungsi |
|---|---|
| Strength | Kekuatan fisik dan kemampuan menggunakan tenaga. |
| Agility | Kelincahan, kecepatan, dan kemampuan bergerak. |
| Constitution | Ketahanan fisik dan daya tahan tubuh. |
| Magical Power | Kemampuan dan kekuatan sihir. |

Setiap statistik memiliki nilai antara **0–100**.

Statistik dapat berubah seiring perkembangan cerita, misalnya melalui latihan, pengalaman, pembelajaran, cedera, kelelahan, maupun konsekuensi tindakan lainnya.

Peningkatan statistik tidak diberikan secara otomatis. Perkembangan harus diperoleh melalui tindakan dan hasil yang masuk akal.

---

## 🤝 Karakter yang Ditemui

Setiap karakter yang benar-benar ditemui selama permainan dapat muncul pada bagian **Karakter yang Ditemui**.

Klik karakter untuk melihat informasi lebih lanjut, seperti:

- Nama karakter.
- Deskripsi.
- Kepribadian.
- Status.
- Statistik karakter.
- Catatan perkembangan.

### Sistem Fokus

Permainan memiliki dua mode fokus:

**1. Fokus pada Diri Sendiri**

Mode ini menjadikan karakter pemain sebagai pusat perhatian cerita.

Cocok untuk:
- Eksplorasi dunia.
- Latihan kemampuan.
- Mengembangkan karakter.
- Menentukan tujuan pribadi.
- Mengambil keputusan sendiri.

**2. Fokus pada Karakter**

Pilih karakter dari daftar untuk mengarahkan interaksi cerita kepadanya.

Cocok untuk:
- Memulai percakapan.
- Mengenal karakter lebih jauh.
- Membangun hubungan.
- Melakukan interaksi tertentu.

Karakter lain tetap memiliki tujuan, ingatan, kepribadian, dan kehendak masing-masing. Mereka tidak selalu mengikuti keinginan pemain.

---

## 📖 Informasi Perkembangan Cerita

Pada bagian atas panel cerita terdapat tiga informasi:

- **Chapter:** Menunjukkan bab atau bagian cerita saat ini.
- **Lokasi:** Menunjukkan tempat berlangsungnya cerita.
- **Giliran:** Menunjukkan jumlah giliran permainan yang telah berjalan.

Setiap kali pemain mengirimkan tindakan dan AI berhasil memprosesnya, giliran akan bertambah.

---

## 💾 Menyimpan Permainan

Tekan tombol **Simpan** untuk menyimpan progres permainan.

Data permainan disimpan secara lokal menggunakan `localStorage` pada browser.

Ketika halaman dibuka kembali menggunakan browser yang sama, permainan akan mencoba memuat progres terakhir secara otomatis.

**Perlu diperhatikan:**
- Data tersimpan pada browser dan perangkat yang digunakan.
- Menghapus data situs atau penyimpanan browser dapat menghilangkan progres.
- Progres tidak otomatis tersinkronisasi ke perangkat lain.

---

## 🔄 Memulai Permainan Baru

Tekan tombol **Game Baru** untuk membuka kembali pengaturan permainan.

Kamu dapat menentukan:
- Nama karakter baru.
- Premis cerita yang berbeda.
- Dunia dan latar cerita baru.

Permainan baru akan menggantikan sesi permainan aktif. Jika ingin mempertahankan progres sebelumnya, pastikan sudah menyimpannya terlebih dahulu.

---

## ⚙️ Pengaturan dan Status Gemini API

Pada bagian **Gemini API Status**, kamu dapat melihat informasi penggunaan API dari aplikasi.

Informasi yang ditampilkan meliputi:

- Status koneksi Gemini.
- Model AI yang digunakan.
- Jumlah permintaan berhasil.
- Total token.
- Input token.
- Output token.
- Waktu aktivitas API terakhir.

Tersedia juga tombol **Reset Statistik Lokal** untuk menghapus catatan penggunaan API yang tersimpan pada browser.

Statistik tersebut hanya mencatat penggunaan dari aplikasi ini, bukan sisa kuota resmi akun Google.

Jika ingin mengganti API Key, gunakan tombol **API Key** pada bagian atas permainan.

---

## ⚠️ Hal yang Perlu Diperhatikan

1. Koneksi internet diperlukan selama permainan berlangsung.
2. Gemini API Key wajib tersedia agar AI dapat menghasilkan cerita.
3. Respons AI membutuhkan waktu untuk diproses.
4. AI dapat menghasilkan cerita yang berbeda meskipun diberikan tindakan serupa.
5. Tindakan pemain tidak selalu berhasil dan dapat menghasilkan konsekuensi.
6. Jangan membagikan Gemini API Key kepada siapa pun.
7. Jika terjadi kesalahan koneksi atau respons AI, periksa API Key, koneksi internet, dan ketersediaan kuota API.

---

## ✨ Tips Bermain

- Buat premis cerita yang jelas dan menarik.
- Jelaskan tindakan secara spesifik agar AI memahami maksudmu.
- Jangan ragu mencoba tindakan di luar rekomendasi.
- Perhatikan statistik sebelum mengambil keputusan berisiko.
- Gunakan mode fokus karakter ketika ingin berinteraksi dengan NPC tertentu.
- Bangun cerita secara bertahap agar dunia dan karakternya berkembang secara konsisten.

---

**Selamat bermain!**

*Your story. Your choices. Your world.*

Setiap tindakan memiliki kemungkinan. Setiap keputusan membawa konsekuensi. Dan setiap cerita dimulai dari imajinasimu.
