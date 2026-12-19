# 🌳 Klasifikasi Profil Pemicu Kehilangan Tutupan Pohon Kabupaten/Kota Indonesia

Proyek *machine learning* yang mengelompokkan **497 kabupaten/kota di Indonesia** ke dalam profil pemicu utama kehilangan tutupan pohon (2001–2025), lalu memberi **rekomendasi penanganan awal** sesuai profilnya. Proyek disusun mengikuti kerangka **CRISP-DM**.

> ⚠️ *Tree cover loss* **tidak sama dengan deforestasi**, dan seluruh rekomendasi bersifat arahan awal yang **wajib diverifikasi di lapangan**.

---

## 📌 Latar Belakang dan Tujuan

Penyebab hilangnya tutupan pohon berbeda antarwilayah (pembukaan lahan pertanian, kebakaran, pembalakan, tambang, dll.), sehingga penanganannya juga berbeda. Proyek ini bertujuan untuk:

1. Menentukan **profil pemicu dominan** tiap kabupaten/kota berdasarkan data driver.
2. Melatih model klasifikasi yang dapat **menduga profil wilayah dari pola kehilangan dan data karbon saja**, berguna untuk wilayah yang data drivernya belum tersedia.
3. Menghasilkan **rekomendasi penanganan** sesuai profil.

---

## 📂 Struktur Repositori

```
.
├── 01_Data_Preparation.ipynb            # Data Understanding & Preparation
├── 02_Modeling_Klasifikasi_Profil.ipynb # Modeling & Evaluation
├── 03_Deployment_Rekomendasi.ipynb      # Deployment: prediksi + rekomendasi
├── IDN.xlsx                             # Data mentah (GFW / WRI)
├── data_kabupaten_final.csv             # Output notebook 1 (497 baris)
├── fitur_model.json                     # Output notebook 1 (daftar 15 fitur)
├── model_profil_deforestasi.pkl         # Output notebook 2 (model Random Forest)
├── hasil_prediksi_rekomendasi.csv       # Output notebook 3 (hasil akhir)
└── README.md
```

---

## 🗂️ Data

**Sumber:** `IDN.xlsx`, data Global Forest Watch / World Resources Institute, periode 2001–2025 (versi v20260427).

Dari 16 sheet, yang dipakai hanya tiga sheet **level kabupaten/kota (Subnational 2)** dengan ambang kerapatan tajuk (*threshold*) **30%**:

| Sheet | Dipakai untuk |
|---|---|
| `Subnational 2 tree cover loss` | Fitur: luas, sisa hutan (extent), kehilangan per tahun 2001–2025 |
| `Subnational 2 drivers` | **Label** (proporsi tiap jenis pemicu), bukan fitur |
| `Subnational 2 carbon data` | Fitur: kepadatan karbon, emisi, removal, net flux |

Sheet level negara, Subnational 1, *primary loss*, dan threshold selain 30 tidak dipakai.

**Jenis driver:** pertanian permanen, tambang/energi (*hard commodities*), ladang berpindah, logging, kebakaran, permukiman & infrastruktur, gangguan alam lainnya.

---

## 🔁 Alur Kerja (CRISP-DM)

```
IDN.xlsx
  │  Filter threshold = 30 (Subnational 2)
  ▼
Penyatuan data: pivot driver → merge (subnational1, subnational2) → 1 baris = 1 kabupaten/kota
  ▼
Pembersihan & feature engineering (isi kosong = 0, rasio, pola waktu, variabel karbon)
  ▼
Penentuan label target (4 kelas, berbasis aturan proporsi driver)
  ▼
Split 80/20 (stratified) → latih Decision Tree & Random Forest → evaluasi F1 & confusion matrix
  ▼
Output: profil + rekomendasi per kabupaten/kota
```

**Catatan pembersihan:** tiga wilayah tidak ada di sheet drivers (Jakarta Pusat, Kota Tegal, Kota Yogyakarta). Setelah merge, nilainya diisi 0.

---

## 🏷️ Label Target (4 Kelas)

Label ditentukan dengan aturan berurutan (prioritas dari atas ke bawah) dari proporsi driver:

| Kelas | Aturan | Jumlah |
|---|---|---|
| **Risiko Rendah** | Tidak ada driver tercatat, atau total kehilangan 2001–2025 < 100 ha | 43 |
| **Pertanian Permanen** | Proporsi pertanian permanen ≥ 50% | 347 |
| **Kebakaran/Logging/Tambang** | Proporsi (kebakaran + logging + tambang/energi) ≥ 35% | 47 |
| **Campuran/Lainnya** | Sisanya (ladang berpindah, permukiman, gangguan alam, atau tidak ada yang dominan) | 60 |

Ambang (50%, 35%, 100 ha) merupakan keputusan analis dan dapat diubah di notebook 1 (`AMBANG_PERTANIAN`, `AMBANG_EKSTRAKTIF`, `AMBANG_LOSS_MIN_HA`).

---

## 🧮 Fitur Model (15 fitur)

Proporsi driver **tidak dipakai sebagai fitur** untuk mencegah *target leakage* (label dihitung dari proporsi tersebut). Model hanya melihat:

| Kelompok | Fitur |
|---|---|
| Ukuran & sisa hutan | `area_ha`, `extent_ratio_area`, `extent_drop_2000_2010` |
| Intensitas kehilangan | `loss_ratio_extent` |
| Pola waktu | `loss_early_ratio`, `loss_recent5_ratio`, `loss_cv`, `loss_slope`, `peak_year_idx`, `loss_peak_share` |
| Karbon | `agb_density`, `emis_per_ha_extent`, `removal_per_ha_extent`, `netflux_per_ha_extent`, `emis_per_ha_loss` |

Rumus lengkap ada pada sel *Feature Engineering* di notebook 1.

---

## 📈 Hasil

Evaluasi pada 100 wilayah uji (20%, stratified) dan validasi silang 5-fold. Metrik utama: **F1 macro**, karena distribusi kelas timpang (70% Pertanian Permanen).

| Model | Accuracy (uji) | F1 macro (uji) | F1 macro (CV 5-fold) |
|---|---|---|---|
| **Random Forest** (model final) | 0,86 | **0,79** | 0,73 ± 0,06 |
| Decision Tree (pembanding) | 0,76 | 0,62 | 0,54 ± 0,04 |

- Random Forest dipilih sebagai model final karena lebih baik dari Decision Tree, lalu dilatih ulang pada seluruh data dan disimpan di `model_profil_deforestasi.pkl`.
- Kelas *Campuran/Lainnya* paling sulit diprediksi karena isinya heterogen.
- Prediksi out-of-fold pada seluruh wilayah cocok dengan label aturan sebesar ±82%.
- **Demonstrasi kebocoran:** jika proporsi driver dimasukkan sebagai fitur, F1 macro menjadi 0,98. Angka ini menyesatkan, sehingga fitur tersebut tidak dipakai.

---

## 🧭 Rekomendasi per Profil

| Profil | Arah penanganan awal |
|---|---|
| Pertanian Permanen | Tinjau izin dan peta kawasan hutan, dorong perkebunan tanpa deforestasi, lindungi hutan bernilai konservasi tinggi |
| Kebakaran/Logging/Tambang | Perkuat pencegahan karhutla, audit legalitas konsesi, wajibkan reklamasi, peringatan dini satelit |
| Campuran/Lainnya | Survei pemicu lokal, perhutanan sosial/agroforestri, tata ruang infrastruktur |
| Risiko Rendah | Pertahankan tutupan, pemantauan rutin |

Teks lengkap ada di notebook 3 dan di kolom `rekomendasi` pada `hasil_prediksi_rekomendasi.csv`.

---

## ▶️ Cara Menjalankan

### Lingkungan
Dikembangkan dengan Python 3.12 dan library berikut:

```
pandas==3.0.6
numpy==2.5.4
scikit-learn==1.9.1
matplotlib==3.11.2
seaborn==0.13.2
openpyxl==3.1.5
joblib==1.6.0
```

```bash
pip install pandas numpy scikit-learn matplotlib seaborn openpyxl joblib jupyter
```

> File `.pkl` sebaiknya dimuat dengan versi scikit-learn yang sama dengan saat pelatihan. Jika berbeda, latih ulang lewat notebook 2.

### Urutan eksekusi
Jalankan **berurutan**, dengan `IDN.xlsx` berada di folder yang sama dengan notebook.

1. `01_Data_Preparation.ipynb` → menghasilkan `data_kabupaten_final.csv` dan `fitur_model.json`
2. `02_Modeling_Klasifikasi_Profil.ipynb` → menghasilkan `model_profil_deforestasi.pkl`
3. `03_Deployment_Rekomendasi.ipynb` → menghasilkan `hasil_prediksi_rekomendasi.csv`

**Google Colab:** unggah file yang dibutuhkan notebook tersebut ke panel folder sebelum *Run all* (file tidak terbawa otomatis antar-notebook).

| Notebook | File yang diunggah |
|---|---|
| 1 | `IDN.xlsx` |
| 2 | `data_kabupaten_final.csv`, `fitur_model.json` |
| 3 | `data_kabupaten_final.csv`, `model_profil_deforestasi.pkl` |

---

## 🔮 Memprediksi Wilayah Baru

Model tidak membutuhkan data driver, hanya 15 fitur di atas (dihitung dengan rumus yang sama seperti notebook 1).

```python
import joblib, pandas as pd

paket = joblib.load("model_profil_deforestasi.pkl")
model, FITUR = paket["model"], paket["fitur"]

x = pd.DataFrame([fitur_wilayah_baru])[FITUR]      # dict berisi 15 fitur
proba = model.predict_proba(x)[0]
print(model.classes_[proba.argmax()], proba.max())
```

Fungsi siap pakai `prediksi_wilayah()` tersedia di notebook 3 (mengembalikan profil, keyakinan, probabilitas, dan rekomendasi). Untuk integrasi ke website, model dapat dibungkus dengan API (misalnya FastAPI). `.pkl` sendiri bukan API.

Latih ulang model bila rilis data baru terbit, ambang label diubah, atau performa pada data baru menurun.

---

## ⚠️ Batasan

- Data bersifat **agregat tingkat kabupaten/kota**. Pemicu dominan ditentukan per sel 1 km dan tidak menunjukkan campuran atau urutan pemicu di dalamnya.
- *Tree cover loss* mencakup juga panen/rotasi hutan tanaman dan kebakaran yang dapat tumbuh kembali, sehingga bukan setara deforestasi.
- Label hasil **aturan ambang buatan analis**, sehingga skor model mengukur kemampuan meniru aturan tersebut dari fitur non-driver, bukan "kebenaran lapangan".
- Kelas minoritas hanya puluhan wilayah, jadi skor per kelas dapat berubah antar-split.
- Model dilatih pada data Indonesia, threshold 30%, periode 2001–2025; tidak dijamin akurat untuk konteks lain.
- Data emisi, removal, dan net flux adalah hasil pemodelan yang memiliki ketidakpastian; baca dokumentasi sumber sebelum menafsirkan.
- Hasil tidak menggantikan verifikasi lapangan.

---

## 📚 Sitasi Data

- Hansen, M.C., et al. 2013. *High-Resolution Global Maps of 21st-Century Forest Cover Change.* Science 342: 850–53.
- Sims, M., et al. 2025. *Global Drivers of Forest Loss at 1 km Resolution.* Environmental Research Letters 20(7): 074027.
- Harris, N.L., et al. 2021. *Global maps of twenty-first century forest carbon fluxes.* Nature Climate Change 11: 234–240.
- Gibbs, D.A., et al. 2025. *Revised and updated geospatial monitoring of 21st century forest carbon fluxes.* ESSD 17(3): 1217–1243.
- Global Administrative Areas Database (GADM), versi 4.1.

---

## 📄 Lisensi

Tambahkan lisensi kode sesuai kebutuhan (misalnya MIT). Periksa ketentuan lisensi penggunaan data Global Forest Watch / WRI sebelum mendistribusikan ulang `IDN.xlsx`.
