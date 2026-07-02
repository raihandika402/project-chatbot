# PMB Digital UPGRISBA 2026

Aplikasi web Streamlit untuk membantu calon mahasiswa mendapatkan informasi Penerimaan Mahasiswa Baru UPGRISBA melalui chatbot dan integrasi WhatsApp.

## Fitur Utama

- Chatbot PMB berbasis basis pengetahuan.
- Algoritma klasifikasi pertanyaan dengan scoring kata kunci per kategori.
- Jawaban otomatis untuk prodi, persyaratan, biaya, jadwal, beasiswa, fasilitas, RPL, profil, dan daftar ulang.
- Integrasi WhatsApp `wa.me` dengan pesan otomatis berisi nama, kategori, tingkat kecocokan, waktu, dan ringkasan chat.
- Dashboard ringkas untuk melihat jumlah pertanyaan, jawaban bot, kategori terakhir, dan kecocokan algoritma.
- Logo UPGRISBA baru tersimpan di `assets/logo_upgrisba_baru.png`.

## Alur Chatbot

1. Pengguna memasukkan nama dan pertanyaan.
2. Sistem menormalisasi teks pertanyaan.
3. Sistem membandingkan pertanyaan dengan kata kunci pada basis pengetahuan PMB.
4. Kategori dengan skor tertinggi dipilih.
5. Chatbot menampilkan jawaban sesuai kategori beserta tingkat kecocokan.
6. Jika perlu bantuan lanjutan, pengguna menekan tombol WhatsApp.

## Cara Menjalankan

```bash
pip install -r requirements.txt
streamlit run app.py
```

## Konfigurasi

Ubah `DEFAULT_WHATSAPP_NUMBER` di `app.py` jika nomor admin PMB berubah.
