# Klasifikasi Gaya Belajar & Prediksi IPK — Proyek UAS Pembelajaran Mesin

Proyek UAS mata kuliah **Pembelajaran Mesin**, Universitas Atma Jaya Yogyakarta, Gasal 2026/2027 — **Kelompok KelpLOL**.

| Nama | NPM |
|---|---|
| Andika Surya Wonowijaya | 240712825 |
| Samuel Viva Gracia | 240712828 |
| Rhiquelshen Charolim | 240712846 |

| Proyek | Framework | Fitur X | Target y | Model dibandingkan | Model tersimpan |
|---|---|---|---|---|---|
| A — Klasifikasi | VARK | 64 indikator 0/1 (16 skenario × V/A/R/K) | `label_vark` (Visual / Aural / Read/Write / Kinesthetic / Seri) | SVM vs Random Forest | SVM (RBF) |
| B — Regresi | Felder–Silverman | 32 item Likert 1–5 | `ipk` (numerik 0–4) | Linear Regression vs Random Forest Regressor | Random Forest |

**Aplikasi Streamlit:** https://projectmachinelearning-kl8zaj5r4yw5jtctezfru7.streamlit.app/ · **Repository:** https://github.com/Xtech-RC/Project_Machine_Learning

## Struktur folder

```
├── app.py                         # aplikasi Streamlit (tab Klasifikasi & Regresi)
├── requirements.txt
├── README.md
├── anggota_dan_tautan.txt
├── Laporan_UAS.pdf
├── notebook/
│   ├── Notebook_A_Klasifikasi.ipynb
│   └── Notebook_B_Regresi_IPK.ipynb
├── dataset/
│   ├── KelpLOL_survey_prepared.csv   # input: dataset hasil UTS (tanpa identifier langsung)
│   ├── KelpLOL_data_dictionary.xlsx  # input: data dictionary UTS (teks pertanyaan, kunci VARK)
│   ├── Dataset_klasifikasi.csv       # output: X + label_vark (192 baris)
│   └── Dataset_regresi.csv           # output: X + ipk (173 baris)
├── models/
│   ├── Model_klasifikasi.joblib      # pipeline + metadata (fitur, kelas, teks pertanyaan)
│   └── Model_regresi.joblib
└── figures/                          # grafik EDA & evaluasi (dibuat otomatis oleh notebook)
```

## Cara menjalankan

Folder `.venv` dan data mentah dari dosen tidak disertakan di repository. Setiap orang membuat virtual environment sendiri dari `requirements.txt`, sehingga versi pustakanya sama persis dengan saat model dilatih.

### 1. Prasyarat

- Python 3.13 (cek dengan `python --version`)
- Git

### 2. Clone repository

```bash
git clone https://github.com/Xtech-RC/Project_Machine_Learning.git
cd Project_Machine_Learning
```

### 3. Buat dan aktifkan virtual environment, lalu pasang pustaka

Windows (PowerShell):

```powershell
python -m venv .venv
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass   # hanya jika muncul error "running scripts is disabled"
.\.venv\Scripts\activate
pip install -r requirements.txt jupyter ipykernel
```

macOS / Linux:

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt jupyter ipykernel
```

Pastikan versinya benar sebelum menjalankan notebook:

```bash
python -c "import sklearn; print(sklearn.__version__)"   # harus 1.9.1
```

Versi scikit-learn wajib 1.9.1. Versi lain dapat menghasilkan angka Random Forest yang sedikit berbeda, dan model `.joblib` yang dibuat dengan versi lain bisa gagal dimuat oleh aplikasi.

### 4. Jalankan ulang notebook (opsional)

Notebook sudah tersimpan lengkap dengan output-nya. Untuk menjalankan ulang:

- VS Code: buka notebook, pilih kernel di pojok kanan atas, yaitu Python Environments → `.venv`, lalu klik Restart dan Run All, kemudian simpan (Ctrl+S).
- Jupyter: jalankan `jupyter notebook`, buka notebook, pilih Kernel → Restart & Run All.
- Terminal:

  ```bash
  cd notebook
  jupyter nbconvert --to notebook --execute --inplace Notebook_A_Klasifikasi.ipynb
  jupyter nbconvert --to notebook --execute --inplace Notebook_B_Regresi_IPK.ipynb
  cd ..
  ```

Notebook membuat ulang `dataset/Dataset_*.csv`, `models/Model_*.joblib`, dan seluruh grafik di `figures/`. Hasilnya dapat direproduksi (`random_state = 42`). Cek bahwa sel pertama mencetak `scikit-learn 1.9.1 | pandas 3.0.5 | numpy 2.5.3`, dan angka-angkanya sama dengan bagian Hasil di bawah. Kernel yang keliru (bukan `.venv`) adalah penyebab paling umum hasil yang berbeda.

### 5. Jalankan aplikasi Streamlit

```bash
streamlit run app.py
```

Aplikasi terbuka di `http://localhost:8501`. Tekan Ctrl+C di terminal untuk menghentikannya.

### Deploy ke Streamlit Community Cloud

Push repository ke GitHub, buka share.streamlit.io, pilih *Create app*, lalu pilih repository ini, branch `main`, dan file `app.py`. Pada *Advanced settings* pilih Python 3.13, lalu *Deploy*. Streamlit Cloud memasang pustaka dari `requirements.txt` secara otomatis. Aplikasi versi gratis akan "tertidur" bila lama tidak dibuka; klik tombol untuk membangunkannya dan tunggu sekitar 30 detik.

## Ringkasan metode

- Data berasal dari survei resmi dosen dan diproses pada UTS (194 → 192 respons). Data mentah **tidak** disertakan di repository.
- Klasifikasi: teks jawaban VARK dipecah per `;` dan dicocokkan dengan kunci instrumen menjadi 64 indikator 0/1. Pengodean ini diulang di Notebook A (subbab 4.1) dan identik dengan dataset.
- Split train:test **80:20, `random_state = 42`** (stratifikasi untuk klasifikasi), dilakukan sebelum scaling/imputasi/tuning. Preprocessing berada di dalam `Pipeline`, sehingga hanya dipelajari dari data training.
- Hyperparameter dipilih dengan GridSearchCV 5-fold **pada data training**. Model akhir dipilih dari skor cross-validation, bukan skor test.
- Regresi: 19 responden tanpa IPK (mahasiswa tanpa riwayat IPS) **dikeluarkan, tidak diimputasi**.

## Hasil

**Klasifikasi (test, n = 39)**

| Model | Accuracy | Macro-F1 |
|---|---|---|
| Baseline mayoritas | 0,256 | 0,082 |
| SVM | 0,641 | 0,614 |
| Random Forest | 0,641 | 0,612 |

Kesalahan hampir seluruhnya terjadi pada responden yang skornya seri atau unggul 1 poin; kelas `Seri` paling sulit.

**Regresi IPK (test, n = 35)**

| Model | MAE | RMSE | R² |
|---|---|---|---|
| Baseline rerata | 0,356 | 0,442 | −0,001 |
| Linear Regression | 0,416 | 0,524 | −0,410 |
| Random Forest | 0,365 | 0,445 | −0,017 |

Jawaban Felder–Silverman praktis tidak memprediksi IPK (setara baseline). Ini konsisten dengan EDA dan temuan UTS.

## Batas interpretasi

- Label klasifikasi dihitung dari jawaban yang juga menjadi fitur; model **meniru aturan skoring**, bukan memvalidasi gaya belajar.
- Prediksi IPK **bukan IPK resmi**, bukan bukti sebab-akibat, dan bukan prediksi prospektif.
- Aplikasi tidak meminta identitas pengguna. Data pribadi tidak dipublikasikan.
