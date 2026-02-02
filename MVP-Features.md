# This is StudySnap's MVP features

## 1. Tính năng đề xuất: Snap-to-Note  
*(Chụp & Chuyển đổi thành Note soạn thảo được)*

Đây không chỉ là OCR (nhận diện chữ), mà là **quy trình liền mạch** từ **chụp ảnh → trích xuất chữ → đưa vào trình soạn thảo văn bản thô ngay lập tức**.

---

## Tiêu chí 1: Core Problem (Vấn đề cốt lõi)

### Vấn đề
Sinh viên chụp slide/bảng xong, về nhà nhìn vào ảnh rất **nản**:
- Không thể copy–paste
- Không chỉnh sửa được
- Nội dung trong ảnh trở thành **“nội dung chết”**

### Giải quyết
Tính năng **Snap-to-Note** biến **“ảnh chết” thành “chữ sống”**:
- Sửa lại định nghĩa sai ngay **trong app**
- Biến ảnh thành **tài nguyên học tập thực sự**

## Tiêu chí 2: Better than Current Solution (Tốt hơn hiện tại)

### Cách hiện tại
- Mở ảnh trong **Gallery**
- Zoom ảnh
- Mở **Word / Notion** ở app khác
- Gõ lại từng chữ bằng tay

**Chậm – rời rạc – dễ sai**

### StudySnap
- **1 cú bấm chụp**
- **Chờ ~2 giây**
- Có ngay **văn bản chỉnh sửa được**

**Nhanh hơn ~10 lần so với gõ tay**

## Tiêu chí 3: Câu hỏi loại trừ

### Câu hỏi
> Nếu bỏ tính năng **“Chuyển đổi thành Note”**, StudySnap còn ý nghĩa không?

### Trả lời
**KHÔNG**

Nếu bỏ tính năng này:
- App chỉ còn là **Album ảnh** (như Gallery)
- Hoặc **máy Scan PDF** (như CamScanner)

Mất hoàn toàn giá trị cốt lõi:
- **Học tập**
- **Tiết kiệm thời gian**

## Tiêu chí 4: Nguồn lực (Feasibility)

### Khả năng thực thi
**Hoàn toàn khả thi cho MVP**

- Không cần build OCR model từ đầu
- Có thể dùng API sẵn có:
  - Google ML Kit
  - Tesseract
  - Azure Computer Vision

### Phạm vi MVP
- Chi phí thấp hoặc miễn phí
- Xử lý text ở mức cơ bản:
  - Line break
  - Paragraph
- Chưa cần:
  - AI tóm tắt
  - Format nâng cao

---

## So sánh với các giải pháp hiện tại

| Tiêu chí | StudySnap (MVP) | Google Lens | CamScanner | Notion |
|--------|----------------|-------------|------------|--------|
| **Chức năng chính** | Chuyển ảnh thành Note học tập | Tìm kiếm & sao chép nhanh | Scan tài liệu & PDF | Quản lý kiến thức |
| **Lưu trữ** | Lưu dạng Note theo môn | Không lưu (copy tạm) | Lưu ảnh/PDF | Lưu dạng Note |
| **Khả năng chỉnh sửa** | Cao (sửa ngay sau khi chụp) | Thấp (chỉ copy text) | Thấp (chủ yếu là ảnh) | Cao (nhưng nhập liệu lâu) |
| **Quy trình (Flow)** | Chụp → Ra chữ → Lưu | Chụp → Copy → Paste app khác | Chụp → Crop → Filter → PDF | Mở Page → Gõ/Paste |
| **Điểm yếu** | OCR công thức toán có thể lỗi ở MVP | Rời rạc, không tổ chức bài học | Nặng, nhiều quảng cáo | Không có OCR trực tiếp mạnh |

---

## 2. Tính năng: Tổ chức theo môn học

Người dùng (học sinh/sinh viên) tư duy theo "Môn học" (Toán, Lý, Văn...), không tư duy theo "File" hay "Thư mục" chung chung.

## Tiêu chí 1: Vấn đề cốt lõi

**"Rác thông tin"** sau một thời gian sử dụng:

- Chụp ~50 ảnh bảng/tài liệu
- Thuộc ~5 môn khác nhau trong 1 tuần
- Gallery điện thoại trở thành **một đống hỗn độn**

Khi cần ôn **môn Toán**, người dùng phải:
- Lướt qua ảnh **Văn**
- Lướt qua ảnh **Lý**
- Mất thời gian, dễ nản

### Giải quyết
**Gom nhóm ngay từ đầu**: Gom nhóm ngay từ đầu vào. Chụp xong -> Chọn môn -> Xếp vào đúng ngăn.

## Tiêu chí 2: Hành vi hiện tại

### Cách hiện tại

#### Thư viện ảnh
- Tất cả ảnh nằm chung trong **Recents**
- Một số rất ít người:
  - Tạo Album thủ công
  - Nhưng **tốn công** → dễ bỏ

#### Vở ghi truyền thống
- Tự nhiên đã phân chia:
  - Mỗi môn một quyển

### StudySnap
- **Mô phỏng chồng vở ghi**
- Vào app là thấy ngay các “bìa”:
  - Toán
  - Lý
  - Anh

Phù hợp **tư duy học tập tự nhiên**

## Tiêu chí 3: Câu hỏi loại trừ

### Câu hỏi
> Nếu bỏ tính năng chia môn, StudySnap còn giá trị không?

### Trả lời
**Giá trị giảm ~50%**

- Sau 1 tuần:
  - App trở nên lộn xộn như Gallery
  - Người dùng **nản**
  - Quay lại:
    - Vở giấy
    - App Note mặc định

Mất lợi thế cạnh tranh

## Tiêu chí 4: Nguồn lực và thực thi

### Thực thi

- Về kỹ thuật: Đây là quan hệ cơ bản trong Database

- Về UI: Cần một màn hình tạo môn học và một thao tác chọn (Dropdown/Tag) khi lưu note.

---

## So sánh với các giải pháp hiện tại

| Tiêu chí | StudySnap (MVP) | Google Keep | Evernote / Notion | Thư viện ảnh (iOS/Android) |
|--------|----------------|-------------|-------------------|-----------------------------|
| **Đơn vị quản lý** | Môn học (Subject) | Nhãn / Màu sắc | Notebook / Page | Album |
| **Thao tác** | Chọn môn ngay khi lưu | Gán nhãn sau khi tạo | Tạo Page lồng nhau | Chọn ảnh → Add to Album |
| **Trải nghiệm tìm kiếm** | Theo thời khóa biểu (Hôm nay học Toán) | Theo từ khóa | Theo cấu trúc cây | Theo thời gian chụp |
| **Ưu điểm** | Nhanh, đúng tâm lý học sinh | Linh hoạt | Mạnh, tùy biến cao | Có sẵn trong máy |

## 3. Tính năng: Tìm kiếm từ khóa

## Tiêu chí 1: Vấn đề cốt lõi

- **Vấn đề**: "Trí nhớ ngắn hạn". Học sinh có thể chụp 100 tấm ảnh trong 1 tháng. Khi cần ôn thi, họ nhớ khái niệm (keyword) nhưng không nhớ vị trí (tấm ảnh đó nằm ở môn nào, chụp ngày nào).

- **Giải quyết**: Gõ từ khóa -> App trả về đúng đoạn Note chứa từ đó.

## Tiêu chí 2: Hành vi hiện tại

### Cách hiện tại

- Gallery: Lướt bằng mắt (Scrolling) qua hàng trăm ảnh nhỏ. Rất mỏi mắt và dễ bỏ sót.

- Vở giấy: Lật từng trang để tìm.

### StudySnap

Cung cấp thanh tìm kiếm (Search Bar) hoạt động trên toàn bộ văn bản đã được OCR.

## Tiêu chí 3: Câu hỏi loại trừ

- **Câu hỏi**: Nếu StudySnap có tính năng OCR xịn, chia môn tốt, nhưng KHÔNG cho tìm kiếm, app còn giá trị không?
- **Trả lời**: Giá trị giảm mạnh. Nếu không tìm kiếm được, dữ liệu OCR chỉ dùng để "copy-paste" lúc đó rồi bỏ.

## Tiêu chí 4: Nguồn lực & thực thi

- Giai đoạn MVP chưa cần tìm kiếm mờ hay AI ngữ nghĩa.

- Chỉ cần tìm kiếm chính xác hoặc tìm kiếm theo cụm từ.

---

## So sánh với các giải pháp hiện tại

| Tiêu chí | StudySnap (MVP) | Thư viện ảnh (iOS/Android) | Google Keep | Sách/Vở giấy |
|--------|----------------|----------------------------|-------------|--------------|
| **Đối tượng tìm kiếm** | Nội dung văn bản bên trong ảnh (Text) | Ngày tháng, Địa điểm, Khuôn mặt (Metadata) | Từ khóa trong Note | Mục lục (nếu có) |
| **Độ sâu** | Tìm thấy cụm từ cụ thể trong bài giảng | Không tìm được chữ trong ảnh (trừ các máy đời mới nhất có tích hợp sâu) | Tìm rất nhanh | Phụ thuộc vào trí nhớ người học |
| **Tốc độ** | < 1 giây | Chậm (phải lướt) | < 1 giây | Chậm (phải lật) |
|**Hạn chế**|Có thể chưa sửa được lỗi chính tả của OCR nên tìm không ra | Không hỗ trợ tìm nội dung học tập chuyên sâu | Note lộn xộn nếu không gắn tag kỹ | Phải mất thời gian lật trang nhiều để tìm kiếm|

---

## 4. Tính năng: Tạo Flashcard nhanh từ Note

## Tiêu chí 1: Vấn đề cốt lõi

- Khi đọc lại note, học sinh thường nghĩ "mình biết cái này rồi", nhưng vào phòng thi lại dễ quên.

- Giải quyết: Phương pháp Active Recall. Thay vì đọc lại, user tự kiểm tra mình bằng FlashCard (Mặt trước: Câu hỏi/Từ khóa -> Mặt sau: Đáp án/Giải thích).

## Tiêu chí 2: Hành vi hiện tại

- Quizlet/Anki: Rất tốt, NHƯNG phải tự gõ tay từng câu hỏi và đáp án vào. Cực kỳ tốn thời gian (ngại làm).

- Giấy nhớ: Viết tay dán lên tường, dễ mất, không mang đi được.

- StudySnap: Tận dụng văn bản đã OCR. User chỉ cần bôi đen đoạn văn -> Chọn "Tạo Flashcard" -> Xong. Giảm 90% thao tác nhập liệu.

## Tiêu chí 3: Câu hỏi loại trừ

> Nếu không có FlashCard, StudySnap có còn giá trị không?

- Vẫn còn giá trị lưu trữ và tìm kiếm (như một quyển vở số). Tuy nhiên, thiếu Flashcard, app sẽ thiếu tính "thu hút" và thiếu công cụ để giúp user đạt điểm cao thực sự.

## Tiêu chí 4: Nguồn lực và thực thi

- Cần AI tạo câu hỏi tự động (cân nhắc cho phase sau MVP).

---

## So sánh với các giải pháp hiện tại

| Tiêu chí | StudySnap (MVP) | Quizlet | Anki | Google Keep / Note thường |
|--------|----------------|---------|------|---------------------------|
| **Cách tạo thẻ** | Trích xuất từ ảnh chụp (nhanh) | Nhập tay thủ công (lâu) | Nhập tay, giao diện khó dùng | Không có chế độ thẻ |
| **Ngữ cảnh** | Flashcard gắn liền với bài giảng gốc | Flashcard tách biệt, rời rạc | Tách biệt hoàn toàn | Chỉ là văn bản thô |
| **Trải nghiệm ôn** | Lật thẻ cơ bản | Game hóa, nhiều chế độ | Thuật toán lặp lại ngắt quãng (SRS) | Không có chế độ ôn |
| **Điểm yếu MVP** | Chưa có thuật toán nhắc nhở ôn tập thông minh (SRS) | Phải trả phí cho các tính năng nâng cao | Khó dùng cho người không chuyên | Không giúp ghi nhớ |

---

## 5. Tính năng: Trình soạn thảo & Chỉnh sửa cơ bản

## Tiêu chí 1: Vấn đề cốt lõi

- **Vấn đề**: Công nghệ OCR vẫn có thể sai sót với chữ viết tay hoặc ảnh chụp nghiêng. Nếu app hiển thị một đoạn văn sai lỗi chính tả mà không cho người dùng sửa, người dùng sẽ cảm thấy khó chịu khi sử dụng ứng dụng.

- **Giải quyết**: Cung cấp quyền kiểm soát lại cho người dùng. Họ có thể sửa lỗi sai, bôi đậm từ khóa, gạch đầu dòng các ý chính.

## Tiêu chí 2: Hành vi hiện tại

- Google Lens: Quét xong -> Copy -> Mở một app khác (Notes/Zalo/Word) -> Paste -> Sửa. (Quá nhiều bước chuyển đổi app).

- Gõ lại: Vừa gõ vừa định dạng (chậm nhưng chủ động).

- **StudySnap**: Sửa ngay tại chỗ (In-place Editing). Ảnh gốc ở trên, văn bản ở dưới, đối chiếu và sửa ngay lập tức.

## Tiêu chí 3: Câu hỏi loại trừ

> Nếu StudySnap chỉ hiện văn bản OCR (Read-only) mà không cho sửa, app còn giá trị không?

- gười dùng sẽ dùng app để quét, nhưng sau đó buộc phải copy sang Notion hoặc Word để lưu trữ bản hoàn chỉnh. Điều này khiến StudySnap mất vai trò "Lưu trữ", chỉ còn là công cụ "Chuyển đổi" trung gian. Tỷ lệ giữ chân (Retention) sẽ rất thấp.

## Tiêu chí 4: Nguồn lực & thực thi

- Không cần build bộ editor phức tạp như Word.

- Chỉ cần các tính năng cơ bản: Bold (B), Italic (I), List (Gạch đầu dòng), và sửa text. Các thư viện open-source cho mobile (như Flutter Quill, React Native Markdown...) đều hỗ trợ sẵn việc này.

---

## So sánh với các giải pháp hiện tại

| Tiêu chí | StudySnap (MVP) | Google Lens | Apple Notes / Samsung Notes | Notion (Mobile) |
|--------|----------------|-------------|-----------------------------|------------------|
| **Khả năng sửa** | Trực tiếp, song song với ảnh gốc | Không thể sửa trực tiếp (phải copy ra ngoài) | Sửa tốt, công cụ vẽ mạnh | Sửa tốt nhưng thao tác trên mobile hơi chậm |
| **Định dạng** | Cơ bản (Bold, List) | Không có | Đầy đủ | Rất mạnh (Block-based) |
| **Mục đích** | Tối ưu cho việc sửa nhanh lỗi OCR | Tối ưu cho việc tìm kiếm thông tin | Ghi chép tổng hợp | Quản lý kiến thức |
| **Trải nghiệm** | Liền mạch (Scan → Fix → Save) | Rời rạc (Scan → Copy → Switch App) | Phải nhập liệu thủ công nhiều | Nặng nề cho ghi chú nhanh |

---

## Đánh giá điểm và Công thức Priority

### Thanh điểm (Scale 1 - 5)

**Value (Giá trị mang lại cho User)**:

  - 5: Giải quyết nỗi đau lớn nhất

  - 1: Tính năng phụ, ít dùng

**Impact (Tác động đến mục tiêu kinh doanh/sản phẩm)**:

- 5: Tính năng lõi, dùng mỗi ngày

- 1: Tính năng phụ, ít dùng

**Effort (Nỗ lực phát triển - Dev + Design)**:

- 5: Khó (Cần R7D, train AI model, ...)

- 1: Dẽ (< 2 ngày Phát triển)

## Tổng kết các tính năng

| Feature | User Problem | Value (1–5) | Impact (1–5) | Effort (1–5) | Priority | MVP? | Trạng thái |
|--------|--------------|-------------|--------------|--------------|----------|------|------------|
| **Snap-to-Note** | Mất thời gian chép lại, ảnh trong Gallery bị “chết” (không sửa/tìm được) | 5 | 5 | 3 | 3.3 | MVP | Core |
| **Sắp xếp theo môn** | Note lộn xộn, tìm lại bài cũ trong Gallery rất mất thời gian | 4 | 4 | 2 | 4.0 | MVP | Nên làm |
| **Tìm kiếm từ khóa** | Nhớ mang máng nội dung (vd: *axit clohidric*) nhưng không nhớ đã chụp ở đâu | 4 | 4 | 2 | 4.0 | MVP | Nên làm |
| **Tạo Flashcard** | Học xong quên ngay, ngại tạo đề cương vì mất thời gian chép lại | 4 | 4 | 3 | 2.33 | Sau MVP | Cân nhắc |
| **Chỉnh sửa Note** | OCR có sai sót, văn bản thô khó học | 4 | 3 | 2 | 3.5 | MVP | Nên làm |

