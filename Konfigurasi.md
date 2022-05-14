# Pengenalan

Semua konfigurasi bisa di simpan di file `.env`. Untuk contoh file `.env` bisa dilihat di file `.env.example`.

Salin contoh file `.env`:

```
cp .env.example .env
```

Dan isi environment yg ditandai `xxx`, lebih detail baca sampai bawah...

# Debug Mode

* Environment `DEBUG` untuk menandai aplikasi sedang dalam mode pengembangan. Untuk mengaktifkan mode `DEBUG` atur saja ke `1`, selain nilai itu akan dianggap salah alias dalam mode produksi.

# Authentication

* Environment `ADMIN_USERNAME`: Email pengguna.
* Environment `ADMIN_PASSWORD`: Password pengguna (minimum 8 karakter).
* Environment `JWT_SECRET_KEY`: Secret key untuk JWT. (minimum 30 karakter)


# MongoDB

# Redis

# Payment Gateways

## IPaymu

## Xendit

## Duitku