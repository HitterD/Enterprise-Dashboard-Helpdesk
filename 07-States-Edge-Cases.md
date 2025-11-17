# UI SPEC 07: States, Feedback & UX Edge Cases

**Platform Helpdesk Ticketing Enterprise - Flutter Web**

---

## Overview

Dokumen ini mendefinisikan pattern global untuk handling states, feedback mechanisms, dan edge cases di seluruh aplikasi.

**Goal**: Consistency dalam user feedback, error handling, dan edge case management

---

## 1. Loading States

### 1.1. Loading Pattern Hierarchy

**Guideline**: Pilih loading pattern berdasarkan durasi dan context:

| Duration | Pattern | Use Case |
|----------|---------|----------|
| < 300ms | No indicator | Instant, tidak perlu feedback |
| 300ms - 3s | Skeleton screen | Page load, list load |
| > 3s | Skeleton + Progress | Large data, file upload |
| Long running | Progress + Cancel | Import/export, batch operations |

### 1.2. Skeleton Screen (Preferred untuk List/Table)

**Rationale**: Lebih baik dari spinner karena:
- User tetap lihat layout structure
- Perceived performance lebih cepat
- Tidak jarring/disruptive

**Implementation**:
```
┌─ Skeleton List Item ────────────────────────┐
│ ▯▯▯▯▯▯▯▯ ▯▯▯ ▯▯▯▯▯                        │
│ ▯▯▯▯▯▯▯▯▯▯▯▯▯▯▯▯ ▯▯▯▯                     │
│ (Shimmer animation, grey bars varying width)│
└──────────────────────────────────────────────┘
```

**When to Use**:
- Initial page load (home dashboard, inbox, list tiket)
- Table data fetch
- Card content load

**Animation**: Shimmer effect (gradient sweep left-to-right, 1.5s duration, infinite)

### 1.3. Spinner (untuk Action Feedback)

**When to Use**:
- Button submit (inside button, replace text)
- Inline action (assign, status change)
- Modal content load

**Variants**:
- Small: 16px (inline, button)
- Medium: 24px (modal center)
- Large: 48px (full page initial load, rare)

**Color**: Inherit dari context (primary color untuk primary button, grey untuk secondary)

### 1.4. Progress Bar (untuk Long Operations)

**When to Use**:
- File upload (show % progress)
- Export data generation
- Bulk operations

**UI**:
```
┌─ Uploading File ────────────────────────────┐
│ document.pdf (2.3 MB)                       │
│ ████████████░░░░░░░░░░ 60%                 │
│ 1.4 MB / 2.3 MB                             │
│ [Cancel]                                    │
└──────────────────────────────────────────────┘
```

**Behavior**:
- Show percentage (0-100%)
- Show bytes uploaded / total
- Allow cancel (if applicable)

### 1.5. Global Loading Overlay (Avoid)

**When to Use**: Only for critical operations that must block entire UI (rare, e.g., logout, session refresh)

**UI**: Full-screen overlay dengan spinner center + text "Processing..."

**Warning**: Overuse = bad UX, prefer skeleton atau inline loading

---

## 2. Empty States

### 2.1. Empty State Pattern

**Goal**: Educate user apa yang harus dilakukan, bukan hanya "No data"

**Structure**:
```
┌──────────────────────────────┐
│    [Ilustrasi/Icon]          │
│    Primary Message           │
│    Secondary explanation     │
│    [Primary CTA]             │
└──────────────────────────────┘
```

### 2.2. Empty State Variations

**No Data Yet** (User belum buat konten):
```
┌──────────────────────────────┐
│    📋                        │
│    Belum Ada Tiket           │
│    Buat tiket pertama untuk  │
│    mendapatkan bantuan       │
│    [Buat Tiket Baru]         │
└──────────────────────────────┘
```

**No Results** (Filter/search tidak ada hasil):
```
┌──────────────────────────────┐
│    🔍                        │
│    Tidak Ada Hasil           │
│    Coba ubah filter atau     │
│    kata kunci pencarian      │
│    [Reset Filter]            │
└──────────────────────────────┘
```

**Success Empty** (Inbox kosong karena semua resolved):
```
┌──────────────────────────────┐
│    🎉                        │
│    Inbox Kosong              │
│    Great job! Semua tiket    │
│    sudah ditangani           │
│    (No CTA needed)           │
└──────────────────────────────┘
```

**Permission Denied**:
```
┌──────────────────────────────┐
│    🔒                        │
│    Akses Ditolak             │
│    Anda tidak memiliki izin  │
│    untuk melihat data ini    │
│    [Kembali ke Home]         │
└──────────────────────────────┘
```

### 2.3. Microcopy Guidelines

**Primary Message**: Short (2-4 words), describes state clearly

**Secondary**: Explain why empty + what user can do (max 2 sentences)

**CTA**: Action-oriented, specific ("Buat Tiket" bukan "Continue")

---

## 3. Error States

### 3.1. Error Severity Levels

| Level | Color | Icon | Pattern |
|-------|-------|------|---------|
| **Info** | Blue | ℹ️ | Banner (dismissible) |
| **Warning** | Amber | ⚠️ | Banner/inline (persistent) |
| **Error** | Red | ✖️ | Modal/banner (action required) |
| **Critical** | Red | 🚫 | Full-page (blocks interaction) |

### 3.2. Inline Error (Form Field)

**Pattern**: Error message di bawah field, border red, icon

**UI**:
```
[Input field with red border]
✖️ Email wajib diisi
```

**Trigger**: On blur (leave field) atau on submit

**Clear**: Saat user mulai ketik (remove error immediately)

### 3.3. Toast Error (Transient)

**When**: API error, network error, non-blocking failure

**UI**:
```
┌─ Toast (Bottom Center) ──────┐
│ ✖️ Gagal menyimpan data      │
│ Silakan coba lagi            │
│ [Retry] [Dismiss]            │
└──────────────────────────────┘
```

**Duration**: 6 seconds (with action) atau 4 seconds (no action)

**Action**: Optional [Retry] button untuk re-attempt

### 3.4. Banner Error (Persistent)

**When**: System-wide issue (service down, maintenance)

**UI**:
```
┌─ Banner (Top, Full Width, Red BG) ────────────────────────┐
│ ⚠️ Sistem sedang mengalami gangguan. Beberapa fitur      │
│ mungkin tidak tersedia. [Dismiss] [Learn More]           │
└───────────────────────────────────────────────────────────┘
```

**Position**: Top of page, below AppBar, sticky

**Dismissible**: X button (save dismissed state, jangan show lagi untuk session ini)

### 3.5. Modal Error (Blocking Action)

**When**: Critical error yang perlu user action (session expired, permission denied)

**UI**:
```
┌─ Error ──────────────────────────────────┐
│ ✖️ Sesi Anda Telah Berakhir              │
│                                          │
│ Silakan login kembali untuk melanjutkan │
│                                          │
│ [Login Kembali]                          │
└──────────────────────────────────────────┘
```

**Modal**: Cannot dismiss without action (no X button atau click outside)

**CTA**: Clear action untuk resolve issue

### 3.6. Full-Page Error (Critical Failure)

**When**: 404, 500, Fatal error, App crash

**UI**:
```
┌──────────────────────────────────────────┐
│              ⚠️                          │
│         Terjadi Kesalahan                │
│                                          │
│ Maaf, halaman ini tidak dapat dimuat.   │
│ Kode error: 500 Internal Server Error   │
│                                          │
│ [Kembali ke Home] [Reload Page]          │
│ [Report Issue]                           │
└──────────────────────────────────────────┘
```

**Error Code**: Show untuk debugging (user bisa screenshot + report)

**Actions**: Navigate home, reload, or report

### 3.7. Error Messages Examples

**Network Error**:
- "Koneksi terputus. Periksa jaringan Anda dan coba lagi."

**Validation Error**:
- "Email wajib diisi"
- "Judul minimal 10 karakter"
- "File terlalu besar (maksimal 10 MB)"

**Permission Error**:
- "Anda tidak memiliki izin untuk melakukan aksi ini"
- "Hubungi administrator untuk akses"

**Server Error**:
- "Terjadi kesalahan server. Tim kami sudah diberitahu."
- "Silakan coba lagi dalam beberapa menit"

**Not Found**:
- "Tiket tidak ditemukan"
- "Halaman yang Anda cari tidak ada"

**Conflict Error**:
- "Data sudah diubah oleh user lain. Refresh untuk melihat perubahan terbaru."

---

## 4. Success States & Feedback

### 4.1. Toast Success (Confirmation)

**When**: Action berhasil (save, submit, delete)

**UI**:
```
┌─ Toast (Green) ──────────────┐
│ ✓ Tiket berhasil dibuat      │
│ TICK-12345                   │
└──────────────────────────────┘
```

**Duration**: 3 seconds (auto-dismiss)

**Content**: Short confirmation + relevant detail (ID, name)

### 4.2. Inline Success (Form)

**When**: Form submission success (alternative to redirect)

**UI**: Green banner di atas form dengan checkmark + message

### 4.3. Modal Success (Important Milestone)

**When**: Critical action completed (account created, major setting changed)

**UI**: Modal dengan illustration + message + CTA to next step

### 4.4. Optimistic UI (Instant Feedback)

**Pattern**: Update UI immediately (assume success), rollback jika gagal

**Use Case**:
- Like/unlike, favorite
- Toggle switch (settings)
- Inline edit (jika lightweight)

**Behavior**:
- Click → UI update instantly
- API call background
- If fail → Rollback + show error toast

---

## 5. Confirmation Dialogs

### 5.1. Confirmation Pattern

**When**: Destructive action atau irreversible change

**UI**:
```
┌─ Konfirmasi ─────────────────────────────┐
│ Apakah Anda yakin ingin menghapus        │
│ kategori "Network"?                      │
│                                          │
│ Tindakan ini tidak dapat dibatalkan.    │
│ (15 tiket akan di-reassign)              │
│                                          │
│ [Batal] [Hapus]                          │
│  Ghost   Danger                          │
└──────────────────────────────────────────┘
```

**Content**:
- Clear question: "Apakah Anda yakin...?"
- Impact statement: "Tindakan ini tidak dapat dibatalkan"
- Context: Show affected items (e.g., "15 tiket")

**Buttons**:
- Cancel (secondary/ghost): Left
- Confirm (danger if destructive, primary otherwise): Right
- Focus default: Cancel (safe choice)

### 5.2. High-Risk Confirmation (Type to Confirm)

**When**: Critical destructive action (delete all data, delete account)

**UI**:
```
┌─ Hapus Kategori ─────────────────────────┐
│ Ketik nama kategori untuk konfirmasi:    │
│                                          │
│ [Input: __________]                      │
│ Expected: "Network"                      │
│                                          │
│ [Batal] [Hapus] (disabled until match)  │
└──────────────────────────────────────────┘
```

**Validation**: Confirm button disabled until input match (case-insensitive)

---

## 6. Realtime Updates & Conflict Resolution

### 6.1. New Data Available (Realtime)

**Scenario**: User viewing list, new item added (e.g., new ticket di inbox)

**Pattern**: 
- Item slide in from top dengan highlight animation (3s)
- Badge counter update
- Optional toast: "1 tiket baru masuk [Scroll to Top]"

### 6.2. Data Updated (Concurrent Edit)

**Scenario**: Agent A view tiket, Agent B update status, A belum refresh

**Pattern**:
```
┌─ Toast (Amber) ──────────────────────────┐
│ ⚠️ Tiket diupdate oleh Agent B           │
│ [Refresh] untuk melihat perubahan        │
│ atau [Continue Editing]                  │
└──────────────────────────────────────────┘
```

**Options**:
- [Refresh]: Reload data (discard unsaved changes)
- [Continue]: Keep editing (risk overwrite)

**Best Practice**: Jika user punya unsaved changes → Show diff modal (before/after) + merge option

### 6.3. Offline Detection

**Scenario**: Network connection lost

**Pattern**:
```
┌─ Banner (Top, Red) ──────────────────────┐
│ 🚫 Koneksi terputus                      │
│ Perubahan tidak akan tersimpan           │
└──────────────────────────────────────────┘
```

**Behavior**:
- Disable submit buttons
- Show banner immediately
- Auto-hide saat connection restored + toast "Koneksi kembali"

**Optional**: Queue actions locally, sync saat online (advanced, bisa phase 2)

---

## 7. Pagination & Infinite Scroll

### 7.1. Pagination (Desktop Table)

**Pattern**: Traditional pagination dengan page numbers

**UI**:
```
Showing 1-20 of 156  [<] 1 2 3 ... 8 [>]
```

**Behavior**:
- Max 7 page numbers visible (truncate dengan ...)
- Current page: Bold, `primary-600`
- Click page → Scroll to top + load data
- Disable [<] jika page 1, [>] jika last page

**When to Use**: Desktop table view, known total count

### 7.2. Infinite Scroll (Mobile List)

**Pattern**: Auto-load next batch saat scroll near bottom

**Trigger**: Scroll position > 80% of total height

**UI**: Spinner di bottom list "Memuat lebih banyak..."

**End State**: "Semua data sudah ditampilkan" (text, grey, center)

**When to Use**: Mobile list, feed-like UI, unknown total count

**Edge Case**: Rapid scroll → Prevent duplicate API calls (debounce/throttle)

---

## 8. Session & Authentication

### 8.1. Session Timeout

**Scenario**: JWT expired (e.g., after 8 hours idle)

**Detection**: API return 401 Unauthorized

**Pattern**:
```
┌─ Sesi Berakhir ──────────────────────────┐
│ Sesi Anda telah berakhir karena          │
│ tidak ada aktivitas.                     │
│                                          │
│ Silakan login kembali untuk melanjutkan │
│                                          │
│ [Login Kembali]                          │
└──────────────────────────────────────────┘
```

**Action**: 
- [Login] → Redirect ke Keycloak SSO login
- After auth → Redirect back to current URL (deep link)

### 8.2. Session Expiry Warning (Optional)

**Pattern**: Show warning 5 min before expiry

**UI**: Toast "Sesi akan berakhir dalam 5 menit. [Extend Session]"

**Action**: [Extend] → Refresh JWT via API call

### 8.3. Force Logout (Security)

**Scenario**: Admin force logout user (suspicious activity, policy change)

**Pattern**: Same as timeout, but message "Anda telah dilogout oleh administrator"

---

## 9. File Upload States

### 9.1. Upload Progress

**UI**:
```
┌─ Uploading ──────────────────────────────┐
│ document.pdf                             │
│ ████████████░░░░░░░░ 60% (1.4/2.3 MB)   │
│ [Cancel]                                 │
└──────────────────────────────────────────┘
```

**States**: Idle → Uploading → Success/Error

### 9.2. Upload Success

**UI**: Checkmark icon + filename + size

**Action**: [Remove] button (X icon) untuk delete file

### 9.3. Upload Error

**UI**: X icon + error message "Gagal upload (network error)" + [Retry]

**Common Errors**:
- File too large: "File melebihi batas 10 MB"
- Invalid type: "Tipe file tidak didukung"
- Network: "Koneksi terputus, coba lagi"

### 9.4. Multiple File Upload

**UI**: List dengan progress per file

**Behavior**: Upload parallel (max 3 concurrent), queue sisanya

---

## 10. Search States

### 10.1. Search Input States

**Empty**: Placeholder "Cari tiket..."

**Typing**: Debounce 500ms, show loading spinner di input (right side)

**Results**: Show count "156 hasil untuk 'network'"

**No Results**: "Tidak ada hasil untuk 'xyz'. Coba kata kunci lain."

### 10.2. Search Suggestions (Autocomplete)

**UI**: Dropdown below input showing recent searches + suggestions

**Keyboard**: Arrow up/down navigate, Enter select, Esc close

---

## 11. Bulk Operations

### 11.1. Bulk Select

**Pattern**: Checkbox di header table untuk select all, checkbox per row

**UI**: 
```
☑ [Select All] → "15 tiket dipilih"
Actions: [Assign to] [Change Status] [Export]
```

**Feedback**: Show selected count + available bulk actions

### 11.2. Bulk Action Progress

**UI**: Progress bar dengan count "Processing 5 of 15..."

**Errors**: Show summary "12 berhasil, 3 gagal [View Errors]"

---

## 12. Keyboard Shortcuts Feedback

### 12.1. Shortcut Hint Tooltip

**Pattern**: Show shortcut hint di tooltip button

**Example**: Hover "Save" button → Tooltip "Save (Ctrl+S)"

### 12.2. Shortcut Help Modal

**Trigger**: Press `?` key

**UI**: Modal showing all shortcuts grouped by context

**Searchable**: Input to filter shortcuts

---

## 13. Maintenance & Downtime

### 13.1. Planned Maintenance

**Advance Notice**: Banner 24h before "Scheduled maintenance on [Date Time]"

**During**: Full-page maintenance screen dengan countdown + ETA

**UI**:
```
┌──────────────────────────────────────────┐
│              🔧                          │
│    Scheduled Maintenance                 │
│                                          │
│ Sistem sedang dalam maintenance          │
│ Estimasi selesai: 2 Nov 2025, 03:00 WIB │
│                                          │
│ Terima kasih atas kesabaran Anda        │
└──────────────────────────────────────────┘
```

### 13.2. Unplanned Downtime

**Detection**: API health check fail

**UI**: Similar maintenance screen + "Unplanned downtime" + "Kami sedang menangani masalah"

---

**Next**: Lihat file 08-Accessibility-Responsive.md untuk spesifikasi aksesibilitas dan responsive design.
