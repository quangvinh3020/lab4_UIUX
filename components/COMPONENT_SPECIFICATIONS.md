# Thông Số Kỹ Thuật Component - Hệ Thống Thiết Kế

## Component 1: Button Component

### Mô Tả
Nút tương tác. Sử dụng trong các hành động chính, thứ yếu và sắc nhấn.

### Các Biến Thể (Variants)

#### 1.1 Kiểu Nút (Style)

**Primary Button**
- Background: #667eea
- Color Text: White
- Padding: 10px 20px
- Border Radius: 6px
- Font Weight: 600
- Font Size: 0.95rem
- Transition: 0.3s
- Mục đích: Hành động chính, Call-to-action

**Secondary Button**
- Background: #f5f5f5
- Color Text: #667eea
- Border: 2px solid #667eea
- Padding: 10px 20px
- Border Radius: 6px
- Font Weight: 600
- Transition: 0.3s
- Mục đích: Hành động phụ, Cancel

**Accent Button**
- Background: #ff6b6b
- Color Text: White
- Padding: 10px 20px
- Border Radius: 6px
- Font Weight: 600
- Transition: 0.3s
- Mục đích: Cảnh báo, Xóa, Danger actions

#### 1.2 Kích Cỡ (Size)

| Size | Padding | Font Size | Sử dụng |
|------|---------|-----------|---------|
| Small | 8px 16px | 0.85rem | Hành động nhỏ, inline |
| Medium | 10px 20px | 0.95rem | Hành động tiêu chuẩn |
| Large | 12px 24px | 1.05rem | Hành động chính, prominent |

#### 1.3 Trạng Thái (State)

**Default**
- Hover: Transform translateY(-2px), Box-shadow: 0 4px 12px rgba()
- Transition: 0.3s ease

**Disabled**
- Opacity: 0.5
- Cursor: not-allowed
- Không hover effect

**Loading**
- Loading spinner inside button
- Text ẩn hoặc mờ
- Cursor: waiting

#### 1.4 Full Width
- Width: 100%
- Padding: Theo kích cỡ
- Sử dụng: Mobile, Modal actions

### Đặc Điểm
- Tất cả types: `button`, `submit`, `reset`
- Hỗ trợ icon bên trái/phải
- Tùy chọn loading state
- Accessibility: Focus state rõ ràng
- Responsive: Full width mobile, auto width desktop

### Component Instances Sử Dụng
- Homepage: Primary button "SHOP NOW"
- Product page: Primary "ADD TO CART", Secondary "WISHLIST"
- Forms: Primary "SUBMIT", Secondary "CANCEL"
- Product detail: Large primary, accent delete

---

## Component 2: Product Card Component

### Mô Tả
Thẻ hiển thị sản phẩm với hình ảnh, tên, giá, rating và hành động.

### Cấu Trúc (Structure)

```
┌──────────────────────┐
│ ┌────────────────┐   │
│ │                │   │ Image Container (h: 200px)
│ │     Image      │   │ Badge (top-right): "NEW", "SALE", "-25%"
│ │                │   │ Favorite icon (top-left)
│ └────────────────┘   │
│                      │
│ Product Name         │ h3, font-weight: 600, line-height: 1.3
│                      │
│ ★★★★★ (245)        │ Rating display + review count
│                      │
│ 299.000 ₫            │ Current price, font-size: 1.2rem, color: #ff6b6b
│ ~~399.000 ₫~~       │ Original price (lined through)
│                      │
│ [THÊM VÀO GIỎ]      │ Button - Primary, full width
│                      │
└──────────────────────┘
```

### Các Biến Thể (Variants)

#### 2.1 Display Type

**Standard**
- Hiển thị tất cả information
- Sử dụng: Product listing, homepage featured
- Height: ~350px

**Compact**
- Không hiển thị description
- Nhỏ hơn, dùng cho related products
- Height: ~280px

**Large**
- Hình ảnh lớn hơn
- Thêm description
- Sử dụng: Homepage featured products
- Height: ~400px

#### 2.2 Badge Types

| Badge | Màu | Mục đích |
|-------|-----|---------|
| NEW | #667eea | Sản phẩm mới |
| SALE | #ff6b6b | Đang bán |
| -25% | #ff6b6b | Discount percentage |
| TRENDING | #764ba2 | Sản phẩm phổ biến |
| LIMITED | #ff6b6b | Hàng giới hạn |

#### 2.3 Hover State
- Nâng card lên: Transform translateY(-8px)
- Bóng đổ: 0 12px 24px rgba(0,0,0,0.15)
- Hình ảnh zoom nhẹ: scale(1.05)
- Transition: 0.3s ease-out
- Button nổi bật hơn

#### 2.4 Interactive Elements
- **Image:** Hover zoom, click to detail page
- **Rating:** Click to reviews section
- **Favorite Icon:** Toggle wishlist
- **Button:** Add to cart, open product detail

### Responsive
- Desktop: 4 per row
- Tablet: 2 per row
- Mobile: 1 per row (full width with margin)

### Component Instances
- Homepage: 3 featured + 6 hot deals
- Product listing: Grid of 12-24 products
- Product detail: 4 related products horizontal
- Wishlist: Full page grid

---

## Component 3: Navigation Bar Component

### Mô Tả
Thanh điều hướng chính, cố định ở đầu trang.

### Cấu Trúc (Structure)

```
┌─────────────────────────────────────────────────────────────┐
│ Logo [Search Input] [Menus] [Account] [Wishlist] [Cart]    │
└─────────────────────────────────────────────────────────────┘

Desktop Layout:
│ Logo │ Search │ Home │ Category │ Deals │ Contact │ SignIn │ ❤️ │ 🛒 │

Mobile Layout:
│ Menu │ Logo │ Search │ Account │ Cart │
│ Mobile Menu (Drawer from left)
```

### Yếu Tố Chính

#### 3.1 Logo
- Font size: 1.3rem
- Font weight: 700
- Color: White
- Click: Go to home page
- Responsive: Tắt icon chi tiết trên mobile (chỉ lưu logo)

#### 3.2 Search Bar
- Placeholder: "Tìm kiếm sản phẩm..."
- Input width: Auto, max 300px
- Icon: Search icon bên phải
- Suggest dropdown khi typing
- Enter key: Submit search
- Mobile: Ẩn mặc định, show trên click search icon

#### 3.3 Main Navigation Menu
- Menus: Home, Categories, Deals, Contact, Blog
- Hover: Background thay đổi, underline hiện
- Active state: Bold, underline
- Responsive: Ẩn mobile, show trong drawer

#### 3.4 User Account Section
- Hi, [Name]
- Account / Sign in
- Orders history
- Wishlist count
- Click: Dropdown menu

#### 3.5 Wishlist Icon
- Icon: Heart ❤️
- Count badge: Số lượng item yêu thích
- Click: Go to wishlist page

#### 3.6 Shopping Cart Icon
- Icon: Shopping bag 🛒
- Count badge: Số lượng items (red circle with number)
- Hover: Mini cart dropdown
- Click: Go to cart page

### Đặc Điểm

**Desktop**
- Height: 60px
- Padding: 15px 20px
- Position: Cố định (fixed) ở top
- Z-index: 1000
- Background: Gradient #667eea → #764ba2
- Justify-content: space-between

**Tablet**
- Height: 60px
- Search bar compact
- Menu drawer toggle button
- Giữ account + cart visible

**Mobile**
- Height: 56px
- Hamburger menu icon
- Search toggle
- Logo center
- Account + Cart right side
- Responsive drawer menu từ left

### Drawer Menu (Mobile)
- Width: 80% max 300px
- Position: Fixed left
- Background: White
- Items: 
  - Home
  - Categories (expandable)
  - Deals
  - Contact
  - Blog
  - Account
  - Sign out

### Hover & Active States
- Link hover: Color change, underline appear
- Active link: Bold, underline, color = accent
- Icon hover: Opacity 0.8, slight scale

### Accessibility
- Role: navigation
- Links: Proper semantic HTML
- Focus state: Visible outline
- ARIA labels: For icons

### Component Instances
- Présent on: All pages (fixed at top)
- Consistent across: All breakpoints
- interactions: Working search, category dropdown

---

## Component 4: Input Field Component

### Mô Tả
Trường nhập liệu sử dụng trong forms, search bars, filters.

### Cấu Trúc (Structure)

```
LABEL (optional)
├─ Text: "Email Address"
├─ Required indicator: * (red if required)
└─ Helper text: "(Required)" (optional)

INPUT FIELD
├─ Placeholder: "example@email.com"
├─ Icon (optional): Left or right
├─ Focused state: Blue border
├─ Error state: Red border + error message
└─ Success state: Green checkmark

ERROR MESSAGE (optional)
└─ Text: "Email format tidak valid"
   Color: #ff6b6b

HELPER TEXT (optional)
└─ Text: "Email sẽ được sử dụng để đăng nhập"
   Font-size: 0.8rem, Color: #999
```

### Input Types

| Type | Mục đích | Validation | Icon |
|------|---------|-----------|------|
| text | Username, product search | Length | 🔍 |
| email | Email address | Email format | ✉️ |
| password | Password | Min length, complexity | 👁️ |
| tel | Phone number | Phone format | 📞 |
| number | Quantity, price | Numeric only | - |
| date | Date picker | Date format | 📅 |
| search | Search input | Autocomplete | 🔍 |

### States

#### Default
- Border: 1px solid #ddd
- Background: White
- Color: #333
- Placeholder color: #999
- Padding: 10px 12px
- Border radius: 6px

#### Focus
- Border: 2px solid #667eea
- Box-shadow: 0 0 0 3px rgba(102, 126, 234, 0.1)
- Outline: None
- Background: #f9f9f9

#### Filled
- Border: 1px solid #667eea
- Value color: #333
- Label color: #667eea

#### Error
- Border: 2px solid #ff6b6b
- Box-shadow: 0 0 0 3px rgba(255, 107, 107, 0.1)
- Error message: Hiển thị dưới input
- Color text lỗi: #ff6b6b

#### Success
- Border: 2px solid #51cf66
- Checkmark icon: Right side
- Success message: Hiển thị dưới input (optional)

#### Disabled
- Background: #f5f5f5
- Border: 1px solid #ddd
- Color: #999
- Cursor: not-allowed

### Size Variants

| Size | Padding | Font Size | Height |
|------|---------|-----------|--------|
| Small | 8px 10px | 0.85rem | 32px |
| Medium | 10px 12px | 0.95rem | 40px |
| Large | 12px 14px | 1rem | 48px |

### Features

**Icons**
- Left icon: Indicator (search, email, lock)
- Right icon: Clear button, show/hide password, validation icon
- Icon padding: 10px from edge
- Icon color: #999 (focused: #667eea)

**Placeholder**
- Color: #ccc
- Font style: Italic
- Clear on focus

**Clear Button**
- Show trên focus sau khi input có giá trị
- Icon: ✕
- Click: Clear value + focus input

**Counter (for textarea)**
- Hiển thị: "X/Max characters"
- Color: Gray
- Warn nếu > 80% limit (orange)
- Error nếu exceed (red)

### Component Instances
- Homepage search: Large search input
- Forms: Medium email, password, name inputs
- Product filter: Small price range inputs
- Reviews: Large textarea

---

## Summary - Component Library

| Component | Sử dụng Chính | Số Variants | States |
|-----------|-------------|------------|--------|
| Button | CTA, Actions | 3 types × 3 sizes | 4 states |
| Product Card | Listings | 3 types | 3 states |
| Navigation Bar | Header | 2 layouts | 3 states |
| Input Field | Forms | 6 types | 6 states |

---

## Hướng Dẫn Figma

### Tạo Main Components

1. **Button Component:**
   - Create component group: "Button"
   - Variants: [Type: Primary/Secondary/Accent] × [Size: S/M/L] × [State: Default/Hover/Disabled]
   - Total: 27 component variants

2. **Product Card Component:**
   - Create component: "ProductCard"
   - Variants: [Display: Standard/Compact/Large] × [Badge: None/New/Sale/Trending]
   - Total: 9 component variants

3. **Navigation Bar Component:**
   - Create component: "NavBar"
   - Variants: [Breakpoint: Mobile/Tablet/Desktop] × [Menu: Open/Close]
   - Total: 6 component variants

4. **Input Field Component:**
   - Create component: "InputField"
   - Variants: [Type: Text/Email/Password/Search] × [State: Default/Focus/Error/Success]
   - Total: 16 component variants

### Sử Dụng Instances
- Insert instances của main components vào wireframes
- Swap variants khi cần
- Tạo constraints cho responsive

### Export
- Export components documentation
- Generate specs cho developers

---

## Checklist

- [ ] Tạo tất cả 4 Main Components
- [ ] Tạo variants đầy đủ cho mỗi component
- [ ] Áp dụng trong wireframes
- [ ] Test responsive behavior
- [ ] Tạo component documentation
- [ ] Export component library
