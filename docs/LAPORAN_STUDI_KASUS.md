# Laporan Studi Kasus

## Judul

Perancangan PMB Digital UPGRISBA 2026 sebagai Web Chatbot Informasi Penerimaan Mahasiswa Baru yang Terintegrasi dengan WhatsApp.

## 1. Latar Belakang

Calon mahasiswa baru sering membutuhkan informasi cepat tentang pendaftaran, program studi, biaya kuliah, beasiswa, fasilitas, RPL, dan daftar ulang. Jika seluruh pertanyaan langsung masuk ke admin, respon dapat melambat karena banyak pertanyaan berulang. Karena itu dibuat chatbot PMB yang mampu memberikan jawaban awal dan mengarahkan konsultasi lanjutan ke WhatsApp admin.

## 2. Rumusan Masalah

1. Bagaimana membuat chatbot PMB yang sesuai dengan kebutuhan calon mahasiswa UPGRISBA?
2. Bagaimana sistem mengenali kategori pertanyaan calon mahasiswa?
3. Bagaimana menghubungkan hasil percakapan chatbot ke admin PMB melalui WhatsApp?
4. Bagaimana menampilkan identitas UPGRISBA dengan logo terbaru?

## 3. Tujuan

1. Membangun aplikasi web PMB menggunakan Streamlit.
2. Menyediakan jawaban otomatis berdasarkan basis pengetahuan PMB.
3. Menerapkan algoritma klasifikasi sederhana berbasis scoring kata kunci.
4. Mengintegrasikan konsultasi lanjutan dengan WhatsApp `wa.me`.
5. Menggunakan logo UPGRISBA terbaru pada tampilan aplikasi.

## 4. Aktor Sistem

1. Calon mahasiswa: mengisi nama, bertanya, membaca jawaban, dan menghubungi admin jika diperlukan.
2. Chatbot PMB: mengolah pertanyaan, menentukan kategori, dan memberi jawaban.
3. Admin PMB: menerima ringkasan konsultasi melalui WhatsApp.

## 5. Basis Pengetahuan

Chatbot memiliki kategori utama:

1. Program Studi.
2. Persyaratan.
3. Biaya.
4. Jadwal.
5. Beasiswa.
6. Fasilitas.
7. Daftar Ulang.
8. RPL.
9. Profil UPGRISBA.

Setiap kategori memiliki daftar kata kunci dan template jawaban yang sesuai dengan konteks PMB UPGRISBA.

## 6. Algoritma Chatbot

1. Sistem menerima input pertanyaan dari pengguna.
2. Pertanyaan dinormalisasi menjadi huruf kecil dan spasi dirapikan.
3. Sistem menghitung skor setiap kategori berdasarkan kemunculan kata kunci.
4. Kata kunci frasa seperti `program studi` atau `daftar ulang` diberi bobot lebih tinggi dibanding kata tunggal.
5. Kategori dengan skor tertinggi dipilih sebagai kategori pertanyaan.
6. Sistem menghitung tingkat kecocokan dari skor kategori terpilih dibanding total skor.
7. Jawaban dari basis pengetahuan ditampilkan ke pengguna.
8. Kategori dan kecocokan disimpan ke session state untuk dashboard dan integrasi WhatsApp.

## 7. Integrasi WhatsApp

Integrasi menggunakan link resmi `https://wa.me/`. Sistem menyusun pesan otomatis berisi:

1. Nama calon mahasiswa.
2. Kategori pertanyaan terakhir.
3. Tingkat kecocokan algoritma.
4. Tanggal dan waktu konsultasi.
5. Ringkasan riwayat chat.
6. Catatan tambahan jika ada.

Dengan alur ini, admin PMB menerima konteks percakapan sebelum membalas pengguna.

## 8. Teknologi

1. Python.
2. Streamlit.
3. HTML dan CSS untuk tampilan.
4. WhatsApp `wa.me` untuk integrasi komunikasi.
5. File aset lokal untuk logo UPGRISBA terbaru.

## 9. Kelebihan Sistem

1. Menjawab pertanyaan umum PMB secara cepat.
2. Membantu mengurangi pertanyaan berulang ke admin.
3. Menyediakan alur konsultasi lanjutan yang jelas.
4. Dashboard menampilkan kategori terakhir dan kecocokan algoritma.
5. Tampilan memakai identitas UPGRISBA terbaru.

## 10. Keterbatasan

1. Algoritma masih berbasis kata kunci, belum memakai model NLP penuh.
2. Data jadwal dan biaya rinci per prodi belum terhubung ke database resmi.
3. Pengiriman WhatsApp tetap memerlukan pengguna menekan tombol kirim di aplikasi WhatsApp.

## 11. Pengembangan Lanjutan

1. Menghubungkan jadwal dan biaya ke database PMB.
2. Menambahkan dashboard admin untuk analisis pertanyaan terbanyak.
3. Menambahkan NLP atau LLM agar chatbot lebih fleksibel memahami variasi bahasa.
4. Menambahkan formulir minat prodi agar admin menerima data calon mahasiswa lebih lengkap.

## 12. Kesimpulan

PMB Digital UPGRISBA 2026 membantu calon mahasiswa memperoleh informasi awal secara cepat dan menyediakan jalur konsultasi lanjutan ke admin WhatsApp. Sistem ini sesuai untuk studi kasus layanan PMB karena memiliki antarmuka web, chatbot berbasis algoritma klasifikasi, basis pengetahuan PMB, dashboard sederhana, dan integrasi komunikasi yang praktis.
