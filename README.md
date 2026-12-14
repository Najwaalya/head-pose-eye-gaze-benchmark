# Benchmark Head Pose & Eye Gaze Lintas-Dataset

Repositori ini berisi notebook eksperimen untuk **evaluasi zero-shot lintas-dataset** dan **benchmark runtime CPU/ONNX** pada dua ranah:

- **Head Pose Estimation**: FSA-Net, HopeNet, dan WHENet.
- **Eye Gaze Estimation**: ptgaze dan MobileGaze.

Fokus utama repositori adalah membandingkan akurasi (MAE sudut) dan efisiensi inferensi (latensi CPU, FPS, ukuran model) secara reproducible, dengan hasil ringkasan tersedia dalam format Excel di folder [`results/`](results/).

## Sorotan

- Evaluasi head pose dilakukan secara **zero-shot**: model yang dilatih pada MPIIFaceGaze diuji pada AFLW2000-3D dan MPIIFaceGaze tanpa fine-tuning.
- Benchmark runtime membandingkan **PyTorch FP32**, **ONNX FP32**, **ONNX INT8 dinamis**, dan **ONNX INT8 statis** pada CPU.
- Evaluasi eye gaze menggunakan **Columbia Gaze** dengan 54 subjek uji dan 5.670 frame.
- Seluruh tabel hasil lengkap, termasuk metrik per sumbu, interval kepercayaan, dan uji degradasi, disimpan di folder `results/`.

## Hasil Utama

### 1. Akurasi Head Pose

MAE sudut dalam derajat, semakin kecil semakin baik.

| Model | AFLW2000-3D (3 sumbu) | MPIIFaceGaze normalized (yaw+pitch) | MPIIFaceGaze asli (yaw+pitch) |
|---|---:|---:|---:|
| FSA-Net 1x1 | **4,98** | 9,67 | 10,52 |
| HopeNet robust_alpha1 | **4,29** | **8,93** | **9,65** |
| WHENet EfficientNet-B0 | 7,04 | — | — |

Rincian per sumbu pada AFLW2000-3D:

| Model | MAE Yaw | MAE Pitch | MAE Roll | Baseline median |
|---|---:|---:|---:|---:|
| FSA-Net 1x1 | 4,16 | 5,99 | 4,79 | 17,36 |
| HopeNet robust_alpha1 | 3,59 | 5,00 | 3,53 | 19,32 |

Catatan: baseline median dihitung dari data uji masing-masing notebook. WHENet hanya dievaluasi pada AFLW2000-3D.

### 2. Runtime CPU Head Pose

| Model | Konfigurasi | Input | MAE | Latensi median (ms) | FPS | Ukuran (MB) |
|---|---|---|---:|---:|---:|---:|
| FSA-Net 1x1 | ONNX FP32 | 64×64 | 4,98 | **2,03** | **491,6** | 1,00 |
| HopeNet robust_alpha1 | ONNX FP32 | 224×224 | 4,15* | 144,06 | 6,94 | 95,57 |
| HopeNet robust_alpha1 | ONNX INT8 Statis | 224×224 | 4,35* | 86,38 | 11,58 | 24,43 |
| WHENet EfficientNet-B0 | PyTorch FP32 | 224×224 | 7,04 | 61,07 | 16,38 | 16,80 |
| WHENet EfficientNet-B0 | ONNX FP32 | 224×224 | 7,04 | 33,44 | 29,90 | 16,50 |
| WHENet EfficientNet-B0 | ONNX INT8 Statis | 224×224 | 9,06 | 34,94 | 28,62 | 4,94 |

\* MAE deployment HopeNet diukur pada subset 500 gambar AFLW2000-3D; MAE evaluasi penuh adalah 4,29°.

Tabel lengkap—termasuk INT8 dinamis, input 160×160 dan 128×128, serta speedup—tersedia di [`results/Perbandingan_FSANet_vs_HopeNet.xlsx`](results/Perbandingan_FSANet_vs_HopeNet.xlsx).

### 3. Akurasi & Latensi Eye Gaze (Columbia Gaze)

| Model | MAE 3D | MAE Horizontal | MAE Vertical | P90 | Latensi pipeline (ms) | FPS | Parameter (juta) |
|---|---:|---:|---:|---:|---:|---:|---:|
| ptgaze | **6,48** | **3,72** | **4,54** | **11,81** | **86,9** | **11,5** | 2,883 |
| MobileGaze | 8,37 | 4,72 | 5,92 | 13,77 | 196,2 | 5,1 | **1,238** |

Baseline konstan: 12,05°. Evaluasi menggunakan 54 subjek uji dan 5.670 frame. Detail metrik distribusi, interval kepercayaan bootstrap, sensitivitas pose kepala, dan uji degradasi tersedia di [`results/Perbandingan_ptgaze_vs_MobileGaze_ColumbiaGaze-v2.xlsx`](results/Perbandingan_ptgaze_vs_MobileGaze_ColumbiaGaze-v2.xlsx).

### Temuan Singkat

- **FSA-Net** unggul pada kecepatan dan ukuran model (ONNX FP32 2,03 ms; 1,00 MB), tetapi performa zero-shot-nya menurun pada MPIIFaceGaze.
- **HopeNet** memberikan akurasi head pose terbaik pada AFLW2000-3D dan MPIIFaceGaze, dengan konsekuensi model jauh lebih berat (95,57 MB FP32) dan latensi lebih tinggi.
- **WHENet** menunjukkan bahwa ONNX FP32 memangkas latensi CPU hampir 2× dibanding PyTorch FP32 (61,07 ms → 33,44 ms) tanpa penurunan MAE. INT8 statis mengecilkan model ke 4,94 MB, tetapi menaikkan MAE menjadi 9,06°.
- **ptgaze** lebih akurat dan lebih cepat secara end-to-end dibanding MobileGaze pada Columbia Gaze, meskipun MobileGaze memiliki jumlah parameter lebih sedikit.

## Struktur Direktori

```text
.
├── notebooks/
│   ├── head-pose/
│   │   ├── 01_fsanet_zeroshot_eval.ipynb
│   │   ├── 02_hopenet_zeroshot_eval.ipynb
│   │   └── 03_whenet_cpu_benchmark.ipynb
│   └── eye-gaze/
│       ├── 01_ptgaze_columbiagaze_eval.ipynb
│       └── 02_mobilegaze_columbiagaze_eval.ipynb
├── results/
│   ├── Perbandingan_FSANet_vs_HopeNet.xlsx
│   ├── Perbandingan_ptgaze_vs_MobileGaze_ColumbiaGaze_Ringkasan_Utama.xlsx
│   └── Perbandingan_ptgaze_vs_MobileGaze_ColumbiaGaze-v2.xlsx
├── .gitignore
└── README.md
```

## File Hasil

| File | Isi |
|---|---|
| `Perbandingan_FSANet_vs_HopeNet.xlsx` | Ringkasan akurasi, deployment CPU, perbandingan langsung FSA-Net vs HopeNet, dan catatan metodologi. |
| `Perbandingan_ptgaze_vs_MobileGaze_ColumbiaGaze_Ringkasan_Utama.xlsx` | Ringkasan utama akurasi 3D, metrik distribusi, interval kepercayaan, dan efisiensi pipeline. |
| `Perbandingan_ptgaze_vs_MobileGaze_ColumbiaGaze-v2.xlsx` | Versi lengkap: ringkasan utama, sensitivitas pose kepala/arah pandang, efisiensi & latensi, serta ketahanan terhadap degradasi citra. |

## Dataset & Bobot

Dataset mentah **tidak diunggah** ke repositori karena batas ukuran dan lisensi:

- **AFLW2000-3D** — 1.969 gambar uji beserta anotasi `*.mat`.
- **MPIIFaceGaze** — 37.651 frame normalized dan 37.628 frame asli.
- **Columbia Gaze** — 54 subjek, 5.670 frame uji.

Bobot model dan artefak besar seperti `*.h5`, `*.pth`, `*.onnx`, `*.pkl`, dan `*.zip` juga diabaikan melalui `.gitignore`. Unduh dataset dan bobot secara manual, lalu sesuaikan path pada sel konfigurasi setiap notebook.

## Cara Menjalankan

1. Clone repositori:
   ```bash
   git clone https://github.com/<username>/head-pose-eye-gaze-benchmark.git
   cd head-pose-eye-gaze-benchmark
   ```
2. Buka notebook di Google Colab atau Jupyter.
3. Unduh dataset dan bobot model yang diperlukan.
4. Jalankan sel instalasi dependensi, lalu sesuaikan path dataset (`AFLW_DIR`, `DATA_DIR`, `ORIG_DIR`, dan sejenisnya).
5. Jalankan notebook dari atas ke bawah. Beberapa notebook menggunakan Google Drive untuk menyimpan checkpoint dan hasil evaluasi.

## Lingkungan Pengukuran

- Python 3.10, PyTorch, ONNXRuntime, OpenCV, pandas, dan openpyxl.
- Benchmark head pose CPU menggunakan **1 thread** PyTorch/ONNXRuntime.
- Benchmark eye gaze menggunakan Google Colab CPU (2 vCPU); RetinaFace pada MobileGaze tidak dikunci ke 1 thread.
- Latensi dapat sedikit berbeda antar-run karena variasi CPU, versi ONNXRuntime, dan beban sistem.

## Catatan Metodologi

- MAE dihitung dalam derajat; nilai lebih kecil menunjukkan akurasi lebih baik.
- Latensi FSA-Net, HopeNet, dan WHENet **tidak dapat dibandingkan langsung** karena perbedaan arsitektur dan ukuran input (64×64, 224×224, dan varian downscale).
- MAE HopeNet pada tabel deployment diukur pada subset 500 gambar, sedangkan evaluasi akurasi penuh menggunakan 1.969 gambar.
- Label roll pada MPIIFaceGaze asli bersifat pseudo-label dan tidak sekuat label yaw/pitch.
- Perbedaan kualitas label, rentang pose, dan strategi crop membuat MAE antar-dataset tidak selalu sebanding langsung.
