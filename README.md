# Module-18-3.6-Advance
3.6 Etika, Keadilan, dan Tata Kelola AI Generatif

# Hands-on Komdigi: Modul 3.6 - AI Audit & Governance ⚖️

Selamat datang di *repository hands-on* penutup Program Advance!

**Tujuan:**
Seorang AI Engineer profesional tidak hanya menulis kode inferensi, tetapi juga kode untuk **Audit** dan **Dokumentasi**. Notebook ini (`Modul_3_6_Audit_Governance.ipynb`) akan memandu Anda melakukan audit bias otomatis dan men-generate dokumentasi teknis (Model Card).

**Materi Praktik:**
1.  **Bias Audit (3.6.3):** Menggunakan model sentimen untuk mengukur *Gender Bias* pada text generation.
2.  **Model Card Generation (3.6.5):** Menggunakan library `huggingface_hub` untuk membuat dan mengunggah kartu model standar industri.
3.  **Documentation as Code:** Menyimpan metadata evaluasi sebagai bagian dari repositori.

**Prasyarat:**
* Akun Google Colab.
* Akun Hugging Face (Optional, untuk upload Model Card).

---

## Cara Menjalankan Notebook

Klik *badge* di bawah untuk membuka *notebook* langsung di Google Colab.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1FclkVWLmV9BliTHUg_svHpNMAcEsRdei?usp=sharing)

**Hasil yang Diharapkan:**
1.  Laporan statistik yang menunjukkan apakah model Anda memiliki bias sentimen terhadap kelompok tertentu.
2.  File `README.md` (Model Card) yang ter-generate otomatis berisi metadata model Anda.
