# 📋 HƯỚNG DẪN CÀI ĐẶT VÀ SỬ DỤNG

## Hệ thống Quản lý Đề cương / Nhiệm vụ
**Công nghệ:** Google Apps Script + Google Sheets + HTML Frontend

---

## BƯỚC 1: Tạo Google Sheets Database

Tạo một Google Spreadsheet mới và tạo các sheet sau (đặt tên **chính xác**):

### 1.1 Sheet `Account`
| Cột A | Cột B | Cột C | Cột D | Cột E | Cột F | Cột G |
|-------|-------|-------|-------|-------|-------|-------|
| STT | username | password | role | status | hoTen | maSo |
| 1 | admin | (hash SHA-256 của mật khẩu) | Admin | active | Admin | ADM001 |

> **Role hợp lệ:** `Admin`, `HocVien`, `GiangVien`  
> **Status hợp lệ:** `active`, `inactive`

---

### 1.2 Sheet `DS_Register`
Danh sách người được phép đăng ký. Format:
| Cột A | Cột B | Cột C | Cột D |
|-------|-------|-------|-------|
| STT | Họ và tên | Mã số (MSSV/MSGV) | Role |
| 1 | Nguyễn Văn A | SV001 | HocVien |
| 2 | Trần Thị B | GV001 | GiangVien |

---

### 1.3 Sheet `DS_Năm học`
| Cột A | Cột B |
|-------|-------|
| STT | Năm học |
| 1 | 2023-2024 |
| 2 | 2024-2025 |

---

### 1.4 Sheet `DS_Khóa`
| Cột A | Cột B |
|-------|-------|
| STT | Tên khóa/chương trình |
| 1 | Khóa 1 |
| 2 | Khóa 2 |

---

### 1.5 Sheet `DS_HV`
| Cột A | Cột B |
|-------|-------|
| STT | Tên học viên |

---

### 1.6 Sheet `DS_GV`
| Cột A | Cột B |
|-------|-------|
| STT | Tên giảng viên |
| 1 | GV. Nguyễn Văn X |

---

### 1.7 Sheet `Nhiệm vụ_HV`
| Cột A | Cột B |
|-------|-------|
| STT | Tên nhiệm vụ |
| 1 | Thực hiện đề tài |
| 2 | Bảo vệ luận văn |

---

### 1.8 Sheet `Nhiệm vụ_GV`
| Cột A | Cột B |
|-------|-------|
| STT | Tên nhiệm vụ |
| 1 | Giảng dạy |
| 2 | Hướng dẫn |
| 3 | Phản biện |

---

### 1.9 Sheet `Học phần`
| Cột A | Cột B | Cột C |
|-------|-------|-------|
| STT | Bậc | Tên học phần |
| 1 | Thạc sĩ | Phương pháp nghiên cứu |
| 2 | Thạc sĩ | Toán cao cấp |
| 3 | Tiến sĩ | Chuyên đề tiến sĩ 1 |

> ⚠️ Cột B = Bậc (`Thạc sĩ` hoặc `Tiến sĩ`), Cột C = Tên học phần

---

### 1.10 Sheet `GV_Đề xuất`
| Cột A | Cột B | Cột C | Cột D | Cột E | Cột F | Cột G |
|-------|-------|-------|-------|-------|-------|-------|
| STT | GV | Năm học | Khóa | Bậc | Nhiệm vụ | Tên nhiệm vụ |

> Hệ thống sẽ tự ghi vào sheet này khi GV đề xuất

---

### 1.11 Sheet `HV_Đăng ký`
| Cột A | Cột B | Cột C | Cột D | Cột E | Cột F | Cột G | Cột H |
|-------|-------|-------|-------|-------|-------|-------|-------|
| STT | MSHV | Bậc | Họ tên | Năm học | Khóa | Giảng viên | Tên NV |

---

### 1.12 Sheet `Phân công GV`
| Cột A | Cột B | Cột C | Cột D | Cột E | Cột F | Cột G |
|-------|-------|-------|-------|-------|-------|-------|
| STT | Nhiệm vụ | Năm học | Khóa | Bậc | Giảng viên | Học phần/Tên NV |

---

### 1.13 Sheet `Tiến độ SV`
(Sử dụng cho theo dõi tiến độ sau này)

---

## BƯỚC 2: Deploy Google Apps Script

1. Mở **Google Apps Script** tại: https://script.google.com
2. Tạo project mới hoặc mở project có sẵn
3. **Xóa nội dung `Code.gs` mặc định**
4. **Copy toàn bộ nội dung file `Code.gs`** vào editor
5. **Thay thế ID Spreadsheet:**
   ```javascript
   const SPREADSHEET_ID = 'YOUR_SPREADSHEET_ID_HERE';
   ```
   > Lấy ID từ URL Spreadsheet: `https://docs.google.com/spreadsheets/d/`**`ID_Ở_ĐÂY`**`/edit`

6. **Deploy:**
   - Click **Deploy → New deployment**
   - Type: **Web app**
   - Execute as: **Me**
   - Who has access: **Anyone** (hoặc Anyone with Google account)
   - Click **Deploy**
   - **Copy URL** dạng: `https://script.google.com/macros/s/AKf.../exec`

---

## BƯỚC 3: Cài đặt Frontend

### Cách 1: Nhúng vào Google Apps Script (khuyến nghị)

1. Trong Google Apps Script, thêm file `Index.html`:
   - Click **+** → **HTML**
   - Đặt tên: `Index`
   - Copy nội dung file `Index.html` vào

2. Thêm hàm `doGet` phục vụ HTML (thêm vào đầu `Code.gs`):
   ```javascript
   // Thêm dòng này vào đầu Code.gs để phục vụ HTML khi truy cập URL
   function doGetHTML(e) {
     return HtmlService.createHtmlOutputFromFile('Index')
       .setTitle('Quản lý Đề cương')
       .setXFrameOptionsMode(HtmlService.XFrameOptionsMode.ALLOWALL);
   }
   ```

### Cách 2: Dùng như file HTML độc lập

1. Mở file `Index.html` trong trình duyệt
2. Điền **GAS URL** vào ô cấu hình ở đầu trang
3. Click **Lưu** và bắt đầu sử dụng

---

## BƯỚC 4: Tạo tài khoản Admin ban đầu

Tài khoản admin cần thêm trực tiếp vào sheet `Account`:

1. Mở Google Sheets
2. Vào sheet `Account`
3. Thêm dòng header: `STT | username | password | role | status | hoTen | maSo`
4. Thêm dòng admin:
   ```
   1 | admin | (sha256 của mật khẩu) | Admin | active | Administrator | ADM001
   ```
   
> **Tạo SHA-256:** Dùng trang https://emn178.github.io/online-tools/sha256.html  
> Ví dụ: password `admin123` → SHA-256: `240be518...`

---

## CẤU TRÚC PHÂN QUYỀN

| Tính năng | Admin | Giảng viên | Học viên |
|-----------|-------|------------|---------|
| Xem/thêm/khóa tài khoản | ✅ | ❌ | ❌ |
| Phân công giảng viên | ✅ | ❌ | ❌ |
| Đề xuất nhiệm vụ | ✅ | ✅ | ❌ |
| Đăng ký nhiệm vụ | ❌ | ❌ | ✅ |
| Xem lịch sử đăng ký | ❌ | ❌ | ✅ |

---

## LOGIC PHÂN CÔNG GV (Admin)

```
IF Nhiệm vụ == "Giảng dạy":
    → Lọc sheet Học phần theo cột B (Bậc đã chọn)
    → Hiển thị dropdown cột C (Tên học phần)
ELSE:
    → Tìm trong GV_Đề xuất với điều kiện:
        GV = cột B
        Nhiệm vụ = cột F
        Năm học = cột C (nếu chọn)
        Khóa = cột D (nếu chọn)
        Bậc = cột E (nếu chọn)
    → Hiển thị kết quả để Admin chọn
```

## LOGIC ĐĂNG KÝ HV (Học viên)

```
Sau khi chọn Nhiệm vụ:
    → Tìm trong GV_Đề xuất với điều kiện:
        Nhiệm vụ = cột F
        Năm học = cột C
        Khóa = cột D
        Bậc = cột E
    → Hiển thị GV + Tên nhiệm vụ để HV chọn
    → Lưu vào HV_Đăng ký: GV → cột G, Tên NV → cột H
```

---

## GHI CHÚ BẢO MẬT

- Mật khẩu được hash bằng SHA-256 phía client trước khi gửi lên GAS
- GAS không nhận plain-text password
- Phân quyền được kiểm tra tại backend (GAS) qua middleware `_getUser()`
- Admin không thể bị khóa bởi Admin khác (nếu muốn thêm logic này)

---

## TROUBLESHOOTING

| Vấn đề | Giải pháp |
|--------|-----------|
| "Lỗi kết nối" | Kiểm tra GAS URL đã điền đúng chưa |
| "Unknown action" | Kiểm tra đã deploy GAS chưa (cần redeploy sau khi sửa code) |
| Dropdown không tải | Kiểm tra tên sheet chính xác (có dấu, đúng chữ hoa/thường) |
| "Không tìm thấy sheet" | Tạo đầy đủ 13 sheet theo danh sách trên |
| Đăng nhập không được | Kiểm tra `status` = `active` trong sheet Account |
