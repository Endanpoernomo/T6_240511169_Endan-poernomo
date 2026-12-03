# LKP 4A — RESTful API Sederhana dengan Express

Proyek RESTful API sederhana berbasis Node.js dan Express.js dengan operasi CRUD menggunakan array _in-memory_.

## Cara Menjalankan

1. Instal dependensi: `npm install`
2. Jalankan server: `npm run dev`
3. Server aktif di `http://localhost:3000`

## Daftar Endpoint

| Method   | Endpoint         | Deskripsi                            | Request Body (JSON)                     |
| -------- | ---------------- | ------------------------------------ | --------------------------------------- |
| `GET`    | `/api/items`     | Mengambil semua data item            | -                                       |
| `GET`    | `/api/items/:id` | Mengambil detail item berdasarkan ID | -                                       |
| `POST`   | `/api/items`     | Menambahkan item baru                | `{"nama": "Keyboard", "harga": 300000}` |
| `PUT`    | `/api/items/:id` | Memperbarui data item berdasarkan ID | `{"harga": 7500000}`                    |
| `DELETE` | `/api/items/:id` | Menghapus item berdasarkan ID        | -                                       |
