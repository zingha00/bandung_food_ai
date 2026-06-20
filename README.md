# Bandung Food AI 🍜

Chatbot rekomendasi kuliner Bandung berbasis AI Agent — tugas mata kuliah Pengantar Kecerdasan Buatan, Universitas Widyatama.

## Stack

- **Frontend**: HTML, Tailwind CSS, Vanilla JavaScript
- **Orchestrator**: [n8n](https://n8n.io) (Webhook → AI Agent → Format Response)
- **LLM**: Google Gemini (`gemini-2.5-flash`)
- **Data Sumber**: Google Sheets (data restoran)
- **Database**: Supabase / PostgreSQL (riwayat chat & foto restoran)

## Struktur Folder

```
bandung-food-ai/
├── frontend/
│   ├── index.html
│   ├── css/style.css
│   └── js/
│       ├── app.js          # Controller utama (navigasi, history, top rated)
│       ├── chat.js         # Logic chat & render card restoran
│       ├── data.js         # Konfigurasi (webhook URL, session ID)
│       ├── saved.js        # Fitur simpan restoran favorit
│       └── supabase.js     # Client Supabase (chat history, foto, top rated)
├── n8n/
│   └── workflow.json       # Export workflow n8n (5 node: Webhook → AI Agent → Respond)
├── docs/
│   └── system-prompt.md    # System prompt AI Agent (lengkap)
└── README.md
```

## Setup

### 1. Konfigurasi Supabase

Buat project baru di [supabase.com](https://supabase.com), lalu jalankan SQL berikut di **SQL Editor** untuk membuat tabel:

```sql
create table chat_history (
  id bigint generated always as identity primary key,
  session_id text not null,
  title text,
  messages jsonb,
  created_at timestamptz default now(),
  update_at timestamptz default now()
);

create table restaurants (
  id bigint generated always as identity primary key,
  nama text not null,
  kategori text,
  area text,
  alamat text,
  harga_min integer,
  harga_max integer,
  rating numeric(2,1),
  jam_buka text,
  deskripsi text,
  foto_url text,
  catatan text
);
```

### 2. Isi kredensial Supabase

**Jangan hardcode API key langsung di file yang di-commit ke Git.** Buka `frontend/js/supabase.js`, dan isi dua baris ini dengan kredensial dari **Supabase Dashboard → Settings → API**:

```javascript
const SUPABASE_URL = 'GANTI_DENGAN_URL_SUPABASE_ANDA';
const SUPABASE_KEY = 'GANTI_DENGAN_ANON_KEY_ANDA';
```

> **Catatan keamanan**: Key di atas adalah `anon` (public) key yang memang didesain untuk dipakai di sisi frontend/browser — bukan secret key. Keamanan data sebenarnya diatur lewat **Row Level Security (RLS)** di Supabase, bukan dengan menyembunyikan key ini. Tetap disarankan tidak commit key asli ke repo publik sebagai praktik baik; gunakan file `.env` atau ganti manual sebelum demo jika diperlukan.

### 3. Setup n8n

1. Import `n8n/workflow.json` ke instance n8n Anda (cloud atau self-hosted).
2. Hubungkan credential Google Gemini API, Google Sheets, dan Supabase secara manual (tidak ikut ter-export karena alasan keamanan).
3. Copy **Production Webhook URL** dari node Webhook.
4. Paste URL tersebut ke `frontend/js/data.js`:

```javascript
const CONFIG = {
  WEBHOOK_URL: 'GANTI_DENGAN_URL_WEBHOOK_N8N_ANDA',
  SESSION_ID: 'session_' + Math.random().toString(36).substr(2, 9),
};
```

### 4. Jalankan Frontend

Buka `frontend/index.html` langsung di browser, atau serve dengan live server (VS Code extension "Live Server" direkomendasikan untuk menghindari masalah CORS).

## Arsitektur Singkat

```
Website → n8n (Webhook → Code → AI Agent → Format Response → Respond to Webhook)
                              ↓
                    Gemini + Simple Memory + Google Sheets (tool)
                              ↓
                         Supabase (riwayat chat & foto)
```

AI Agent menggunakan system prompt dengan aturan ketat: **wajib memanggil tool Google Sheets** sebelum menyebut nama restoran apa pun, untuk mencegah AI mengarang data (hallucination). Detail lengkap di `docs/system-prompt.md`.

## Tim

Proyek kelompok — Universitas Widyatama, Program Studi Sistem Informasi.
