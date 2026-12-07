# Helmet Detection System

Aplikasi web dan REST API berbasis **Flask** untuk mendeteksi penggunaan helm keselamatan (*safety helmet*) pada gambar menggunakan model *binary image classification* **EfficientNetB0** (TensorFlow/Keras).

## Fitur Utama

- **Upload Gambar**: Mendukung *drag & drop* maupun pemilihan file langsung (`PNG`, `JPG`, `JPEG`, maks. 16 MB).
- **Live Camera Capture**: Mengambil tangkapan gambar dari kamera browser (`getUserMedia`) lalu mengirimkannya untuk dianalisis.
- **Preprocessing Otomatis**: Konversi otomatis ke RGB, *resize* ke `224x224` (Lanczos), dan normalisasi menggunakan `efficientnet.preprocess_input`.
- **REST API & Health Check**: Menyediakan endpoint JSON untuk upload file, gambar *base64* dari kamera, serta pemantauan status aplikasi dan model.
- **Siap Deploy**: Dilengkapi konfigurasi `Procfile` (Gunicorn) dan `.python-version` untuk deployment (misalnya Railway).

## Arsitektur & Teknologi

- **Backend**: Python `3.12.7`, Flask `3.1.1`, Gunicorn `23.0.0`
- **Machine Learning**: TensorFlow `2.19.0` (Keras `3.10.0`), NumPy `2.1.3`, Pillow `11.2.1`
- **Model**: EfficientNetB0 (*input shape* `(224, 224, 3)`, *output sigmoid* untuk klasifikasi biner)
  - `0` → `without_helmet` (raw prediction ≤ `0.5`)
  - `1` → `with_helmet` (raw prediction > `0.5`)
- **Frontend**: HTML, CSS, dan Vanilla JavaScript (`templates/index.html`)

> **Catatan**: `app.py` mengatur `CUDA_VISIBLE_DEVICES="-1"` sehingga inferensi berjalan di CPU secara default.

## Struktur Project

```text
helmet-detection/
├── app.py                  # Aplikasi Flask, preprocessing, inferensi, & API endpoints
├── requirements.txt        # Daftar dependensi Python
├── Procfile                # Perintah start production server (Gunicorn)
├── .python-version         # Versi Python target (3.12.7)
├── online.txt              # Referensi URL deployment
├── templates/
│   └── index.html          # Antarmuka web (Upload Image & Live Camera)
└── model/                  # Koleksi model Keras (.keras)
    ├── base_model.keras                  # Default model (17 MB)
    ├── best_model.keras                  # Model terbaik (40 MB)
    ├── callback_augmentation_model.keras # Model hasil training dengan augmentasi (40 MB)
    └── helmet_detection_model.keras      # Model deteksi helm (40 MB)
```

## Instalasi & Menjalankan Secara Lokal

### 1. Clone Repository

```bash
git clone https://github.com/notrizal/helmet-detection.git
cd helmet-detection
```

### 2. Buat Virtual Environment (Opsional, Direkomendasikan)

```bash
python -m venv venv
source venv/bin/activate  # Linux/macOS
# venv\Scripts\activate   # Windows
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Jalankan Aplikasi

**Mode Development (Flask):**

```bash
python app.py
```

Aplikasi akan berjalan di `http://localhost:5000`.

**Mode Production (Gunicorn, sesuai `Procfile`):**

```bash
gunicorn -w 1 -b 0.0.0.0:8080 app:app
```

Aplikasi akan berjalan di `http://localhost:8080`.

## Konfigurasi Environment Variable

Aplikasi mendukung beberapa *environment variable* opsional:

| Variabel | Default | Keterangan |
| --- | --- | --- |
| `MODEL_PATH` | `model/base_model.keras` | Path ke file model `.keras` yang digunakan saat startup |
| `UPLOAD_FOLDER` | `uploads` | Direktori upload yang dibuat otomatis saat startup |
| `MAX_CONTENT_LENGTH` | `16777216` (16 MB) | Batas ukuran maksimum *request* upload dalam byte |

Contoh mengganti model saat menjalankan aplikasi:

```bash
MODEL_PATH=model/best_model.keras python app.py
```

## Cara Penggunaan Web Interface

1. Buka `http://localhost:5000` di browser.
2. **Tab Upload Image**:
   - *Drag & drop* gambar (`png`, `jpg`, atau `jpeg`) ke area upload atau klik **Choose Image**.
   - Hasil prediksi (`WITH HELMET` / `WITHOUT HELMET`) dan persentase *confidence* akan tampil otomatis.
3. **Tab Live Camera**:
   - Klik **Start Camera** dan izinkan akses kamera di browser (memerlukan `localhost` atau HTTPS).
   - Klik **Capture & Analyze** untuk mengambil frame gambar dan memprediksinya.
   - Klik **Stop Camera** jika sudah selesai.

## Dokumentasi API

### 1. `GET /`
Menampilkan halaman antarmuka web (`templates/index.html`).

### 2. `GET /health`
Mengecek status kesehatan API dan apakah model berhasil dimuat.

**Contoh Response (`200 OK`):**

```json
{
  "status": "healthy",
  "model_status": "loaded",
  "message": "Helmet Detection API is running"
}
```

### 3. `POST /predict/upload`
Melakukan prediksi dari file gambar yang dikirim melalui `multipart/form-data`.

- **Form Field**: `file` (format yang diizinkan: `png`, `jpg`, `jpeg`)

**Contoh Request (`curl`):**

```bash
curl -X POST http://localhost:5000/predict/upload \
  -F "file=@contoh.jpg"
```

**Contoh Response (`200 OK`):**

```json
{
  "predicted_class": 1,
  "class_name": "with_helmet",
  "confidence": 98.45,
  "raw_prediction": 0.9845
}
```

### 4. `POST /predict/camera`
Melakukan prediksi dari gambar berformat *base64 data URL* (misalnya hasil `canvas.toDataURL()`).

- **Content-Type**: `application/json`
- **Body**:

```json
{
  "image": "data:image/jpeg;base64,/9j/4AAQSkZJRgABAQ..."
}
```

**Contoh Response (`200 OK`):**

```json
{
  "predicted_class": 0,
  "class_name": "without_helmet",
  "confidence": 94.12,
  "raw_prediction": 0.0588
}
```

### Format Error Response

Endpoint `/predict/upload` dan `/predict/camera` mengembalikan JSON `{"error": "..."}` dengan status:
- `400 Bad Request`: File tidak ada, tipe file tidak didukung, atau payload *base64* / gambar tidak valid.
- `500 Internal Server Error`: Model gagal dimuat atau terjadi error saat pemrosesan/prediksi.

## Deployment

Konfigurasi deployment menggunakan `Procfile`:

```text
web: gunicorn -w 1 -b 0.0.0.0:8080 app:app
```

URL deployment sebelumnya tercatat di `online.txt`:
- `https://helmet-detection-production.up.railway.app/`
