# UI SPEC 06: Admin Panel (Konfigurasi Sistem)

**Platform Helpdesk Ticketing Enterprise - Flutter Web**

---

## Overview

Admin Panel untuk konfigurasi sistem helpdesk: kategori, SLA, routing, integrations, security.

**Persona**: System admin, IT admin, helpdesk manager dengan role `helpdesk-admin`  
**Goal**: Configure sistem, manage integrations, maintain data consistency  
**Key Features**: CRUD operations, integration health monitoring, audit trail

---

## 1. Layout Global Admin

### 1.1. Structure
```
┌─Sidebar(260px, expandable)─┬─ AppBar ─────────────────────────────────┐
│ [🏠] Dashboard             │ [🔍 Search settings...] [Theme][User]   │
│ [🎫] Ticket Config      ▼  ├──────────────────────────────────────────┤
│     ├─ Kategori            │                                          │
│     ├─ SLA Rules           │ Main Content Area                        │
│     └─ Priority Settings   │ (Forms, Tables, Configuration Panels)    │
│ [🔀] Routing & Assignment  │                                          │
│ [🔌] Integrations       ▼  │                                          │
│     ├─ Channels            │                                          │
│     ├─ Botpress            │                                          │
│     ├─ jBPM                │                                          │
│     ├─ Metabase            │                                          │
│     └─ BookStack           │                                          │
│ [🔒] Security & Audit      │                                          │
│ [⚙️] System Settings       │                                          │
└────────────────────────────┴──────────────────────────────────────────┘
```

### 1.2. Sidebar Features

**Expandable Sections**: Click parent → Toggle expand/collapse (arrow icon rotate 90°)

**Active State**: Child item active → Parent auto-expand, child highlighted

**Search Box** (AppBar): Fuzzy search untuk setting names → Jump to relevant page + highlight section

---

## 2. Dashboard Admin (System Health)

### 2.1. Layout
```
┌─ System Status Cards ────────────────────────────────────┐
│ [Total Users] [Active Agents] [Total Categories] [Rules] │
│   1,245        8/12           25                  18     │
└──────────────────────────────────────────────────────────┘

┌─ Integration Health (Cards) ─────────────────────────────┐
│ [Botpress ✓] [jBPM ✓] [Metabase ⚠] [BookStack ✓]       │
│ Connected    Connected  Degraded    Connected            │
│ Last: 2m ago Last: 5m   Last: 30m   Last: 1m            │
└──────────────────────────────────────────────────────────┘

┌─ Recent Admin Activities (Table) ────────────────────────┐
│ Time       │ Admin        │ Action                       │
│ 2h ago     │ Admin User   │ Updated SLA: Network to 4h   │
│ 5h ago     │ Admin User   │ Created Category: VPN        │
│ 1d ago     │ Admin User   │ Changed Routing: Email team  │
│ [View Full Audit Log →]                                  │
└──────────────────────────────────────────────────────────┘

┌─ Quick Actions ──────────────────────────────────────────┐
│ [+ New Category] [+ New SLA Rule] [Test Integration]    │
└──────────────────────────────────────────────────────────┘
```

### 2.2. Integration Health Cards

**Status Indicators**:
- ✓ Connected (green): Last ping < 5 min
- ⚠ Degraded (amber): Last ping 5-30 min atau response time slow
- ✖ Disconnected (red): Last ping > 30 min atau error

**Click Card**: Navigate to integration detail page

**Last Check**: Realtime update (auto-refresh every 1 min)

---

## 3. Manajemen Kategori & Sub-kategori

### 3.1. Layout
```
┌─ Kategori Management ────────────────────────────────────┐
│ [+ Add Category] [Import CSV] [Export CSV]               │
├──────────────────────────────────────────────────────────┤
│ Tree View:                                               │
│ ▼ Network (ID: 1, 345 tiket)               [Edit][Del]  │
│   ├─ Internet (120 tiket)                  [Edit][Del]  │
│   ├─ VPN (89 tiket)                        [Edit][Del]  │
│   └─ Wi-Fi (136 tiket)                     [Edit][Del]  │
│ ▼ Email (ID: 2, 298 tiket)                 [Edit][Del]  │
│   ├─ Quota (145 tiket)                     [Edit][Del]  │
│   └─ Access (153 tiket)                    [Edit][Del]  │
│ ▶ Software (ID: 3, 256 tiket)              [Edit][Del]  │
└──────────────────────────────────────────────────────────┘
```

### 3.2. Tree View Behavior

**Expand/Collapse**: Click arrow icon (▼/▶) → Toggle children visibility

**Drag & Drop** (Optional): Reorder categories atau move sub-category to different parent

**Ticket Count**: Show jumlah tiket per kategori (readonly, dari database)

**Actions**:
- [Edit]: Inline edit (click → show input field) atau modal
- [Del]: Delete dengan confirmation dialog (warning jika ada tiket aktif)

### 3.3. Add/Edit Category Modal

**UI**:
```
┌─ Add Category ───────────────────────────────────────────┐
│ Name*: [Input field]                                     │
│ Parent: [Dropdown: None (root) | Network | Email | ...] │
│ Description: [Textarea]                                  │
│ Icon: [Icon picker atau emoji] (optional)               │
│ Default SLA: [Dropdown: Use parent | Custom]            │
│ Active: [Toggle switch: Yes/No]                          │
│                                                          │
│ [Cancel] [Save]                                          │
└──────────────────────────────────────────────────────────┘
```

**Validation**:
- Name: Required, unique per parent level
- Parent: Optional (default = root)
- Active: Inactive category tidak muncul di dropdown user

**Delete Behavior**:
- Jika category punya sub-category → Error "Hapus sub-category dahulu"
- Jika category punya active tickets → Warning "Ada 25 tiket aktif, yakin hapus? (Tiket akan di-reassign ke Uncategorized)"
- Confirmation: "Ketik nama category untuk konfirmasi: [Network]"

---

## 4. SLA Rules Definition

### 4.1. Layout
```
┌─ SLA Rules ──────────────────────────────────────────────┐
│ [+ Add Rule] [Export Rules]                              │
├──────────────────────────────────────────────────────────┤
│ Kategori       │ Priority │ Response │ Resolution │ Act │
│ Network        │ P1       │ 1h       │ 4h         │ [E][D]│
│ Network        │ P2       │ 4h       │ 24h        │ [E][D]│
│ Email          │ P1       │ 2h       │ 8h         │ [E][D]│
│ (Default)      │ P3       │ 8h       │ 48h        │ [E][D]│
│ (Filter by Category, Priority, Active status)            │
└──────────────────────────────────────────────────────────┘
```

### 4.2. SLA Rule Structure

**Fields**:
- **Kategori**: Dropdown (include sub-kategori), "(Default)" untuk rule fallback
- **Priority**: P1-P4 atau "All"
- **Response SLA**: Input time (hours or format HH:MM)
- **Resolution SLA**: Input time
- **Escalation** (optional): Auto-escalate jika breach, define escalation rule (notify supervisor, reassign)

**Matching Logic**: 
- System cari rule paling specific (kategori + priority)
- Jika tidak ada, fallback ke default rule
- Precedence: Kategori+Priority > Kategori > Priority > Default

### 4.3. Add/Edit SLA Rule Modal

**UI**:
```
┌─ SLA Rule ───────────────────────────────────────────────┐
│ Kategori: [Dropdown]                                     │
│ Priority: [P1|P2|P3|P4|All]                              │
│                                                          │
│ Response Time SLA*:                                      │
│ [Input hours: 4] Hours (or [Custom format: 1d 2h])      │
│                                                          │
│ Resolution Time SLA*:                                    │
│ [Input hours: 24] Hours                                  │
│                                                          │
│ Business Hours: [Toggle: 24/7 | Working Hours (8-5)]    │
│ (If Working Hours: exclude weekends & holidays)          │
│                                                          │
│ Escalation Rule (optional):                              │
│ [✓] Auto-escalate on breach                             │
│     Notify: [Dropdown: Supervisor | Manager | Team]      │
│     Action: [Reassign to senior | Notify only]          │
│                                                          │
│ [Cancel] [Save]                                          │
└──────────────────────────────────────────────────────────┘
```

**Validation**:
- Response < Resolution (validation error jika tidak)
- Unique combination (Kategori + Priority), jika duplicate → Error

**Business Hours**:
- 24/7: SLA countdown terus (including weekend)
- Working Hours: Countdown hanya saat jam kerja (e.g., 8 AM - 5 PM, Mon-Fri)

---

## 5. Routing & Assignment Rules

### 5.1. Layout
```
┌─ Routing Rules ──────────────────────────────────────────┐
│ [+ Add Rule] [Test Routing]                              │
├──────────────────────────────────────────────────────────┤
│ Priority │ Condition                        │ Assign To  │
│ 1        │ Kategori = Network               │ Team: Net  │
│ 2        │ Kategori = Email, Priority = P1  │ Agent: John│
│ 3        │ Dept = IT                        │ Team: IT   │
│ 4        │ Default (fallback)               │ Queue: Gen │
│ [Drag to reorder priority ↕]                            │
└──────────────────────────────────────────────────────────┘
```

### 5.2. Rule Structure

**Priority**: Execution order (1 = first), drag handle untuk reorder

**Condition**: Multi-condition dengan AND/OR logic
- Kategori = [Value]
- Sub-kategori = [Value]
- Priority = [Value]
- User Department = [Value] (from Keycloak claim)
- User Location = [Value]
- Channel = [Value]
- Keywords in Title/Description contains [Text]

**Assign To**:
- Team/Queue: Round-robin ke agent di team
- Specific Agent: Direct assign (use case: VIP user → senior agent)
- Unassigned: Tiket masuk general queue

**Logic**: System evaluate rules top to bottom, first match wins

### 5.3. Add/Edit Routing Rule Modal

**UI**:
```
┌─ Routing Rule ───────────────────────────────────────────┐
│ Rule Name*: [Input]                                      │
│                                                          │
│ Conditions (Match ALL):                                  │
│ ┌─────────────────────────────────────────────────────┐ │
│ │ Field: [Kategori▼] Operator: [=▼] Value: [Network▼]│ │
│ │ [+ Add Condition] [- Remove]                        │ │
│ └─────────────────────────────────────────────────────┘ │
│                                                          │
│ Assign To:                                               │
│ Type: [Team | Agent | Queue]                             │
│ Select: [Dropdown based on type]                         │
│                                                          │
│ Active: [Toggle]                                         │
│                                                          │
│ [Cancel] [Save]                                          │
└──────────────────────────────────────────────────────────┘
```

**Test Routing** (Button):
- Open modal: Input sample ticket data (kategori, priority, user dept, dll.)
- Click [Test] → Backend dry-run routing logic → Show which rule matched + result assignment
- Use case: Validate rule before activate

---

## 6. Integrations & Channel Management

### 6.1. Layout (Integrations Landing)
```
┌─ Integrations ───────────────────────────────────────────┐
│ [Channels] [Services] [Webhooks]                         │
├──────────────────────────────────────────────────────────┤
│ Channel: WhatsApp ✓                      [Configure]    │
│ Status: Connected | Last sync: 2 min ago                 │
│ Gateway: Evolution API | Endpoint: https://evo.internal  │
│                                                          │
│ Channel: Microsoft Teams ✓               [Configure]    │
│ Channel: Email ⚠ (Auth expired)          [Configure]    │
│ Channel: Web Portal ✓                    [Configure]    │
├──────────────────────────────────────────────────────────┤
│ Service: Botpress ✓                      [Configure]    │
│ Service: jBPM ✓                          [Configure]    │
│ Service: Metabase ⚠ (Slow response)      [Configure]    │
│ Service: BookStack ✓                     [Configure]    │
│ Service: Keycloak ✓                      [View Only]    │
└──────────────────────────────────────────────────────────┘
```

### 6.2. Channel Configuration (WhatsApp via Evolution API)

**UI**:
```
┌─ WhatsApp Configuration ─────────────────────────────────┐
│ Gateway: Evolution API                                   │
│ Status: ✓ Connected                                      │
│                                                          │
│ API Endpoint*: [https://evolution.internal:8080]        │
│ API Key*: [***************************] [Show]           │
│ Instance Name: [helpdesk-bot]                            │
│                                                          │
│ Webhook URL (untuk Botpress):                            │
│ [https://serverpod.internal/webhook/whatsapp] [Copy]    │
│                                                          │
│ QR Code (untuk connect device):                          │
│ [Tampilkan QR] (fetch dari Evolution API)                │
│                                                          │
│ Connection Test:                                         │
│ [Test Connection] → Result: ✓ Success (200ms latency)    │
│                                                          │
│ Logs (Last 10 messages):                                 │
│ [View Logs] → Table (timestamp, sender, status, error)   │
│                                                          │
│ [Save] [Disconnect]                                      │
└──────────────────────────────────────────────────────────┘
```

**Actions**:
- [Test Connection]: API call ke Evolution API health endpoint
- [Tampilkan QR]: Fetch QR code untuk pair device (jika belum connected)
- [Disconnect]: Unpair device (confirmation required)

### 6.3. Service Configuration (Botpress)

**UI**:
```
┌─ Botpress Configuration ─────────────────────────────────┐
│ Status: ✓ Connected                                      │
│                                                          │
│ Botpress Server URL*:                                    │
│ [https://botpress.internal:3000]                         │
│                                                          │
│ Bot ID: [helpdesk-bot-v1]                                │
│                                                          │
│ Webhook Configuration:                                   │
│ Serverpod Endpoint untuk Botpress:                       │
│ [https://serverpod.internal/api/botpress/webhook]        │
│ (Copy this to Botpress webhook settings)                 │
│                                                          │
│ API Token (untuk Serverpod call Botpress)*:              │
│ [***************************] [Regenerate]               │
│                                                          │
│ [Test Connection] → Result: ✓ Bot responding             │
│                                                          │
│ NLU Stats (from Botpress API):                           │
│ - Total Intents: 25                                      │
│ - Avg Confidence: 87%                                    │
│ - Last Trained: 2 days ago                               │
│                                                          │
│ [Open Botpress Admin] [Save]                             │
└──────────────────────────────────────────────────────────┘
```

**Test Connection**: Send test message ke bot → Verify response

**Link to External**: [Open Botpress Admin] → Open Botpress admin UI in new tab

### 6.4. Service Configuration (Metabase)

**UI**:
```
┌─ Metabase Configuration ─────────────────────────────────┐
│ Status: ⚠ Connected (Degraded, slow response)            │
│                                                          │
│ Metabase URL*: [https://metabase.internal]               │
│ Secret Key (for embedding)*: [**********] [Show][Regen]  │
│                                                          │
│ Database Connections (managed in Metabase):              │
│ - PostgreSQL (helpdesk_db): ✓                            │
│ - MongoDB (helpdesk_logs): ✓                             │
│                                                          │
│ Embedded Dashboards:                                     │
│ - SLA Overview (ID: 12) [Preview]                        │
│ - Agent Performance (ID: 15) [Preview]                   │
│ [+ Add Dashboard] [Manage in Metabase]                   │
│                                                          │
│ Performance:                                             │
│ Avg Response Time: 2.5s ⚠ (threshold: 1s)               │
│ Last Check: 5 min ago                                    │
│                                                          │
│ [Test Connection] [Save] [Open Metabase Admin]           │
└──────────────────────────────────────────────────────────┘
```

**Degraded Warning**: Show alert jika response time > threshold, suggest optimization atau server upgrade

---

## 7. Security & Audit

### 7.1. Audit Log Viewer

**Layout**:
```
┌─ Audit Log ──────────────────────────────────────────────┐
│ Filter: [User▼] [Action Type▼] [Date Range]  [Search]   │
├──────────────────────────────────────────────────────────┤
│ Time       │ User         │ Action              │ Entity │
│ 2h ago     │ admin@co.com │ Update SLA          │ SLA:5  │
│ 5h ago     │ admin@co.com │ Create Category     │ Cat:26 │
│ 1d ago     │ admin@co.com │ Delete Agent        │ Usr:89 │
│ (Click row → Show detail modal with before/after values) │
├──────────────────────────────────────────────────────────┤
│ Pagination: [<] 1 2 3 ... 45 [>]                         │
│ [Export Log (CSV)]                                       │
└──────────────────────────────────────────────────────────┘
```

**Filter**:
- User: Dropdown (all admin users)
- Action Type: Create, Update, Delete, Login, Logout, Config Change
- Date Range: Picker (default: Last 7 days)
- Search: Free text (search in entity, action description)

**Detail Modal** (click row):
```
┌─ Audit Detail ───────────────────────────────────────────┐
│ Action: Update SLA Rule                                  │
│ User: admin@company.com (Admin User)                     │
│ Timestamp: 2 Nov 2025 14:30:25                           │
│ IP Address: 192.168.1.100                                │
│ User Agent: Chrome 119 on Windows                        │
│                                                          │
│ Changes:                                                 │
│ Field: response_sla                                      │
│ Old Value: 2 hours                                       │
│ New Value: 4 hours                                       │
│                                                          │
│ Field: escalation_enabled                                │
│ Old Value: false                                         │
│ New Value: true                                          │
│                                                          │
│ [Close]                                                  │
└──────────────────────────────────────────────────────────┘
```

### 7.2. Role Mapping (Info Only, Link to Keycloak)

**UI**:
```
┌─ Role Management ────────────────────────────────────────┐
│ Roles dikelola di Keycloak (External IAM)                │
│                                                          │
│ Roles Available:                                         │
│ - helpdesk-user (Basic access, buat tiket)              │
│ - helpdesk-agent (Handle tiket, akses konsol)           │
│ - helpdesk-supervisor (View reports, monitor)           │
│ - helpdesk-admin (Full system config)                   │
│                                                          │
│ User Assignment:                                         │
│ (Managed in Keycloak, not editable here)                 │
│                                                          │
│ [Open Keycloak Admin Console] (new tab)                 │
│                                                          │
│ Role Permissions Matrix (readonly, for reference):       │
│ | Permission         | User | Agent | Super | Admin |   │
│ | Create Ticket      |  ✓   |   ✓   |   ✓   |   ✓   |   │
│ | View All Tickets   |  -   |   ✓   |   ✓   |   ✓   |   │
│ | Edit SLA           |  -   |   -   |   -   |   ✓   |   │
│ | ... (full matrix)                                       │
└──────────────────────────────────────────────────────────┘
```

**Rationale**: Role management di Keycloak (single source of truth untuk IAM), app hanya show info + link

---

## 8. System Settings

### 8.1. General Settings

**UI**:
```
┌─ System Settings ────────────────────────────────────────┐
│ General:                                                 │
│ - System Name: [Helpdesk Portal]                         │
│ - Support Email: [support@company.com]                   │
│ - Default Language: [Bahasa Indonesia▼]                  │
│ - Timezone: [Asia/Jakarta▼]                              │
│                                                          │
│ Ticket Settings:                                         │
│ - Auto-close Resolved after: [7] days                    │
│ - Require CSAT for closure: [Toggle: No]                 │
│ - Allow user reopen Closed ticket: [Toggle: Yes]         │
│                                                          │
│ Notification Settings:                                   │
│ - Email notifications: [Toggle: Yes]                     │
│ - Browser push: [Toggle: Yes]                            │
│ - SMS notifications: [Toggle: No] (future)               │
│                                                          │
│ File Upload:                                             │
│ - Max file size: [10] MB                                 │
│ - Max files per ticket: [5]                              │
│ - Allowed types: [jpg, png, pdf, doc, zip] [Edit]        │
│                                                          │
│ [Save Settings]                                          │
└──────────────────────────────────────────────────────────┘
```

### 8.2. Email Templates (Optional)

**UI**: CRUD untuk email templates (Ticket Created, Assigned, Resolved, SLA Breach, dll.) dengan placeholder variables `{{ticket_id}}`, `{{user_name}}`, dsb.

---

## 9. States & Permissions

### 9.1. Unsaved Changes Warning

**Scenario**: Admin edit form, belum save, coba navigate away

**Modal**:
```
┌─ Unsaved Changes ────────────────────────────────────────┐
│ Anda memiliki perubahan yang belum disimpan.            │
│ Apakah Anda ingin menyimpan sebelum keluar?             │
│                                                          │
│ [Discard] [Cancel] [Save & Continue]                    │
└──────────────────────────────────────────────────────────┘
```

### 9.2. Insufficient Permission

**Scenario**: User dengan role supervisor coba akses Admin panel

**UI**: Redirect ke home atau show error page "Access Denied, contact admin"

---

**Next**: Lihat file 07-States-Edge-Cases.md untuk handling states global dan file 08-Accessibility-Responsive.md untuk spesifikasi accessibility.
