<div align="center">

# Klasifikasi Toksisitas Jamur
### Menggunakan Algoritma *Logistic Regression* pada *Secondary Mushroom Dataset*

![Status](https://img.shields.io/badge/Status-Completed-success?style=flat-square)
![Platform](https://img.shields.io/badge/Platform-Altair%20AI%20Studio%20%7C%20RapidMiner-orange?style=flat-square)
![Algorithm](https://img.shields.io/badge/Algorithm-Logistic%20Regression-blue?style=flat-square)
![Validation](https://img.shields.io/badge/Validation-10--Fold%20CV-informational?style=flat-square)
![Accuracy](https://img.shields.io/badge/Accuracy-99.96%25-brightgreen?style=flat-square)

</div>

---

## Tentang Proyek
Salah mengidentifikasi jamur liar bisa berakibat fatal. Dalam konteks keamanan pangan, **False Negative** (jamur beracun diprediksi aman dikonsumsi) memiliki risiko jauh lebih berbahaya dibanding **False Positive**.

Proyek *data mining* ini membangun model klasifikasi biner menggunakan **Logistic Regression** untuk memisahkan jamur *poisonous* (`p`) dan *edible* (`e`) dengan fokus utama: **akurasi tinggi** sekaligus **menekan angka *False Negative* hingga nol (`FN = 0`)**.

---

## Ringkasan Dataset & Metode
| Parameter | Keterangan |
| :--- | :--- |
| **Dataset** | *Secondary Mushroom Dataset* (`data/secondary_data.csv`) |
| **Sampel Evaluasi** | **10.000 data** (5.058 *poisonous*, 4.942 *edible*) |
| **Atribut Target** | `class` (`p` = beracun, `e` = aman dikonsumsi) |
| **Prapemrosesan** | `Set Role` → `Replace Missing Values` → `Nominal to Numerical` (*dummy coding*, tanpa eliminasi fitur) |
| **Validasi** | *10-Fold Stratified Cross Validation* (`automatic sampling`) |
| **Perangkat Lunak** | Altair AI Studio (RapidMiner) |

---

## Alur Proses Eksperimen
Seluruh alur prapemrosesan hingga evaluasi *10-Fold Cross Validation* dijalankan secara terintegrasi di Altair AI Studio:

<p align="center">
  <img src="images/rapidminer_process.png" alt="Alur Proses RapidMiner" width="90%">
</p>

---

## Hasil Evaluasi & Performa Model

### Metrik Utama
| Metrik Evaluasi | Hasil |
| :--- | :---: |
| **Accuracy** | **99,96% ± 0,07%** (*micro avg:* 99,96%) |
| **Precision (Poisonous)** | 99,92% |
| **Precision (Edible)** | **100,00%** |
| **Recall / Sensitivity (Poisonous)** | **100,00%** |
| **Specificity (Edible)** | 99,92% |
| **F1-Score** | **99,96%** |

<p align="center">
  <img src="images/performance_vector.png" alt="Performance Vector RapidMiner" width="85%">
</p>

### Confusion Matrix (`N = 10.000`)
> **Key Highlight:** Dari 5.058 sampel jamur beracun, **seluruhnya terdeteksi dengan benar (`FN = 0`)**. Hanya terdapat 4 kesalahan konservatif (`FP = 4`) yang aman (*fail-safe*).

<p align="center">
  <img src="images/confusion_matrix.png" alt="Confusion Matrix & Distribusi Risiko" width="90%">
</p>

---

## Perbandingan dengan Studi Terdahulu
Model *Logistic Regression* dengan *dummy coding* tanpa pemangkasan fitur terbukti kompetitif dibandingkan pendekatan non-linear dan ansambel yang lebih kompleks:

<p align="center">
  <img src="images/benchmark.png" alt="Perbandingan Studi Terdahulu" width="90%">
</p>

---

## Struktur Repositori
```text
mushroom-toxicity-classification/
├── data/
│   └── secondary_data.csv        # Subset dataset 10.000 sampel
├── images/
│   ├── rapidminer_process.png    # Desain alur operator RapidMiner
│   ├── performance_vector.png    # Screenshot output PerformanceVector
│   ├── confusion_matrix.png      # Visualisasi Confusion Matrix & profil risiko
│   └── benchmark.png             # Grafik metrik & perbandingan studi terdahulu
├── process/
│   └── *.rmp                     # File proses ekspor Altair AI Studio
└── README.md
```

---

## Cara Menggunakan Ulang
1. *Clone* repositori ini:
   ```bash
   git clone [https://github.com/KyorakuSenz/mushroom-toxicity-classification.git](https://github.com/KyorakuSenz/mushroom-toxicity-classification.git)
   ```
2. Buka **Altair AI Studio (RapidMiner)**.
3. Impor file `.rmp` dari folder `process/` melalui menu **File → Import Process**.
4. Arahkan operator **Retrieve** ke file `data/secondary_data.csv`, lalu klik **Run**.

---

## Author
**Raihan Dwi Yanuar**  