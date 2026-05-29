# Eksperimen_SML_Waldi_Bahy_Hanif_Ramadhani

Repository ini berisi eksperimen data dan preprocessing untuk proyek akhir **Studi Mandiri Machine Learning (SML)** di Dicoding.

## Deskripsi
Proyek ini menggunakan dataset **Breast Cancer Wisconsin** untuk melakukan klasifikasi tumor (benign/malignant). Repository ini berfokus pada tahap **eksplorasi data (EDA)** dan **preprocessing otomatis**.

## Struktur Direktori

```
Eksperimen_SML_Waldi_Bahy_Hanif_Ramadhani/
├── .github/
│   └── workflows/
│       └── preprocess.yml          # GitHub Actions untuk otomasi preprocessing
├── breast_cancer_raw/
│   └── dataset.csv                 # Dataset mentah (raw)
├── preprocessing/
│   ├── automate_Waldi_Bahy_Hanif_Ramadhani.py  # Script otomasi preprocessing
│   └── breast_cancer_preprocessing/
│       ├── dataset.csv             # Dataset lengkap
│       ├── X_train.csv             # Fitur data training (sudah di-scale)
│       ├── X_test.csv              # Fitur data testing (sudah di-scale)
│       ├── y_train.csv             # Label data training
│       ├── y_test.csv              # Label data testing
│       ├── scaler.joblib           # StandardScaler yang sudah di-fit
│       └── preprocessing.py        # Module preprocessing
├── Eksperimen_Waldi_Bahy_Hanif_Ramadhani.ipynb  # Notebook EDA & Preprocessing
└── README.md
```

## Tahapan Preprocessing
1. **Load Data** — Memuat dataset Breast Cancer dari file CSV
2. **Data Cleaning** — Mengisi missing values dengan rata-rata kolom numerik
3. **Feature Engineering** — Memisahkan fitur (X) dan target (y)
4. **Train-Test Split** — Membagi data 80:20 dengan stratified sampling
5. **Feature Scaling** — Standarisasi fitur menggunakan `StandardScaler`
6. **Save Artifacts** — Menyimpan data preprocessing dan scaler ke file

## Cara Menjalankan

### Manual
```bash
pip install pandas numpy scikit-learn joblib
python preprocessing/automate_Waldi_Bahy_Hanif_Ramadhani.py
```

### Otomatis via GitHub Actions
Workflow `preprocess.yml` akan berjalan secara otomatis setiap kali ada push ke branch `main`, atau dapat di-trigger manual via `workflow_dispatch`.

## Teknologi
- Python 3.12
- pandas, numpy, scikit-learn, joblib
- GitHub Actions (CI/CD)

## Author
**Waldi Bahy Hanif Ramadhani**
