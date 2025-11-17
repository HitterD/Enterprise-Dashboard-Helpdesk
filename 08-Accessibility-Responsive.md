# UI SPEC 08: Accessibility & Responsiveness

**Platform Helpdesk Ticketing Enterprise - Flutter Web**

---

## Overview

Dokumen ini mendefinisikan standar accessibility (WCAG 2.1 AA) dan responsive design untuk memastikan platform dapat diakses oleh semua user dan berfungsi optimal di berbagai device.

**Target**: WCAG 2.1 Level AA compliance + Responsive di desktop, tablet, mobile

---

## 1. Accessibility Standards (WCAG 2.1 AA)

### 1.1. Color Contrast Ratios

**Requirement**: Minimum contrast ratio untuk text dan interactive elements

| Element Type | Minimum Ratio | Standard |
|--------------|---------------|----------|
| Normal text (< 18px) | 4.5:1 | WCAG AA |
| Large text (≥ 18px or ≥ 14px bold) | 3:1 | WCAG AA |
| UI components (button, input border) | 3:1 | WCAG AA |
| Graphical objects (icon, chart) | 3:1 | WCAG AA |

**Implementation**:
- Test semua color combinations dengan contrast checker tool
- Light theme: Text `grey-900` (#111827) on `white` = 19:1 ✓
- Dark theme: Text `grey-50` (#F9FAFB) on `grey-900` = 18:1 ✓
- Primary button: White text on `primary-600` (#2563EB) = 8.6:1 ✓
- Danger button: White text on `red-600` (#DC2626) = 7.2:1 ✓

**Warning States**: Amber text on white = 2.3:1 ✗ → Use `amber-800` untuk text agar ≥ 4.5:1 ✓

### 1.2. Keyboard Navigation

**Requirement**: Semua interactive element dapat diakses via keyboard

**Tab Order**:
- Logical order: Top to bottom, left to right
- Skip links: Provide "Skip to main content" link (hidden, visible on focus)
- Focus trap: Modal/drawer trap focus inside (Tab cycle within modal, Esc to close)

**Focus State**:
- **Visible Indicator**: 3px outline `primary-600` dengan 3px offset (gap)
- **All Elements**: Button, link, input, dropdown, checkbox, radio, tab
- **Custom Widgets**: Ensure focusable dengan `tabindex="0"`

**Keyboard Shortcuts** (from file 04):
- Global: `J/K` (navigate), `E` (edit), `T` (take), `/` (search), `Esc` (close)
- Respect OS shortcuts: Ctrl+C (copy), Ctrl+V (paste), Ctrl+Z (undo)
- Provide shortcut help modal (`?` key)

**Implementation Flutter**:
- Use `FocusNode` untuk manage focus
- `Shortcuts` widget untuk define keyboard shortcuts
- `Actions` widget untuk bind action
- Test dengan Tab key navigation flow

### 1.3. Screen Reader Support

**Requirement**: Semantic HTML, ARIA labels, announcement

**Semantic Elements**:
- Use `<button>` bukan `<div onclick>` (Flutter: `ElevatedButton` vs `GestureDetector`)
- Use `<input type="text">` bukan custom paint
- Use `<nav>`, `<main>`, `<aside>`, `<header>` untuk structure

**ARIA Labels**:
```dart
// Flutter Semantics widget
Semantics(
  label: 'Buat tiket baru',
  hint: 'Tekan untuk membuka form tiket',
  button: true,
  child: ElevatedButton(...)
)
```

**Required ARIA**:
- Icon button (no text): `aria-label="Close"` atau `Semantics(label: 'Tutup')`
- Image: `alt="Screenshot error message"` atau `Semantics(image: true, label: ...)`
- Form field: Label association (implicit atau explicit)
- Status badge: `role="status"` untuk dynamic content
- Live region: `aria-live="polite"` untuk notification, toast

**Screen Reader Testing**: Test dengan NVDA (Windows), JAWS, VoiceOver (Mac), TalkBack (Android)

### 1.4. Text & Typography

**Requirement**: Readable, scalable, tidak bergantung pada warna saja

**Font Size**:
- Minimum body text: 14px (sudah defined di file 01)
- Allow user zoom: Support browser zoom 200% tanpa loss of content/functionality
- Relative units: Prefer `rem` atau `em` over hardcoded `px` (untuk CSS, Flutter gunakan scale factor)

**Line Height**: 1.5 untuk body text (sudah defined: 20px/14px = 1.43 ✓)

**Color Dependency**:
- Jangan gunakan color saja untuk convey information
- Example: SLA breach → Red color + icon (✖) + label "Breached"
- Status badge → Color + text label, not color only

### 1.5. Touch Target Size (Mobile)

**Requirement**: Minimum touch target 44x44 px (iOS HIG, Android Material)

**Implementation**:
- Button height: 48px (default, sudah memenuhi)
- Icon button: 40x40 minimum (dengan padding)
- List item: 64px height minimum (sudah defined)
- Spacing: 8px gap antar touch targets untuk prevent mis-tap

**Flutter**: Gunakan `MaterialStateProperty` untuk define minimum size

### 1.6. Animations & Motion

**Requirement**: Respect `prefers-reduced-motion` untuk user dengan motion sensitivity

**Implementation**:
```dart
// Check system preference
final reducedMotion = MediaQuery.of(context).disableAnimations;

// Conditional animation
duration: reducedMotion ? Duration.zero : Duration(milliseconds: 300);
```

**Safe Animations**: 
- Fade: Safe
- Slide: Safe (jika < 200px distance)
- Scale: Use sparingly
- Rotate, Parallax: Avoid atau disable jika reduced motion

### 1.7. Error Identification & Suggestions

**Requirement**: Error harus clearly identified + provide suggestion

**Pattern**:
- Visual indicator: Red border, red text, icon (✖)
- Text description: "Email wajib diisi" (jelas, actionable)
- Suggestion: "Format: nama@domain.com" (jika format error)
- Programmatic association: Error message linked to field (via `aria-describedby` atau Flutter `Semantics`)

---

## 2. Responsive Design

### 2.1. Breakpoints

**Defined Breakpoints** (from file 01):

| Name | Range | Layout Strategy |
|------|-------|-----------------|
| **Desktop** | ≥ 1280px | Full layout, sidebar, multi-column dashboard |
| **Tablet** | 768px - 1279px | Sidebar collapse/hidden, 2-column grid, horizontal scroll table |
| **Mobile** | < 768px | Stack vertical, sidebar → drawer, table → card list |

**Implementation Flutter**:
```dart
// LayoutBuilder untuk conditional rendering
LayoutBuilder(
  builder: (context, constraints) {
    if (constraints.maxWidth >= 1280) {
      return DesktopLayout();
    } else if (constraints.maxWidth >= 768) {
      return TabletLayout();
    } else {
      return MobileLayout();
    }
  }
)
```

### 2.2. Responsive Patterns per Component

#### 2.2.1. AppBar

**Desktop**: Logo + Menu horizontal + Search + Actions (right)

**Tablet**: Logo + Menu collapse (hamburger) + Actions

**Mobile**: Hamburger + Logo/Title + Minimal actions (search icon, user)

#### 2.2.2. Sidebar

**Desktop**: 240px visible (expanded), collapsible to 64px

**Tablet**: Collapsed (64px) default, atau hidden → hamburger menu

**Mobile**: Hidden, access via hamburger → drawer overlay (slide from left)

#### 2.2.3. Detail Panel (Agent Console)

**Desktop**: Right panel 360px (resizable 320-480px)

**Tablet**: Full-width drawer overlay (slide from right)

**Mobile**: Full-page navigation (push to detail page, back button to list)

#### 2.2.4. Table

**Desktop**: Full table dengan scroll horizontal jika banyak column

**Tablet**: Horizontal scroll, atau hide non-critical columns

**Mobile**: Switch to card list view (example from file 03):
```
┌─────────────────────────────┐
│ [TICK-123][Badge][SLA]      │
│ Judul tiket...              │
│ Kategori | 2 jam lalu       │
└─────────────────────────────┘
```

**Columns Priority** (desktop → mobile):
1. Essential: ID, Title, Status
2. Important: Category, SLA, Updated
3. Optional: Agent, Priority (hide di mobile)

#### 2.2.5. Dashboard Cards

**Desktop**: 4-column grid (KPI cards)

**Tablet**: 2-column grid

**Mobile**: 1-column stack (full width)

#### 2.2.6. Charts

**Desktop**: Multi-column layout (e.g., chart 8-col + stats 4-col)

**Tablet**: Full width (stack vertical)

**Mobile**: Full width, scrollable horizontal (jika terlalu dense)

**Implementation**: Use responsive chart library atau embed Metabase dengan responsive iframe

#### 2.2.7. Form

**Desktop**: 2-column (form 60% + info panel 40%)

**Tablet**: Stack vertical (form full width → info panel below)

**Mobile**: Full width, single column

#### 2.2.8. Modal/Dialog

**Desktop**: Center modal, max width 640px

**Tablet**: Center modal, max width 90vw

**Mobile**: Full-screen modal (slide up from bottom) atau near full-screen (16px margin)

#### 2.2.9. Filter Drawer

**Desktop**: Slide from right, 360px width

**Tablet**: Slide from right, 50vw width

**Mobile**: Slide up from bottom (bottom sheet pattern) atau full-screen

### 2.3. Responsive Typography

**Strategy**: Scale font size based on viewport (optional, use sparingly)

**Implementation**:
```dart
// Base size 14px desktop, 13px mobile (subtle)
final baseFontSize = MediaQuery.of(context).size.width < 768 ? 13.0 : 14.0;
```

**Warning**: Jangan scale terlalu agresif, maintain readability

**Better Approach**: Keep font size sama, adjust spacing dan layout

### 2.4. Touch vs Mouse Interactions

**Mouse** (Desktop):
- Hover states: Background change, underline, tooltip
- Right-click: Context menu
- Double-click: Quick action (optional)

**Touch** (Mobile/Tablet):
- Hover: N/A (jangan rely on hover untuk critical info)
- Long-press: Context menu alternative
- Swipe: Optional gesture (e.g., swipe to delete, swipe to next ticket)

**Pattern**: Always provide button/icon alternative untuk mouse hover actions

### 2.5. Orientation (Mobile)

**Portrait** (Default): Vertical stack, standard layout

**Landscape**: 
- More horizontal space → Consider 2-column untuk form
- AppBar: Reduce height dari 64px ke 56px untuk more screen space
- Keyboard: Aware of keyboard overlap (use `MediaQuery.of(context).viewInsets.bottom`)

### 2.6. Safe Area (Mobile)

**iOS Notch/Dynamic Island**: Use `SafeArea` widget Flutter

**Android Navigation Bar**: Respect system UI insets

**Implementation**:
```dart
SafeArea(
  child: Scaffold(...)
)
```

### 2.7. Performance Considerations

**Image Optimization**:
- Desktop: Load high-res image
- Mobile: Load lower-res atau use `srcset` equivalent (Flutter: conditional asset loading)

**Lazy Loading**:
- Infinite scroll: Load 20 items per batch (mobile/tablet)
- Pagination: Load full page (desktop)

**Bundle Size**:
- Code splitting: Lazy load admin panel (tidak semua user akses)
- Tree shaking: Remove unused widgets/libraries

---

## 3. Internationalization (i18n) Preparation

**Requirement**: Design untuk support multi-language (phase 2)

**Considerations**:
- **Text Expansion**: German/French bisa 30% lebih panjang dari English → Allocate space
- **RTL Languages**: Arabic/Hebrew → Mirror layout (future support)
- **Date/Time Format**: ISO format di backend, locale format di frontend (use `intl` package Flutter)
- **Number Format**: Decimal separator (1,234.56 vs 1.234,56)

**Implementation**:
- Avoid hardcoded strings, use i18n keys
- Avoid icon-only buttons (tambah text atau tooltip)
- Test dengan long text (simulate German) untuk check truncation/overflow

---

## 4. Testing Checklist

### 4.1. Accessibility Testing

**Manual Tests**:
- [ ] Tab navigation: Semua interactive element accessible, logical order
- [ ] Focus visible: Outline jelas di semua element
- [ ] Screen reader: Announcement make sense, label ada semua
- [ ] Color contrast: Pass WCAG AA tool check
- [ ] Keyboard only: Dapat complete task tanpa mouse
- [ ] Zoom 200%: Content masih accessible, tidak ada overlap

**Tools**:
- Chrome Lighthouse Accessibility Audit
- axe DevTools
- WAVE browser extension
- Flutter Semantics Debugger

**Screen Reader Testing**:
- NVDA (Windows, free)
- JAWS (Windows, paid)
- VoiceOver (Mac, built-in): Cmd+F5
- TalkBack (Android): Settings > Accessibility

### 4.2. Responsive Testing

**Manual Tests**:
- [ ] Desktop (1920x1080, 1440x900, 1280x720)
- [ ] Tablet (iPad 1024x768, Surface 1366x768)
- [ ] Mobile (iPhone 375x667, Android 360x640)
- [ ] Landscape orientation (mobile/tablet)
- [ ] Zoom in/out browser (50% - 200%)

**Tools**:
- Chrome DevTools Device Emulator
- Firefox Responsive Design Mode
- Real device testing (iOS Safari, Android Chrome)
- BrowserStack (cross-browser, multiple devices)

**Checklist per Breakpoint**:
- [ ] Layout tidak break (no horizontal scroll unintended)
- [ ] Text readable (tidak terlalu kecil)
- [ ] Buttons/touch target adequate size (44x44 minimum)
- [ ] Images/charts scale properly
- [ ] No content cut off atau overlap

### 4.3. Performance Testing

**Metrics** (Flutter Web):
- First Contentful Paint (FCP): < 1.5s
- Largest Contentful Paint (LCP): < 2.5s
- Time to Interactive (TTI): < 3.5s
- Cumulative Layout Shift (CLS): < 0.1

**Tools**:
- Chrome Lighthouse Performance Audit
- WebPageTest
- Flutter DevTools Performance tab

**Optimization**:
- Code splitting (lazy load routes)
- Image optimization (compress, WebP format)
- Minimize main.dart.js size (tree shaking)
- Use CanvasKit vs HTML renderer (trade-off: size vs performance)

---

## 5. Accessibility Features (Enhanced)

### 5.1. Skip Links

**Purpose**: Allow keyboard user skip to main content (bypass navigation)

**Implementation**:
```dart
// Hidden by default, visible on focus
FocusableActionDetector(
  child: Text('Skip to main content'),
  onFocus: () => show link,
)
```

**Position**: First focusable element di page

### 5.2. Landmark Regions

**Purpose**: Screen reader user dapat navigate by landmark

**Regions**:
- `<header>`: AppBar
- `<nav>`: Sidebar
- `<main>`: Main content area
- `<aside>`: Detail panel, filter drawer
- `<footer>`: Page footer (jika ada)

**Flutter**: Use `Semantics` widget dengan `container: true` + appropriate label

### 5.3. Live Regions (Announcements)

**Purpose**: Announce dynamic content change ke screen reader

**Use Cases**:
- Toast notification
- Realtime tiket update
- Form validation error
- Loading state change

**Implementation**:
```dart
Semantics(
  liveRegion: true, // aria-live="polite"
  child: Text('Tiket baru masuk'),
)
```

**Politeness Levels**:
- `polite`: Wait current announcement finish (default, most cases)
- `assertive`: Interrupt current announcement (urgent, e.g., error)

### 5.4. Loading State Announcement

**Pattern**: Announce "Loading..." dan "Loaded" atau "Failed"

**Implementation**:
```dart
// Show loading
Semantics(liveRegion: true, child: Text('Memuat data tiket'))

// After loaded
Semantics(liveRegion: true, child: Text('156 tiket dimuat'))
```

### 5.5. Error Summary (Form)

**Pattern**: Jika multiple validation error, show summary di top + link to each error

**UI**:
```
┌─ Error Summary (role="alert") ───────────┐
│ ⚠ Ada 3 kesalahan dalam form:            │
│ 1. [Email wajib diisi] (jump to field)   │
│ 2. [Judul minimal 10 karakter]           │
│ 3. [File terlalu besar]                  │
└──────────────────────────────────────────┘
```

**Benefit**: User dengan screen reader dapat review all errors tanpa navigate setiap field

---

## 6. Print Stylesheet (Optional)

**Purpose**: Support print tiket detail, report

**Implementation**:
- Hide navigation, sidebar, actions (print only content)
- Black text on white (override dark theme)
- Show URLs di link (a:after { content: " (" attr(href) ")"; })
- Page breaks: Avoid break dalam table row/card

**Flutter Web**: Limited print control, alternatively provide PDF export button

---

## 7. Progressive Enhancement & Fallbacks

### 7.1. JavaScript Disabled (Rare di Flutter Web)

**Impact**: Flutter Web requires JavaScript, app tidak jalan jika disabled

**Fallback**: Show `<noscript>` message:
```html
<noscript>
  Aplikasi ini memerlukan JavaScript untuk berjalan.
  Silakan aktifkan JavaScript di browser Anda.
</noscript>
```

### 7.2. Older Browser Support

**Minimum Support**:
- Chrome/Edge: Last 2 versions
- Firefox: Last 2 versions
- Safari: Last 2 versions

**Fallback**: Show unsupported browser message jika detect old browser (via user agent)

---

## Summary

### Key Accessibility Requirements
1. ✓ Color contrast ≥ 4.5:1 (text), ≥ 3:1 (UI components)
2. ✓ Keyboard navigation (semua interactive element)
3. ✓ Focus indicator visible (3px outline)
4. ✓ Screen reader support (semantic HTML, ARIA labels)
5. ✓ Touch target ≥ 44x44px (mobile)
6. ✓ Text scalable (200% zoom support)
7. ✓ No color-only information (icon + label)

### Key Responsive Requirements
1. ✓ Breakpoints: Desktop (1280+), Tablet (768-1279), Mobile (<768)
2. ✓ Layout adaptation (sidebar collapse, table → card list)
3. ✓ Touch-friendly (adequate spacing, button size)
4. ✓ Performance optimized (lazy load, image optimization)

### Testing Priority
1. Manual keyboard navigation test (High priority, every release)
2. Screen reader test (Medium priority, major features)
3. Responsive device test (High priority, every release)
4. Automated accessibility audit (Lighthouse, CI/CD)

---

**End of UI SPEC Documentation**

Tim Flutter dapat mulai implementasi dengan confidence bahwa semua edge cases, states, accessibility, dan responsive behaviors sudah terdefinisi dengan jelas.
