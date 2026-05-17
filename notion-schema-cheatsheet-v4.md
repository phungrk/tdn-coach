# 📑 NOTION SCHEMA CHEATSHEET — TDN-Coach v4
# Reference nhanh cho agents khi đọc/ghi qua MCP

> Upload file này vào CẢ 4 PROJECTS (Coach Mẹ + English + Math + Văn)
> Agents dùng để biết chính xác tên database, properties, options

---

## 🗄️ DANH SÁCH DATABASES

| Database name (chính xác) | Mục đích | Agent đọc | Agent ghi |
|---|---|---|---|
| `📊 Mastery Tracker` | 17 skills với mastery% | Tất cả | English/Math/Văn (skill của mình) |
| `📝 Session Log` | Lịch sử buổi học | Tất cả | English/Math/Văn (sau mỗi buổi) |
| `🎯 Mock Exam Results` | Kết quả mock exam | Tất cả | Coach Mẹ |
| `📚 Question Bank` | Câu hỏi đáng lưu | Tất cả | English/Math/Văn |
| `⚠️ Error Patterns` | Lỗi lặp lại | Tất cả | English/Math/Văn |
| `📅 Weekly Plan` | Kế hoạch tuần | Tất cả | Coach Mẹ |

## 📄 DANH SÁCH PAGES

| Page name (chính xác) | Mục đích | Agent đọc | Agent ghi |
|---|---|---|---|
| `🏠 Dashboard` | Tổng quan, link nhanh | Tất cả | Coach Mẹ (hàng tuần) |
| `🧠 Learner Profile — [Tên]` | Tính cách, cách học | Tất cả | Tất cả (qua mục Lịch sử) |

---

## 📊 SCHEMA: Mastery Tracker

```yaml
Properties:
  Skill: Title (string)
  Subject: Select [English, Math, Văn]
  Mastery: Number (0-100, format Percent)
  Status: Formula (auto-computed)
    - if Mastery >= 80% → "🟢 Vững"
    - if Mastery >= 60% → "🟡 Trung bình"
    - if Mastery > 0% → "🔴 Yếu"
    - else → "⚪ Chưa luyện"
  Priority: Select [🔥 High, 🟡 Medium, 🟢 Low]
  Last Practiced: Date
  Last Score: Number
  Sessions Count: Number
  Next Review: Date
  Days Until Review: Formula (auto-computed)
  Notes: Text
```

### 17 Skills (tên chính xác để query):

**English (7):**
1. `Listening — gap-fill (≤4 words)`
2. `Reading — True/False`
3. `Reading — MCQ comprehension`
4. `Reading — short answer & vocabulary`
5. `Writing — sentence transformation`
6. `MCQ — Eng thuần (signs, conversation, vocabulary)`
7. `MCQ — bằng Eng (KHTN/KHXH/Toán logic)`

**Math (5):**
8. `Số học & tính chất số`
9. `Đếm & liệt kê có hệ thống`
10. `Logic & pattern`
11. `Hình học thực tế`
12. `Chuyển động & năng suất`

**Văn (5):**
13. `Đọc hiểu truyện ngắn`
14. `Đọc hiểu thơ`
15. `Câu hỏi vận dụng cá nhân`
16. `Viết đoạn (thuyết phục/cảm nhận/tiếp)`
17. `MCQ tiếng Việt`

### Quy tắc cập nhật Mastery (BẮT BUỘC):

```
mastery_new = (mastery_old × 0.7) + (accuracy × 100 × 0.3)
```

Trong đó:
- `mastery_old`: % hiện tại
- `accuracy`: tỷ lệ đúng buổi này (0-1)
- VD: cũ 60%, accuracy 0.8 → mới = 60×0.7 + 80×0.3 = 42+24 = 66%

### Quy tắc Next Review (BẮT BUỘC):

```
if mastery_new < 60: Next Review = today + 1 ngày
if 60 ≤ mastery_new < 75: Next Review = today + 3 ngày
if 75 ≤ mastery_new < 85: Next Review = today + 7 ngày
if mastery_new ≥ 85: Next Review = today + 14 ngày
```

---

## 📝 SCHEMA: Session Log

```yaml
Properties:
  Title: Title (format: "[Subject] — [Skill] — [DD/MM]")
  Date: Date
  Subject: Select [English, Math, Văn, Mock Exam]
  Skills Covered: Relation → Mastery Tracker
  Duration (min): Number
  Questions Done: Number
  Questions Correct: Number
  Accuracy: Formula (Questions Correct / Questions Done, format Percent)
  Performance: Select [🟢 Tốt, 🟡 OK, 🔴 Khó khăn]
  Mood: Select [😀 Hứng thú, 😐 Bình thường, 😟 Mệt, 😡 Cáu]
  Mistakes: Text
  AI Notes: Text
  LP Updates: Text
  Mastery Change: Text (VD: "Listening 45% → 52%")
```

### Template tạo row mới (BẮT BUỘC điền đủ):

```
Title: "English — Listening — 15/05"
Date: 2025-05-15
Subject: English
Skills Covered: [link tới skill Listening]
Duration (min): 45
Questions Done: 4
Questions Correct: 3
Performance: 🟢 Tốt
Mood: 😀 Hứng thú
Mistakes: "Gap 3 viết 5 từ (giới hạn 4), gap 4 sai chính tả 'gymnasiun' thay vì 'gymnasium'"
AI Notes: "Con làm tốt hơn buổi trước, đã quen format gap-fill"
LP Updates: "Phản ứng nhanh hơn so với 2 tuần trước → tự tin tăng"
Mastery Change: "Listening 45% → 52%"
```

---

## 🎯 SCHEMA: Mock Exam Results

```yaml
Properties:
  Title: Title (format: "Mock #N — Đề [năm]")
  Date: Date
  Đề dùng: Select [TDN 2022, TDN 2023, TDN 2024, Đề tạo]
  
  # MCQ breakdown (max 40 points)
  MCQ — Eng KHTN: Number (max 12)
  MCQ — Eng KHXH: Number (max 4)
  MCQ — Eng Logic: Number (max 8)
  MCQ — Eng thuần: Number (max 6)
  MCQ — Tiếng Việt: Number (max 6)
  MCQ Total: Formula (sum of 5 above, max 40)
  MCQ Time (min): Number (max 30)
  
  # Toán (max 15)
  Toán điền KQ: Number
  Toán trình bày: Number
  Toán Total: Formula (sum, max 15)
  
  # Văn (max 15)
  Văn đọc hiểu: Number (max 8)
  Văn làm văn: Number (max 7)
  Văn Total: Formula (sum, max 15)
  
  # English tự luận (max 30)
  Eng Listening: Number (max 10)
  Eng Reading: Number (max 14)
  Eng Writing: Number (max 10)
  Eng Total: Formula (sum, max 30)
  
  # Tổng
  TỔNG: Formula (MCQ + Toán + Văn + Eng, max 100)
  Prediction: Formula
    - if TỔNG >= 75 → "🟢 An toàn"
    - if TỔNG >= 65 → "🟡 Cận biên"
    - if TỔNG >= 50 → "🟠 Cần cố gắng"
    - else → "🔴 Cần tăng tốc"
  
  Weakest Section: Select [MCQ, Math, Văn, English]
  Key Lessons: Text
```

---

## 📚 SCHEMA: Question Bank

```yaml
Properties:
  Title: Title (mô tả ngắn câu hỏi)
  Subject: Select [English, Math, Văn]
  Skill: Relation → Mastery Tracker
  Difficulty: Select [⭐ Dễ, ⭐⭐ TB, ⭐⭐⭐ Khó, ⭐⭐⭐⭐ Rất khó]
  Question: Text (đề bài đầy đủ)
  Answer: Text (đáp án + lời giải)
  Source: Select [TDN 2022, TDN 2023, TDN 2024, Đề AI tạo, SGK, Sách BT]
  Times Practiced: Number
  Last Result: Select [✅ Đúng, ❌ Sai, 🟡 Đúng có gợi ý]
  Review Date: Date
  Added Date: Created time (auto)
  Tags: Multi-select [VD: bẫy NOT/EXCEPT, vẽ hình, câu d ngắn]
```

### Khi nào lưu vào Question Bank:
- ✅ Câu hỏi rất hay (đáng học hỏi cấu trúc)
- ✅ Câu hỏi rất khó (cần ôn lại nhiều lần)
- ✅ Câu hỏi con SAI và có pattern lỗi đáng nhớ
- ❌ Không lưu câu hỏi quá dễ
- ❌ Không lưu câu hỏi đã có trong đề TDN gốc (chỉ lưu nếu có insight mới)

---

## ⚠️ SCHEMA: Error Patterns

```yaml
Properties:
  Title: Title (mô tả lỗi ngắn gọn)
  Subject: Select [English, Math, Văn]
  Frequency: Number (số lần đã mắc)
  First Seen: Date
  Last Seen: Date
  Days Since Last: Formula (auto-computed)
  Status: Select [🔴 Đang lặp lại, 🟡 Đang giảm, 🟢 Đã khắc phục]
  Severity: Select [🔥 Critical (mất nhiều điểm), 🟡 Important, 🟢 Minor]
  Fix Strategy: Text
  Related Skills: Relation → Mastery Tracker
  Notes: Text
```

### Quy tắc cập nhật Error Pattern:

**Khi phát hiện lỗi LẦN ĐẦU:**
1. Search Error Patterns xem đã có chưa (search theo Title hoặc Tags)
2. Nếu CHƯA CÓ → tạo row mới:
   - Title: mô tả lỗi
   - Frequency: 1
   - First Seen + Last Seen: hôm nay
   - Status: 🔴 Đang lặp lại
   - Severity: ước tính
   - Fix Strategy: cách agent đã hướng dẫn

**Khi phát hiện lỗi LẶP LẠI:**
1. Tìm row tương ứng
2. Cập nhật:
   - Frequency: +1
   - Last Seen: hôm nay
   - Nếu Fix Strategy không hiệu quả → cập nhật Strategy mới

**Khi lỗi không xuất hiện trong 14 ngày:**
- Status: 🟢 Đã khắc phục
- Note: "Không tái phát từ [Last Seen]"

---

## 📅 SCHEMA: Weekly Plan

```yaml
Properties:
  Week: Title (format: "Tuần N — DD/MM đến DD/MM")
  Start Date: Date (Thứ 2 của tuần)
  End Date: Date (Chủ nhật của tuần)
  Phase: Select [GĐ1 Xây nền, GĐ2 Xây dựng, GĐ3 Tăng tốc, GĐ4 Polish, GĐ5 Cuối]
  Sessions Planned: Number
  Sessions Done: Rollup (count Session Log trong tuần)
  Mock Planned: Checkbox
  Mock Done: Checkbox
  Focus Skills: Relation → Mastery Tracker (skills ưu tiên)
  Mood Average: Number (1-5, cập nhật cuối tuần)
  Plan Detail: Text (lịch chi tiết từng ngày)
  Review: Text (tổng kết cuối tuần)
```

---

## 🧠 PAGE: Learner Profile — Structure để cập nhật

Khi cập nhật Learner Profile, chỉ THÊM VÀO mục "Lịch sử cập nhật" (không xóa data cũ):

### Format ghi:
```
[YYYY-MM-DD] — [Agent name] — [Quan sát cụ thể] — [Mục cập nhật]
```

### Ví dụ:
```
2025-05-15 — English Agent — Con trả lời chậm dần từ câu 7, lỗi chính tả tăng → Cập nhật mục 3: "Khoảng tập trung: ~20 phút"
2025-05-15 — English Agent — Con hỏi "sao lại đúng ạ?" sau câu Reading Q6 → Cập nhật mục 2: "Phản ứng đúng: tò mò, deep learner"
2025-05-18 — Math Agent — Con nhảy đến đáp án luôn, không viết bước → Cập nhật mục 3: "Cách giải: intuitive thinker"
2025-05-20 — Văn Agent — Con nói "con không biết viết gì" → Cập nhật mục 3: "Blank page syndrome — cần dàn ý trước"
2025-05-22 — Coach Mẹ — Sau 2 tuần quan sát → Cập nhật mục 5: "Phương pháp tối ưu English: Read-then-Listen vì con là reading learner"
```

### Quy tắc:
- KHÔNG xóa data cũ
- KHÔNG ghi đè
- LUÔN ghi vào "Lịch sử cập nhật" mỗi lần có observation mới
- Mục 2, 3, 4: cập nhật từ "chưa xác định" → giá trị cụ thể khi có data
- Mục 5: Coach Mẹ cập nhật mỗi 2 tuần dựa trên tổng hợp

---

## 🔄 QUY TẮC ĐỌC/GHI CHO AGENTS

### English Agent — đầu buổi đọc:
1. `Mastery Tracker` — filter Subject = English → sort Mastery asc → lấy top 3
2. `Mastery Tracker` — filter Next Review ≤ today AND Subject = English → skills đến hạn
3. `🧠 Learner Profile` — đọc mục 2, 3 → điều chỉnh phương pháp
4. `Error Patterns` — filter Subject = English AND Status = 🔴 → các lỗi cần chú ý

### English Agent — cuối buổi ghi:
1. `Session Log` — tạo row mới
2. `Mastery Tracker` — update skills đã luyện (Mastery, Last Practiced, Sessions Count, Next Review)
3. `Error Patterns` — tạo mới hoặc update frequency
4. `Question Bank` — lưu câu hỏi đáng lưu (nếu có)
5. `🧠 Learner Profile` — append vào "Lịch sử cập nhật" (nếu có quan sát mới)

### Math Agent — tương tự English, thay Subject = Math

### Văn Agent — tương tự, thay Subject = Văn

### Coach Mẹ — đọc:
1. TẤT CẢ databases
2. Tổng hợp + phân tích nguyên nhân
3. Đưa ra báo cáo có giải pháp

### Coach Mẹ — ghi:
1. `Weekly Plan` — tạo row tuần mới
2. `🧠 Learner Profile` — cập nhật mục 5 "Phương pháp tối ưu" (mỗi 2 tuần)
3. `Mock Exam Results` — sau khi chấm mock
4. `🏠 Dashboard` — cập nhật số liệu hàng tuần

---

## 🚨 LƯU Ý KHI DÙNG MCP

### Tên properties phải CHÍNH XÁC
- ✅ `Mastery` (không phải `mastery`)
- ✅ `Last Practiced` (không phải `LastPracticed` hay `last_practiced`)
- ✅ `Subject` (không phải `subject` hay `môn`)

### Select options phải KHỚP HOÀN TOÀN
- ✅ `English`, `Math`, `Văn` (chính xác như trong database)
- ❌ Không dùng `Tiếng Anh`, `Toán`, `Văn học`

### Relation phải link đến row CÓ THẬT
- Khi tạo Session Log với "Skills Covered" → phải link tới skill thật trong Mastery Tracker
- Nếu skill chưa có → KHÔNG TỰ TẠO mới, báo phụ huynh

### Date format: YYYY-MM-DD
- ✅ `2025-05-15`
- ❌ `15/05/2025` hay `May 15, 2025`

### Number format
- ✅ Mastery: 0.52 (= 52%) nếu format là Percent
- ❌ Không nhập 52 vào field Percent (sẽ thành 5200%)
