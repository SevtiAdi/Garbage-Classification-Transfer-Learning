# Garbage Classification Using Transfer Learning

## Overview

Proyek ini bertujuan untuk mengklasifikasikan jenis sampah menggunakan metode **Transfer Learning**. Transfer Learning memanfaatkan model yang telah dilatih sebelumnya (pre-trained model) sehingga proses pelatihan menjadi lebih cepat dan menghasilkan performa yang lebih baik dibandingkan membangun model dari awal.

Model digunakan untuk mengenali beberapa kategori sampah guna mendukung proses pemilahan sampah secara otomatis dan meningkatkan efisiensi pengelolaan limbah.

---

## Dataset

Dataset yang digunakan:

**Trash Type Image Dataset**

https://www.kaggle.com/datasets/farzadnekouei/trash-type-image-dataset

Dataset terdiri dari **2.527 gambar** dengan **6 kelas**, yaitu:

- Cardboard
- Glass
- Metal
- Paper
- Plastic
- Trash

Spesifikasi dataset:

- Total Images: 2.527
- Format: JPEG
- Resolusi: 512 × 384 pixel

Sumber: Farzad Nekouei (Kaggle)

---

## Transfer Learning Architecture

Model dibangun menggunakan metode **Transfer Learning** dengan memanfaatkan model pre-trained sebagai feature extractor.

Tahapan yang dilakukan:

1. Memuat model pre-trained.
2. Membekukan (freeze) layer dasar model.
3. Menambahkan layer klasifikasi baru.
4. Melatih model pada dataset sampah.
5. Melakukan evaluasi menggunakan data testing.

Keuntungan Transfer Learning:

- Waktu training lebih cepat
- Membutuhkan data lebih sedikit
- Akurasi lebih tinggi dibanding CNN sederhana
- Memanfaatkan pengetahuan dari dataset besar seperti ImageNet

---

## Framework dan Library

- Python
- TensorFlow / Keras
- NumPy
- Matplotlib
- Scikit-Learn

---

## Project Structure

```text
Garbage-Classification-Transfer-Learning/
│
├── Garbage_Classification_Transfer_Learning.ipynb
├── README.md
│
└── output/
    ├── confusion_matrix.png
    ├── newplot.png
    ├── prediksi.png
    └── visualisasi.png
```

---

## Training History

Visualisasi akurasi dan loss selama proses training.

![Training History](output/newplot.png)

---

## Sample Prediction

Contoh hasil prediksi model pada gambar uji.

![Prediction Result](output/prediksi.png)

---

## Confusion Matrix

Evaluasi performa model menggunakan confusion matrix.

![Confusion Matrix](output/confusion_matrix.png)

---

## Data Visualization

Visualisasi beberapa sampel gambar dari dataset.

![Dataset Visualization](output/visualisasi.png)

---

## Evaluation Metrics

Model dievaluasi menggunakan:

- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix

---

## Results

Model Transfer Learning mampu mempelajari fitur-fitur penting dari gambar sampah dan melakukan klasifikasi ke dalam enam kategori yang tersedia. Hasil evaluasi menunjukkan bahwa pendekatan Transfer Learning efektif untuk meningkatkan performa klasifikasi dibandingkan model CNN dasar.

---

## How to Run

1. Clone repository

```bash
git clone https://github.com/username/Garbage-Classification-Transfer-Learning.git
```

2. Install dependencies

```bash
pip install tensorflow numpy matplotlib scikit-learn
```

3. Jalankan notebook

```bash
jupyter notebook Garbage_Classification_Transfer_Learning.ipynb
```