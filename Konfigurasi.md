# Pengenalan

Semua konfigurasi bisa di simpan di file `.env`. Untuk contoh file `.env` bisa dilihat di file `.env.example`.

Salin contoh file `.env`:

```
cp .env.example .env
```

Dan isi environment yg ditandai `xxx`, lebih detail baca sampai bawah...

# Debug Mode

* Environment `DEBUG` untuk menandai aplikasi sedang dalam mode pengembangan. Kamu bisa mengatur nilai apa saja, seperti `1`, `0`, `blabla` ke environment. Jika `DEBUG` tersedia maka akan dianggap aplikasi ini berjalan dalam mode pengembangan. Jika ingin menonaktifkan mode ini, unset saja environment `DEBUG`.

# Authentication

* Environment `ADMIN_USERNAME`: Email pengguna.
* Environment `ADMIN_PASSWORD`: Password pengguna (minimum 8 karakter).

Oleh bawaan, service ini mendukung 2 metode autentikasi. 

## 1. JSON Web Token (JWT)

Untuk mendapatkan JWT kamu bisa meminta ke titik akhir `/v1/auth/signin`.
Kirimkan `ADMIN_USERNAME` dan `ADMIN_PASSWORD` untuk mendapatkan akses token.

> Note
>
> Akses token JWT hanya bertahan 15 menit jika dalam mode `DEBUG`, jika dalam mode produksi token akan bertahan dalam 1 hari.

## 2. API Key


# MongoDB

# Redis

# Payment Gateways

## IPaymu

## Xendit

## Duitku