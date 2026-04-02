# Thông Số Kỹ Thuật Wireframes - Nền Tảng Thương Mại Điện Tử

## Tổng Quan Dự Án

**Tên Dự Án:** ShopHub - Nền tảng thương mại điện tử  
**Loại Ứng Dụng:** Website thương mại điện tử  
**Khán Giả Mục Tiêu:** Người mua hàng trực tuyến, người bán hàng  
**Mục Đích:** Cung cấp trải nghiệm mua sắm trực tuyến dễ dàng, an toàn và tinh gọn

---

## Trang 1: Trang Chủ (Home Page)

### Wireframe Layout

```
┌─────────────────────────────────────────┐
│         NAVIGATION BAR (ShopHub)        │ Height: 60px
│  Logo    [Home] [Categories] [Deals]    │
│          [Contact] [Sign In]            │
└─────────────────────────────────────────┘

┌─────────────────────────────────────────┐
│                                         │
│           HERO BANNER SECTION           │ Height: 400px
│    (Hình ảnh nền + Tiêu đề chính)      │
│  "Khám phá bộ sưu tập mùa hè 2024"     │
│            [SHOP NOW Button]            │
│                                         │
└─────────────────────────────────────────┘

┌─────────────────────────────────────────┐
│      FEATURED CATEGORIES SECTION        │ Height: 200px
│  ┌─────┐  ┌─────┐  ┌─────┐  ┌─────┐   │
│  │Thời │  │Điện │  │Nhà   │  │Thể  │   │
│  │Trang│  │Tử   │  │Cửa   │  │Thao │   │
│  └─────┘  └─────┘  └─────┘  └─────┘   │
└─────────────────────────────────────────┘

┌─────────────────────────────────────────┐
│      HOT DEALS / PROMOTED PRODUCTS      │ Height: 300px
│  ┌──────────┐ ┌──────────┐ ┌─────────┐ │
│  │ Sản phẩm │ │ Sản phẩm │ │Sản phẩm│ │
│  │    1     │ │    2     │ │   3    │ │
│  │ 299K ₫  │ │ 499K ₫  │ │699K ₫ │ │
│  └──────────┘ └──────────┘ └─────────┘ │
└─────────────────────────────────────────┘

┌─────────────────────────────────────────┐
│          NEWSLETTER SECTION             │ Height: 150px
│      "Đăng ký nhận thông tin mới"      │
│    [Email Input] [SUBSCRIBE Button]     │
└─────────────────────────────────────────┘

┌─────────────────────────────────────────┐
│              FOOTER                     │ Height: 150px
│  [Company Info] [Links] [Social Media]  │
│  Copyright © 2024 ShopHub               │
└─────────────────────────────────────────┘
```

### Yếu Tố Chính

- **Navigation Bar:** Logo, Menu chính, Tìm kiếm, Đăng nhập
- **Hero Banner:** Hình ảnh lớn, Tiêu đề chính, Call-to-action button
- **Featured Categories:** 4 danh mục nổi bật (dạng grid)
- **Hot Deals:** Hiển thị 3-4 sản phẩm được ưu tiên
- **Newsletter:** Form đăng ký email
- **Footer:** Thông tin công ty, liên kết, mạng xã hội

### Yêu Cầu Thiết Kế

- Responsive: Mobile (100%), Tablet (50%), Desktop (100%)
- Áp dụng Style Guide: Màu chính #667eea, Font Segoe UI
- Navigation cố định khi cuộn
- Hero banner có độ dốc (opacity) 70% trên hình ảnh nền

---

## Trang 2: Danh Sách Sản Phẩm (Product Listing Page)

### Wireframe Layout

```
┌─────────────────────────────────────────┐
│         NAVIGATION BAR (ShopHub)        │ Height: 60px
└─────────────────────────────────────────┘

┌─────────────────────────────────────────┐
│  BREADCRUMB: Home > Categories > Áo    │ Height: 40px
└─────────────────────────────────────────┘

┌─────────────────────────────────────────┐
│ FILTERS (Left Sidebar)│ PRODUCT GRID    │
│ ┌─────────────────┐  │ ┌──────┐┌──────┐│
│ │ Danh Mục        │  │ │Sản   ││Sản   ││
│ │ ☐ Áo            │  │ │phẩm  ││phẩm  ││
│ │ ☐ Quần          │  │ │  1   ││  2   ││
│ │ ☐ Giày          │  │ └──────┘└──────┘│
│ └─────────────────┘  │ ┌──────┐┌──────┐│
│ ┌─────────────────┐  │ │Sản   ││Sản   ││
│ │ Giá             │  │ │phẩm  ││phẩm  ││
│ │ [Min]─[Max] ₫  │  │ │  3   ││  4   ││
│ └─────────────────┘  │ └──────┘└──────┘│
│ ┌─────────────────┐  │ ┌──────┐┌──────┐│
│ │ Rating          │  │ │Sản   ││Sản   ││
│ │ ★★★★★ - up    │  │ │phẩm  ││phẩm  ││
│ │ ★★★★☆        │  │ │  5   ││  6   ││
│ └─────────────────┘  │ └──────┘└──────┘│
│ ┌─────────────────┐  │               [V]
│ │ [Filter Button] │  │          Show more
│ └─────────────────┘  │
└─────────────────────────────────────────┘

┌─────────────────────────────────────────┐
│              FOOTER                     │
└─────────────────────────────────────────┘
```

### Yếu Tố Chính

- **Left Sidebar:** Bộ lọc (Danh mục, Giá, Rating)
- **Main Content:** Lưới sản phẩm (2-4 cột tùy theo kích thước)
- **Product Card:** Hình ảnh, tên, giá, rating, nút "Thêm vào giỏ"
- **Pagination/Infinite Scroll:** Tải thêm sản phẩm
- **Sort Option:** Sắp xếp theo (Mới nhất, Phổ biến, Giá)

### Yêu Cầu Thiết Kế

- Bộ lọc có thể ẩn trên mobile (drawer/modal)
- Product grid responsive: 1 cột mobile, 2 cột tablet, 3-4 cột desktop
- Hover effect trên product card (nâng lên, bóng đổ)
- Badge cho sản phẩm mới, sale, trending

---

## Trang 3: Chi Tiết Sản Phẩm (Product Detail Page)

### Wireframe Layout

```
┌─────────────────────────────────────────┐
│         NAVIGATION BAR (ShopHub)        │ Height: 60px
└─────────────────────────────────────────┘

┌─────────────────────────────────────────┐
│  BREADCRUMB: Home > Áo > Áo Sơ Mi Xanh  │ Height: 40px
└─────────────────────────────────────────┘

┌─────────────────────────────────────────┐
│ IMAGE GALLERY│ PRO DETAILS & ACTIONS    │
│ ┌──────────┐ │ Áo Sơ Mi Xanh Bộ Chính  │
│ │          │ │ ★★★★★ (245 đánh giá)   │
│ │  Ảnh 1   │ │ Giá: 299.000 ₫         │
│ │  (chính) │ │ Giá gốc: 399.000 ₫ (25%)
│ │          │ │                        │
│ └──────────┘ │ Mô tả:                 │
│ ┌─┐ ┌─┐ ┌─┐ │ Chất liệu: 100% Cotton │
│ │2│ │3│ │4│ │ Kích cỡ: [S] [M] [L]   │
│ └─┘ └─┘ └─┘ │ Màu sắc: [Xanh] [Đỏ]  │
│              │ Số lượng: [1] [+][-]   │
│              │ [THÊM VÀO GIỎ Button]  │
│              │ [WISHLIST Button]      │
│              │                        │
│              │ SELLER INFO:           │
│              │ ShopHub Official       │
│              │ ⭐ 4.8 (5000 sales)   │
│              │ [Follow] [Chat]        │
└─────────────────────────────────────────┘

┌─────────────────────────────────────────┐
│          REVIEWS & RATINGS              │ Height: 300px
│  ★★★★★ 4.8/5.0 (245 reviews)         │
│  ┌─────────────────────────────────┐  │
│  │ Thảo Nguyễn - ★★★★★           │  │
│  │ "Sản phẩm tuyệt vời, giao hàng  │  │
│  │ nhanh, dich vụ tốt"              │  │
│  │ 1 tuần trước                     │  │
│  └─────────────────────────────────┘  │
│  ┌─────────────────────────────────┐  │
│  │ Minh Tú - ★★★★☆                │  │
│  │ "Hơi nhỏ so với dự kiến"        │  │
│  │ 2 tuần trước                     │  │
│  └─────────────────────────────────┘  │
│              [View More Reviews]       │
└─────────────────────────────────────────┘

┌─────────────────────────────────────────┐
│      RECOMMENDED / RELATED PRODUCTS     │ Height: 250px
│  ┌──────┐ ┌──────┐ ┌──────┐ ┌──────┐  │
│  │Sản   │ │Sản   │ │Sản   │ │Sản   │  │
│  │phẩm  │ │phẩm  │ │phẩm  │ │phẩm  │  │
│  │tương │ │tương │ │tương │ │tương │  │
│  │tự 1  │ │tự 2  │ │tự 3  │ │tự 4  │  │
│  └──────┘ └──────┘ └──────┘ └──────┘  │
└─────────────────────────────────────────┘

┌─────────────────────────────────────────┐
│              FOOTER                     │
└─────────────────────────────────────────┘
```

### Yếu Tố Chính

- **Image Gallery:** Ảnh chính lớn, thumbnail nhỏ có thể cuộn
- **Product Details:** Tên, giá, giá gốc, description, size, color
- **Action Buttons:** Thêm vào giỏ, Wishlist, Chia sẻ
- **Seller Info:** Thông tin người bán, rating, contact
- **Reviews Section:** Đánh giá từ khách hàng
- **Related Products:** Sản phẩm tương tự

### Yêu Cầu Thiết Kế

- Image gallery responsive: hình lớn trên desktop, hình toàn màn hình mobile
- Zoom effect khi hover lên hình ảnh
- Sticky "Add to Cart" button khi cuộn xuống
- Review section có filter (rating, top, recent)
- Lazy loading cho ảnh và sản phẩm liên quan

---

## Yếu Tố Thiết Kế Chung

### Typography
- **Headings:** Font weight 600-700, Color #667eea
- **Body Text:** Font weight 400, Color #333
- **Button Text:** Font weight 600, uppercase

### Colors
- **Primary:** #667eea
- **Secondary:** #764ba2
- **Accent:** #ff6b6b
- **Background:** #f5f5f5
- **Text:** #333
- **Border:** #ddd

### Spacing
- Container padding: 20px
- Section margin: 30px
- Card padding: 15px
- Element gap: 10-20px

### Components Được Sử Dụng
1. Navigation Bar
2. Product Card
3. Button (Primary, Secondary, Accent)
4. Input Fields
5. Filter Section
6. Rating Display
7. Review Card
8. Footer

### Mockup Notes

**Trang Chủ:**
- Layout: 1 column desktop/tablet, 1 column mobile
- Featured categories: 4 items desktop, 2 items tablet, 1 item mobile
- Hot deals: grid responsive

**Product Listing:**
- Sidebar filters hidden on mobile (drawer menu)
- Product grid: 4 desktop, 2 tablet, 1 mobile
- Infinite scroll or pagination at bottom

**Product Detail:**
- Image gallery: side-by-side desktop, stacked mobile
- Details section: right side desktop, below gallery mobile
- Related products: horizontal scroll on mobile

---

## Hướng Dẫn Tạo Wireframes Trên Figma

1. **Tạo artboards** cho mỗi breakpoint (Mobile, Tablet, Desktop)
2. **Thêm components** từ Style Guide (buttons, cards, navigation)
3. **Sử dụng constraints** để đảm bảo responsive
4. **Thêm annotations** cho các interactive states
5. **Tạo component instances** cho độc lập và tái sử dụng
6. **Lên kế hoạch prototype** cho navigation giữa các trang

---

## Checklist Hoàn Thành

- [ ] Wireframe Trang Chủ
- [ ] Wireframe Danh Sách Sản Phẩm
- [ ] Wireframe Chi Tiết Sản Phẩm
- [ ] Áp dụng Style Guide đầy đủ
- [ ] Tạo components tái sử dụng
- [ ] Kiểm tra responsive trên 3 breakpoints
- [ ] Thêm interactions/prototypes
- [ ] Export cho developer
