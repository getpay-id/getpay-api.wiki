# Pengenalan

Semua konfigurasi bisa di simpan di file `.env`. Untuk contoh file `.env` bisa dilihat di file `.env.example`.

Salin contoh file `.env`:

```
cp .env.example .env
```

Dan isi environment yg ditandai `xxx`, lebih detail baca sampai bawah...

# Debug Mode

* `DEBUG` untuk menandai aplikasi sedang dalam mode pengembangan. Untuk mengaktifkan mode `DEBUG` atur saja ke `1`, selain nilai itu akan dianggap salah alias dalam mode produksi.

# Authentication

* `ADMIN_USERNAME`: Email pengguna.
* `ADMIN_PASSWORD`: Password pengguna (minimum 8 karakter).
* `JWT_SECRET_KEY`: Secret key untuk JWT. (minimum 30 karakter)

# Payment Gateways

## IPaymu

* `IPAYMU_URL`: Base URL API ipaymu. (default https://sandbox.ipaymu.com)
* `IPAYMU_VIRTUAL_ACCOUNT`: VA Account (Dapatkan di dashboard ipaymu.com)
* `IPAYMU_API_KEY`: API Key (Dapatkan di dashboard ipaymu.com)
* `IPAYMU_CALLBACK_URL`: Callback url (default http://domain.com/callback/ipaymu)

## Xendit

* `XENDIT_API_KEY`: API Key xendit dengan permission seperti gambar dibawah:

<img width="601" alt="image" src="https://user-images.githubusercontent.com/37798612/168964847-098145ee-ef0b-4dca-8996-a97ce19fee00.png">

* `XENDIT_SECRET_KEY`: Untuk verifikasi http request yg berasal dari xendit. a.k.a Callback verification token (lihat gambar)

<img width="847" alt="image" src="https://user-images.githubusercontent.com/37798612/168965089-b53b697c-ec46-4c12-84c6-0b2ea4e0fad0.png">

* `XENDIT_QRCODE_CALLBACK_URL`: Endpoint untuk menangani pembayaran dengan metode QRIS. (default: http://domain.com/callback/xendit/qr)

## Duitku

* `DUITKU_URL`: Base URL API (default https://sandbox.duitku.com)
* `DUITKU_API_KEY`: API Key proyek.
* `DUITKU_MERCHANT_CODE`: Kode merchant.
