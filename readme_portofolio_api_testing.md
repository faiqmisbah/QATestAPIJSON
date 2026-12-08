# 🧪 REST API Testing Portfolio — JSONPlaceholder

Dokumentasi pengujian fungsional dan validasi penanganan error (*error handling*) pada REST API menggunakan **Postman** terhadap layanan publik [JSONPlaceholder](https://jsonplaceholder.typicode.com/). Proyek ini mencakup penyusunan skenario pengujian positif dan negatif, eksekusi *end-to-end* pada berbagai metode HTTP, dokumentasi contoh respons (*Saved Examples*), serta pelaporan *bug* terstruktur.

---

## 📋 Informasi Proyek

* **QA Tester:** Faiq Misbah Yazdi
* **Target Sistem (Base URL):** `https://jsonplaceholder.typicode.com`
* **Tools:** Postman (Collection v2.1), Google Sheets / Microsoft Excel
* **Tanggal Eksekusi:** 8 Desember 2026
* **Cakupan Modul:** `/posts`, `/comments`, `/users`, `/todos`

---

## 📊 Ringkasan Hasil Pengujian

Seluruh skenario pengujian dieksekusi dan dicatat secara sistematis dengan ringkasan metrik sebagai berikut:

| Metrik Pengujian | Hasil |
| :--- | :--- |
| **Total Test Case** | `14` Skenario (`10 Positive`, `4 Negative`) |
| **Status Eksekusi** | `14` Executed (`0 Not Run`) |
| **Passed** | `12` Test Case |
| **Failed** | `2` Test Case |
| **Pass Rate** | **85,7%** |
| **Rata-rata Response Time** | **370 ms** *(Batas SLA: `< 1000 ms`)* |
| **Total Bug Ditemukan** | `2` Bug (`BUG-001`, `BUG-002`) |

---

## 🔍 Rincian Test Case

Pengujian mencakup operasi dasar **CRUD** (*Create, Read, Update, Delete*), penggunaan *Query Parameters*, *Nested Endpoints*, serta validasi struktur *payload* dan penanganan kesalahan.

| ID | Modul | Skenario Pengujian | Tipe | Method | Endpoint | Expected Status | Actual Status | Response Time | Status | Bug ID |
| :--- | :--- | :--- | :---: | :---: | :--- | :---: | :---: | :---: | :---: | :---: |
| **API-001** | Posts | Ambil satu post yang valid | Positive | `GET` | `/posts/1` | `200` | `200` | 136 ms | **Pass** | - |
| **API-002** | Posts | Ambil post dengan ID tidak ada | Negative | `GET` | `/posts/9999` | `404` | `404` | 376 ms | **Pass** | - |
| **API-003** | Posts | Filter post berdasarkan `userId` | Positive | `GET` | `/posts?userId=1` | `200` | `200` | 120 ms | **Pass** | - |
| **API-004** | Posts | Buat post baru dengan body valid | Positive | `POST` | `/posts` | `201` | `201` | 814 ms | **Pass** | - |
| **API-005** | Posts | Buat post dengan body kosong (`{}`) | Negative | `POST` | `/posts` | `400` | `201` | 656 ms | **Fail** | `BUG-001` |
| **API-006** | Posts | Hapus post yang valid | Positive | `DELETE` | `/posts/1` | `200` | `200` | 322 ms | **Pass** | - |
| **API-007** | Posts | Ambil seluruh daftar post | Positive | `GET` | `/posts` | `200` | `200` | 31 ms | **Pass** | - |
| **API-008** | Posts | Update seluruh data post (`PUT`) | Positive | `PUT` | `/posts/1` | `200` | `200` | 269 ms | **Pass** | - |
| **API-009** | Posts | Update sebagian field post (`PATCH`) | Positive | `PATCH` | `/posts/1` | `200` | `200` | 724 ms | **Pass** | - |
| **API-010** | Posts | Update post yang tidak ada (`PUT`) | Negative | `PUT` | `/posts/9999` | `404` | `404` | 783 ms | **Pass** | - |
| **API-011** | Comments | Ambil komentar pada post tertentu (Nested) | Positive | `GET` | `/posts/1/comments` | `200` | `200` | 70 ms | **Pass** | - |
| **API-012** | Users | Ambil profil user beserta nested object | Positive | `GET` | `/users/1` | `200` | `200` | 81 ms | **Pass** | - |
| **API-013** | Todos | Filter todos dengan kombinasi 2 query params | Positive | `GET` | `/todos?userId=1&completed=false` | `200` | `200` | 81 ms | **Pass** | - |
| **API-014** | Posts | Kirim request dengan format JSON rusak | Negative | `POST` | `/posts` | `400` | `500` | 841 ms | **Fail** | `BUG-002` |

---

## 🐞 Ringkasan Temuan Bug (*Defect Report*)

Selama pengujian negatif (*negative testing*), ditemukan dua kelemahan pada validasi *input* dan penanganan *exception* di sisi server:

### 1. `BUG-001` — Endpoint `POST /posts` menerima request body kosong tanpa validasi
* **Test Case Terkait:** `API-005`
* **Severity / Priority:** Medium / Medium
* **Langkah Reproduksi:**
  1. Kirim request `POST` ke `https://jsonplaceholder.typicode.com/posts`.
  2. Set header `Content-Type: application/json` dan kirim body kosong `{}`.
* **Expected Result:** Server menolak permintaan dan mengembalikan status `400 Bad Request` dengan pesan kesalahan validasi *field* wajib (`title`, `body`, `userId`).
* **Actual Result:** Server tetap memproses permintaan dan mengembalikan `201 Created` dengan respons `{"id": 101}`.
* **Dampak:** Berpotensi menyebabkan masuknya data kosong (*corrupt/incomplete records*) ke dalam basis data jika diterapkan pada sistem produksi.

### 2. `BUG-002` — Unhandled `SyntaxError` dan kebocoran *stack trace* pada *malformed JSON*
* **Test Case Terkait:** `API-014`
* **Severity / Priority:** High / High
* **Langkah Reproduksi:**
  1. Kirim request `POST` ke `https://jsonplaceholder.typicode.com/posts`.
  2. Kirim payload JSON dengan sintaks tidak lengkap: `{"title": "Tanpa kurung tutup"`.
* **Expected Result:** Server menangani kesalahan parsing JSON secara aman (*graceful error handling*) dengan status `400 Bad Request` dalam format JSON.
* **Actual Result:** Server mengalami *unhandled exception* (`SyntaxError` pada `JSON.parse`) dan mengembalikan status `500 Internal Server Error` beserta *stack trace* direktori internal server (`/app/node_modules/body-parser/...`) dalam format HTML.
* **Dampak:** Menimbulkan risiko keamanan (*Information Disclosure*) karena struktur jalur direktori dan teknologi *backend* terekspos ke publik.

---

## 📁 Struktur Artefak Repositori

```text
├── README.md                                        # Dokumentasi ringkasan dan laporan hasil pengujian
├── API_Testing.xlsx                                 # Dokumen lengkap Test Case, Bug Report, & Metrik QA
└── JSONPlaceholder_API_Testing.postman_collection.json  # Koleksi Postman (14 requests + Saved Examples)
```

---

## 🚀 Cara Menjalankan Koleksi Postman

1. Unduh file `JSONPlaceholder_API_Testing.postman_collection.json` dari repositori ini.
2. Buka aplikasi **Postman**, klik tombol **Import** di pojok kiri atas, lalu pilih file `.json` tersebut.
3. Setelah koleksi **JSONPlaceholder API Testing** muncul di sidebar kiri:
   * Buka masing-masing request (`API-001` s.d. `API-014`) untuk melihat konfigurasi *endpoint*, *body*, dan **Saved Examples** hasil pengujian.
   * Klik **Send** pada request yang diinginkan untuk menjalankan pengujian ulang secara langsung (*live*).