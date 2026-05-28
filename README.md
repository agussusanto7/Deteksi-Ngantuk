# Deteksi Ngantuk (Drowsiness Detection)

Aplikasi desktop sederhana untuk mendeteksi mata tertutup dan menguap menggunakan webcam. Ketika terindikasi mengantuk, aplikasi memutar alarm suara.

## Prasyarat

- **Python 3.11** (direkomendasikan)
- Webcam aktif

## Instalasi

1. Buat virtual environment:

```powershell
py -3.11 -m venv .venv
.\.venv\Scripts\Activate.ps1
```

2. Install dependensi:

```powershell
pip install -r requirements.txt
```

## Menjalankan Aplikasi

```powershell
python main.py
```

Saat berjalan, sebuah jendela video akan muncul.

**Kontrol:**
- Tekan **R** untuk menghentikan alarm.
- Tekan **Q** untuk keluar.

## Struktur Berkas Penting

- `main.py` — kode utama deteksi mata/mulut.
- `requirements.txt` — daftar dependensi Python.
- `assets/audio/Alarm.mp3` — file suara alarm (harus ada).

## Pengembangan

Beberapa nilai ambang dapat disesuaikan langsung di `main.py`, misalnya:

- `drowsy_frames > 20` — jumlah frame sebelum dianggap mengantuk.
- `max_mouth` dan perbandingan `max_mouth / 1.5` — sensitivitas deteksi menguap.

Jika Anda menambahkan model/algoritma baru, pastikan:
- tetap menggunakan `requirements.txt` untuk dependensi,
- file asset (audio/gambar) disimpan di folder `assets`.

## Troubleshooting

- **Webcam tidak terbaca:** pastikan tidak ada aplikasi lain yang sedang menggunakan webcam.
- **Alarm tidak berbunyi:** pastikan file `assets/audio/Alarm.mp3` ada dan dapat dibuka.
