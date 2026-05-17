# 💻 KNOWLEDGE — MOCK EXAM ONLINE TEMPLATE

## ARCHITECTURE

Mock exam online = **HTML artifact** chạy trong chat Claude. Dùng `window.storage` API để lưu progress.

### Tính năng bắt buộc
1. ⏰ Timer 90 phút (30p MCQ + 60p tự luận)
2. 💾 Auto-save mỗi 30 giây
3. 🔒 Lock MCQ sau 30 phút
4. 📤 Auto-submit khi hết giờ
5. 📊 Hiển thị kết quả MCQ ngay khi submit
6. 🔄 Resume được nếu đóng tab giữa chừng

## DATA STRUCTURE

### Storage keys
```javascript
'mock-[N]-meta'        // metadata: start time, status, etc.
'mock-[N]-mcq'         // MCQ answers (20 câu)
'mock-[N]-toan'        // Toán bài làm
'mock-[N]-van'         // Văn bài làm
'mock-[N]-eng'         // English bài làm
'mock-[N]-final'       // Submitted data (sau khi nộp)
```

### Schema cho 'mock-[N]-final'
```json
{
  "mock_id": 1,
  "started_at": "2025-05-15T08:00:00",
  "submitted_at": "2025-05-15T09:30:00",
  "duration_minutes": 90,
  "mcq": {
    "1": "A",
    "2": "C",
    ...
    "20": "B"
  },
  "toan": {
    "bai_1": "Đáp số: 245",
    "bai_2": "Đáp số: 18 viên",
    "bai_3": "Lời giải: ..."
  },
  "van": {
    "doc_hieu_a": "...",
    "doc_hieu_b": "...",
    "doc_hieu_c": "...",
    "doc_hieu_d": "...",
    "lam_van": "..."
  },
  "eng": {
    "listening_1": "...",
    "listening_2": "...",
    "listening_3": "...",
    "listening_4": "...",
    "reading_tf_1": "True",
    "reading_tf_2": "False",
    "reading_mcq_1": "B",
    "reading_mcq_2": "A",
    "reading_short_1": "...",
    "reading_short_2": "...",
    "writing_1": "...",
    "writing_2": "..."
  }
}
```

## TEMPLATE HTML

Khi agent tạo artifact mock exam, dùng cấu trúc này:

```html
<style>
  body { font-family: system-ui; max-width: 900px; margin: 0 auto; padding: 20px; }
  .timer { position: fixed; top: 10px; right: 10px; background: #e74c3c; color: white;
           padding: 10px 20px; border-radius: 8px; font-weight: bold; font-size: 18px; }
  .timer.warning { background: #f39c12; }
  .timer.danger { background: #c0392b; animation: blink 1s infinite; }
  .section { margin: 30px 0; padding: 20px; border: 2px solid #3498db; border-radius: 10px; }
  .section.locked { opacity: 0.4; pointer-events: none; }
  .question { margin: 15px 0; padding: 10px; background: #f8f9fa; border-radius: 6px; }
  .option { display: block; padding: 8px; margin: 4px 0; cursor: pointer; border-radius: 4px; }
  .option:hover { background: #e3f2fd; }
  .option.selected { background: #2196f3; color: white; }
  textarea { width: 100%; min-height: 100px; padding: 10px; border-radius: 6px; }
  .submit-btn { background: #27ae60; color: white; padding: 15px 30px; border: none;
                border-radius: 8px; font-size: 18px; cursor: pointer; margin: 20px 0; }
  .result { background: #d4edda; padding: 20px; border-radius: 10px; }
  @keyframes blink { 50% { opacity: 0.5; } }
</style>

<div class="timer" id="timer">90:00</div>

<h1>📝 Mock Exam #[N] — TDN</h1>
<p>Thời gian: 90 phút | Tổng điểm: 100</p>

<button id="start-btn" onclick="startExam()">🚀 BẮT ĐẦU LÀM BÀI</button>

<!-- PHẦN I: MCQ -->
<div class="section" id="section-mcq" style="display:none;">
  <h2>Phần I: Trắc nghiệm (40đ) — 30 phút</h2>
  <div id="mcq-questions"></div>
</div>

<!-- PHẦN II: TỰ LUẬN -->
<div class="section locked" id="section-essay" style="display:none;">
  <h2>Phần II: Tự luận (60đ) — 60 phút</h2>
  
  <h3>🧮 Toán (15đ)</h3>
  <div id="toan-questions"></div>
  
  <h3>📖 Văn (15đ)</h3>
  <div id="van-questions"></div>
  
  <h3>🇬🇧 Tiếng Anh (30đ)</h3>
  <div id="eng-questions"></div>
</div>

<button class="submit-btn" id="submit-btn" onclick="submitExam()" style="display:none;">
  📤 NỘP BÀI
</button>

<div class="result" id="result" style="display:none;"></div>

<script>
const MOCK_ID = '[N]';
const EXAM_DATA = { /* embed mock data here */ };

let startTime = null;
let timerInterval = null;
let mcqLocked = false;

// ===== AUTO-SAVE =====
async function autoSave() {
  const answers = collectAnswers();
  try {
    await window.storage.set(`mock-${MOCK_ID}-progress`, JSON.stringify(answers));
  } catch (e) { console.error('Auto-save failed:', e); }
}

setInterval(autoSave, 30000); // mỗi 30s

// ===== TIMER =====
function startExam() {
  startTime = Date.now();
  document.getElementById('start-btn').style.display = 'none';
  document.getElementById('section-mcq').style.display = 'block';
  document.getElementById('section-essay').style.display = 'block';
  document.getElementById('submit-btn').style.display = 'block';
  
  renderQuestions();
  startTimer();
  
  window.storage.set(`mock-${MOCK_ID}-meta`, JSON.stringify({
    started_at: new Date().toISOString(),
    status: 'in_progress'
  }));
}

function startTimer() {
  timerInterval = setInterval(() => {
    const elapsed = Math.floor((Date.now() - startTime) / 1000);
    const totalSec = 90 * 60;
    const remaining = totalSec - elapsed;
    
    if (remaining <= 0) {
      submitExam();
      return;
    }
    
    // Lock MCQ sau 30 phút
    if (elapsed >= 30 * 60 && !mcqLocked) {
      mcqLocked = true;
      document.getElementById('section-mcq').classList.add('locked');
      alert('Đã hết 30 phút làm MCQ. Chuyển sang phần Tự luận.');
    }
    
    const min = Math.floor(remaining / 60);
    const sec = remaining % 60;
    const timer = document.getElementById('timer');
    timer.textContent = `${min}:${sec.toString().padStart(2, '0')}`;
    
    if (remaining < 10 * 60) timer.classList.add('warning');
    if (remaining < 5 * 60) timer.classList.add('danger');
  }, 1000);
}

// ===== RENDER QUESTIONS =====
function renderQuestions() {
  // MCQ
  const mcqDiv = document.getElementById('mcq-questions');
  EXAM_DATA.mcq.forEach((q, idx) => {
    const num = idx + 1;
    mcqDiv.innerHTML += `
      <div class="question">
        <b>Câu ${num}:</b> ${q.text}
        ${q.image ? `<img src="${q.image}" style="max-width:300px;">` : ''}
        ${Object.entries(q.options).map(([key, val]) => `
          <label class="option">
            <input type="radio" name="mcq-${num}" value="${key}" 
                   onchange="this.parentElement.classList.add('selected')"> 
            ${key}. ${val}
          </label>
        `).join('')}
      </div>
    `;
  });
  
  // Toán
  const toanDiv = document.getElementById('toan-questions');
  EXAM_DATA.toan.forEach((bai, idx) => {
    toanDiv.innerHTML += `
      <div class="question">
        <b>Bài ${idx + 1} (${bai.points}đ):</b> ${bai.text}
        <textarea id="toan-${idx + 1}" placeholder="Viết lời giải tại đây..."></textarea>
      </div>
    `;
  });
  
  // Văn
  const vanDiv = document.getElementById('van-questions');
  vanDiv.innerHTML = `
    <div class="question">
      <b>Đọc hiểu (8đ):</b>
      <div style="background:white; padding:15px; border-radius:6px;">
        ${EXAM_DATA.van.passage}
      </div>
      ${EXAM_DATA.van.questions.map((q, i) => `
        <p><b>Câu ${String.fromCharCode(97 + i)} (${q.points}đ):</b> ${q.text}</p>
        <textarea id="van-${String.fromCharCode(97 + i)}"></textarea>
      `).join('')}
    </div>
    <div class="question">
      <b>Làm văn (7đ):</b> ${EXAM_DATA.van.writing.text}
      <textarea id="van-lam-van" style="min-height:200px;"></textarea>
    </div>
  `;
  
  // English
  const engDiv = document.getElementById('eng-questions');
  engDiv.innerHTML = `
    <h4>Listening (${EXAM_DATA.eng.listening.points}đ)</h4>
    <p>⚠️ Phụ huynh đọc transcript 2 lần (giả lập audio):</p>
    <details><summary>📜 Transcript (chỉ phụ huynh xem)</summary>
      <div>${EXAM_DATA.eng.listening.transcript}</div>
    </details>
    ${EXAM_DATA.eng.listening.gaps.map((g, i) => `
      <p><b>Gap ${i + 1}:</b> ${g.text}
      <input type="text" id="listening-${i + 1}" maxlength="50" 
             placeholder="Điền ≤4 từ"></p>
    `).join('')}
    
    <h4>Reading (${EXAM_DATA.eng.reading.points}đ)</h4>
    <div style="background:white; padding:15px;">${EXAM_DATA.eng.reading.passage}</div>
    ${EXAM_DATA.eng.reading.questions.map((q, i) => `
      <div class="question">
        <b>Q${i + 1}:</b> ${q.text}
        ${q.type === 'tf' ? `
          <label><input type="radio" name="reading-${i + 1}" value="True"> True</label>
          <label><input type="radio" name="reading-${i + 1}" value="False"> False</label>
        ` : q.type === 'mcq' ? `
          ${Object.entries(q.options).map(([k, v]) => `
            <label><input type="radio" name="reading-${i + 1}" value="${k}"> ${k}. ${v}</label>
          `).join('')}
        ` : `<textarea id="reading-${i + 1}"></textarea>`}
      </div>
    `).join('')}
    
    <h4>Writing (${EXAM_DATA.eng.writing.points}đ)</h4>
    ${EXAM_DATA.eng.writing.prompts.map((p, i) => `
      <div class="question">
        <b>Câu ${i + 1}:</b> ${p.text}
        <input type="text" id="writing-${i + 1}" style="width:100%;" 
               placeholder="≤15 từ">
      </div>
    `).join('')}
  `;
}

// ===== COLLECT ANSWERS =====
function collectAnswers() {
  const data = { mcq: {}, toan: {}, van: {}, eng: {} };
  
  // MCQ
  for (let i = 1; i <= 20; i++) {
    const checked = document.querySelector(`input[name="mcq-${i}"]:checked`);
    data.mcq[i] = checked ? checked.value : null;
  }
  
  // Toán
  EXAM_DATA.toan.forEach((_, idx) => {
    const el = document.getElementById(`toan-${idx + 1}`);
    if (el) data.toan[`bai_${idx + 1}`] = el.value;
  });
  
  // Văn
  ['a', 'b', 'c', 'd'].forEach(letter => {
    const el = document.getElementById(`van-${letter}`);
    if (el) data.van[`doc_hieu_${letter}`] = el.value;
  });
  const lamVan = document.getElementById('van-lam-van');
  if (lamVan) data.van.lam_van = lamVan.value;
  
  // English
  for (let i = 1; i <= 4; i++) {
    const el = document.getElementById(`listening-${i}`);
    if (el) data.eng[`listening_${i}`] = el.value;
  }
  // Reading + Writing tương tự...
  
  return data;
}

// ===== SUBMIT =====
async function submitExam() {
  clearInterval(timerInterval);
  
  const answers = collectAnswers();
  const final = {
    mock_id: MOCK_ID,
    started_at: new Date(startTime).toISOString(),
    submitted_at: new Date().toISOString(),
    duration_minutes: Math.floor((Date.now() - startTime) / 60000),
    ...answers
  };
  
  try {
    await window.storage.set(`mock-${MOCK_ID}-final`, JSON.stringify(final));
  } catch (e) { console.error('Submit failed:', e); }
  
  // Auto-grade MCQ
  let mcqScore = 0;
  EXAM_DATA.mcq.forEach((q, idx) => {
    if (answers.mcq[idx + 1] === q.correct_answer) mcqScore += 2;
  });
  
  document.getElementById('section-mcq').style.display = 'none';
  document.getElementById('section-essay').style.display = 'none';
  document.getElementById('submit-btn').style.display = 'none';
  document.getElementById('timer').style.display = 'none';
  
  const result = document.getElementById('result');
  result.style.display = 'block';
  result.innerHTML = `
    <h2>✅ Đã nộp bài!</h2>
    <p><b>MCQ tạm tính:</b> ${mcqScore}/40 điểm</p>
    <p><b>Tự luận:</b> Cần Mock Exam Agent chấm</p>
    <p>📌 <b>Bước tiếp theo:</b> Báo phụ huynh mở Mock Exam Agent Project, gửi tin nhắn: 
    <i>"Chấm bài Mock #${MOCK_ID}, đã có data trong storage"</i></p>
    <p>Agent sẽ đọc storage và chấm chi tiết.</p>
  `;
}

// ===== RESUME IF EXISTS =====
async function checkResume() {
  try {
    const meta = await window.storage.get(`mock-${MOCK_ID}-meta`);
    if (meta && JSON.parse(meta.value).status === 'in_progress') {
      if (confirm('Có bài làm dở. Tiếp tục?')) {
        // Resume logic
      }
    }
  } catch (e) {}
}
checkResume();
</script>
```

## CÁCH AGENT CHẤM BÀI ONLINE

Sau khi con nộp bài, agent (Mock Exam Agent Project) sẽ:

```javascript
// 1. Đọc bài làm
const final = await window.storage.get('mock-1-final');
const data = JSON.parse(final.value);

// 2. So sánh với đáp án
// MCQ: auto-grade (đã làm trong artifact)
// Tự luận: agent đọc text + chấm theo rubric

// 3. Output báo cáo chi tiết (xem mock-exam-agent-system-prompt.md)

// 4. Ghi Notion
```

## LƯU Ý KHI TẠO ARTIFACT

- **Không dùng localStorage** — Claude artifact không hỗ trợ. CHỈ DÙNG `window.storage`.
- **Listening workaround**: Vì không có audio, dùng `<details>` để phụ huynh đọc transcript thay phát audio (giả lập 2 lần)
- **Mobile-friendly**: Dùng responsive design vì có thể con làm trên iPad
- **Không có nút "Quay lại"** sau khi nộp — con có thể bấm nhầm
