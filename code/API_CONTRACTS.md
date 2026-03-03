# API Contracts

> Standard Error/Response Handling. Menggunakan standar JSend-style untuk response yang gampang di-parse sama Frontend (React/Vue/Mobile).

## 1. Success Response (2xx)

Setiap request yang sukses **selalu** mengembalikan struktur JSON seperti ini:

```json
{
  "status": "success",
  "data": {
    "user": {
      "id": "usr_123",
      "name": "Diki",
      "email": "diki@example.com"
    }
  }
}
```

- `status`: Selalu `"success"`.
- `data`: Berisi payload sebenarnya. **Jangan** taruh data di luar `data` object.

### Pagination List

Kalau respond list yang ada pagination, formatnya:

```json
{
  "status": "success",
  "data": {
    "items": [
      { "id": "1", "name": "Item A" },
      { "id": "2", "name": "Item B" }
    ],
    "meta": {
      "page": 1,
      "limit": 10,
      "totalDocs": 50,
      "totalPages": 5,
      "hasNextPage": true,
      "hasPrevPage": false
    }
  }
}
```

## 2. Error Response (4xx, 5xx)

Setiap terjadi error (validasi, not found, server error), balas dengan struktur JSON di bawah ini. Frontend nggak perlu nebak-nebak tipe datanya.

```json
{
  "status": "error",
  "message": "Detail error message yang human-readable.",
  "code": "ERR_SPECIFIC_CODE",
  "errors": null
}
```

- `status`: Selalu `"error"`.
- `message`: Kalimat jelas yang bisa langsung dirender di Toast/Alert frontend.
- `code`: Custom error string (misal: `ERR_USER_NOT_FOUND`, `ERR_VALIDATION`). Berguna buat translation atau logic spesifik di FE.
- `errors`: Optional. Biasanya dipake untuk Zod/Joi validation map.

### Contoh Validation Error (400 Bad Request)

```json
{
  "status": "error",
  "message": "Validation failed",
  "code": "ERR_VALIDATION",
  "errors": [
    { "field": "email", "message": "Invalid email format" },
    { "field": "password", "message": "Must be at least 8 characters" }
  ]
}
```

## 3. Standard HTTP Status Codes

Biasakan pakai status code ini sesuai semantics REST:

- `200 OK`: Request sukses, data dikirim.
- `201 Created`: Sukses bikin resource baru (POST).
- `204 No Content`: Sukses delete/update tapi ga ada body balikan.
- `400 Bad Request`: Validation error, input salah.
- `401 Unauthorized`: Token expire, ga ada token, login gagal.
- `403 Forbidden`: User udah login, tapi ga punya akses ke resource ini (Role/Permission).
- `404 Not Found`: API Endpoint ga ada atau Data yang dicari ga eksis.
- `409 Conflict`: Data bentrok (Contoh: Email udah dipake).
- `500 Internal Server Error`: Ada yang crash di backend. Message jangan kasih trace database, ganti jadi "Something went wrong".
