# 📄 KNOWLEDGE — TẠO ĐỀ LOẠI 1 (Đề gốc TDN)

## QUY TRÌNH PARSE FILE PDF ĐỀ GỐC

### Input từ phụ huynh
- File PDF đề thi TDN năm 2022 / 2023 / 2024
- (Tuỳ chọn) File audio Listening
- (Tuỳ chọn) File đáp án chính thức

### Bước 1: Đọc PDF
Claude có khả năng đọc PDF native. Khi phụ huynh upload PDF:
- Đọc toàn bộ nội dung
- Note các trang có hình/biểu đồ (cần xử lý đặc biệt)

### Bước 2: Trích xuất theo cấu trúc

**Phần I - MCQ (20 câu)**
Mỗi câu lưu format:
```yaml
question_id: 1
question_text: "..."
options:
  A: "..."
  B: "..."
  C: "..."
  D: "..."
correct_answer: "C"  # nếu có đáp án
has_image: false
image_description: null  # nếu có hình, mô tả lại
category: "KHTN-Eng"  # KHTN-Eng/KHXH-Eng/Logic-Eng/Eng-thuần/TV
```

**Phần II - Toán tự luận**
```yaml
problem_id: 1
type: "fill_answer"  # fill_answer / show_work
text: "..."
points: 2
correct_answer: "..."
solution_steps: [...]  # nếu là show_work
```

**Phần III - Văn**
```yaml
reading_passage:
  type: "story" / "poem"
  text: "..."
questions:
  - id: a, text: "...", points: 2, type: "recognition"
  - id: b, text: "...", points: 2, type: "comprehension"
  - id: c, text: "...", points: 2, type: "inference"
  - id: d, text: "...", points: 2, type: "personal_opinion"

writing_prompt:
  type: "continuation" / "appreciation" / "persuasion"
  text: "..."
  points: 7
```

**Phần IV - Tiếng Anh**
```yaml
listening:
  transcript: "..."
  audio_file: "..."  # nếu có
  gaps: [4 chỗ trống]
  
reading:
  passage: "..."
  true_false: [2 câu]
  mcq: [2 câu]
  short_answer: [2 câu]
  
writing:
  prompts: [2 câu sentence transformation]
```

### Bước 3: Validate
- Đủ 20 MCQ?
- Đủ 3 phần tự luận?
- Tổng điểm = 100?
- Nếu thiếu/lỗi → báo phụ huynh cụ thể

### Bước 4: Output

**Cho phát hành offline (PDF):**
- Dùng HTML → convert PDF (qua skill `pdf` nếu có)
- Format giống đề TDN gốc: trang bìa, đánh số câu, có không gian viết

**Cho phát hành online (HTML artifact):**
- Embed structured data vào artifact
- Xem template ở `mock-exam-online-template.md`

### Bước 5: Lưu metadata
Sau khi parse xong, lưu metadata vào file/Notion:
```
mock-source-TDN-2023.json
├── Parsed date: ...
├── Total MCQ: 20
├── Total tự luận: 3 phần
├── Đáp án có sẵn: yes/no
├── Audio có sẵn: yes/no
└── Issues: [...]
```

## XỬ LÝ TRƯỜNG HỢP ĐẶC BIỆT

### Đề có hình/biểu đồ
- Đọc hình bằng Claude vision
- Mô tả hình bằng text trong question
- Trong artifact: embed image as base64 hoặc SVG mô tả lại

### Đề thiếu trang
- Báo phụ huynh: "PDF thiếu trang X, có thể bổ sung không?"
- Nếu không có → tạo placeholder, đánh dấu missing

### Listening không có audio
- Dùng transcript làm "đề đọc thay nghe" (workaround)
- HOẶC dùng Text-to-Speech (gợi ý phụ huynh dùng Google TTS / ElevenLabs)

### Đáp án không có sẵn
- Agent TỰ SOẠN đáp án dựa trên kiến thức về TDN
- Đánh dấu rõ: "Đáp án do AI suy luận, có thể không 100% chính xác"
- Khuyến nghị phụ huynh tham khảo thêm từ hoatieu.vn

## NGUỒN ĐỀ GỐC TIN CẬY

Khuyến nghị phụ huynh tải từ:
1. https://hoatieu.vn/de-thi-vao-lop-6-chuyen-tran-dai-nghia-220949
2. Sách "Tuyển tập đề thi vào lớp 6 chuyên TDN"
3. Group Facebook phụ huynh TDN

KHÔNG dùng:
- Đề trên các trang quảng cáo trung tâm (thường sai/thiếu)
- Đề "tham khảo" không rõ nguồn
