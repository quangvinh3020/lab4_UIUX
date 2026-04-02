# Hướng Dẫn Xử Lý Ảnh trong Photoshop

## Tổng Quan

Hướng dẫn này cung cấp các bước chi tiết để chuẩn bị ảnh cho nền tảng thương mại điện tử ShopHub sử dụng Adobe Photoshop.

---

## Phần 1: Chuẩn Bị Ban Đầu

### Tệp Ảnh Gốc Được Chọn
Bạn sẽ cần chuẩn bị 2-3 ảnh cho dự án:

1. **Hero Banner Image** (cho trang chủ)
   - Kích thước gốc: Cối nhất 1920x600px
   - Chủ đề: Thời trang, shopping, lifestyle
   - Format: JPG hoặc PNG

2. **Product Feature Images** (cho sản phẩm featured/deals)
   - Kích thước gốc: Cối nhất 500x500px
   - Chủ đề: Sản phẩm (áo, quần, giày, phụ kiện)
   - Format: JPG hoặc PNG

3. **Background/Texture** (cho các phần nền)
   - Kích thước gốc: 1200x800px trở lên
   - Chủ đề: Texture, gradient, pattern
   - Format: JPG

### Cách Lấy Ảnh
- **Unsplash:** https://unsplash.com (miễn phí, không cần ghi nhận)
- **Pexels:** https://www.pexels.com (miễn phí)
- **Pixabay:** https://pixabay.com (miễn phí)
- **Shopify:** Tìm ảnh sản phẩm mẫu
- **Chính chụp:** Nếu có

---

## Phần 2: Quy Trình Xử Lý Ảnh trong Photoshop

### 2.1 Mở Ảnh trong Photoshop

```
File > Open (Ctrl+O)
Chọn ảnh gốc từ thư mục trên máy
```

**Lưu ý:** 
- Mở bản sao của ảnh gốc
- Giữ lại file gốc ban đầu

---

### 2.2 Cắt Ảnh (Cropping)

#### Bước 1: Chọn Crop Tool
```
Toolbox (Left Panel) > Crop Tool (C)
hoặc
Click icon hình chữ nhật với góc
```

#### Bước 2: Xác Định Vùng Cắt

**Cho Hero Banner Image:**
- Tỷ lệ: 16:9 (1920x1080 hoặc 1200x675)
- Focus: Phần trung tâm có object chính
- Loại bỏ: Vùng không cần thiết hoặc rối mắt

**Cho Product Images:**
- Tỷ lệ: 1:1 (500x500, 800x800)
- Focus: Sản phẩm chính ở giữa
- Padding: Một chút không gian xung quanh sản phẩm

**Cho Background/Texture:**
- Tỷ lệ tùy chỉnh
- Chọn phần đẹp nhất
- Tập trung vào pattern/texture chất lượng cao

#### Bước 3: Áp Dụng Crop
```
Kéo các góc/cạnh của hộp cắt
Nhấn Enter hoặc Image > Crop Image
```

**Tips:**
- Bấm Shift để giữ tỷ lệ 1:1
- Hộp cắt hiển thị phần giữ lại và phần bỏ
- Preview ngay trên ảnh

---

### 2.3 Thay Đổi Kích Cỡ (Resizing) Cho Web

#### Bước 1: Đi Đến Image > Image Size

```
Menu Top > Image > Image Size
(hoặc Alt+Ctrl+I)
```

#### Bước 2: Thiết Lập Kích Cỡ Cho Web

| Mục Đích | Chiều Rộng | Chiều Cao | DPI | Notes |
|----------|----------|----------|-----|-------|
| Hero Banner | 1920px | 1080px | 72 | Desktop max |
| Product Card | 500px | 500px | 72 | Standard |
| Product Card Thumbnail | 300px | 300px | 72 | Mobile |
| Background Image | 1200px | 800px | 72 | Max width |
| Small Thumbnail | 150px | 150px | 72 | List view |

#### Bước 3: Cấu Hình Chi Tiết

```
Current Size:
Width: [Nhập giá trị] Pixels
Height: [Nhập giá trị] Pixels (hoặc tự động nếu khóa tỷ lệ)

Resolution: 72 pixels/inch (cho Web)

Interpolation: Bicubic Sharper (Reduction)
hoặc
Bicubic Smoother (Enlargement)

Nếu phóng to:
Sử dụng "Preserve Details" (Photoshop đã được cải tiến)
```

#### Bước 4: Áp Dụng
```
Nhấn OK
```

**Tips:**
- Luôn giảm kích cỡ, không nên phóng to (làm mất chất lượng)
- Khóa tỷ lệ (chain icon) để thay đổi tỷ lệ tự động
- DPI 72 là tiêu chuẩn cho web (không cần cao hơn)

---

### 2.4 Điều Chỉnh Độ Sáng & Độ Tương Phản (Brightness & Contrast)

#### Bước 1: Mở Adjustment

```
Menu Top > Image > Adjustments > Brightness/Contrast
hoặc
Sử dụng Adjustment Panel (Window > Adjustments)
```

#### Bước 2: Điều Chỉnh Giá Trị

**Brightness/Contrast Panel:**

```
Brightness: -50 đến +50
├─ Âm: Làm tối hơn
└─ Dương: Làm sáng hơn

Contrast: -50 đến +50
├─ Âm: Giảm độ tương phản (mềm mại)
└─ Dương: Tăng độ tương phản (sắc nét)

Use Legacy: Tắt (sử dụng phương pháp mới)
```

#### Bước 3: Các Trường Hợp Điều Chỉnh Phổ Biến

**Nếu ảnh quá TỐI:**
- Brightness: +20 đến +40
- Contrast: +10 (để tránh mài nhạt)

**Nếu ảnh quá SÁNG:**
- Brightness: -20 đến -40
- Contrast: +10 (để tránh nhạt)

**Nếu ảnh thiếu ĐỘ TƯƠI TÁN TƯ:**
- Contrast: +30 đến +50

**Nếu ảnh quá KHẮC:**
- Contrast: -20 đến -30

#### Bước 4: Thay Đổi Metadata (Optional)

```
Levels Adjustment (chính xác hơn):
Image > Adjustments > Levels (Ctrl+L)

Curves (cấu cao cấp nhất):
Image > Adjustments > Curves (Ctrl+M)
```

**Tips:**
- Xem trước (Preview checkbox) công cụ điều chỉnh
- Sử dụng tổ hợp Brightness + Contrast cho kết quả nhanh
- Cho kết quả chính xác hơn, sử dụng Levels hoặc Curves

---

### 2.5 Các Điều Chỉnh Khác (Tuỳ Chọn)

#### Saturation (Độ Bão Hòa)
```
Image > Adjustments > Hue/Saturation (Ctrl+U)
Saturation: +20 đến +40 (để sản phẩm sáng hơn)
hoặc
Saturation: -20 (cho tone dịu, retro)
```

#### Color Balance (Cân Bằng Màu Sắc)
```
Image > Adjustments > Color Balance
Toàn bộ tông: Điều chỉnh cyan-red, magenta-green, yellow-blue
Highlights: Điều chỉnh vùng sáng
Shadows: Điều chỉnh vùng tối
```

#### Vibrance (Độ Sống Động)
```
Camera Raw Filter > Vibrance
Vibrance: +10 đến +30 (làm màu sắc sống động)
Saturation: +5 (tăng độ bão hòa toàn cục)
```

---

## Phần 3: Export Ảnh Cho Web

### 3.1 Export Format

**Best Practices:**

| Format | Mục Đích | Nén | Chất Lượng |
|--------|---------|-----|-----------|
| **JPG** | Ảnh nhiều màu, photo | Cao | Tốt (80-90) |
| **PNG** | Ảnh cơ bản, background, icon | Trung bình | Tuyệt vời |
| **WebP** | Web tiên tiến | Rất cao | Tương tự JPG |

### 3.2 Tùy Chọn Export Khuyến Nghị

#### Sử dụng Export As (File > Export As)

```
File > Export As (Shift+Ctrl+Alt+W)
```

#### Cấu Hình Cho JPG

```
Format: JPEG
Quality: 80 (cho web tối ưu - có thể thay đổi 75-90)
Metadata: Loại bỏ (IPTC, XMP)
Color Space: sRGB
```

#### Cấu Hình Cho PNG

```
Format: PNG
Interlace: None hoặc Adam7
Color Space: sRGB
Bit Depth: 8-bit (cho web)
```

#### Cấu Hình Cho WebP (Nếu Lưu PSD trước)

```
File > Export As
Chọn WebP format (nếu có Adobe plugin)
hoặc sử dụng online converter:
Squoosh.app (com)
```

### 3.3 Bước Export Chi Tiết

**Bước 1: Chọn File > Export As**

```
File > Export As
hoặc
Shift + Ctrl + Alt + W
```

**Bước 2: Đặt Tên File & Thư Mục**

```
Tên file: product-1.jpg
Loại: JPEG (*.JPG)
Vị trí: c:\Users\ADMIN\Desktop\lab4\images\
```

**Bước 3: Cấu Hình Export Options**

```
- Format: JPEG
- Quality: 80
- Progressive: Ticked (để tải từng phần)
- Embed Color Profile: Ticked
```

**Bước 4: Lưu**

```
Nhấn "Export" hoặc "Save"
Xác nhận settings (nếu yêu cầu)
```

### 3.4 Tối Ưu Hóa Kích Cỡ File

**Trước Export:**
- Loại bỏ lớp không cần thiết (Layer > Delete)
- Flatten ảnh nếu không cần lớp (Image > Flatten Image)

**Sau Export (Qua Online Tools):**
- **TinyJPG:** https://tinyjpg.com
- **Squoosh:** https://squoosh.app
- **ImageOptim:** (Mac)

---

## Phần 4: Workflow Hoàn Chỉnh

### Ảnh 1: Hero Banner

```
1. Mở ảnh gốc trong Photoshop
   File > Open (ảnh 1920x1200 chẳng hạn)

2. Cắt Ảnh
   C (Crop Tool)
   Tỷ lệ 16:9 → 1920x1080
   Focus vào vùng có người hoặc sản phẩm chính
   Enter

3. Thay Đổi Kích Cỡ
   Image > Image Size
   1920 x 1080 px, 72 DPI
   OK

4. Điều Chỉnh
   Image > Brightness/Contrast
   Brightness: +10 (nếu cần)
   Contrast: +15 (để tươi tán)
   OK

5. Điều Chỉnh Bao Quát (Optional)
   Image > Adjustments > Hue/Saturation
   Saturation: +20
   OK

6. Export
   File > Export As
   Tên: hero-banner.jpg
   Quality: 85
   Export

7. Lưu PSD
   File > Save As
   Tên: hero-banner.psd
   Vị trí: c:\Users\ADMIN\Desktop\lab4\images\
   Save
```

### Ảnh 2: Product Image

```
1. Mở ảnh gốc
   File > Open (ảnh sản phẩm 600x600 chẳng hạn)

2. Cắt Ảnh
   C (Crop Tool)
   Tỷ lệ 1:1 → 500x500
   Center trên sản phẩm
   Enter

3. Thay Đổi Kích Cỡ
   Image > Image Size
   500 x 500 px (cho desktop)
   72 DPI
   OK

4. Căn Chỉnh Độ Tương Phản
   Image > Adjustments > Levels
   Kéo slider giữa/phải để tăng độ sáng
   OK

5. Tăng Độ Sống Động
   Image > Adjustments > Hue/Saturation
   Saturation: +30
   OK

6. Export
   File > Export As
   Tên: product-featured-1.jpg
   Quality: 80
   Export

7. Lưu PSD
   File > Save As
   Tên: product-featured-1.psd
   Save
```

### Ảnh 3: Background/Texture

```
1. Mở ảnh gốc
   File > Open (texture/pattern)

2. Cắt Vùng Đẹp
   Crop Tool > Select vùng pattern tốt

3. Thay Đổi Kích Cỡ
   Image > Image Size
   1200 x 800 px
   72 DPI
   OK

4. Điều Chỉnh Cân Bằng
   Image > Adjustments > Color Balance
   Midtones: Điều chỉnh cho hài hòa

5. Export
   File > Export As
   Tên: bg-texture.jpg
   Quality: 75
   Export

7. Lưu PSD
   File > Save As
   Tên: bg-texture.psd
   Save
```

---

## Phần 5: Chuẩn Bị Cho Figma

### 5.1 Chuẩn Bị Thư Mục

```
c:\Users\ADMIN\Desktop\lab4\images\
├── hero-banner.jpg (1920x1080)
├── product-featured-1.jpg (500x500)
├── product-featured-2.jpg (500x500)
├── bg-texture.jpg (1200x800)
│
└── psd-files\
    ├── hero-banner.psd
    ├── product-featured-1.psd
    ├── product-featured-2.psd
    └── bg-texture.psd
```

### 5.2 Import Vào Figma

```
1. Mở Figma Design File
2. Chọn Assets Panel (phía trái)
3. Kéo ảnh JPG từ thư mục vào Figma
   hoặc
   File > Place Image
   Chọn ảnh từ thư mục images/
4. Scale ảnh trong design
5. Lưu Figma file
```

### 5.3 Lưu Ảnh Gốc (Optional)

```
Tạo thư mục "Originals" để backup:
c:\Users\ADMIN\Desktop\lab4\images\originals\

Lưu các file gốc chưa xử lý vào đó.
```

---

## Checklist Hoàn Thành

- [ ] Lấy/tải 2-3 ảnh gốc
- [ ] Mở ảnh 1 trong Photoshop
  - [ ] Cắt ảnh theo tỷ lệ phù hợp
  - [ ] Thay đổi kích cỡ cho web
  - [ ] Điều chỉnh độ sáng/tương phản
  - [ ] Lưu PSD
  - [ ] Export JPG
- [ ] Mở ảnh 2 & 3, lặp lại quy trình trên
- [ ] Tạo thư mục images và lưu tất cả ảnh JPG
- [ ] Import ảnh vào Figma
- [ ] Xác nhận kích cỡ file < 500KB mỗi ảnh
- [ ] Tạo backup PSD files

---

## Tips & Tricks

### Photoshop Shortcuts
```
Crop Tool: C
Image Size: Alt+Ctrl+I hoặc Cmd+Alt+I
Brightness/Contrast: Ctrl+B (nếu có)
Levels: Ctrl+L hoặc Cmd+L
Curves: Ctrl+M hoặc Cmd+M
Hue/Saturation: Ctrl+U hoặc Cmd+U
Export As: Ctrl+Shift+Alt+W
Save As: Ctrl+Shift+S hoặc Cmd+Shift+S
Undo: Ctrl+Z hoặc Cmd+Z
```

### Batch Processing (Nếu Có Nhiều Ảnh)
```
File > Automate > Batch
Chọn action để xử lý hàng loạt
Đặt thư mục input/output
Execute
```

### ICC Profile (Cho Màu Chính Xác)
```
Edit > Assign Profile
Chọn sRGB IEC61966-2.1
OK (Đảm bảo màu sắc trên web chính xác)
```

### Giữ Lại Tỷ Lệ Khi Crop
```
Bấm Shift khi kéo corner
Hoặc khóa constraint icon
```

---

## Tham Khảo Thêm

- **Adobe Help:** https://helpx.adobe.com/photoshop/
- **Web Image Optimization:** https://web.dev/image-optimization/
- **Web.dev Image Formats:** https://web.dev/image-modernization/

---

## Kết Luận

Bằng cách tuân theo hướng dẫn này, bạn sẽ có các ảnh được tối ưu hóa cho web:
- ✓ Kích cỡ file nhỏ
- ✓ Chất lượng tốt
- ✓ Đúng kích thước cho từng mục đích
- ✓ Sẵn sàng sử dụng trong Figma

Hãy lưu lại các file PSD để có thể chỉnh sửa lại nếu cần thiết!
