# Greeni

# 🌱 Greeni – Asisten Lingkungan Berbasis AI

**Greeni** adalah bot Discord berbasis Python yang dirancang untuk membantu pengguna mengenali jenis sampah menggunakan teknologi Artificial Intelligence (AI), sekaligus meningkatkan kesadaran tentang lingkungan dan perubahan iklim.

Greeni bukan sekadar bot pendeteksi sampah, tetapi juga teman virtual yang membuat belajar tentang lingkungan menjadi lebih menyenangkan dan interaktif!

## 🌍 Fitur Utama

### ♻️ 1. Deteksi Sampah dengan AI
Pengguna dapat mengirimkan foto sampah melalui Discord. Greeni akan menganalisis gambar menggunakan model AI.

Hasil analisis meliputi:
- Jenis sampah.
- Rekomendasi tempat sampah.
- Dampak sampah terhadap lingkungan.
- Solusi pengelolaan sampah.

### 🧠 2. Eco Quiz
Uji pengetahuan tentang lingkungan melalui kuis interaktif dengan pertanyaan seputar:
- Perubahan iklim.
- Pemanasan global.
- Pengelolaan sampah.
- Pelestarian lingkungan.

### 🌿 3. Eco Challenge
Dapatkan tantangan sederhana dan menyenangkan yang mengajak pengguna menerapkan kebiasaan ramah lingkungan dalam kehidupan sehari-hari.

### 🌎 4. Informasi Lingkungan
Temukan berbagai fakta dan tips menarik tentang lingkungan melalui beberapa perintah:
- `!fakta` – Menampilkan fakta lingkungan secara acak.
- `!tips` – Memberikan tips menjaga lingkungan.
- `!recycle` – Informasi tentang daur ulang.
- `!laut` – Informasi menjaga ekosistem laut.

## 🤖 Daftar Perintah Discord

| Perintah | Fungsi |
|---|---|
| `!upload` | Mendeteksi jenis sampah dari foto |
| `!quiz` | Memulai kuis lingkungan |
| `!challenge` | Mendapatkan tantangan lingkungan |
| `!fakta` | Menampilkan fakta lingkungan |
| `!tips` | Mendapatkan tips ramah lingkungan |
| `!recycle` | Mendapatkan informasi daur ulang |
| `!laut` | Mendapatkan informasi tentang pelestarian laut |
| `!perintah` | Menampilkan daftar perintah bot |

## 🛠️ Teknologi yang Digunakan

- Python
- Discord.py
- TensorFlow / tf_keras
- Teachable Machine
- NumPy
- Pillow (PIL)
- Requests

## 📁 Struktur Proyek

```text
Greeni/
│
├── bot.py
├── bot_logic.py
├── keras_model.h5
├── labels.txt
├── uploads/
├── images(MODUL 2)/
└── README.md
```

## 🎯 Tujuan Proyek

- Membantu pengguna mengenali dan memilah sampah dengan benar.
- Meningkatkan kesadaran tentang permasalahan lingkungan.
- Memberikan edukasi mengenai perubahan iklim.
- Mengajak pengguna melakukan tindakan sederhana untuk menjaga bumi.
- Memanfaatkan teknologi AI untuk mendukung kepedulian terhadap lingkungan.

## 🌱 Hubungan dengan Perubahan Iklim

Pengelolaan sampah yang kurang tepat dapat menyebabkan pencemaran lingkungan dan berkontribusi terhadap emisi gas rumah kaca.

Melalui edukasi pemilahan sampah, daur ulang, dan kebiasaan ramah lingkungan, Greeni mendukung upaya mengurangi dampak lingkungan serta berkontribusi dalam mitigasi perubahan iklim.

## 🚀 Pengembangan Selanjutnya

Greeni masih dapat dikembangkan dengan:
- Menambahkan lebih banyak kategori sampah.
- Memperbanyak kumpulan pertanyaan Eco Quiz.
- Menambahkan variasi Eco Challenge.
- Meningkatkan akurasi pendeteksian sampah.
- Mengembangkan fitur interaktif lainnya.

---

**Belajar. Bermain. Bertindak.**

*Bersama Greeni, wujudkan bumi yang lebih hijau melalui langkah-langkah kecil!* 🌍💚


# Referensi, Panduan, dan Materi Greeni

## Jenis Proyek Saya

**Greeni – AI Environmental Assistant**

Greeni merupakan Discord Bot berbasis Python yang bertujuan membantu pengguna mengenal lingkungan dan perubahan iklim melalui teknologi AI dan edukasi interaktif.

## Pustaka yang Akan Saya Gunakan

1. **discord.py** – Untuk membuat dan mengelola Discord Bot.
2. **TensorFlow** – Untuk menjalankan model AI pendeteksi jenis sampah.
3. **tf_keras** – Untuk mendukung penggunaan model Keras.
4. **NumPy** – Untuk mengolah data gambar.
5. **Pillow (PIL)** – Untuk membuka dan memproses gambar.
6. **Requests** – Untuk mengambil data dari API.
7. **Random** – Untuk memilih pertanyaan kuis dan tantangan secara acak.

## Referensi yang Berguna

1. [Discord.py Examples](https://github.com/Rapptz/discord.py/tree/master/examples)  
   Kumpulan contoh kode untuk memahami pembuatan Discord Bot.

2. [Discord Quiz Bot](https://github.com/drkatnz/discord-quizbot)  
   Contoh proyek kuis menggunakan Discord Bot sebagai inspirasi untuk fitur Eco Quiz.

3. [TensorFlow Examples](https://github.com/tensorflow/examples)  
   Kumpulan contoh penerapan teknologi TensorFlow.

## Artikel Panduan yang Akan Membantu Saya Selama Pengembangan

1. [Discord.py Documentation](https://discordpy.readthedocs.io/en/stable/)  
   Dokumentasi untuk mempelajari command, event, dan fitur Discord Bot.

2. [TensorFlow Image Classification](https://www.tensorflow.org/tutorials/images/classification)  
   Panduan memahami cara AI mengklasifikasikan gambar.

3. [Google Teachable Machine](https://teachablemachine.withgoogle.com/)  
   Platform untuk membuat dan melatih model AI pendeteksi gambar.

4. [Python Random Documentation](https://docs.python.org/3/library/random.html)  
   Panduan menggunakan modul random untuk memilih pertanyaan dan tantangan secara acak.

5. [Python Tutorial](https://docs.python.org/3/tutorial/)  
   Panduan dasar Python untuk membantu proses pengembangan proyek.

## Tujuan Pengembangan

Melalui Greeni, saya ingin menggabungkan teknologi AI dan edukasi lingkungan dalam sebuah Discord Bot yang menarik dan mudah digunakan. Proyek ini diharapkan dapat meningkatkan kesadaran pengguna terhadap perubahan iklim serta mendorong kebiasaan yang lebih ramah lingkungan.
