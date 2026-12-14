# Deteksi Jenis SMS Penipuan (SMS Fraud Type Detection)

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Kristantowinata/SMS-Fraud-Type-Classification/blob/main/AOL_Deteksi_SMS_Penipuan.ipynb)
[![View on nbviewer](https://img.shields.io/badge/lihat-nbviewer-orange)](https://nbviewer.org/github/Kristantowinata/SMS-Fraud-Type-Classification/blob/main/AOL_Deteksi_SMS_Penipuan.ipynb)

Klik **Open in Colab** untuk melihat kode beserta semua output-nya langsung di browser, tanpa download. Kalau Colab lambat, pakai link **nbviewer** (hanya untuk melihat, tidak bisa dijalankan).

Project kelompok mata kuliah **DTSC6008001 Text Mining**.
Kelompok 7.

| Nama | NIM | Kontribusi |
|---|---|---|
| Kenneth Owen Gozali | 2802402590 | Problem & data (topik, dataset, cleaning, EDA: No 1-3), evaluasi & analisis (No 9-11) |
| Kristanto Winata | 2802442285 | Preprocessing, representasi teks, dan modelling TF-IDF + LR & BERT (No 4-8), slide & presentasi, GitHub & README, deklarasi AI |

## Masalah

SMS penipuan biasanya menyamar sebagai pihak yang kita percaya. Project ini mengklasifikasikan SMS berbahasa Inggris ke **5 kelas**:

| Kelas | Artinya |
|---|---|
| `normal` | SMS sehari-hari (bukan penipuan) |
| `banking` | penipuan yang menyamar jadi bank / dompet digital |
| `delivery` | penipuan yang menyamar jadi kurir / paket |
| `government` | penipuan yang menyamar jadi pemerintah (pajak, listrik, dll) |
| `telecom` | penipuan yang menyamar jadi operator seluler |

Dua model dibandingkan: **TF-IDF + Logistic Regression** dan **BERT** (`bert-base-uncased`, fine-tuning). Setelah itu ada analisis shortcut learning dan stress test memakai SMS resmi dari bank asli.

## Isi repo

| File / folder | Isi |
|---|---|
| `AOL_Deteksi_SMS_Penipuan.ipynb` | Notebook utama, No 1 sampai No 10, lengkap dengan output |
| `AOL_Deteksi_SMS_Penipuan.pptx` | Slide presentasi |
| `data/raw/` | Dataset mentah (lihat sumber di bawah) |
| `data/processed/` | Hasil cleaning dan preprocessing, plus `split/` (train/val/test 70/15/15) |
| `requirements.txt` | Library yang dipakai |

Folder `model_bert/` (bobot BERT, sekitar 440 MB) **tidak** ikut di repo karena terlalu besar. Kalau folder itu tidak ada, notebook akan melatih BERT dari awal.

## Dataset

| Dataset | Peran | Sumber |
|---|---|---|
| IMC25 Smishing Dataset | SMS penipuan berlabel jenis (4 kelas penipuan) | https://github.com/reportsmishing/Smishing-Dataset-IMC25 |
| NUS SMS Corpus (English) | SMS normal | https://github.com/kite1988/nus-sms-corpus |
| ExAIS SMS Spam Dataset | SMS resmi bank, hanya untuk stress test | https://github.com/AbayomiAlli/SMS-Spam-Dataset |

File mentah sudah disertakan di `data/raw/`. Kalau file itu dihapus, notebook No 1 akan mengunduhnya lagi dari link di atas. Hak cipta dan lisensi tiap dataset tetap milik pembuat aslinya.

## Cara menjalankan

1. Python 3.10+ disarankan. GPU NVIDIA sangat disarankan untuk BERT (training sekitar 20 menit di RTX 4060; di CPU bisa berjam-jam).
2. Install library:
   ```bash
   pip install -r requirements.txt
   ```
   Untuk GPU, install `torch` versi CUDA dari https://pytorch.org.
3. Buka `AOL_Deteksi_SMS_Penipuan.ipynb` lalu **Run All**. Semua path relatif terhadap folder repo.

## Ringkasan hasil (data test 995 SMS)

| Model | Accuracy | Macro F1 |
|---|---|---|
| TF-IDF + Logistic Regression | 0.9427 | 0.9424 |
| BERT (fine-tuning) | 0.9548 | 0.9547 |

Temuan utama:
- BERT unggul tipis (+0,012 macro F1), tapi rentang 95% bootstrap (−0,003 s.d. +0,026) masih menyentuh 0, dan BERT sekitar 80× lebih lambat saat prediksi.
- Model "curang" yang hanya melihat panjang SMS (macro F1 0,30) atau gaya + token (0,48) jauh di bawah, jadi kedua model memang memakai isi kata.
- Stress test 166 SMS resmi bank (ExAIS): 97% (LR) dan 100% (BERT) dituduh penipuan. Model belajar "gaya SMS bank", bukan "niat menipu", karena data normal hanya berisi chat pribadi.
