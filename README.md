# Deteksi Komponen Makanan pada Program Makan Bergizi Gratis

Repository ini merupakan bagian dari **tugas akhir/skripsi** dengan judul:

> **Deteksi Komponen Makanan pada Program Makan Bergizi Gratis**

Penelitian ini berfokus pada penerapan computer vision untuk mendeteksi komponen makanan pada sajian Program Makan Bergizi Gratis menggunakan algoritma **YOLOv8**. Repository berisi notebook pelatihan, konfigurasi eksperimen, hasil evaluasi, dan bobot model dari beberapa varian YOLOv8.

## Tujuan

- Membangun model deteksi objek untuk mengenali komponen makanan.
- Membandingkan performa beberapa varian model YOLOv8.
- Mengevaluasi pengaruh batch size dan konfigurasi pelatihan terhadap hasil deteksi.
- Menyimpan hasil eksperimen agar dapat dianalisis dan direproduksi.

## Struktur Repository

```text
.
├── YOLOv8_n.ipynb                 # Eksperimen YOLOv8 nano
├── YOLOv8_s.ipynb                 # Eksperimen YOLOv8 small
├── YOLOv8_m.ipynb                 # Eksperimen YOLOv8 medium
├── YOLOv8_l.ipynb                 # Eksperimen YOLOv8 large
├── YOLOv8_x.ipynb                 # Eksperimen YOLOv8 extra large
├── eksperimen_yolov8n/            # Hasil eksperimen varian nano
├── eksperimen_yolov8s/            # Hasil eksperimen varian small
├── eksperimen_yolov8m/            # Hasil eksperimen varian medium
├── eksperimen_yolov8l/            # Hasil eksperimen varian large
└── eksperimen_yolov8x-*.zip       # Arsip hasil eksperimen varian extra large
```

Setiap folder eksperimen dapat berisi:

- `args.yaml`: konfigurasi pelatihan dan validasi.
- `results.csv`: loss, precision, recall, mAP, dan metrik lainnya pada setiap epoch.
- `weights/best.pt`: bobot model terbaik selama pelatihan.
- `weights/last.pt`: bobot model pada epoch terakhir.

## Varian Model

Notebook yang tersedia mencakup lima varian YOLOv8:

| Varian | Notebook | Keterangan |
| --- | --- | --- |
| YOLOv8n | `YOLOv8_n.ipynb` | Nano, model paling ringan |
| YOLOv8s | `YOLOv8_s.ipynb` | Small |
| YOLOv8m | `YOLOv8_m.ipynb` | Medium |
| YOLOv8l | `YOLOv8_l.ipynb` | Large |
| YOLOv8x | `YOLOv8_x.ipynb` | Extra large, model dengan kapasitas terbesar |

Eksperimen menggunakan beberapa batch size, antara lain `8`, `16`, dan `32`, dengan konfigurasi utama hingga `100` epoch. Detail setiap percobaan dapat dilihat pada file `args.yaml` masing-masing folder.

## Teknologi yang Digunakan

- Python
- Jupyter Notebook / Google Colab
- Ultralytics YOLOv8
- Roboflow untuk penyediaan dataset
- PyTorch
- NumPy dan Pandas untuk pengolahan serta analisis data
- Matplotlib dan OpenCV untuk visualisasi/pemrosesan gambar

## Alur Eksperimen

1. Menghubungkan notebook dengan Google Drive pada lingkungan Google Colab.
2. Menginstal Ultralytics dan Roboflow.
3. Mengunduh dataset deteksi objek dari Roboflow dalam format YOLOv8.
4. Memeriksa jumlah data pada split `train`, `valid`, dan `test`.
5. Melatih model YOLOv8 dengan varian dan batch size yang berbeda.
6. Mengevaluasi model menggunakan precision, recall, mAP@50, dan mAP@50-95.
7. Menyimpan konfigurasi, hasil pelatihan, dan bobot model untuk perbandingan.

## Cara Menjalankan

1. Buka salah satu notebook `YOLOv8_*.ipynb` menggunakan Google Colab atau Jupyter Notebook.
2. Siapkan dataset dan kredensial Roboflow pada lingkungan yang digunakan.
3. Sesuaikan path Google Drive, dataset, dan lokasi penyimpanan hasil eksperimen jika diperlukan.
4. Jalankan cell secara berurutan mulai dari instalasi dependensi hingga evaluasi model.

Contoh instalasi dependensi:

```bash
pip install -U ultralytics roboflow
```

> **Catatan keamanan:** API key Roboflow sebaiknya disimpan sebagai secret atau environment variable, bukan ditulis langsung di notebook ketika repository dibagikan secara publik.

## Evaluasi

Hasil evaluasi setiap eksperimen tersimpan pada file `results.csv`. Beberapa metrik yang dapat dianalisis adalah:

- `metrics/precision(B)`: ketepatan prediksi bounding box.
- `metrics/recall(B)`: kemampuan model menemukan objek yang benar.
- `metrics/mAP50(B)`: mean Average Precision pada IoU 0,50.
- `metrics/mAP50-95(B)`: mean Average Precision pada rentang IoU 0,50 sampai 0,95.
- `train/*_loss` dan `val/*_loss`: loss selama proses training dan validasi.

Perbandingan akhir antar-model dapat dilakukan dengan melihat nilai metrik terbaik pada `results.csv` dan menguji bobot `best.pt` pada data yang belum pernah digunakan selama pelatihan.

## Contoh Hasil Deteksi

Berikut beberapa contoh visual hasil prediksi pada data validasi. Gambar-gambar ini dihasilkan oleh Ultralytics YOLOv8 dan tersimpan di folder eksperimen masing-masing.

### YOLOv8n

![Hasil deteksi YOLOv8n](eksperimen_yolov8n/yolov8n_b32_e100/val_batch0_pred.jpg)

### YOLOv8s

| Batch size 8 | Batch size 16 | Batch size 32 |
| --- | --- | --- |
| ![Hasil deteksi YOLOv8s batch 8](eksperimen_yolov8s/yolov8s_b8_e100/val_batch0_pred.jpg) | ![Hasil deteksi YOLOv8s batch 16](eksperimen_yolov8s/yolov8s_b16_e100/val_batch0_pred.jpg) | ![Hasil deteksi YOLOv8s batch 32](eksperimen_yolov8s/yolov8s_b32_e100/val_batch0_pred.jpg) |

### YOLOv8m

| Batch size 8 | Batch size 16 | Batch size 32 |
| --- | --- | --- |
| ![Hasil deteksi YOLOv8m batch 8](eksperimen_yolov8m/yolov8m_b8_e100/val_batch0_pred.jpg) | ![Hasil deteksi YOLOv8m batch 16](eksperimen_yolov8m/yolov8m_b16_e1002/val_batch0_pred.jpg) | ![Hasil deteksi YOLOv8m batch 32](eksperimen_yolov8m/yolov8m_b32_e100/val_batch0_pred.jpg) |

### YOLOv8l

![Hasil deteksi YOLOv8l](eksperimen_yolov8l/yolov8l_b32_e1002/val_batch0_pred.jpg)

Selain gambar di atas, setiap folder eksperimen dapat berisi gambar `val_batch1_pred.jpg`, `val_batch2_pred.jpg`, gambar label, gambar batch training, grafik metrik, dan confusion matrix.

## Status Proyek

Repository ini digunakan sebagai dokumentasi dan penyimpanan eksperimen penelitian tugas akhir/skripsi. Pengembangan berikutnya dapat mencakup analisis per kelas, pengujian pada data eksternal, optimasi model, dan integrasi model ke dalam aplikasi deteksi.