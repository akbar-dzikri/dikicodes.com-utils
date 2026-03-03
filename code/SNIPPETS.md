# Snippets

> Boilerplate logic patterns yang sering kepake di frontend/backend. Tinggal copas aja biar ada standard yang jelas.

## 1. Global Fetcher (Axios Wrapper)

**Goal:** Centralized API client pakai Axios. Otomatis send auth token, handle refresh token, dan standarize error handling.

```typescript
// lib/apiClient.ts
import axios from "axios";

export const apiClient = axios.create({
  baseURL: process.env.NEXT_PUBLIC_API_URL || "http://localhost:3000/api",
  timeout: 10000,
  headers: {
    "Content-Type": "application/json",
  },
});

// Interceptor Request: inject token
apiClient.interceptors.request.use((config) => {
  // Ambil token (z.b. Zustand, LocalStorage, atau Cookies)
  const token = localStorage.getItem("token");
  if (token && config.headers) {
    config.headers.Authorization = `Bearer ${token}`;
  }
  return config;
});

// Interceptor Response: handle global errors
apiClient.interceptors.response.use(
  (response) => {
    // Kalau API pakai JSend format: return response.data.data
    // agar komponen langsung dapat payload aslinya
    return response.data;
  },
  (error) => {
    // Check 401 Unauthorized
    if (error.response?.status === 401) {
      // Force logout / redirect login logic
      console.error("Session expired");
      // window.location.href = '/login';
    }

    // Extract message dari backend biar seragam
    const errorMessage =
      error.response?.data?.message || "Something went wrong";
    return Promise.reject(new Error(errorMessage));
  },
);
```

### Usage (dengan React Query):

```typescript
// services/userService.ts
import { apiClient } from "@/lib/apiClient";

export const getUserProfile = async () => {
  const response = await apiClient.get("/users/me");
  return response.data; // ambil field "data" dari format JSend
};
```

---

## 2. Date Formatting (Date-fns)

**Goal:** Konsisten nampilin tanggal. Jangan pakai Native Date JS karena rentan bug timezone, pakai `date-fns` (lebih enteng dari moment).

```bash
npm install date-fns
```

```typescript
// lib/date.ts
import { format, formatDistanceToNow, isAfter, subDays } from "date-fns";
import { id } from "date-fns/locale"; // Lokal Indonesia (optional)

// Format standard: "12 Okt 2024"
export const formatDate = (date: string | Date | number) => {
  if (!date) return "-";
  return format(new Date(date), "dd MMM yyyy", { locale: id });
};

// Format detail: "12 Okt 2024, 14:30"
export const formatDateTime = (date: string | Date | number) => {
  if (!date) return "-";
  return format(new Date(date), "dd MMM yyyy, HH:mm", { locale: id });
};

// Relative date: "2 hari yang lalu"
export const timeAgo = (date: string | Date | number) => {
  if (!date) return "-";
  return formatDistanceToNow(new Date(date), { addSuffix: true, locale: id });
};
```

---

## 3. API Error Helper (Backend)

Biar konsisten balikan JSON response di Backend (Express / Next.js API Routes).

```typescript
// utils/response.ts

/**
 * Send Success Response (JSend format)
 */
export const sendSuccess = (res, data, statusCode = 200) => {
  return res.status(statusCode).json({
    status: "success",
    data,
  });
};

/**
 * Send Error Response (JSend format)
 */
export const sendError = (
  res,
  message,
  errorCode = "ERR_INTERNAL",
  statusCode = 500,
  errors = null,
) => {
  return res.status(statusCode).json({
    status: "error",
    message,
    code: errorCode,
    ...(errors && { errors }), // include errors array (e.g., dari Zod validation)
  });
};
```
