# UI SPEC 04: Konsol Agent (Inbox Realtime)

**Platform Helpdesk Ticketing Enterprise - Flutter Web**

---

## Overview

Konsol Agent dirancang untuk power user yang bekerja dengan volume tiket tinggi. Fokus pada produktivitas, kecepatan, dan kemudahan akses informasi.

**Persona**: Agent helpdesk internal, heavy user, kerja 8 jam/hari  
**Goal**: Handle tiket cepat, communicate dengan user, access knowledge base  
**Key Features**: Realtime updates, keyboard shortcuts, quick actions

---

## 1. Layout Global Konsol Agent

### 1.1. Structure
```
┌─Sidebar(240px)─┬─ AppBar (64px) ──────────────────┬─ Optional Detail Panel (360px) ─┐
│ [≡] Logo       │ Breadcrumb                       │ (Toggleable, resizable)         │
│                ├──────────────────────────────────┤                                 │
│ [📥] Inbox(12) │ Main Content (List/Search)       │ Tiket Detail:                   │
│ [📋] My        │ ┌─ TICK-123 [New][P1]           │ - Overview                      │
│ [🔍] All       │ │  Internet down cabang          │ - Komunikasi                    │
│ [📚] KB        │ │  Network | 5 min ago           │ - History                       │
│ [⚙️] Settings  │ ├─ TICK-122 [In Progress]       │ - Related                       │
│                │ │  Reset password                │                                 │
│ [👤] Agent     │ │  Email | 1 hour ago            │ [Close X]                       │
│ [↪] Logout     │ └─ ...                           │                                 │
└────────────────┴──────────────────────────────────┴─────────────────────────────────┘
```

### 1.2. Sidebar (240px expanded, 64px collapsed)

**Items** (dengan badge counter realtime):
- **Inbox (12)**: New + Open tiket di queue agent
- **My Tickets**: Assigned to agent ini
- **All Tickets**: Global search & filter
- **Knowledge Base**: Integrated search BookStack
- **Settings**: Personal preferences

**Footer**:
- Agent status indicator: Online/Away/Busy (colored dot)
- Avatar + name
- Logout button

**Collapse**: Click hamburger → 300ms slide animation → Show icon only + tooltip on hover

**Active State**: `primary-50` bg, border left 3px `primary-600`

### 1.3. AppBar

**Left**: Hamburger (toggle sidebar) + Breadcrumb (clickable)

**Right**: Search icon, Notification (badge counter), Theme toggle, User menu

**Breadcrumb**: `Inbox > Network Team > TICK-12345` (max 3 levels)

### 1.4. Detail Panel (360px, resizable 320-480px)

**Position**: Right side, overlay di tablet/mobile (drawer)

**Toggle**: Click tiket item → Open, Close button → Close

**Resize**: Drag handle di left edge, snap to min/max

**Tab**: [Overview][Komunikasi][History][Related] (horizontal, underline style)

---

## 2. Inbox / Queue (Realtime)

### 2.1. Layout
```
Header:
Inbox (12 tiket)  [Filter🔽][Saved Views▼][Refresh↻]

Filter Bar (slide drawer from right):
Status, Priority, Kategori, SLA, Channel, Date, Agent

List:
┌─ [P1🔴] TICK-123 [New][⚠SLA][💬WA] ───┐
│  Internet down cabang Jakarta          │
│  Network | 5 min ago | Unassigned      │
│  [Take] [View]                         │
├────────────────────────────────────────┤
│ TICK-122 [In Progress][✓SLA][📧]      │
│  ...                                   │
└────────────────────────────────────────┘

Pagination/Infinite Scroll
```

### 2.2. Header Actions

**Filter Button**: Click → Open filter drawer (360px right)

**Saved Views**: Dropdown preset filter (My Open, P1 Only, SLA At Risk, dll.) + [Save Current View]

**Refresh**: Manual refresh (meski auto-update realtime)

### 2.3. Filter Drawer

**Sections**:
- Status: Multi-checkbox (New, Open, In Progress, Pending, Resolved)
- Priority: Multi-checkbox (P1-P4)
- Kategori: Dropdown multi-level
- SLA Status: Radio (All, On Track, At Risk, Breached)
- Channel: Multi-checkbox (Web, WhatsApp, Teams, Email, Bot)
- Date Range: Date picker (Created, Updated)
- Agent: Dropdown (Unassigned, Me, Other agents)

**Actions**: [Apply] [Reset] [Save as View...]

### 2.4. List Item Structure

**Compact** (80px height):
```
[P1🔴] TICK-123 [Status Badge] [SLA Icon] [Channel Icon]
Judul: Internet down cabang Jakarta
Network | Updated: 5 min ago | Agent: Unassigned
[Take] [View]
```

**Highlight**:
- New tiket: Background `blue-50` (light), `blue-900` (dark)
- SLA breached: Border left 3px `red-600`

**Interaction**:
- Click item → Open detail panel
- [Take] button → Assign to self → Toast "TICK-123 assigned to you" → Button change to [View]
- [View] button → Same as click item
- Right-click: Context menu (Assign to, Change priority, Merge)

**Icons**:
- Priority: P1🔴, P2🟠, P3🟡, P4🟢 (emoji atau icon)
- SLA: ✓ (green), ⚠ (amber), ✖ (red)
- Channel: 💬 (WA), 📧 (Email), 👥 (Teams), 🌐 (Web), 🤖 (Bot)

### 2.5. Realtime Behavior

**New Ticket Animation**:
- Tiket baru → Slide in from top (300ms)
- Highlight background 3 detik
- Badge counter update
- Toast (jika agent scroll down): "1 tiket baru masuk [Scroll to Top]"

**Update Existing**:
- Jika tiket di list diupdate → Flash animation (background pulse)
- Badge/status update realtime

**Conflict Handling**:
- Jika agent view tiket yang diupdate user lain → Toast "Tiket diupdate oleh [Name], refresh?" + [Refresh] button

### 2.6. Sort & Pagination

**Sort** (Dropdown): Terbaru (default), Prioritas, SLA Urgency, Updated

**Pagination**: Infinite scroll, load 20 items per batch, spinner di bottom saat loading

### 2.7. Empty State

**No Tickets**: "Inbox kosong. Great job! 🎉"

**No Results** (filter): "Tidak ada tiket. [Reset Filter]"

---

## 3. Detail Tiket Agent (Full Edit)

### 3.1. Tab: Overview

**Layout**:
```
┌─ Quick Actions Card ─────────────┐
│ Status: [Dropdown▼]              │
│ Priority: [Dropdown▼]            │
│ Assigned: [Dropdown▼]            │
│ SLA: Response✓ | Resolution⚠12h  │
│ [Save Changes]                   │
└──────────────────────────────────┘

┌─ Informasi Tiket ────────────────┐
│ ID: TICK-12345 [Copy]            │
│ Judul: [Editable inline]         │
│ Kategori: [Dropdown]             │
│ Sub-kategori: [Dropdown]         │
│ Channel: 💬 WhatsApp             │
│ Created: 2 Nov 10:30             │
│ Updated: 2 Nov 14:20             │
└──────────────────────────────────┘

┌─ Pemohon Info ───────────────────┐
│ Nama: John Smith                 │
│ Email: john@company.com          │
│ Dept: IT | Lokasi: Jakarta       │
│ Phone: +62812... [Call]          │
└──────────────────────────────────┘

┌─ Deskripsi & Lampiran ───────────┐
│ [Textarea editable]              │
│ [📎 file1.pdf] [📷 img.png]     │
└──────────────────────────────────┘

┌─ Chat Transcript (Collapsible) ──┐
│ Percakapan dengan Bot sebelum    │
│ tiket dibuat (readonly)          │
└──────────────────────────────────┘
```

**Quick Actions**:
- **Dropdown Inline Edit**: Click → Dropdown → Select → Auto-save (debounce 1s) → Toast "Disimpan"
- **SLA Countdown**: Realtime update setiap menit, color: green (safe), amber (at risk), red (breached)
- **Save Button**: Manual save jika prefer (disable auto-save via settings)

**Editable Fields**:
- Judul: Click → Text input → Blur/Enter → Save
- Kategori/Sub-kategori: Dropdown
- Deskripsi: Textarea (jika agent perlu clarify/edit)

**Pemohon Info**:
- Data dari Keycloak/AD: Department, Location, Manager
- [Call] button: Trigger system call (integration dengan softphone) atau copy phone number

**Chat Transcript**:
- Readonly, chat bubble layout
- Only visible jika tiket dari bot
- Info label: "Percakapan ini terjadi sebelum tiket dibuat"

### 3.2. Tab: Komunikasi

**Layout**:
```
┌─ Log Komunikasi (Scrollable) ────────────────────┐
│ [Agent Reply Card]                               │
│ [Avatar] John Doe (Agent) - 2 Nov 11:20         │
│ Terima kasih atas laporannya...                 │
│ [📎 Attachment]                                  │
│                                                  │
│ [User Comment Card - Blue BG]                   │
│ [Avatar] User - 2 Nov 14:00                     │
│ Internet sudah normal...                        │
│                                                  │
│ [Internal Note Card - Amber BG with 🔒]         │
│ [Avatar] Supervisor - 2 Nov 15:00              │
│ (Note tidak visible untuk user)                │
└──────────────────────────────────────────────────┘

┌─ Composer (Sticky Bottom) ───────────────────────┐
│ [Tab: Reply to User | Internal Note]            │
│ ┌──────────────────────────────────────────────┐│
│ │ Ketik balasan... (Rich text editor)          ││
│ │ Toolbar: B I U • List Link 😊 [Template▼]   ││
│ └──────────────────────────────────────────────┘│
│ [📎 Attach][📚 Insert KB][Template] │ [Send]    │
└──────────────────────────────────────────────────┘
```

**Log Komunikasi**:
- **Agent Reply**: White/grey-800 bg, avatar left, timestamp, support rich text (bold, italic, list, link)
- **User Comment**: Blue-50/blue-900 bg
- **Internal Note**: Amber-50/amber-900 bg, 🔒 icon, label "Internal", not visible to user
- **Auto-scroll**: Scroll to bottom saat new message, kecuali user scroll up (show "New message ↓" button)

**Composer**:
- **Tab Switch**: Reply vs Internal Note (change background color preview)
- **Rich Text**: Minimal editor (bold, italic, underline, list, link, emoji picker)
  - Toolbar: Icon buttons, tooltip showing shortcut (e.g., "Bold (Ctrl+B)")
- **Attach File**: Upload file (sama seperti user buat tiket), preview inline
- **Insert KB Article**: Button → Open KB search modal → Select article → Insert link atau snippet ke composer
- **Template**: Dropdown canned responses:
  - "Terima kasih atas laporan Anda, sedang kami proses"
  - "Masalah sudah kami perbaiki, mohon dicoba kembali"
  - Custom templates (agent buat sendiri via settings)
  - Click template → Insert ke composer (append, bukan replace)

**Send**:
- Shortcut: Ctrl+Enter
- Action: Submit → Loading (spinner in button) → Clear composer → New message append to log → Toast "Balasan terkirim"
- Validation: Tidak boleh empty (plain text check, bukan HTML check)

**Keyboard Shortcuts**:
- `Ctrl+B`: Bold
- `Ctrl+I`: Italic
- `Ctrl+K`: Insert link
- `Ctrl+Enter`: Send
- `Esc`: Cancel/unfocus composer

### 3.3. Tab: History

**Layout**:
```
┌─ Timeline (Vertical) ─────────────────────────────┐
│ [●] Tiket dibuat - User - 2 Nov 10:30            │
│ [●] Agent assigned (You) - System - 2 Nov 10:35  │
│ [●] Status changed: New → In Progress            │
│     By: You - 2 Nov 11:00                        │
│ [●] Priority changed: P3 → P2                    │
│     By: Supervisor - 2 Nov 11:15                 │
│     Reason: "Escalated due to impact"            │
│ [●] User replied - User - 2 Nov 14:00            │
│ [●] Status changed: In Progress → Resolved       │
│     By: You - 2 Nov 15:30                        │
│ [●] CSAT submitted: ⭐⭐⭐⭐⭐ (5/5)                │
│     By: User - 2 Nov 16:00                       │
│     Comment: "Fast response, thank you!"         │
│ [Lihat 10 aktivitas lainnya ▼]                   │
└───────────────────────────────────────────────────┘
```

**Event Types**:
- Tiket created, Agent assigned, Status changed, Priority changed, Category changed, User replied, Agent replied, Internal note added, SLA breached, CSAT submitted, Tiket reopened, Tiket merged

**Bullet Colors**:
- Default: `grey-400`
- Important (assigned, status changed): `primary-600`
- Positive (resolved, CSAT high): `green-600`
- Negative (SLA breached, CSAT low): `red-600`

**Expand**: Default show 10 recent, "Lihat 10 lainnya" → Load more

**Detail Popup**: Click event → Modal showing full detail (e.g., old value → new value, full comment)

### 3.4. Tab: Related

**Layout**:
```
┌─ Linked Tickets ──────────────────────────────────┐
│ [TICK-100] Internet issue (Merged)               │
│ [TICK-095] Network problem (Related)             │
│ [+ Link Another Ticket]                          │
└───────────────────────────────────────────────────┘

┌─ Similar Tickets (Auto-suggested) ────────────────┐
│ [TICK-110] Internet lambat cabang (70% similar)  │
│ [TICK-089] VPN connection failed (50% similar)   │
└───────────────────────────────────────────────────┘

┌─ User's Other Tickets ────────────────────────────┐
│ [TICK-050] Email quota full (Closed)             │
│ [TICK-032] Reset password (Closed)               │
└───────────────────────────────────────────────────┘
```

**Linked Tickets**:
- Manual link: [+ Link] button → Search modal → Select tiket → Relationship (Merged, Related, Duplicate, Blocks, Blocked by)
- Display: Ticket ID clickable, relationship label, status badge

**Similar Tickets** (Auto):
- Backend ML/semantic search berdasarkan judul + deskripsi
- Show similarity score (%)
- Clickable → Open in new tab atau drawer

**User's Other Tickets**:
- All tickets created by same user (exclude current)
- Sort by updated desc
- Quick context untuk agent

---

## 4. Knowledge Base Panel (Integrated)

### 4.1. KB Search (Sidebar menu → KB)

**Layout**:
```
┌─ Knowledge Base Search ───────────────────────────┐
│ [🔍 Search articles...]                          │
├───────────────────────────────────────────────────┤
│ Recent Searches:                                 │
│ - reset password                                 │
│ - VPN setup                                      │
├───────────────────────────────────────────────────┤
│ Popular Articles:                                │
│ [📄] Cara reset password (1.2k views)            │
│ [📄] Setup VPN connection (890 views)            │
│ [📄] Email quota management (670 views)          │
├───────────────────────────────────────────────────┤
│ Categories:                                      │
│ Network | Email | Software | Hardware            │
└───────────────────────────────────────────────────┘
```

**Search**:
- Debounce 300ms → API call BookStack `/api/search`
- Results: Title, snippet (100 char), relevance score
- Click article → Open in embedded iframe atau new tab

### 4.2. KB Article Suggestion (In Komunikasi Tab)

**Trigger**: Agent ketik reply, real-time suggestion based on content

**UI** (Right panel dalam komunikasi):
```
┌─ Suggested Articles ─────────────┐
│ 💡 Might help:                   │
│ [📄] Troubleshoot VPN            │
│     85% relevant                 │
│     [Insert Link][View]          │
│ [📄] Network diagnostic          │
│     70% relevant                 │
└──────────────────────────────────┘
```

**Actions**:
- [Insert Link]: Insert article URL ke composer
- [View]: Preview article in modal
- [Mark Helpful]: Save feedback for ML improvement

---

## 5. Keyboard Shortcuts (Productivity)

### 5.1. Global Shortcuts

| Shortcut | Action | Context |
|----------|--------|---------|
| `J` / `K` | Next / Previous ticket | Inbox list |
| `E` | Focus composer (reply) | Detail tiket |
| `T` | Take/Assign to self | Inbox list item focused |
| `S` | Save changes | Edit mode |
| `/` | Focus search box | Anywhere |
| `Esc` | Close panel/modal | Anywhere |
| `Ctrl+F` | Open global search | Anywhere |
| `1-4` | Switch tab (Overview, Kom, History, Related) | Detail |
| `Ctrl+Enter` | Send message | Composer focused |
| `Ctrl+Shift+I` | Switch to Internal Note | Composer |
| `?` | Show shortcuts help | Anywhere |

### 5.2. Shortcuts Help Modal

**Trigger**: Press `?` or Help menu → Keyboard Shortcuts

**UI**: Modal listing all shortcuts grouped by context (Global, Inbox, Detail, Composer)

**Toggle**: Settings untuk enable/disable shortcuts (untuk user yang prefer mouse)

---

## 6. Search Tiket Global

### 6.1. Layout (All Tickets page)

```
┌─ Advanced Search ─────────────────────────────────┐
│ [🔍 Search...] [Advanced Filters▼]               │
│ Quick: [Unassigned][My Team][SLA Breached]       │
├───────────────────────────────────────────────────┤
│ Results (256 tickets):                           │
│ [Table/List sama seperti Inbox]                 │
└───────────────────────────────────────────────────┘
```

**Search Input**:
- Search di: Ticket ID, Judul, Deskripsi, User name, User email
- Fuzzy search support
- Debounce 500ms

**Advanced Filters** (Dropdown panel):
- All filters dari Inbox + additional: Date range (wider), User department, Tags (jika ada), Resolution notes

**Quick Filters** (Chips):
- Unassigned: All tickets tanpa agent
- My Team: Tickets assigned ke team agent ini
- SLA Breached: All breached, sort by breach duration

**Results**: Table sama seperti Inbox, tapi tambah column "Assigned To"

---

## 7. Settings (Personal Preferences)

### 7.1. Layout

```
┌─ Settings ────────────────────────────────────────┐
│ [Appearance][Notifications][Shortcuts][Templates]│
├───────────────────────────────────────────────────┤
│ Appearance:                                      │
│ - Theme: [Light|Dark|System]                     │
│ - Density: [Comfortable|Compact]                 │
│ - Show avatar in list: [Toggle]                  │
│                                                  │
│ Notifications:                                   │
│ - New ticket assigned: [Email][Browser][Both]    │
│ - SLA breach warning: [Email][Browser][Both]     │
│ - User replied: [Browser]                        │
│                                                  │
│ Shortcuts:                                       │
│ - Enable keyboard shortcuts: [Toggle]            │
│ - Customize shortcuts: [Edit]                    │
│                                                  │
│ Templates:                                       │
│ - Canned responses: [Manage]                     │
│   + Add new template                             │
│   - Template 1 [Edit][Delete]                    │
│                                                  │
│ [Save] [Cancel]                                  │
└───────────────────────────────────────────────────┘
```

**Preferences**:
- Theme, Density (spacing), Auto-save vs Manual save
- Notification channels (Email via backend, Browser push API)
- Keyboard shortcuts enable/disable + customize
- Canned response templates (CRUD)

**Save**: Save to backend (user preferences table), apply immediately

---

## 8. States & Edge Cases

### 8.1. Concurrent Edit Conflict

**Scenario**: Agent A dan Agent B view tiket yang sama, A edit status, B belum refresh.

**Handling**:
- B coba save → Backend detect conflict (compare updated_at timestamp)
- Frontend show toast: "Tiket diupdate oleh Agent A. [Refresh] untuk lihat perubahan terbaru atau [Force Save] untuk overwrite."
- Recommended: Refresh (load latest) → Re-apply B's changes manually

### 8.2. Offline Mode (Network Lost)

**Detection**: API call fail with network error

**Handling**:
- Show banner (top, red): "Koneksi terputus. Perubahan tidak akan tersimpan."
- Disable form submit
- Queue actions (optional): Save locally, sync saat online kembali
- Realtime stream: Auto-reconnect dengan exponential backoff

### 8.3. Session Timeout

**Scenario**: JWT expired (e.g., after 8 hours)

**Handling**:
- API return 401 Unauthorized
- Show modal: "Sesi Anda telah berakhir. Silakan login kembali."
- [Login] button → Redirect ke Keycloak → After auth → Redirect back to current page (deep link)

### 8.4. No Tickets in Inbox

**Empty State**: "Inbox kosong. Kerja bagus! 🎉" dengan ilustrasi

---

**Next**: Lihat file 05-UI-Supervisor-Dashboard.md untuk antarmuka supervisor dan reporting.
