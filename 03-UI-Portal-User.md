# UI SPEC 03: Portal User (End-User/Pemohon)

**Platform Helpdesk Ticketing Enterprise - Flutter Web**

---

## Overview

Portal untuk end-user internal (karyawan) yang memerlukan support. UI intuitif, self-explanatory, minimal training.

**Persona**: Karyawan non-technical, akses occasional via browser  
**Goal**: Buat tiket mudah, track status, beri feedback

---

## 1. Home Dashboard

### 1.1. Layout
```
AppBar: [Logo] Home|Tiket|Buat|Bantuan [Theme][Avatar]

Hero (gradient, 240px):
  Selamat datang, [Nama User]
  Apa yang bisa kami bantu?
  [Buat Tiket][Lihat Tiket]

┌─ Recent Tickets ─┬─ Quick Stats ─┐
│ 5 terbaru        │ 3 Open         │
│ [Lihat Semua]    │ 1 Pending      │
└──────────────────┴────────────────┘

┌─ FAQ / KB Populer ──────────────┐
│ 5 artikel [Lihat Semua]         │
└──────────────────────────────────┘
```

### 1.2. Komponen

**Hero**: Gradient `primary-50`, 2 CTA buttons (Primary: Buat, Secondary: Lihat)

**Recent Tickets**: List 5 tiket, clickable → detail, Empty state: "Buat tiket pertama"

**Quick Stats**: 3 metrics (Open, Pending, Closed), large number + label

**FAQ**: 5 artikel populer dari BookStack API, clickable

### 1.3. States
- Loading: Skeleton untuk cards
- Empty: Ilustrasi + CTA
- Error: "Gagal memuat" + Retry

---

## 2. Buat Tiket Baru

### 2.1. Layout (2-Column Desktop)
```
Form (60%):                Panel Info (40%):
- Kategori*                - Estimasi SLA
- Sub-kategori*            - Tips Pengisian
- Judul* (suggestion KB)   - FAQ Terkait
- Deskripsi*
- Lampiran
- Prioritas (auto)
[Draft][Kirim]
```

### 2.2. Field Specs

**Kategori** (Dropdown, required):
- Data: API `/categories`
- On change: Load sub-kategori + update SLA
- Error: "Kategori wajib dipilih"

**Sub-kategori** (Dropdown, required, dependent):
- Disabled jika kategori kosong
- Placeholder: "Pilih kategori dahulu"

**Judul** (Text, 10-120 char, required):
- Debounce 500ms → API suggestion KB
- Show suggestion di bawah field (collapsible)
- Counter: "[80/120]"
- Error: "Min 10, max 120 karakter"

**Deskripsi** (Textarea, 20-5000 char, required):
- Auto-expand (min 120px, max 400px)
- Counter: "[320/5000]"
- Helper: "Semakin detail, semakin cepat"

**Lampiran** (Multi-file, optional, max 5×10MB):
- Accepted: jpg, png, pdf, doc, zip
- UI: Drag-drop area atau browse
- Preview: Thumbnail (image), icon+name (doc)
- Remove: X button per file
- Error: File type, size validation

**Prioritas** (Read-only, auto):
- Badge: P1-P4 dengan icon/color
- Logic: Backend calculate dari kategori + keywords
- Helper: "Ditentukan otomatis"

### 2.3. Panel Info

**Estimasi SLA**: Update saat kategori dipilih, format "4 Jam" human-readable

**Tips** (Collapsible): Best practice buat tiket

**FAQ Terkait**: Dynamic dari judul suggestion

### 2.4. Actions

**Simpan Draft**: Save tanpa validasi, toast "Draft disimpan", stay on page

**Kirim Tiket**: 
- Validate → Submit → Loading
- Success: Toast + navigate `/tickets/{id}`
- Error: Toast "Gagal" + highlight errors

### 2.5. States
- Validation: Inline (on blur) + global (on submit)
- Scroll to first error
- Loading: Button spinner "Mengirim..."

---

## 3. Daftar Tiket Saya

### 3.1. Layout
```
Header: Tiket Saya (156) [Buat +]

Filter: [All][Open][Pending][Resolved][Closed]
Search: [🔍 Cari...] Sort: [Terbaru▼]

Table/List:
ID | Judul | Kategori | Status | SLA | Updated

Pagination: [<] 1 2 3 ... 8 [>]
```

### 3.2. Filter & Sort

**Chips**: Status filter (single select), active = `primary-50` bg

**Search**: Debounce 500ms, search di ID/judul

**Sort**: Dropdown (Terbaru, Terlama, Prioritas)

### 3.3. Table (Desktop)

**Columns**: ID (100px), Judul (flex, truncate), Kategori (150px), Status (badge, 120px), SLA (icon, 80px), Updated (150px)

**Row**: Hover `grey-50`, clickable, SLA breached = border left red 3px

**SLA Icon**: ✓ (green met), ⚠ (amber risk), ✖ (red breached)

### 3.4. List (Mobile)
```
┌─────────────────────────────┐
│ [TICK-123][Badge][SLA]      │
│ Judul tiket...              │
│ Kategori | 2 jam lalu       │
└─────────────────────────────┘
```

### 3.5. States
- Loading: Skeleton 10 rows
- Empty (no tickets): Ilustrasi + "Buat tiket"
- Empty (no results): "Tidak ada hasil" + Reset
- Pagination: Max 7 pages, disable < > di edge

---

## 4. Detail Tiket (User View)

### 4.1. Layout
```
Header:
TICK-12345 [Status][Priority][SLA]
Judul Tiket
Created | Updated

Info Card (Collapsible):
Kategori, Prioritas, SLA detail, Agent, Deskripsi

Timeline:
[●] Event 1 - Actor - Time
[Lihat 5 lainnya ▼]

Komunikasi:
- Chat Transcript (bot, collapsible)
- Agent Reply (card)
- User Comment (card)
[+ Tambah Komentar]

CSAT (if Resolved):
Rating ⭐⭐⭐⭐⭐
[Komentar optional]
[Kirim Feedback][Buka Ulang]
```

### 4.2. Header
- Ticket ID: Monospace, copy icon
- Badges: Status, Priority, SLA (inline, 8px gap)
- Metadata: Created, Updated (relative time hover)

### 4.3. Info Card (Collapsible)
- Kategori breadcrumb, Prioritas icon, SLA detail (Response/Resolution), Agent, Lokasi, Pemohon
- Deskripsi: Max 200px height → [Lihat Selengkapnya]
- Lampiran: Thumbnail/icon, clickable

### 4.4. Timeline
- Vertical timeline, bullet colors (grey default, primary important, green resolved)
- Events: Created, Assigned, Status changed, Replied
- Default show 5, expand → 10 more

### 4.5. Komunikasi

**Chat Transcript** (collapsible):
- Bubble layout (left bot, right user)
- Timestamp per message

**Agent Reply** (card):
- Avatar, name, time
- Content (support basic formatting)
- Attachment download

**User Comment** (card):
- Blue background (`blue-50`)

**Add Comment** (button):
- Modal: Textarea + upload + [Batal][Kirim]
- Submit → Toast → Refresh

### 4.6. CSAT Section (Status = Resolved)

**UI**:
```
Bagaimana kepuasan Anda?
[⭐⭐⭐⭐⭐] (clickable stars)
[Textarea: Komentar tambahan (optional)]
[Kirim Feedback] [Buka Ulang Tiket]
```

**Behavior**:
- Rating: Click star → fill up to clicked (1-5)
- Required: Rating, Optional: Komentar (max 500 char)
- Submit: API POST `/tickets/{id}/csat` → Toast "Terima kasih" → Hide form → Show submitted rating (read-only)
- Buka Ulang: Modal "Jelaskan alasan" (required) → POST reopen → Status → Open → Toast

**After Closed**:
- Show rating yang sudah dikirim (read-only, no action)
- Text: "Terima kasih atas feedback Anda"

### 4.7. Actions (Bottom Sticky)

**Status = Open/In Progress**:
- [Tambah Komentar] (primary)
- [Tutup Tiket] (secondary) → Confirmation dialog

**Status = Resolved**:
- Show CSAT form

**Status = Closed**:
- No action, read-only

### 4.8. States
- Loading: Skeleton sections
- Error: "Tiket tidak ditemukan atau tidak ada akses"
- Realtime update: Toast "Tiket diupdate oleh agent" jika ada perubahan dari agent saat user view

---

**Next**: Lihat file 04-UI-Konsol-Agent.md untuk antarmuka agent lengkap.
