# UI SPEC 02: Information Architecture & Navigasi

**Platform Helpdesk Ticketing Enterprise - Flutter Web**

---

## 1. Sitemap & Role-Based Access

### 1.1. Role Keycloak & Access Mapping

Platform memiliki 4 role utama (managed di Keycloak):

| Role | Access Level | Primary Area |
|------|--------------|--------------|
| `helpdesk-user` | Basic | Portal User |
| `helpdesk-agent` | Extended | Konsol Agent |
| `helpdesk-supervisor` | Management | Dashboard Supervisor |
| `helpdesk-admin` | Full Control | Admin Konfigurasi |

**Hierarki**: Admin > Supervisor > Agent > User  
*Note*: Role tidak exclusive, seorang user bisa punya multiple roles (e.g., Agent + Supervisor).

### 1.2. Sitemap Lengkap

```
Platform Helpdesk
│
├── PORTAL USER (helpdesk-user)
│   ├── Home Dashboard
│   ├── Buat Tiket Baru
│   ├── Daftar Tiket Saya
│   │   └── Detail Tiket (view + feedback)
│   └── Profil & Pengaturan
│
├── KONSOL AGENT (helpdesk-agent)
│   ├── Inbox / Queue (realtime)
│   │   └── Detail Tiket (full edit + komunikasi)
│   ├── My Tickets (assigned to me)
│   ├── All Tickets (search & filter global)
│   ├── Knowledge Base (integrated search)
│   ├── Saved Views (custom filter presets)
│   └── Settings (personal preferences)
│
├── DASHBOARD SUPERVISOR (helpdesk-supervisor)
│   ├── Dashboard Overview (SLA & Volume)
│   ├── SLA Report (breakdown per kategori)
│   ├── Agent Performance (tickets resolved, CSAT, AHT)
│   ├── Bot Analytics (deflection rate, top intents)
│   ├── CSAT Report (per agent, per kategori)
│   └── Export Data (CSV/PDF untuk semua laporan)
│
└── ADMIN KONFIGURASI (helpdesk-admin)
    ├── Dashboard Admin (system health overview)
    ├── Ticket Configuration
    │   ├── Kategori & Sub-kategori Management
    │   ├── SLA Rules Definition
    │   └── Priority Settings
    ├── Routing & Assignment
    │   ├── Team/Queue Management
    │   └── Auto-assignment Rules
    ├── Integrations
    │   ├── Channels (WhatsApp, Teams, Email, Web)
    │   ├── Botpress Configuration (webhook, API key)
    │   ├── jBPM Workflow Status
    │   ├── Metabase Connection
    │   └── BookStack Integration
    ├── Security & Audit
    │   ├── Audit Log Viewer (all changes)
    │   └── Role Mapping (info only, link ke Keycloak admin)
    └── System Settings
```

### 1.3. URL Structure Pattern

**Convention**: Kebab-case, RESTful pattern

```
Portal User:
/                           → Home dashboard
/tickets/new                → Buat tiket baru
/tickets                    → List tiket saya
/tickets/{id}               → Detail tiket

Agent Console:
/agent/inbox                → Inbox queue
/agent/inbox?detail={id}    → Inbox dengan detail panel open
/agent/tickets              → My tickets
/agent/search               → Global search
/agent/kb                   → Knowledge base search

Supervisor:
/supervisor/dashboard       → Dashboard overview
/supervisor/sla-report      → SLA breakdown
/supervisor/agent-performance  → Agent metrics
/supervisor/bot-analytics   → Bot deflection

Admin:
/admin/dashboard            → System health
/admin/categories           → Kategori management
/admin/sla-rules            → SLA configuration
/admin/routing              → Assignment rules
/admin/integrations         → Channels & services
/admin/audit                → Audit log viewer
```

**Deep Linking**: Setiap halaman dapat di-bookmark dan di-share. Browser back/forward berfungsi normal.

---

## 2. Pola Navigasi per Area

### 2.1. Portal User (End-User/Pemohon)

#### Navigation Pattern: Top Horizontal Nav

**Rationale**: 
- User adalah casual user, tidak perlu sidebar kompleks
- Akses langsung ke fitur utama dengan minimal clicks
- Clean dan simple, fokus pada task

#### Structure

**AppBar** (fixed top, 64px):
```
┌─ [Logo] Helpdesk          Home | Tiket Saya | Buat Tiket | Bantuan     [Theme][User] ─┐
```

**Menu Items**:
1. **Home**: Dashboard overview
2. **Tiket Saya**: List semua tiket user
3. **Buat Tiket**: Form create tiket baru
4. **Bantuan**: Link ke FAQ/KB (external atau embedded)

**Right Actions**:
- Theme toggle (sun/moon icon)
- User avatar + dropdown:
  - Profil Saya
  - Pengaturan
  - Logout

#### Mobile Behavior
- Menu collapse ke hamburger icon (left)
- Hamburger → drawer slide from left dengan menu vertical

#### Breadcrumb
Tidak perlu, karena struktur flat (max 2 level: list → detail).

---

### 2.2. Konsol Agent (Power User)

#### Navigation Pattern: Sidebar Vertical + Tab Horizontal

**Rationale**:
- Agent bekerja dengan volume tinggi, perlu quick access ke multiple sections
- Sidebar persistent untuk context awareness
- Tab untuk context switching dalam tiket (Overview, Komunikasi, History)

#### Structure

**Sidebar** (fixed left, 240px):
```
┌─────────────┐
│ [≡] Logo    │ ← Collapse button
├─────────────┤
│ [📥] Inbox  │ ← Badge counter: (12)
│ [📋] My     │
│ [🔍] All    │
│ [📚] KB     │
│ [⚙️] Settings│
└─────────────┘
│ [👤] Agent  │ ← User info + status
│ [↪] Logout  │
└─────────────┘
```

**Sidebar Items dengan Badge**:
- **Inbox (12)**: Tiket baru + open (realtime count)
- **My Tickets**: Assigned to agent ini
- **All Tickets**: Search & filter global
- **Knowledge Base**: Integrated search BookStack
- **Settings**: Personal preferences

**Active State**: Background highlight + border left accent.

**AppBar** (fixed top):
```
┌─ [≡] Breadcrumb: Inbox > Network Team > TICK-12345    [Search][Notif][Theme][User] ─┐
```

**Breadcrumb**:
- Format: `Section > Context > Item`
- Clickable untuk navigate back
- Max 3 levels, truncate middle dengan "..."
- Last item non-clickable, bold

**Tab** (dalam detail tiket):
```
[Overview] [Komunikasi] [History] [Related]
```
- Switch tanpa reload page
- Tab state persisted jika agent navigate away lalu balik

#### Keyboard Shortcuts (Productivity Boost)

| Shortcut | Action | Context |
|----------|--------|---------|
| `J` / `K` | Next / Previous ticket | Inbox list |
| `E` | Edit / Reply | Detail tiket |
| `T` | Take / Assign to self | Inbox item |
| `S` | Save changes | Edit mode |
| `Esc` | Close detail panel/modal | Anywhere |
| `Ctrl+F` | Open search | Anywhere |
| `/` | Focus search box | Anywhere |
| `1-5` | Switch tab | Detail tiket |

**Indicator**: Tooltip showing shortcut hint on hover (e.g., "Take (T)").

#### Mobile/Tablet Behavior
- **Tablet**: Sidebar collapse to 64px (icon only) atau hidden, hamburger menu
- **Mobile**: Sidebar hidden, drawer overlay, detail panel → full page

---

### 2.3. Dashboard Supervisor (Management View)

#### Navigation Pattern: Sidebar + Tab Filter

**Rationale**:
- Supervisor fokus pada metrics & reports, tidak perlu tiket-level navigation
- Sidebar untuk switch antar report type
- Tab untuk time range filter (global untuk semua report)

#### Structure

**Sidebar** (fixed left):
```
┌──────────────────┐
│ [📊] Dashboard   │
│ [⏱️] SLA Report   │
│ [👥] Agent Perf  │
│ [🤖] Bot Analytics│
│ [⭐] CSAT Report  │
│ [📥] Export Data │
└──────────────────┘
```

**AppBar dengan Time Filter**:
```
┌─ [Title]    [Today] [This Week] [This Month] [Custom Range]    [Export][Theme][User] ─┐
```

**Tab Filter** (horizontal, sticky):
- Today
- This Week
- This Month
- Custom Range (date picker modal)

**Filter State**: Global untuk semua halaman supervisor, persisted selama session.

**Export Button**:
- Dropdown: CSV, PDF, Excel
- Download current report dengan filter yang aktif

---

### 2.4. Admin Konfigurasi (System Configuration)

#### Navigation Pattern: Sidebar Multi-Level

**Rationale**:
- Admin memiliki banyak sub-sections, perlu grouped navigation
- Expandable menu untuk organization
- Search untuk quick access ke setting

#### Structure

**Sidebar** (fixed left, 260px):
```
┌───────────────────────────┐
│ [🏠] Dashboard            │
│ [🎫] Ticket Config     ▼  │
│     ├ Kategori            │
│     ├ SLA Rules           │
│     └ Priority            │
│ [🔀] Routing & Assignment │
│ [🔌] Integrations      ▼  │
│     ├ Channels            │
│     ├ Botpress            │
│     ├ jBPM                │
│     └ Metabase            │
│ [🔒] Security & Audit     │
│ [⚙️] System Settings      │
└───────────────────────────┘
```

**Expandable Menu**:
- Click parent → toggle expand/collapse (arrow icon rotate)
- Active child: Indent + highlight
- Collapsed: Hide children

**AppBar dengan Search**:
```
┌─ [≡] Admin Panel    [🔍 Search settings...]    [Theme][User] ─┐
```

**Search Feature**:
- Fuzzy search untuk setting/config names
- Results: Jump to page + highlight relevant section
- Example search: "SLA", "WhatsApp", "kategori"

---

## 3. Navigation States & Behaviors

### 3.1. Active State Indicators

**Sidebar Item**:
- Background: `primary-50` (light) atau `primary-900` (dark)
- Border left: 3px solid `primary-600`
- Text: `primary-700` (light) atau `primary-300` (dark), bold
- Icon: Same color as text

**Tab**:
- Border bottom: 2px solid `primary-600`
- Text: `primary-700`, bold

**Breadcrumb**:
- Active (last item): Text `grey-900`, no underline, not clickable
- Clickable items: Text `primary-600`, underline on hover

### 3.2. Loading State saat Navigasi

**Pattern**: Skeleton screen (preferred over full-screen spinner)

**Behavior**:
- Sidebar/AppBar tetap visible (tidak di-block)
- Content area: Tampilkan skeleton placeholder (animasi shimmer)
- Duration: Show skeleton jika loading > 300ms (avoid flash)

**Skeleton Contoh**:
- List: Rectangle bars dengan varying width (simulate text)
- Card: Rectangle dengan rounded corner
- Table: Header + rows placeholder

**Fallback**: Jika skeleton tidak feasible, gunakan centered spinner dengan text "Memuat data..."

### 3.3. Error State Navigasi

**Jika page gagal load** (network error, 404, 500):
```
┌──────────────────────────────┐
│    [⚠️ Icon]                 │
│    Halaman Tidak Ditemukan   │
│    atau Terjadi Kesalahan    │
│                              │
│    [Kembali] [Reload]        │
└──────────────────────────────┘
```

**Microcopy**:
- 404: "Halaman tidak ditemukan. URL mungkin salah atau sudah dihapus."
- 500: "Terjadi kesalahan server. Silakan coba lagi atau hubungi admin."
- Network: "Koneksi terputus. Periksa jaringan Anda dan coba lagi."

### 3.4. Deep Linking & State Restoration

**Requirement**: URL harus fully represent state untuk bookmark & share.

**Examples**:
- `/tickets?status=open&priority=p1` → List tiket filter status open, priority P1
- `/agent/inbox?detail=TICK-12345&tab=komunikasi` → Inbox dengan detail panel open, tab komunikasi active
- `/supervisor/sla-report?from=2025-11-01&to=2025-11-30` → SLA report custom range

**Browser Back/Forward**:
- Back: Pop navigation stack, restore previous state
- Forward: Restore next state
- Drawer/Modal: Jika opened via URL param, back → close drawer → remove param

**Deep Link to Modal/Drawer**:
- Modal open: Add query param `?modal=create-ticket`
- Back button: Remove param + close modal (smooth transition)

### 3.5. Unauthorized Access Handling

**Jika user akses halaman tanpa permission** (RBAC check gagal):

1. **Redirect**: Auto redirect ke halaman yang sesuai role mereka
   - User tanpa role agent akses `/agent/inbox` → redirect ke `/` (portal user home)
   
2. **Error Page** (alternatif):
```
┌──────────────────────────────┐
│    [🔒 Icon]                 │
│    Akses Ditolak             │
│    Anda tidak memiliki       │
│    izin untuk halaman ini    │
│                              │
│    [Kembali ke Home]         │
└──────────────────────────────┘
```

**Microcopy**: "Anda tidak memiliki role yang sesuai. Hubungi admin jika Anda memerlukan akses."

**Log**: Backend log unauthorized access attempt untuk audit trail.

---

## 4. Navigation Performance & UX

### 4.1. Preloading & Caching

**Strategy**:
- **Prefetch**: Hover pada link → prefetch data (speculative loading)
- **Cache**: Cache response data (dengan TTL) untuk halaman yang sering diakses
- **Optimistic Navigation**: Navigate immediately, show skeleton, update saat data ready

**Implementation**:
- Gunakan service worker (web worker) untuk caching
- Flutter: `Provider` atau `Bloc` dengan cache layer

### 4.2. Transition Animation

**Page Transition**:
- Duration: 250ms
- Easing: Ease-out
- Type: Fade (default), Slide (untuk drawer/modal)

**Avoid**: Overly fancy animation yang memperlambat navigation.

### 4.3. Scroll Position Restoration

**Behavior**: Saat user navigate back ke list page, restore scroll position.

**Implementation**:
- Save scroll offset sebelum navigate away
- Restore saat back (gunakan `ScrollController` Flutter)

**Caveat**: Jika data berubah (realtime update), scroll ke item yang sama (by ID), bukan by offset.

---

## 5. Global Navigation Components

### 5.1. Global Search

**Trigger**: Shortcut `Ctrl+F` atau `/`, atau click search icon di AppBar.

**UI**: Modal overlay (center screen, 640px width).

**Structure**:
```
┌────────────────────────────┐
│ [🔍] Search...             │ ← Input field, autofocus
├────────────────────────────┤
│ Recent Searches            │
│ - TICK-12345               │
│ - "internet lambat"        │
├────────────────────────────┤
│ Suggestions                │
│ [Tiket] TICK-12345: ...    │
│ [KB] Cara reset password   │
│ [Agent] John Doe           │
└────────────────────────────┘
```

**Behavior**:
- Autocomplete saat user ketik (debounce 300ms)
- Search scope: Tiket (ID, title), KB articles, Agents (jika supervisor/admin)
- Results grouped by type
- Click result → navigate + close modal
- Esc → close modal

### 5.2. Notification Center

**Trigger**: Click notif icon (bell) di AppBar.

**UI**: Drawer slide from right (360px width).

**Structure**:
```
┌─ Notifications ────────────┐
│ [Mark All Read]            │
├────────────────────────────┤
│ [🔵] Tiket TICK-123 assigned│
│      to you - 5 mins ago   │
│ [🟢] TICK-120 resolved by  │
│      User - 1 hour ago     │
│ [⚪] SLA breached: TICK-100 │
│      - 2 hours ago         │
└────────────────────────────┘
```

**Types**:
- Tiket assigned (blue dot)
- Status changed (green/red dot based on status)
- SLA warning/breach (orange/red dot)
- System announcement (grey dot)

**Behavior**:
- Badge counter: Unread count (realtime via Serverpod stream)
- Click notification → navigate ke tiket + mark as read
- Mark all read → clear badge
- Auto-dismiss after 7 days

### 5.3. User Menu (Avatar Dropdown)

**Trigger**: Click user avatar di AppBar.

**UI**: Dropdown menu (align right, 240px width).

**Structure**:
```
┌─ [Avatar] Agent Name ──────┐
│    agent@company.com       │
├────────────────────────────┤
│ [👤] Profil Saya           │
│ [⚙️] Pengaturan            │
│ [❓] Bantuan               │
│ [🌙/☀] Theme: Dark/Light  │
├────────────────────────────┤
│ [↪] Logout                 │
└────────────────────────────┘
```

**Menu Items**:
- Profil: View & edit user profile (nama, email, avatar)
- Pengaturan: App preferences (language, notification, keyboard shortcuts)
- Bantuan: Link ke FAQ, documentation, atau support contact
- Theme toggle: Inline switch (bukan link)
- Logout: Confirmation dialog → clear session → redirect ke login (Keycloak)

---

**Next**: Lihat file 03-UI-Portal-User.md untuk spesifikasi lengkap antarmuka end-user.
