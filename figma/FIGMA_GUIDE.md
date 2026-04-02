# Hướng Dẫn Sử Dụng Figma - ShopHub E-commerce Design

## Mục Lục

1. [Chuẩn Bị Figma](#chuẩn-bị-figma)
2. [Thiết Lập Dự Án](#thiết-lập-dự-án)
3. [Tạo Style Guide Trong Figma](#tạo-style-guide-trong-figma)
4. [Xây Dựng Wireframes](#xây-dựng-wireframes)
5. [Tạo Components](#tạo-components)
6. [Thiết Kế High-Fidelity](#thiết-kế-high-fidelity)
7. [Tạo Prototypes](#tạo-prototypes)
8. [Export & Handoff](#export--handoff)

---

## Chuẩn Bị Figma

### Bước 1: Tạo Tài Khoản & Dự Án

```
1. Truy cập: https://www.figma.com
2. Đăng ký hoặc đăng nhập
3. Tạo Team mới (nếu cần)
4. Tạo dự án mới: "ShopHub"
5. Tạo Figma File: "ShopHub-E-commerce"
```

### Bước 2: Chuẩn Bị Tài Nguyên

**File cần có sẵn:**
- [ ] Color palette values (#667eea, #764ba2, v.v.)
- [ ] Typography specifications (fonts, sizes, weights)
- [ ] Spacing values (8px grid)
- [ ] Wireframe sketches/notes
- [ ] Optimized images (từ Photoshop)

---

## Thiết Lập Dự Án

### Bước 1: Tạo Pages

Trong Figma, tạo các pages sau:

```
Pages:
├── 📖 Style Guide
├── 🏠 Home Page
├── 📋 Product Listing
├── 📦 Product Detail
├── 🧩 Components
└── 📱 Prototype / Flows
```

### Bước 2: Tạo Frames Cho Breakpoints

Trên page "Home Page", tạo các frames:

```
Mobile (375x812)      - iPhone
Tablet (768x1024)     - iPad
Desktop (1920x1080)   - Desktop
```

**Cách tạo:**
```
1. Chọn Frame tool (F)
2. Tìm "iPhone SE" preset (Mobile)
3. Tạo frame 375x812
4. Duplicate & đổi tên "Tablet"
5. Đổi kích cỡ → 768x1024
6. Duplicate & đổi tên "Desktop"
7. Đổi kích cỡ → 1920x1080
```

### Bước 3: Thiết Lập Grid & Guides

```
Right Panel > Design > Layout grid

Grid Settings:
- Type: Uniform Grid
- Count: 12 (columns)
- Gutter: 16px
- Margin: 20px (left/right)

Thêm Row Grid (nếu cần):
- Type: Rows
- Count: Auto
- Gutter: 16px
```

---

## Tạo Style Guide Trong Figma

### Bước 1: Tạo Color Components

```
1. Vào page "Components"
2. Tạo Rectangle (khóa size)
3. Điền màu #667eea
4. Thêm text bên cạnh: "Primary"
5. Select cả hai → Right chuột → Create component
6. Lặp lại cho các màu khác
```

### Bước 2: Tạo Typography Components

```
1. Tạo text styles:
   - H1: 32px, Weight 700, Line 1.2
   - H2: 24px, Weight 600, Line 1.3
   - H3: 20px, Weight 600, Line 1.4
   - Body: 16px, Weight 400, Line 1.6
   - Button: 15px, Weight 600
   - Label: 14px, Weight 500, Uppercase

2. Menu > Typography → Create text style
3. Tên: "Heading/H1" (theo cấu trúc)
4. Áp dụng cho tất cả text trên Figma
```

### Bước 3: Tạo Spacing Scale

```
1. Tạo 6 rectangles trong page Components
2. Kích cỡ: 4px, 8px, 16px, 24px, 32px, 40px
3. Label: "Spacing XS", "Spacing SM", v.v.
4. Sẽ dùng làm reference
```

---

## Xây Dựng Wireframes

### Bước 1: Home Page Wireframe

```
1. Vào page "Home Page"
2. Chọn frame "Mobile (375x812)"
3. Bố cục từ trên xuống:

┌─────────────────┐ 60px
│  NAVIGATION BAR │
└─────────────────┘
┌─────────────────┐ 300px
│  HERO BANNER    │
└─────────────────┘
┌─────────────────┐ 150px
│ CATEGORIES (2x2)│
└─────────────────┘
┌─────────────────┐ 250px
│ HOT DEALS (3)   │
└─────────────────┘
┌─────────────────┐ 100px
│  NEWSLETTER     │
└─────────────────┘
┌─────────────────┐ 100px
│  FOOTER         │
└─────────────────┘
```

**Tạo wireframe:**
```
1. Draw Rectangle cho Navigation (khóa width)
2. Tô màu background #f5f5f5
3. Thêm text "Navigation"
4. Repeat cho các section khác
5. Adjust spacing dùng grid
6. Đặt constraints cho responsive
```

### Bước 2: Thêm Components Vào Wireframe

```
1. Vào page "Components"
2. Tạo main Button component:
   - Rectangle + Text
   - Điều chỉnh padding/radius
   - Right chuột → Create component

3. Vào Home Page frame
4. Insert → Component → Button
5. Adjust size/position
6. Duplicate cho các nút khác
```

### Bước 3: Product Listing Wireframe

```
Layout:
┌─────────────────────────────────┐
│ NAVIGATION BAR                  │
├───────────┬─────────────────────┤
│ FILTERS   │ PRODUCT GRID        │
│ ┌─────┐   │ ┌────┐ ┌────┐      │
│ │ Cat │   │ │ P1 │ │ P2 │      │
│ │ Pr  │   │ ├────┤ ├────┤      │
│ │ Rat │   │ │ P3 │ │ P4 │      │
│ └─────┘   │ └────┘ └────┘      │
└───────────┴─────────────────────┘
```

### Bước 4: Product Detail Wireframe

```
Layout:
┌─────────────────────────────────┐
│ NAVIGATION BAR                  │
├──────────────┬──────────────────┤
│ IMAGE GALL   │ PRODUCT DETAILS  │
│ ┌──────────┐ │ • Name           │
│ │ Main     │ │ • Price          │
│ │ Image    │ │ • Description    │
│ └──────────┘ │ • Size/Color     │
│ Thumb 1 2 3  │ • [Add to Cart]  │
│              │ • Wishlist       │
├──────────────┴──────────────────┤
│ REVIEWS SECTION                 │
├─────────────────────────────────┤
│ RELATED PRODUCTS               │
└─────────────────────────────────┘
```

---

## Tạo Components

### Bước 1: Button Component

```
1. New Frame "Button" (200x50)

2. Tạo button states:
   - Default (rect #667eea, text white)
   - Hover (rect #5568d3, shadow)
   - Disabled (rect #ccc, opacity 0.5)
   - Loading (spinner + text mờ)

3. Select all → Create component
   - Name: "Button/Primary/Medium/Default"

4. Edit component:
   - Tab "Variants" (right panel)
   - Tạo variant groups:
     * Type: Primary, Secondary, Accent
     * Size: Small, Medium, Large
     * State: Default, Hover, Disabled

5. Create 27 variants (3 × 3 × 3)
```

### Bước 2: Product Card Component

```
1. New Frame 260x350 "ProductCard"

2. Cấu trúc:
   - Image area (rect, đặt placeholder)
   - Product name (text)
   - Rating (★★★★★)
   - Price (text, color #ff6b6b)
   - Button (thêm component Button)
   - Badge (NEW/SALE - optional)

3. Group tất cả → Create component
   - Name: "ProductCard/Standard"

4. Create variants:
   - Type: Standard, Compact, Large
   - Badge: None, New, Sale, Trending
   - Total: 8 variants
```

### Bước 3: Navigation Bar Component

```
1. New Frame 375x60 "NavBar"

2. Tạo layout:
   - Logo (text/icon - left)
   - Menu items (center)
   - Icons (user, cart - right)
   - Background gradient

3. Create component
   - Name: "NavBar/Mobile"

4. Duplicate → "NavBar/Tablet" (768x60)
   - Adjust layout

5. Duplicate → "NavBar/Desktop" (1920x60)
   - Full menu visible
```

### Bước 4: Input Field Component

```
1. New Frame 300x50 "InputField"

2. Tạo states:
   - Default (border #ddd, placeholder visible)
   - Focus (border #667eea, shadow)
   - Filled (border #667eea, value)
   - Error (border #ff6b6b, icon)
   - Success (border #51cf66, checkmark)
   - Disabled (#f5f5f5, opacity 0.5)

3. Create component
   - Name: "InputField/Default"

4. Create variants:
   - Type: Text, Email, Password, Search
   - State: Default, Focus, Error, Success
```

---

## Thiết Kế High-Fidelity

### Bước 1: Thêm Hình Ảnh

```
1. Right chuột trên frame → "Place image"
2. Chọn ảnh từ c:\Users\ADMIN\Desktop\lab4\images\
3. Adjust size + constraints
4. Đặt trong hero banner hoặc background
```

### Bước 2: Áp Dụng Typography Styles

```
1. Select text element
2. Right panel → "Typography" dropdown
3. Chọn H1, H2, Body, v.v.
4. Text sẽ tự động match style
```

### Bước 3: Áp Dụng Color Palette

```
1. Select shape
2. Right panel → "Fill"
3. Chọn local colors được tạo
4. Adjust opacity nếu cần
```

### Bước 4: Refinement

```
- Adjust spacing dùng grid
- Verify contrast ratios (WCAG AA)
- Add shadows/effects khi cần
- Ensure alignment & consistency
```

---

## Tạo Prototypes

### Bước 1: Thiết Lập Interactions

```
1. Select element (e.g., Button)
2. Right panel → "Interactions" tab
3. Click "+" button
4. Cấu hình:
   - Trigger: On click
   - Action: Navigate to
   - Destination: Product Detail frame
   - Animation: Fade / Smart animate
```

### Bước 2: Tạo Navigation Links

```
Gán interactions cho:
- Home button → Home frame
- Product card → Product Detail frame
- Navigation menu items → Relevant pages
- Back button → Previous page
- Cart icon → Cart page (nếu có)
```

### Bước 3: Test Prototype

```
1. Press "Play" button (right corner)
2. Click trên các elements
3. Verify navigation works
4. Test animation smoothness
```

---

## Export & Handoff

### Bước 1: Tạo Design Specs

```
1. Right chuột trên component → "Copy all properties"
2. Tạo document tập hợp specs:
   - Dimensions
   - Colors
   - Typography
   - Spacing
   - States
```

### Bước 2: Export Assets

```
1. Select element
2. Right panel → "Export" section
3. Cấu hình export:
   - Format: PNG / SVG / PDF
   - Scale: 1x, 2x (cho retina)
   - Name: descriptive-name

4. Chuẩn bị:
   - All buttons (multiple states)
   - All icons
   - All component variants
```

### Bước 3: Tạo Developer Handoff

```
1. Chọn tất cả elements
2. Right chuột → "Create component set"
3. Trong "Assets" panel:
   - Tất cả components được listed
   - Developers có thể view properties
   - Copy code snippets (nếu bật code export)
```

### Bước 4: Chia Sẻ Figma File

```
1. Click "Share" button (top right)
2. Cấu hình:
   - Can view / Can edit
   - Thêm emails collaborators
   - Generate public link (nếu cần)
```

---

## Shortcut Keys (Figma)

```
Mac / Windows:
- V: Select tool
- F: Frame tool
- R: Rectangle
- T: Text
- P: Pen tool
- C: Comment
- Shift+D: Component
- Cmd+Alt+G / Ctrl+Alt+G: Group
- Shift+H: Hide/Show
- / : Search
- S : Slice tool (export)

Mac:
- Cmd+; : Go to main component
- Cmd+Shift+; : Go to all instances

Windows:
- Ctrl+; : Go to main component
- Ctrl+Shift+; : Go to all instances
```

---

## Best Practices

### Layout & Responsive
- [x] Sử dụng constraints cho mỗi element
- [x] Test trên 3 breakpoints (mobile, tablet, desktop)
- [x] Sử dụng auto-layout cho flexible layouts
- [x] Group related elements

### Components
- [x] Đặt tên component theo cấu trúc (Type/Variant1/Variant2/State)
- [x] Create variants cho tất cả states
- [x] Sử dụng instances thay vì duplicates
- [x] Document component behavior

### Design System
- [x] Maintain consistent typography
- [x] Apply color palette từ library
- [x] Sử dụng spacing scale
- [x] Document interactions/animations

### Performance
- [x] Dùng components thay vì duplicates
- [x] Compress images trước khi insert
- [x] Group layers hợp lý
- [x] Cleanup unused styles

---

## Troubleshooting

### Component không update
```
→ Chọn main component
→ Right chuột → "Push changes"
→ Hoặc reload page (F5)
```

### Layout không responsive
```
→ Select element
→ Right panel → Constraints
→ Chọn fixed/responsive option
→ Test trên khác breakpoints
```

### Image không hiển thị
```
→ Double check file path
→ Đảm bảo image được upload
→ Thử right chuột → "Relink image"
```

### Prototype không hoạt động
```
→ Select element → Interactions tab
→ Verify trigger + action được set
→ Check destination frame valid
→ Try "Play" preview mode
```

---

## Checklist Figma Complete

- [ ] Tài khoản + dự án tạo xong
- [ ] Pages được tạo (SG, Home, Product, Components, Prototype)
- [ ] Frames cho 3 breakpoints (Mobile, Tablet, Desktop)
- [ ] Color styles & typography styles
- [ ] 4 main components tạo xong (Button, Card, NavBar, Input)
- [ ] Wireframes cho 3 trang
- [ ] High-fidelity mockups
- [ ] Images imported & placed
- [ ] Interactions/prototypes tạo
- [ ] Components exported
- [ ] Design specs documented
- [ ] File shared với team/developers

---

## Next Steps

1. **Complete all pages** - Finish product listing & detail
2. **Refine interactions** - Test user flows
3. **Gather feedback** - Share prototype with stakeholders
4. **Iterate** - Make improvements
5. **Finalize specs** - Document all properties
6. **Handoff** - Share with development team

---

## Resources

- **Figma Docs:** https://help.figma.com/
- **Figma Design System:** https://www.figma.com/design-systems/
- **Component Guidelines:** https://www.figma.com/best-practices/
- **Prototype Tutorial:** https://www.youtube.com/results?search_query=figma+prototype+tutorial

---

Good luck building in Figma!

