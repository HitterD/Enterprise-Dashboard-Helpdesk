# UI SPEC 01: Design System & Prinsip UX Global

**Platform Helpdesk Ticketing Enterprise - Flutter Web**

---

## 1. Design Principles

### 1.1. Clarity First
Setiap elemen UI memiliki tujuan jelas. Label eksplisit, hierarchy tegas, minimalis.

### 1.2. Productivity-Oriented
Agent adalah power user. Keyboard shortcuts, quick actions, 1-click untuk aksi umum, saved preferences, realtime updates.

### 1.3. Consistency Across Contexts
Komponen identik di semua area. Button style, status badge, form validation pattern konsisten.

### 1.4. Progressive Disclosure
Info penting visible, detail dalam collapsible/drawer/modal. Show more untuk long content.

### 1.5. Realtime Awareness
Badge counter, toast notification, live update, conflict warning, visual indicator terkini.

### 1.6. Accessible by Default
Contrast 4.5:1 (WCAG AA), keyboard accessible, focus state jelas, screen reader support.

---

## 2. Tipografi

| Style | Weight | Size | Line Height | Use Case |
|-------|--------|------|-------------|----------|
| Display Large | Bold 700 | 32px | 40px | Hero title |
| Heading 1 | SemiBold 600 | 24px | 32px | Page title |
| Heading 2 | SemiBold 600 | 20px | 28px | Card title |
| Heading 3 | Medium 500 | 16px | 24px | Section header |
| Body Large | Regular 400 | 16px | 24px | Form label |
| Body Regular | Regular 400 | 14px | 20px | Default text |
| Body Small | Regular 400 | 12px | 16px | Helper text |
| Label | Medium 500 | 14px | 20px | Button, badge |
| Monospace | Mono 400 | 13px | 20px | Ticket ID, log |

**Font**: Inter/Roboto (sans), JetBrains Mono (mono)  
**Implementasi**: `TextTheme` dalam `ThemeData`

---

## 3. Spacing (8-Point Grid)

| Token | Value | Use Case |
|-------|-------|----------|
| space-2xs | 4px | Icon padding |
| space-xs | 8px | List gap |
| space-sm | 12px | Form gap |
| space-md | 16px | Default padding |
| space-lg | 24px | Section gap |
| space-xl | 32px | Page margin |
| space-2xl | 48px | Major divider |

**Grid**: 12-col (desktop), 8-col (tablet), 4-col (mobile)

---

## 4. Color System

### Primary (Brand)
- `primary-600` #2563EB → Button, link (light)
- `primary-400` #60A5FA → Link (dark)
- `primary-50` #EFF6FF → BG accent (light)
- `primary-900` #1E3A8A → BG accent (dark)

### Neutral
- Light: BG `grey-50`, Surface `white`, Border `grey-200`, Text `grey-900`
- Dark: BG `grey-900`, Surface `grey-800`, Border `grey-700`, Text `grey-50`

### Semantic
| Type | Light BG/Text | Dark BG/Text | Use |
|------|---------------|--------------|-----|
| Success | Green 50 / 700 | Green 900 / 300 | Resolved, SLA met |
| Warning | Amber 50 / 800 | Amber 900 / 300 | SLA at risk |
| Danger | Red 50 / 700 | Red 900 / 300 | SLA breached, error |
| Info | Blue 50 / 700 | Blue 900 / 300 | Neutral info |

### Status Tiket
| Status | Light | Dark | Style |
|--------|-------|------|-------|
| New | Blue 50/700 | Blue 900/300 | Solid bold |
| Open | Cyan 50/700 | Cyan 900/300 | Solid |
| In Progress | Amber 50/800 | Amber 900/300 | Solid |
| Pending | Grey 100/700 | Grey 700/300 | Outline |
| Resolved | Green 50/700 | Green 900/300 | Solid |
| Closed | Grey 200/600 | Grey 800/400 | Subtle |

---

## 5. Komponen Dasar

### 5.1. AppBar
- Height: 64px, fixed position
- Content: Logo/Menu (left), Breadcrumb (center), Search/Notif/Theme/User (right)
- Shadow: 2dp saat scroll

### 5.2. Sidebar
- Width: 240px (expanded), 64px (collapsed)
- Active item: `primary-50` BG, border left 3px `primary-600`
- Collapse animation: 300ms ease

### 5.3. Tab
- Style: Underline, Height: 48px
- Active: Border bottom 2px `primary-600`, bold text
- Scrollable horizontal jika overflow

### 5.4. Card
- Border: 1px, Radius: 8px, Padding: 16px
- Shadow: 1dp default, 4dp hover (clickable)

### 5.5. Badge (Status)
- Height: 24px, Radius: 12px (pill)
- Typography: Medium 500, 12px
- Optional leading icon 12px

### 5.6. Table/List
- Header: `grey-50` BG, border bottom 2px
- Row: 12px vertical padding, hover `grey-50`
- List item: Min 64px, 16px padding

### 5.7. Filter Chip
- Height: 32px, Radius: 16px
- Active: `primary-50` BG, border `primary-600`
- Close icon untuk removable

### 5.8. Form Field
- Height: 48px, Radius: 8px
- Focus: Border `primary-600`, shadow `primary-100`
- Error: Border `red-600`, helper text merah
- Label: Floating atau top

### 5.9. Button

| Variant | BG | Text | Use |
|---------|----|----- |-----|
| Primary | `primary-600` | White | Main CTA |
| Secondary | `grey-100` | `grey-900` | Secondary |
| Outline | Transparent | `grey-700` | Tertiary |
| Ghost | Transparent | `grey-700` | Icon button |
| Danger | `red-600` | White | Destructive |

- Height: 40px (default), 48px (large), 32px (small)
- Radius: 8px
- States: hover (darken 10%), active (darken 20%), disabled (opacity 40%), loading (spinner)

### 5.10. Dialog (Modal)
- Max width: 480px (S), 640px (M), 960px (L)
- Padding: 24px, Radius: 12px
- Overlay: Black 40% opacity
- Animation: Fade + scale 200ms
- Structure: Header (title + close), Body (scrollable), Footer (actions)

### 5.11. Drawer
- Width: 360px (standard), 480px (wide)
- Position: Right (detail), Left (mobile menu)
- Shadow: 8dp, Slide animation 250ms

### 5.12. Toast/Snackbar
- Position: Bottom center (16px from bottom)
- BG: `grey-800` 95% opacity
- Duration: 4s (default), 6s (with action)
- Variants: Success/Error/Info dengan icon

---

## 6. Implementasi Flutter

### 6.1. ThemeData
Buat custom theme dengan:
- `colorScheme` untuk primary/secondary/error colors
- `textTheme` untuk semua typography styles
- Component themes: `elevatedButtonTheme`, `inputDecorationTheme`, dll.

### 6.2. Reusable Widgets
Widget library: `AppButton`, `AppCard`, `AppBadge`, `AppTextField`, `AppDialog`, dll.  
API konsisten dengan parameter variant dan state.

### 6.3. Design Tokens
Class `AppColors`, `AppSpacing`, `AppTypography`, `AppBorderRadius` dengan constant values.

### 6.4. Responsive
Helper untuk breakpoint menggunakan `MediaQuery` dan `LayoutBuilder`.

### 6.5. Theme Toggle
Provider/Bloc pattern untuk manage light/dark theme state global.

---

**Next**: Lihat file 02-Information-Architecture.md untuk struktur navigasi lengkap.
