# RFR-Sugar-Price

* [English](#english)
* [Bahasa Indonesia](#bahasa-indonesia)

---

## English

This repository contains the code for sugar price prediction.

### Screenshots

#### Homepage
Public sugar price prediction view featuring a Local/Premium sugar toggle, forecast summary metrics, province selector, and historical vs. forecast price chart.

![Homepage with dark and light theme split](screenshot/Homepage.png)

#### Dashboard
Admin dashboard for managing datasets, triggering model retraining, and viewing prediction results by province.

![Dashboard with dark and light theme split](screenshot/Dashboard.png)

#### Dashboard Evaluation
Model evaluation tab displaying the Train/Validation/Test split ratio, RMSE and MAPE metrics, and an actual vs. predicted price comparison chart.

![Dashboard Evaluation with dark and light theme split](screenshot/Dasboard%20Evalulation.png)

### Project Structure

*   **`rfr-sp-notebook/`**: Contains Jupyter notebooks (`.ipynb`) for data exploration, model training, and analysis.
*   **`rfr-sp-web/`**: Contains the source code for the prediction website/web application. It is a Django project with the following main apps:
    *   **`rfr_model/`**: Handles the machine learning model (Random Forest Regressor) integration and prediction logic.
    *   **`sugar/`**: The main Django app containing the core web functionality, views, and user interface logic.
    *   **`theme/`**: The Tailwind CSS application that manages the frontend styling and assets.

### Development Setup

This project uses [`uv`](https://github.com/astral-sh/uv) for fast Python package resolution and virtual environment management.

#### Environment setup

1.  Make sure you have `uv` installed.
2.  The virtual environment is managed entirely by `uv`. You can activate the existing virtual environment or let `uv` handle it.

If you need to install dependencies or sync the environment:

```bash
uv sync
```

#### Running the Web Application

To start the web development mode, navigate into the `rfr-sp-web/` directory and run the Tailwind server:

```bash
cd rfr-sp-web/
python manage.py tailwind dev
```
*(Make sure your virtual environment is active, or use `uv run python manage.py tailwind dev`)*

#### Running Background Tasks (Queue)

To run the queue for background processes:

```bash
cd rfr-sp-web/
python manage.py qcluster
```
*(As above, ensure the virtual environment is active or use `uv run python manage.py qcluster`)*

---

## Bahasa Indonesia

Repositori ini berisi kode untuk prediksi harga gula.

### Tangkapan Layar

#### Halaman Utama (Homepage)
Tampilan publik prediksi harga gula yang dilengkapi pilihan jenis gula Lokal/Premium, ringkasan hasil prediksi, pemilih provinsi, serta grafik perbandingan harga historis dan prediksi.

![Halaman Utama dengan tema gelap dan terang](screenshot/Homepage.png)

#### Dashboard
Halaman dashboard untuk mengelola dataset, melatih ulang (*retrain*) model, dan melihat hasil prediksi per provinsi.

![Dashboard with dark and light theme split](screenshot/Dashboard.png)

#### Evaluasi Model (Dashboard Evaluation)
Tab evaluasi model yang menampilkan rasio pembagian data Train/Val/Test, metrik RMSE dan MAPE, serta grafik perbandingan harga aktual dan prediksi.

![Evaluasi Model dengan tema gelap dan terang](screenshot/Dasboard%20Evalulation.png)

### Struktur Proyek

*   **`rfr-sp-notebook/`**: Berisi file Jupyter notebook (`.ipynb`) untuk eksplorasi data, pelatihan model, dan analisis.
*   **`rfr-sp-web/`**: Berisi kode sumber untuk situs web / aplikasi web prediksi. Direktori ini adalah proyek Django yang mencakup aplikasi utama berikut:
    *   **`rfr_model/`**: Menangani integrasi model *machine learning* (Random Forest Regressor) dan logika prediksi.
    *   **`sugar/`**: Aplikasi utama Django yang berisi fungsionalitas web inti, *views*, dan logika antarmuka pengguna.
    *   **`theme/`**: Aplikasi Tailwind CSS yang mengatur *styling* dan aset *frontend*.

### Persiapan Pengembangan (Development Setup)

Proyek ini menggunakan [`uv`](https://github.com/astral-sh/uv) untuk resolusi paket Python yang cepat dan manajemen virtual environment.

#### Pengaturan Environment

1.  Pastikan Anda telah menginstal `uv`.
2.  Virtual environment dikelola sepenuhnya oleh `uv`. Anda dapat mengaktifkan virtual environment yang sudah ada atau membiarkan `uv` menanganinya.

Jika Anda perlu menginstal dependensi atau menyinkronkan environment:

```bash
uv sync
```

#### Menjalankan Aplikasi Web

Untuk memulai mode pengembangan web, arahkan terminal ke dalam direktori `rfr-sp-web/` dan jalankan server Tailwind:

```bash
cd rfr-sp-web/
python manage.py tailwind dev
```
*(Pastikan virtual environment Anda sudah aktif, atau gunakan `uv run python manage.py tailwind dev`)*

#### Menjalankan Background Task (Queue)

Untuk menjalankan antrean (queue) untuk proses di latar belakang:

```bash
cd rfr-sp-web/
python manage.py qcluster
```
*(Sama seperti sebelumnya, pastikan virtual environment aktif atau gunakan `uv run python manage.py qcluster`)*
