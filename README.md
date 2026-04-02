# ShopHub - Dự Án Thiết Kế UX/UI

## Tổng Quan

ShopHub là một dự án thiết kế UX/UI toàn diện cho nền tảng thương mại điện tử hiện đại. Dự án này minh họa quy trình thiết kế đầy đủ bao gồm phát triển Style Guide, tạo wireframe, thiết kế component, và tối ưu hóa hình ảnh.

**Loại Dự Án:** Thiết Kế Web (Nền Tảng Thương Mại Điện Tử)  
**Trạng Thái:** Giai Đoạn Phát Triển & Thiết Kế  
**Đối Tượng Mục Tiêu:** Người mua hàng trực tuyến, doanh nghiệp thương mại điện tử

---

## Mục Tiêu Dự Án

1. **Tạo Style Guide toàn diện** - Xác định tiêu chuẩn thiết kế cho kiểu chữ, màu sắc, khoảng cách và component
2. **Thiết kế wireframe responsive** - Lên kế hoạch bố cục cho trang chủ, danh sách sản phẩm và trang chi tiết sản phẩm
3. **Xây dựng component tái sử dụng** - Phát triển component nút, thẻ, thanh điều hướng và trường nhập liệu để đảm bảo tính nhất quán
4. **Tối ưu hóa hình ảnh** - Xử lý và chuẩn bị ảnh cho web bằng các công cụ chuyên nghiệp
5. **Tạo prototype tương tác** - Thiết kế các prototype có thể nhấp vào để minh họa các luồng người dùng

---

## 📁 Cấu Trúc Dự Án

```
lab4/
├── README.md                          - Tệp này
├── COMPLETION_CHECKLIST.md            - Danh sách kiểm tra hoàn thành
│ 
├── style-guide/
│   └── index.html                    - Style Guide Tương Tác (Mở trong trình duyệt)
│
├── wireframes/
│   └── WIREFRAME_SPECIFICATIONS.md   - Chi tiết bố cục wireframe & thông số kỹ thuật
│
├── components/
│   └── COMPONENT_SPECIFICATIONS.md   - Tài liệu thư viện component & biến thể
│
├── images/
│   ├── hero-banner.jpg              - Banner hero trang chủ (1920x1080)
│   ├── product-featured-1.jpg       - Sản phẩm nổi bật 1 (500x500)
│   ├── product-featured-2.jpg       - Sản phẩm nổi bật 2 (500x500)
│   ├── bg-texture.jpg               - Texture nền (1200x800)
│   │
│   └── psd-files/                   - Tệp Photoshop gốc
│       ├── hero-banner.psd
│       ├── product-featured-1.psd
│       ├── product-featured-2.psd
│       └── bg-texture.psd
│
├── assets/
│   └── PHOTOSHOP_IMAGE_PROCESSING.md - Hướng dẫn Photoshop đầy đủ
│
└── figma/                             - (Cần tạo)
    ├── FIGMA_GUIDE.md               - Hướng dẫn sử dụng Figma
    └── ShopHub-Design.fig           - Tệp thiết kế Figma chính
```

---

## 🎨 Hệ Thống Thiết Kế

### Bảng Màu

| Màu | Hex | RGB | Sử Dụng |
|-----|-----|-----|---------|
| Chính | #667eea | 102, 126, 234 | Nút, tiêu đề, CTA |
| Phụ | #764ba2 | 118, 75, 162 | Nhấn, gradient |
| Nhấn | #ff6b6b | 255, 107, 107 | Cảnh báo, sale, nguy hiểm |
| Nền | #f5f5f5 | 245, 245, 245 | Nền trang |
| Văn Bản | #333333 | 51, 51, 51 | Nội dung chính |

### Kiểu Chữ

- **Gia Đình Font:** Segoe UI, Tahoma, Geneva, Verdana, sans-serif
- **Tiêu Đề:** Trọng lượng 600-700 (H1: 2rem, H2: 1.5rem, H3: 1.25rem)
- **Văn Bản Nội Dung:** Trọng lượng 400, kích cỡ 1rem, dòng cao 1.6
- **Nhãn:** Trọng lượng 500, kích cỡ 0.875rem, in hoa

### Hệ Thống Khoảng Cách

Tất cả khoảng cách sử dụng lưới 8px:
- XS: 4px | SM: 8px | MD: 16px | LG: 24px | XL: 32px | XXL: 40px

---

## 📱 Component Chính

### 1. Component Nút (Button)
- **Biến Thể:** Chính, Phụ, Nhấn
- **Kích Cỡ:** Nhỏ (8px 16px), Vừa (10px 20px), Lớn (12px 24px)
- **Trạng Thái:** Mặc Định, Hover, Vô Hiệu, Đang Tải
- **Sử Dụng:** CTA, gửi form, hành động điều hướng

### 2. Component Thẻ Sản Phẩm (Product Card)
- **Loại Hiển Thị:** Tiêu Chuẩn (350px), Nhỏ Gọn (280px), Lớn (400px)
- **Tính Năng:** Hình ảnh sản phẩm, giá, xếp hạng, nút hành động
- **Badge:** MỚI, BÁN, -25%, TRENDING, HẠN CHẾ
- **Responsive:** 4 desktop, 2 tablet, 1 mobile

### 3. Component Thanh Điều Hướng (Navigation Bar)
- **Định Vị Cố Định** ở đầu khi cuộn
- **Desktop:** Menu ngang, thanh tìm kiếm, tài khoản người dùng
- **Mobile:** Menu hamburger với điều hướng ngăn kéo
- **Chiều Cao:** 60px desktop, 56px mobile

### 4. Component Trường Nhập Liệu (Input Field)
- **Loại:** Văn bản, email, mật khẩu, tìm kiếm, số, ngày
- **Trạng Thái:** Mặc Định, Focus, Filled, Lỗi, Thành Công, Vô Hiệu
- **Tính Năng:** Biểu Tượng, xác thực, văn bản trợ giúp, thông báo lỗi

---

## 🖼️ Wireframes

### Trang 1: Trang Chủ
- Banner hero với shading gradient
- Danh mục sản phẩm nổi bật (lưới 4)
- Phần khuyến mãi nóng (3-4 sản phẩm)
- Đăng ký bản tin
- Footer với liên kết

### Trang 2: Danh Sách Sản Phẩm
- Thanh bên trái với bộ lọc (danh mục, giá, xếp hạng)
- Lưới sản phẩm (cột responsive)
- Tùy chọn sắp xếp
- Phân trang/cuộn vô hạn
- Chức năng tìm kiếm

### Trang 3: Chi Tiết Sản Phẩm
- Thư viện hình ảnh với phóng to
- Thông tin & giá sản phẩm
- Chọn kích cỡ/màu sắc
- Nút thêm vào giỏ
- Thông tin người bán
- Bình luận khách hàng
- Phần sản phẩm liên quan

---

## 🎯 Giai Đoạn Thiết Kế

### Giai Đoạn 1: Nền Tảng ✓
- [x] Xác định bảng màu
- [x] Thiết lập tiêu chuẩn kiểu chữ
- [x] Tạo hệ thống khoảng cách
- [x] Ghi chép nguyên tắc thiết kế

### Giai Đoạn 2: Wireframing
- [ ] Tạo wireframe độ trung thực thấp
- [ ] Lên kế hoạch luồng trang
- [ ] Xác định thông số kỹ thuật component
- [ ] Tạo bản đồ hành trình người dùng

### Giai Đoạn 3: Thiết Kế Component
- [ ] Thiết kế component chính
- [ ] Tạo biến thể component
- [ ] Ghi chép trạng thái component
- [ ] Xây dựng thư viện component

### Giai Đoạn 4: Thiết Kế Độ Trung Thực Cao
- [ ] Tạo mockup chi tiết
- [ ] Áp dụng phân cấp trực quan
- [ ] Chuẩn bị tài sản hình ảnh
- [ ] Tạo thông số kỹ thuật thiết kế

### Giai Đoạn 5: Tạo Prototype
- [ ] Xây dựng prototype tương tác
- [ ] Kiểm tra tương tác người dùng
- [ ] Tạo luồng người dùng
- [ ] Xác thực thiết kế với các bên liên quan

### Giai Đoạn 6: Bàn Giao
- [ ] Ghi chép thông số kỹ thuật thiết kế
- [ ] Xuất tài sản cho phát triển
- [ ] Tạo hướng dẫn nhà phát triển
- [ ] Chuẩn bị danh sách kiểm tra khả năng tiếp cận

---

## 🛠️ Công Cụ & Công Nghệ

### Công Cụ Thiết Kế
- **Figma** - Nền tảng thiết kế chính, wireframe, component, prototype
- **Adobe Photoshop** - Chỉnh sửa ảnh và tối ưu hóa
- **Adobe XD** (thay thế) - Prototyping và bàn giao

### Tài Liệu
- **HTML/CSS** - Trình bày Style Guide
- **Markdown** - Thông số kỹ thuật và tài liệu
- **GitHub Pages** (tùy chọn) - Lưu trữ Style Guide trực tuyến

### Tối Ưu Hóa Hình Ảnh
- **TinyJPG** - Nén ảnh JPG
- **Squoosh** - Tối ưu hóa WebP và các định dạng khác
- **ImageOptim** - Tối ưu hóa hình ảnh hàng loạt

---

## 📖 Bắt Đầu

### 1. Xem Style Guide
```bash
Mở trong trình duyệt: style-guide/index.html
Xem xét các token thiết kế, kiểu chữ, màu sắc, phần tử giao diện
```

### 2. Xem Xét Wireframes
```bash
Đọc: wireframes/WIREFRAME_SPECIFICATIONS.md
Nghiên cứu bố cục cho từng trang
Hiểu các luồng người dùng
```

### 3. Học Tập Components
```bash
Đọc: components/COMPONENT_SPECIFICATIONS.md
Tìm hiểu thông số kỹ thuật component
Xem xét biến thể và trạng thái
Lên kế hoạch cấu trúc component Figma
```

### 4. Chuẩn Bị Hình Ảnh
```bash
Theo dõi: assets/PHOTOSHOP_IMAGE_PROCESSING.md
Chỉnh sửa ảnh với Photoshop
Xuất ảnh tối ưu hóa vào thư mục images/
```

### 5. Tạo Prototype Figma
```
Mở Figma
Tạo dự án: ShopHub-E-commerce
Xây dựng wireframe bằng component
Nhập ảnh tối ưu hóa
Tạo prototype tương tác
```

---

## 📋 Danh Sách Kiểm Tra Giao Hàng

### Phần 1: Style Guide ✓
- [x] Định nghĩa kiểu chữ
- [x] Bảng màu (5+ màu)
- [x] Hệ thống khoảng cách
- [x] Trưng bày phần tử giao diện
- [x] Hướng dẫn component

### Phần 2: Wireframes
- [ ] Wireframe trang chủ
- [ ] Wireframe danh sách sản phẩm
- [ ] Wireframe chi tiết sản phẩm
- [ ] Bố cục responsive (mobile, tablet, desktop)
- [ ] Phần tử điều hướng
- [ ] Style Guide được áp dụng

### Phần 3: Components
- [ ] Component nút (biến thể & trạng thái)
- [ ] Component thẻ sản phẩm
- [ ] Component thanh điều hướng
- [ ] Component trường nhập liệu
- [ ] Instance component trong wireframe
- [ ] Sử dụng lại component nhất quán

### Phần 4: Xử Lý Hình Ảnh
- [ ] 2-3 hình ảnh được chọn
- [ ] Hình ảnh được cắt phù hợp
- [ ] Hình ảnh được thay đổi kích cỡ cho web
- [ ] Độ sáng/độ tương phản được điều chỉnh
- [ ] Hình ảnh được xuất (PNG/JPG)
- [ ] Hình ảnh được nhập vào Figma

### Phần 5: Tệp Figma
- [ ] Wireframe chất lượng cao
- [ ] Tất cả component được tạo
- [ ] Điểm ngắt responsive được xác định
- [ ] Prototype tương tác với điều hướng
- [ ] Được chia sẻ để cộng tác

### Phần 6: Tài Liệu
- [ ] Tài liệu Style Guide
- [ ] Thông số kỹ thuật wireframe
- [ ] Thông số kỹ thuật component
- [ ] Hướng dẫn xử lý hình ảnh
- [ ] README này

---

## 📐 Điểm Ngắt Responsive

| Thiết Bị | Chiều Rộng | Cột | Mục Đích |
|---------|----------|-----|---------|
| Mobile | 0-599px | 1 | Điện thoại thông minh |
| Tablet | 600-999px | 2 | Máy tính bảng, iPad |
| Desktop | 1000px+ | 3-4 | Máy tính để bàn, Laptop |

---

## ✨ Nguyên Tắc Thiết Kế

1. **Phân Cấp Rõ Ràng** - Các phần tử quan trọng nổi bật về mặt trực quan
2. **Tính Nhất Quán** - Các component giống nhau trông và hoạt động giống hệt nhau
3. **Khả Năng Tiếp Cận** - Độ tương phản đủ, cỡ chữ dễ đọc, điều hướng bàn phím
4. **Hiệu Suất** - Ảnh tối ưu hóa, thời gian tải nhanh
5. **Hướng Đến Người Dùng** - Quyết định thiết kế dựa trên nhu cầu người dùng
6. **Đơn Giản** - Thiết kế sạch sẽ, tối thiểu mà không rối loạn

---

## 🚀 Các Bước Tiếp Theo

1. **Hoàn Thành Wireframe Figma** - Xây dựng cả ba trang
2. **Tạo Thư Viện Component** - Ghi chép component chính và biến thể
3. **Thiết Kế Mockup Độ Trung Thực Cao** - Thêm chi tiết và tinh chỉnh trực quan
4. **Xây Dựng Prototype** - Kết nối các trang với tương tác
5. **Thu Thập Phản Hồi** - Kiểm tra người dùng và xem xét bên liên quan
6. **Lặp Lại** - Tinh chỉnh dựa trên phản hồi
7. **Bàn Giao cho Phát Triển** - Chuẩn bị thông số kỹ thuật cho nhà phát triển

---

## 📚 Tài Nguyên

### Công Cụ Thiết Kế
- **Figma:** https://www.figma.com
- **Adobe Creative Cloud:** https://www.adobe.com
- **Unsplash (Hình Ảnh):** https://unsplash.com
- **Pexels (Hình Ảnh):** https://www.pexels.com

### Tài Nguyên Học Tập
- **Design Systems:** https://www.designsystems.com/
- **Web.dev Design:** https://web.dev/design/
- **Nielsen Norman Group:** https://www.nngroup.com/articles/
- **Awwwards - Web Design:** https://www.awwwards.com/

### Công Cụ Tối Ưu Hóa
- **TinyJPG:** https://tinyjpg.com
- **Squoosh:** https://squoosh.app
- **caniuse.com:** https://caniuse.com

---

## 👥 Nhóm

**Vai Trò:** Nhà Thiết Kế UX/UI  
**Trưởng Dự Án:** Nhóm Thiết Kế  
**Ngày Bắt Đầu:** 2024

---

## 📝 Ghi Chú

- Tất cả hình ảnh được tối ưu hóa cho web (72 DPI)
- Thư viện component được thiết kế cho khả năng mở rộng
- Hệ thống thiết kế tuân theo hướng dẫn khả năng tiếp cận WCAG
- Wireframe không phụ thuộc vào thiết bị, có thể tái sử dụng trên các dự án

---

## 📞 Hỗ Trợ & Câu Hỏi

Để được trả lời các câu hỏi về hệ thống thiết kế hoặc dự án:
1. Xem xét Style Guide (style-guide/index.html)
2. Kiểm tra thông số kỹ thuật component
3. Tham khảo tài liệu wireframe

---

## 📄 Giấy Phép

Dự án này được tạo cho mục đích giáo dục và thương mại.  
Các tài sản thiết kế được tạo trong dự án này.

---

**Cập Nhật Lần Cuối:** Tháng 4 năm 2024  
**Trạng Thái:** Phát Triển Tích Cực

---

### Liên Kết Nhanh

- 📖 [Xem Style Guide](style-guide/index.html)
- 📐 [Thông Số Wireframe](wireframes/WIREFRAME_SPECIFICATIONS.md)
- 🧩 [Thông Số Component](components/COMPONENT_SPECIFICATIONS.md)
- 🖼️ [Hướng Dẫn Hình Ảnh](assets/PHOTOSHOP_IMAGE_PROCESSING.md)
- 🎨 [Dự Án Figma](https://www.figma.com) (Cần Tạo)
- 📋 [Danh Sách Kiểm Tra](COMPLETION_CHECKLIST.md)
