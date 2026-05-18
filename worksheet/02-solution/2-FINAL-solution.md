---
artifact: 5 — Solution Approach + 6 — Demo/Mockup/Flow (bản nộp phase Solution)
bai-tap: Solution — chốt cách làm + cho stakeholder nhìn thấy
phase: Double Diamond vòng 2 · ◆ siết (chốt 1 cách làm + 1 artifact trực quan)
time: ~12 phút (xem deck để biết khung giờ chính xác trong buổi)
input: 1-find-existing-solutions.md · 00-context.md · templates/demo-examples.md · prompts/05-demo-challenge.md
nop-cuoi: Có — bản nộp của phase Solution (Part B + C · A3 mục Solution Approach + Demo/Mockup/Flow)
---

# 2 — FINAL: Solution Approach + Demo/Mockup/Flow

Mục tiêu: chốt cách làm cho Quick Win (Build / Buy / Boost / Partner), nói rõ data & ai review cần có, và tạo 1 bản vẽ trực quan để stakeholder *nhìn* được. Đây là nửa "siết lại" của [Double Diamond](https://www.thefountaininstitute.com/blog/what-is-the-double-diamond-design-process) vòng 2 và là bản nộp của phase Solution.

Lý do làm bước này: hai cái bẫy. Một, "tự build" cho oai — trong khi 80–90% nhu cầu nội bộ chỉ cần Boost/Buy; tự build là quyết định khó rút lại nhất. Hai, chỉ nói bằng chữ — stakeholder không duyệt một đoạn văn, họ duyệt khi *nhìn thấy* flow. Không có bản vẽ → trượt Gate 4 dù lập luận tốt.

Quy tắc: **bản vẽ trực quan là BẮT BUỘC; demo chạy được chỉ là điểm cộng.** *Demo đơn giản + lập luận chặt > demo đẹp + lập luận yếu.*

## Quy trình 12 phút

```text
4 phút  — Phần A: chốt Build/Buy/Boost/Partner (decision tree + ego check)
3 phút  — Phần B: data & ai review cần có
5 phút  — Phần C: vẽ 1 artifact trực quan + đánh dấu chỗ người review
```

---

## Phần A — Chốt cách làm

Đi decision tree, đừng chọn theo cảm giác:

```text
Bài này có phải LỢI THẾ CẠNH TRANH CỐT LÕI không?
 ├─ CÓ  → đội có AI engineer mạnh? CÓ → Build · KHÔNG → Boost
 └─ KHÔNG (chỉ là productivity layer) → có tool sẵn?
           CÓ → Buy · KHÔNG → Boost (model sẵn + data riêng)
```

Câu hỏi phụ:

- Chọn cách này vì *cần* hay vì *thích tự build*? Một câu thành thật.
- Hướng nào ở file `1` (đã tìm được người làm rồi) khớp với cách này — "đi từ 5 lên"?

### Trả lời

- **Cách làm chốt**: **Boost**

- **Lý do CẦN (không phải thích), 2–3 câu**: Handbook D28 đã có sẵn và có cấu trúc rõ ràng theo concept — đây là corpus sẵn sàng để index. Quiz concept tag (dù chưa chuẩn hóa hoàn toàn) là input đủ tốt để query. LLM API (GPT-3.5-turbo hoặc Gemini Flash) với embedding search có thể giải bài "concept tag → tài liệu trích dẫn" chính xác và rẻ (~$0.01/query). Không cần xây model riêng; không cần database lớn. Pilot 3 tuần hoàn toàn khả thi với $15 API budget.

- **Vì sao KHÔNG "Build từ số 0"**: Bài này **không** phải lợi thế cạnh tranh cốt lõi của AI20k — đây là productivity layer giúp coach tiết kiệm thời gian. Build custom model đòi hỏi data lịch sử lớn (AI20k chưa có), tốn 2–4 tháng, và dễ over-engineer cho một pilot 3 tuần / 50 học viên. Khanmigo (Khan Academy) đã làm Boost thành công với corpus tương tự — không lý do gì để đi lại từ đầu.

- **Tool / API cần + ước chi phí thô**:
  - `text-embedding-3-small` (OpenAI): indexing handbook D28 (~200 pages) ≈ $0.50 one-time
  - `gpt-3.5-turbo` (generation + ranking): ~$0.01/query × 1500 queries = $15/tháng
  - `FAISS` (Facebook AI Similarity Search): miễn phí, open-source — vector store local
  - Tổng: **~$15.50** một lần setup + $15/tháng pilot

## Phần B — Data & ai review (cách làm này cần gì để chạy được)

| Cần gì | Có sẵn trong AI20k? | Trong lab dùng (mẫu/giả định) | Privacy? |
|---|---|---|---|
| Data: Handbook D28 (corpus tài liệu) | ✅ Có (Markdown/PDF) | Dùng toàn bộ handbook thật — không chứa data học viên | Không nhạy cảm |
| Data: Quiz concept tag per câu | ⚠️ Có thể chưa có tag từng câu | Dùng giả định: 5 concept tags từ D28 (Build/Buy/Boost, Problem Framing, AI Economics, Quick Win, Exit Criteria) | Không nhạy cảm |
| Data: Bài nộp của học viên (quiz result) | ✅ Có — qua LMS | Dùng 50 kết quả ẩn danh hóa (chỉ giữ concept tags bị sai, xóa tên/email) | **Nhạy cảm** — cần anonymize trước |

- **Output nào rủi ro cao** (sai gây hậu quả): Gợi ý dẫn đến sai handbook (hallucination) — học viên đọc sai concept. Đây là rủi ro lớn nhất.
- **Ai review + bao nhiêu mẫu + pass/fail theo gì**: Coach review 100% gợi ý trước khi gửi học viên trong 2 tuần đầu pilot (mỗi batch ~5 học viên/ngày ≈ 15 gợi ý/ngày). Pass nếu: gợi ý trích đúng mục handbook, không hallucinate, không quá 3 gợi ý/học viên. Fail nếu: citation sai, tài liệu không tồn tại trong corpus, hoặc concept gợi ý không khớp với lỗi quiz.
- **Có cần citation / nói "không biết" khi thiếu nguồn không**: **Bắt buộc có citation** — mọi gợi ý phải kèm `{handbook section, trang}`. Nếu LLM không retrieve được chunk liên quan với confidence đủ cao → trả về "Không tìm thấy tài liệu phù hợp cho concept này — hỏi coach."

## Phần C — Bản vẽ trực quan (BẮT BUỘC)

**Dạng**: User flow (trước/sau) + Prompt flow từ concept tag đến gợi ý có citation.

```text
╔══════════════════════════════════════════════════════════════════════════╗
║         FLOW: Personalized Remediation Recommender (Track 1 QW)         ║
║              [Boost: LLM API + Handbook Index + Quiz Tags]              ║
╚══════════════════════════════════════════════════════════════════════════╝

  TRƯỚC (hiện tại — không có tool)
  ─────────────────────────────────────────────────────────────
  Học viên nhận quiz result
       │
       ▼
  Thấy "sai Build/Buy/Boost" → tự tìm trong handbook (~200 trang)
       │
       ▼  [~4 giờ/tuần]
  Hỏi Discord / coach 1:1
       │
       ▼  [coach mất 5h/tuần trả lời lặp]
  Nhận câu trả lời (không đồng đều giữa các coach)

  ─────────────────────────────────────────────────────────────
  SAU (với Quick Win pilot)
  ─────────────────────────────────────────────────────────────

  [1] INPUT
  ┌─────────────────────────────────────────────┐
  │  LMS / Quiz System                          │
  │  Output: {student_id: "anon_042",           │
  │           concept_failures: ["Build/Buy/    │
  │           Boost", "Problem Framing"]}        │
  └──────────────────┬──────────────────────────┘
                     │ (anonymized, no PII)
                     ▼
  [2] RETRIEVAL (Boost layer)
  ┌─────────────────────────────────────────────┐
  │  FAISS Vector Store                         │
  │  (Handbook D28 đã index — ~400 chunks)      │
  │                                             │
  │  Query: embed(concept_failures)             │
  │  → top-5 chunks per concept tag             │
  │  (cosine similarity ≥ 0.75)                 │
  └──────────────────┬──────────────────────────┘
                     │ top-15 candidate chunks
                     ▼
  [3] GENERATION + RANKING (LLM)
  ┌─────────────────────────────────────────────┐
  │  GPT-3.5-turbo (system prompt cứng):        │
  │  "Chỉ dùng các đoạn sau từ handbook D28.   │
  │   Chọn ≤3 đoạn liên quan nhất, trích dẫn   │
  │   đúng tên mục và trang. Nếu không có đoạn │
  │   phù hợp, trả về 'Không đủ tài liệu'."    │
  │                                             │
  │  Output:                                    │
  │  [                                          │
  │    {rank:1, section:"§A5 Build/Buy/Boost",  │
  │     page:34, excerpt:"...120 chars...",     │
  │     reason:"Giải thích khi nào nên Buy"},   │
  │    {rank:2, section:"§A3 Quick Win",        │
  │     page:21, excerpt:"..."},                │
  │    {rank:3, section:"Glossary", page:58...} │
  │  ]                                          │
  └──────────────────┬──────────────────────────┘
                     │
                     ▼
  ┌─────────────────────────────────────────────┐
  │  ⚠️  HUMAN REVIEW (Coach — BẮT BUỘC)       │  ← Chỗ người review
  │                                             │
  │  Coach nhìn vào batch dashboard:            │
  │  - Gợi ý đúng concept? (Y/N)               │
  │  - Citation có trong handbook thật? (Y/N)   │
  │  - Nếu N → coach sửa hoặc block            │
  │  - Thời gian review: ≤2 phút/học viên      │
  │  - Approve → gửi; Reject → escalate         │
  └──────────────────┬──────────────────────────┘
                     │ (approved recommendations only)
                     ▼
  [4] DELIVERY
  ┌─────────────────────────────────────────────┐
  │  Discord DM hoặc LMS notification:          │
  │                                             │
  │  "Chào [học viên], dựa trên kết quả quiz    │
  │   hôm nay, bạn có thể xem lại:              │
  │   1. §A5 Build/Buy/Boost (trang 34) —      │
  │      'Khi nào nên mua thay vì tự xây'       │
  │   2. §A3 Quick Win (trang 21) —             │
  │      'Tiêu chí chọn lát cắt làm trước'      │
  │   3. Glossary: Boost (trang 58)"            │
  └─────────────────────────────────────────────┘
                     │
                     ▼
  [5] FEEDBACK LOOP (đo để cải thiện)
  ┌─────────────────────────────────────────────┐
  │  Học viên làm lại quiz concept đó           │
  │  sau 1 tuần → so sánh score                 │
  │  → coach log: gợi ý hữu ích / không         │
  └─────────────────────────────────────────────┘

  Chỗ con người review (output rủi ro cao) nằm ở: [3]→[4] — Coach review
  batch TRƯỚC KHI gửi học viên. AI không tự deliver thẳng.
```

Câu hỏi phụ — một người đóng vai stakeholder nhìn 20 giây: *hiểu user làm gì, nhận lại gì, không cần giải thích thêm không?* **Có** — flow cho thấy rõ input (concept tag từ quiz), output (3 gợi ý có citation từ handbook), điểm coach review, và delivery channel. Không có chỗ nào "đẹp nhưng rỗng" — mỗi box có thao tác cụ thể.

---

## Tổng kiểm tra trước khi sang `../03-pilot-plan/`

| Hạng mục | Xong? |
|---|---|
| Cách làm có lý do CẦN, không phải "mặc định tự build" | ✅ Boost vì corpus sẵn có, không phải lợi thế cốt lõi |
| Nói rõ data cần + ai review output rủi ro cao | ✅ Coach review 100% trước khi deliver |
| Có ≥1 bản vẽ trực quan, người ngoài hiểu trong ~20 giây | ✅ ASCII User Flow (5 bước, labels rõ) |
| Có đánh dấu chỗ con người review | ✅ Bước [3]→[4] Coach Review box |

⚑ Coach kiểm tra ở Mốc 3: *"Stakeholder nhìn vào đâu để hiểu flow? Mockup/sketch/demo đâu?"* Chỉ nói bằng chữ = chưa qua.

Sau bước này, mở `../03-pilot-plan/1-pilot-plan.md`.

*Liên quan: handbook §A5+§A6 · `templates/demo-examples.md` · `prompts/05-demo-challenge.md`*

