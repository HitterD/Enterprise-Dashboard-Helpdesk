# UI SPEC 05: Dashboard Supervisor & Reporting

**Platform Helpdesk Ticketing Enterprise - Flutter Web**

---

## Overview

Dashboard Supervisor dirancang untuk management view, fokus pada metrics, analytics, dan monitoring performa tim.

**Persona**: Supervisor/Manager helpdesk, akses untuk monitoring dan decision making  
**Goal**: Monitor SLA, agent performance, identify bottleneck, generate reports  
**Key Features**: Embedded Metabase dashboard, export data, time range filter

---

## 1. Layout Global Supervisor

### 1.1. Structure
```
┌─Sidebar(240px)─┬─ AppBar with Time Filter ────────────────────────────┐
│ [📊] Dashboard │ [Today][This Week][This Month][Custom]  [Export▼]   │
│ [⏱] SLA Report ├──────────────────────────────────────────────────────┤
│ [👥] Agent Perf│                                                      │
│ [🤖] Bot Analyt│ Main Content Area (Dashboard/Charts/Tables)          │
│ [⭐] CSAT      │                                                      │
│ [📥] Export    │                                                      │
│                │                                                      │
│ [👤] Supervisor│                                                      │
└────────────────┴──────────────────────────────────────────────────────┘
```

### 1.2. Time Filter (Global, Sticky AppBar)

**Tab Style**: [Today] [This Week] [This Month] [Custom Range ▼]

**Behavior**:
- Active tab: `primary-600` underline, bold
- Click tab → Update all charts/tables dengan filter baru
- Filter state: Persisted selama session (LocalStorage)
- Custom Range: Click → Date picker modal (from date, to date) → Apply

**Apply to**: Semua halaman supervisor (Dashboard, SLA, Agent Perf, Bot, CSAT)

**Display**: Show selected range di bawah tab: "Menampilkan data: 1 Nov - 30 Nov 2025"

---

## 2. Dashboard Overview (SLA & Volume)

### 2.1. Layout
```
┌─ KPI Cards (4 columns) ──────────────────────────────────┐
│ [Total Tiket]  [SLA Met]   [Avg Response] [CSAT Score]  │
│  1,245 (+12%)   92% (✓)    2.3h (-0.5h)   4.2/5 (⭐)    │
└──────────────────────────────────────────────────────────┘

┌─ Chart: Ticket Trend (8 col) ─┬─ SLA Status Pie (4 col) ┐
│ Line chart: Daily ticket      │ 🟢 Met: 920 (74%)        │
│ volume (last 30 days)         │ 🟠 At Risk: 200 (16%)    │
│                               │ 🔴 Breached: 125 (10%)   │
└───────────────────────────────┴──────────────────────────┘

┌─ Table: Top 5 Kategori by Volume ────────────────────────┐
│ Kategori          │ Total │ Avg Time │ SLA Met % │ Trend │
│ Network           │  345  │  3.2h    │  89%      │  ↑    │
│ Email             │  298  │  1.8h    │  94%      │  →    │
│ Software          │  256  │  4.5h    │  78%      │  ↓    │
└──────────────────────────────────────────────────────────┘

┌─ Chart: Volume by Channel (Bar) ──────────────────────────┐
│ WhatsApp: ████████ 450                                    │
│ Web:      ██████ 380                                      │
│ Email:    ████ 280                                        │
│ Teams:    ███ 135                                         │
└──────────────────────────────────────────────────────────┘
```

### 2.2. KPI Cards

**Structure** (4 cards, equal width):

**Card 1: Total Tiket**:
- Number: Display Large, bold "1,245"
- Change indicator: "+12%" (green up arrow) vs previous period
- Label: "Total Tiket" (Body Regular)
- Subtitle: "vs bulan lalu" (Body Small, grey)

**Card 2: SLA Met Percentage**:
- Number: "92%"
- Icon: ✓ (green) jika ≥ 90%, ⚠ (amber) jika 80-89%, ✖ (red) jika < 80%
- Label: "SLA Terpenuhi"
- Subtitle: "Response + Resolution"

**Card 3: Avg Response Time**:
- Number: "2.3h" (human-readable: 2 jam 18 menit)
- Change: "-0.5h" (green down arrow, faster is better)
- Label: "Rata-rata Response"

**Card 4: CSAT Score**:
- Number: "4.2/5"
- Stars: ⭐⭐⭐⭐☆ (4 filled stars)
- Change: "+0.1" (green)
- Label: "Customer Satisfaction"

**Interaction**: Click card → Drill down ke detail page (e.g., click CSAT → CSAT Report page)

### 2.3. Charts

**Ticket Trend (Line Chart)**:
- X-axis: Date (last 30 days atau sesuai filter)
- Y-axis: Number of tickets
- Lines: Created (blue), Resolved (green), optionally Backlog (grey)
- Tooltip: On hover, show exact value per date
- Implementation: Bisa pakai chart library (fl_chart) atau embed Metabase

**SLA Status (Pie/Donut Chart)**:
- Segments: Met (green), At Risk (amber), Breached (red)
- Center: Total tiket count
- Legend: Right side dengan percentage
- Click segment → Filter table di bawah by SLA status

**Volume by Channel (Horizontal Bar)**:
- Bars: Color per channel (WA green, Web blue, Email grey, Teams purple)
- Value label: Show number di end of bar
- Sort: Descending by volume

### 2.4. Table: Top Kategori

**Columns**:
- Kategori: Name (clickable → filter by category)
- Total: Count
- Avg Time: Response + Resolution average
- SLA Met %: Percentage dengan color indicator
- Trend: Icon ↑ (up), → (flat), ↓ (down) vs previous period

**Sort**: Default by Total desc, allow sort by any column

**Pagination**: Show top 5, "Lihat Semua" → Full table page

---

## 3. SLA Report (Breakdown Detail)

### 3.1. Layout
```
┌─ Summary Cards ──────────────────────────────────────────┐
│ [Response SLA Met] [Resolution SLA Met] [Avg Breach Time]│
│  89% (905/1015)     85% (863/1015)      4.2h             │
└──────────────────────────────────────────────────────────┘

┌─ SLA Breakdown by Kategori (Table) ──────────────────────┐
│ Kategori   │ Response SLA │ Resolution SLA │ Breached  │
│            │ Met / Total  │ Met / Total    │ Tiket     │
│ Network    │  92% (318/345) │ 88% (304/345) │  41      │
│ Email      │  95% (284/298) │ 91% (271/298) │  27      │
└──────────────────────────────────────────────────────────┘

┌─ SLA Trend Chart (Line) ─────────────────────────────────┐
│ Daily SLA Met % over time (separate lines Response/Resol)│
└──────────────────────────────────────────────────────────┘

┌─ Breached Tickets (Table) ───────────────────────────────┐
│ ID       │ Judul        │ Kategori │ Breach Time │ Agent │
│ TICK-123 │ Network...   │ Network  │  +2.5h      │ John  │
│ (Filter: Show only breached, sort by breach time desc)    │
└──────────────────────────────────────────────────────────┘
```

### 3.2. Summary Cards

**Response SLA Met**: Percentage + count "(905/1015)"

**Resolution SLA Met**: Separate metric

**Avg Breach Time**: Average durasi breach (untuk tiket yang breached)

### 3.3. SLA Breakdown Table

**Purpose**: Identify kategori dengan SLA problem

**Columns**: Kategori, Response SLA (%), Resolution SLA (%), Breached Count, Avg Breach Duration

**Color Coding**: 
- ≥ 90%: Green
- 80-89%: Amber
- < 80%: Red

**Sort**: Default by Breached Count desc

**Action**: Click kategori → Drill down view

### 3.4. Breached Tickets Table

**Purpose**: List semua tiket yang SLA breached untuk investigation

**Columns**: ID (clickable), Judul, Kategori, Breach Time (+2.5h = 2.5 jam over SLA), Agent, Priority

**Filter**: Status (Active breach vs Resolved breach)

**Export**: Button "Export Breached Tickets" → CSV

---

## 4. Agent Performance

### 4.1. Layout
```
┌─ Agent Summary Cards ────────────────────────────────────┐
│ [Total Agents] [Online Now] [Avg Tickets/Agent/Day]      │
│   12           8            15.3                          │
└──────────────────────────────────────────────────────────┘

┌─ Agent Leaderboard (Table) ──────────────────────────────┐
│ Agent     │ Tickets │ Avg   │ CSAT │ SLA  │ Status      │
│           │ Resolved│ Time  │ Score│ Met% │             │
│ John Doe  │  156    │  2.1h │ 4.5  │ 92%  │ 🟢 Online   │
│ Jane Smith│  142    │  2.8h │ 4.3  │ 89%  │ 🟢 Online   │
│ (Sort by any column, default by Tickets desc)            │
└──────────────────────────────────────────────────────────┘

┌─ Agent Activity Heatmap (Optional) ──────────────────────┐
│ Visual heatmap: Hour of day (X) vs Day of week (Y)      │
│ Color intensity: Ticket volume per hour                 │
└──────────────────────────────────────────────────────────┘

┌─ Agent Workload Distribution (Bar Chart) ────────────────┐
│ X: Agent name, Y: Current open tickets                  │
│ Color: Red if overload (>20), Amber if high (10-20)     │
└──────────────────────────────────────────────────────────┘
```

### 4.2. Agent Leaderboard

**Purpose**: Gamification + identify top/bottom performers

**Metrics**:
- **Tickets Resolved**: Count (dalam time filter)
- **Avg Handling Time**: (Resolution time - Created time) average
- **CSAT Score**: Average rating dari feedback
- **SLA Met %**: Percentage tiket agent yang SLA met
- **Status**: Online/Away/Offline (realtime)

**Sort**: Multi-column sort, default by Tickets Resolved desc

**Drill Down**: Click agent → Agent detail page (all tickets, performance trend chart)

### 4.3. Agent Detail Page

**Layout** (when click agent from leaderboard):
```
┌─ Agent Profile ──────────────────────────────────────────┐
│ [Avatar] John Doe (john@company.com)                     │
│ Team: Network Support | Status: 🟢 Online                │
│ Total Resolved: 156 | Avg Time: 2.1h | CSAT: 4.5/5      │
└──────────────────────────────────────────────────────────┘

┌─ Performance Trend (Line Chart) ─────────────────────────┐
│ Daily resolved tickets over time (last 30 days)          │
└──────────────────────────────────────────────────────────┘

┌─ Tickets Handled (Table) ────────────────────────────────┐
│ All tickets assigned to this agent (paginated)           │
└──────────────────────────────────────────────────────────┘
```

---

## 5. Bot Analytics (Deflection & Intent)

### 5.1. Layout
```
┌─ Bot Summary Cards ──────────────────────────────────────┐
│ [Total Conversations] [Deflection Rate] [Avg Satisfaction]│
│   1,850               64%              4.1/5              │
└──────────────────────────────────────────────────────────┘

┌─ Deflection Funnel (Visual) ─────────────────────────────┐
│ Total Conversations: 1,850                               │
│   ├─ Resolved by Bot: 1,184 (64%)  ← DEFLECTION         │
│   └─ Escalated to Agent: 666 (36%)                       │
│       ├─ Could have been deflected: 200 (30% of escal)   │
│       └─ Correctly escalated: 466                        │
└──────────────────────────────────────────────────────────┘

┌─ Top Intents (Table) ────────────────────────────────────┐
│ Intent            │ Count │ Resolved │ Escalated │ Conf │
│ reset_password    │  420  │  380(90%)│  40(10%)  │ 92%  │
│ network_issue     │  310  │  150(48%)│  160(52%) │ 78%  │
│ (Sort by Count desc, identify low resolution intents)    │
└──────────────────────────────────────────────────────────┘

┌─ Unresolved Questions (Table) ───────────────────────────┐
│ User Query                          │ Count │ Action     │
│ "Bagaimana cara upgrade RAM laptop?"│  15   │ [Add to KB]│
│ "Kapan server maintenance selesai?" │  12   │ [Add to KB]│
│ (Identify gap in KB for improvement)                     │
└──────────────────────────────────────────────────────────┘
```

### 5.2. Metrics Explanation

**Deflection Rate**: % conversations resolved by bot tanpa escalate ke agent (Goal: > 60%)

**Avg Satisfaction**: Rating dari bot conversation feedback (optional)

**Top Intents**: Intent recognition dari Botpress NLU, sort by volume

**Confidence Score**: NLU confidence, low confidence (<70%) indicate perlu training data lebih

**Unresolved Questions**: Query user yang bot tidak bisa jawab (fallback intent) → Opportunity untuk tambah KB article

### 5.3. Improvement Actions

**[Add to KB] Button**: Click → Pre-fill form buat KB article baru (di BookStack) dengan query sebagai title

**Intent Training**: Link ke Botpress admin untuk retrain model

---

## 6. CSAT Report

### 6.1. Layout
```
┌─ CSAT Summary Cards ─────────────────────────────────────┐
│ [Overall CSAT] [Response Rate] [Promoters (4-5⭐)]       │
│  4.2/5         68%            75%                        │
└──────────────────────────────────────────────────────────┘

┌─ Rating Distribution (Bar Chart) ────────────────────────┐
│ 5⭐: ████████████ 420 (42%)                              │
│ 4⭐: ████████ 330 (33%)                                  │
│ 3⭐: ███ 150 (15%)                                       │
│ 2⭐: ██ 70 (7%)                                          │
│ 1⭐: █ 30 (3%)                                           │
└──────────────────────────────────────────────────────────┘

┌─ CSAT by Kategori (Table) ───────────────────────────────┐
│ Kategori   │ Avg CSAT │ Response Rate │ Low Ratings     │
│ Network    │  4.3     │  72%          │  12 (3%)        │
│ Email      │  4.5     │  80%          │  5 (2%)         │
│ Software   │  3.8     │  60%          │  35 (15%) ⚠     │
│ (Identify problem categories)                            │
└──────────────────────────────────────────────────────────┘

┌─ CSAT by Agent (Table) ──────────────────────────────────┐
│ Agent      │ Avg CSAT │ Total Rated │ Trend           │
│ John Doe   │  4.6     │  85         │  ↑              │
│ Jane Smith │  4.4     │  78         │  →              │
│ (Identify coaching opportunities)                        │
└──────────────────────────────────────────────────────────┘

┌─ Recent Feedback (List) ─────────────────────────────────┐
│ ⭐⭐⭐⭐⭐ TICK-123 - "Fast response!" - 2h ago           │
│ ⭐⭐ TICK-120 - "Took too long" - 5h ago                │
│ (Show recent with comments, filter low rating for review) │
└──────────────────────────────────────────────────────────┘
```

### 6.2. Key Metrics

**Overall CSAT**: Weighted average (1-5 stars)

**Response Rate**: % tiket resolved yang dapat CSAT feedback (low rate = need reminder)

**Promoters**: % rating 4-5 stars (high satisfaction)

**Detractors**: % rating 1-2 stars (need follow-up)

### 6.3. Actions

**Low Rating Alert**: Highlight kategori/agent dengan rating < 3.5 (amber), < 3.0 (red)

**Click Feedback**: Open modal showing full ticket context + feedback comment

**Filter**: By rating (1-5 stars), by kategori, by agent, by date

---

## 7. Export Data

### 7.1. Layout
```
┌─ Export Data ────────────────────────────────────────────┐
│ Pilih Report:                                            │
│ [Dropdown: Dashboard | SLA | Agent | Bot | CSAT]         │
│                                                          │
│ Time Range:                                              │
│ [Today] [This Week] [This Month] [Custom Range]         │
│                                                          │
│ Format:                                                  │
│ [CSV] [Excel] [PDF]                                      │
│                                                          │
│ Include:                                                 │
│ [✓] Summary                                              │
│ [✓] Detailed Data                                        │
│ [✓] Charts (PDF only)                                    │
│                                                          │
│ [Generate Report]                                        │
└──────────────────────────────────────────────────────────┘

┌─ Export History ─────────────────────────────────────────┐
│ report_sla_nov2025.csv - 2 Nov 15:30 [Download]         │
│ report_agent_week44.pdf - 1 Nov 10:20 [Download]        │
└──────────────────────────────────────────────────────────┘
```

### 7.2. Export Options

**Report Type**: Dropdown select which dashboard to export

**Format**:
- **CSV**: Raw data, good for Excel import
- **Excel**: Formatted dengan header, formulas
- **PDF**: Visual report dengan charts + tables

**Include Options**:
- Summary: KPI cards summary
- Detailed Data: Full table data
- Charts: Visual charts (PDF only, embedded as image)

**Generate**: 
- Click → Backend generate report → Progress bar
- Success → Download file atau send email link
- Save to export history (last 30 days)

### 7.3. Scheduled Export (Optional)

**UI**:
```
┌─ Schedule Report ────────────────────────────────────────┐
│ Report: [SLA Report]                                     │
│ Frequency: [Daily | Weekly | Monthly]                    │
│ Send to: [email@company.com]                             │
│ Format: [PDF]                                            │
│ [Save Schedule]                                          │
└──────────────────────────────────────────────────────────┘
```

**Behavior**: Backend cron job generate & email report sesuai schedule

---

## 8. Embedded Metabase Dashboard

### 8.1. Integration Pattern

**Use Case**: Complex custom dashboard yang sulit dibuat native di Flutter, leverage Metabase BI power.

**Implementation**:
- Serverpod backend generate **signed embedding URL** (secure JWT)
- Flutter Web render `HtmlElementView` with iframe pointing to Metabase URL
- URL includes filter parameter (e.g., team_id, time_range) untuk RLS (Row-Level Security)

**UI**:
```
┌─ Metabase Dashboard (Embedded) ──────────────────────────┐
│ <iframe src="https://metabase.internal/embed/dash/..."/> │
│ (Full interactive Metabase dashboard)                    │
│ User can interact: filter, drill down, hover tooltip     │
└──────────────────────────────────────────────────────────┘
```

### 8.2. Loading & Error States

**Loading**: Show skeleton frame dengan spinner center "Memuat dashboard..."

**Error** (Metabase down atau JWT invalid):
```
┌──────────────────────────────────┐
│    [⚠ Icon]                      │
│    Dashboard Tidak Tersedia      │
│    Silakan coba lagi nanti      │
│    [Reload]                      │
└──────────────────────────────────┘
```

**Fallback**: Jika Metabase critical down, show static summary cards (pre-calculated dari cache)

### 8.3. Refresh Button

**UI**: Button "↻ Refresh Dashboard" di top right iframe

**Action**: Regenerate signed URL with new timestamp → Reload iframe

---

## 9. Responsive Behavior

**Desktop (≥1280px)**: Full layout dengan sidebar + multi-column dashboard

**Tablet (768-1279px)**:
- Sidebar collapse atau hidden (hamburger menu)
- Charts/cards: 2-column grid instead of 4
- Tables: Horizontal scroll

**Mobile (<768px)**:
- Stack layout: Cards vertical
- Charts: Full width, scrollable
- Tables: Switch to card list view
- Time filter: Dropdown instead of tab

---

**Next**: Lihat file 06-UI-Admin-Panel.md untuk antarmuka konfigurasi sistem.
