# 05. User flows

# User Flows

## 1. Snap-To-Note Userflow
<img alt="Image" src="https://github.com/user-attachments/assets/bdbcbf6c-cefd-4d5e-9318-2c592c8a488d" />

### 1. Khởi động

1. Start
2. User chọn **Open Camera**
3. Hiển thị **Camera Permission Prompt** (Optional)
4. User **Take Photo**
5. Ảnh được hiển thị ở màn hình **Preview**

### 2. Xác nhận ảnh

6. Hệ thống hỏi: **Retake?**
- Nếu Có -> Quay lại bước **Take Photo**
- Nếu Không -> Sang bước tiếp
7. Hệ thống hỏi: **Continue?**
- Nếu không -> Đưa User về Dashboard, không xử lý ảnh tiếp
- Nếu có -> Bắt đầu xử lý OCR

### 3. Xử lý OCR
8. Hiển thị **Processing OCR**
9. Hiển thị **Loading State**
10. Kiểm tra: **OCR Fail?**
- Nếu Thành công -> Chuyển sang bước 4 (Editable Note)
- Nếu thất bại:
11. Hỏi **Retry?**
- Uer chọn Yes -> Quay lại **Procesing OCR**
- User chọn No -> Hiển thị **Original Image** và cho phép chuyển sang **Editable Note**

### 4. Chỉnh sửa nội dung
12. Hiển thị Editable Note
13. User có thể:

* Sửa lỗi OCR
* Thêm ghi chú
* Format nội dung

### 5. Lưu dữ liệu
14. User nhấn **Save**
15. Hệ thống tiến hành Save (Save Fail?):
- Nếu Không -> Chuyển sang bước 6
- Nếu có, hỏi **Retry?**:
  - User chọn Yes -> Thử lưu lại
  - User chọn No -> Kiểm tra User có muốn lưu tạm trên máy (local) không?
    - Nếu có -> Lưu thành **Local Draft**
    - Nếu không -> Hiển thị lỗi và vẫn giữ ở Editable Note (bước 4)

### 6. Hậu xử lý
17. Nếu Save thành công:
- Auto Categorize
- Dashboard Update
18. End

## 2. Global Keyword Search Userflow
<img alt="Image" src="https://github.com/user-attachments/assets/827c18a2-fc4f-452f-9b23-06645a2186bc" />

### 1. Khởi động tìm kiếm

1. Start
2. User mở App
3. User nhấn vào **Search Bar**
4. User nhập từ khóa
### 2. Kiểm tra dữ liệu nhập
5. Hệ thống kiểm tra: Đã nhập từ khóa chưa? (Keyword Empty?)
- Nếu Keyword rỗng:
6. Hiển thị:
  - Recent Searches
  - Hoặc Search suggestions
7. Chờ user nhập keyword
8. Khi user bắt đầu gõ -> Quay lại bước Enter Keyword
- Nếu keyword không rỗng:
9. Hiển thị Loading
10. Hệ thống Fetch results
### 3. Xử lý kết quả
11. Kiểm tra Có results trả về không? (Has results?)
- Nếu có kết quả:
12. Hiển thị danh sách kết quả
13. User Tap vào một Note
14. Hệ thống Open Note Detail
15. End
- Nếu không có kết quả:
12. Hiển thị "No Results Found"
13. End

More description: [https://github.com/StudySnap-Project-BTL-Mobile-dev/wiki-content/wiki/User-Flows](https://github.com/StudySnap-Project-BTL-Mobile-dev/wiki-content/wiki/User-Flows)