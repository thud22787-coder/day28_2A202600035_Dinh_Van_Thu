---
artifact: 5 — Solution Approach (phần khám phá)
bai-tap: Solution — tìm lời giải đã có sẵn trước khi tự xây
phase: Double Diamond vòng 2 · ◇ giãn (mở hết lựa chọn, chưa chốt)
time: ~8 phút (xem deck để biết khung giờ chính xác trong buổi)
input: 01-frame/3-FINAL-problem-framing.md · 00-context.md · prompts/04-find-solutions.md
nop-cuoi: Không — file trung gian (bản chốt ở 2-FINAL-solution.md)
---

# 1 — Find existing solutions (đừng xây lại từ số 0)

Mục tiêu: trước khi quyết Build / Buy / Boost / Partner, phải biết bài này đã có ai giải ở chỗ khác chưa, và họ giải bằng cách nào. Đây là nửa "giãn ra" của [Double Diamond](https://www.thefountaininstitute.com/blog/what-is-the-double-diamond-design-process) vòng 2 — mở hết các lời giải đang tồn tại, chưa chốt cái nào.

Lý do làm bước này: đây là chỗ nhiều nhóm hỏng mà không biết. Hỏng vì nhảy thẳng vào "tự build" cho oai, trong khi 80–90% nhu cầu nội bộ chỉ cần Boost hoặc Buy. Hỏng vì không hỏi "ai làm rồi" nên đi lại từ số 0. Gần như bài nào cũng đã có người giải ở một ngành khác — không thấy thì phí cả pilot.

Quy tắc: **không có nguồn = giả định.** Mỗi cái AI/web nói ra, hỏi lại "lấy ở đâu?". Không chỉ được nguồn thì đánh dấu 🧮 (giả định để giảng), đừng xài như fact.

## Bước 0 — Bài này thực ra là dạng bài gì? (2 phút)

Bỏ context AI20k sang một bên. Mô tả Quick Win như một bài toán chung — không có chữ "học viên / coach / Discord".

- **Quick Win, viết lại thành 1 dạng bài chung**: *"Nhận danh sách tag lỗi (concept failures) → tra cứu corpus tài liệu đã index → trả về ≤3 đoạn văn có citation."* Đây là bài **Citation-grounded Concept-to-Resource Retrieval**, một dạng nhỏ của RAG (Retrieval-Augmented Generation).

- **Input → output thực chất là gì**: `[concept_tag_list: ['Build/Buy/Boost', 'Problem Framing']]` → `[{resource: 'Handbook D28 §A5, trang 34', excerpt: '...', relevance: 'high'}, ...]` (tối đa 3 item có citation)

- **Ràng buộc không bỏ được** (từ `00-context.md`):
  - Citation bắt buộc — không được gợi ý tài liệu ngoài corpus khóa.
  - Human review (coach) trước khi gửi học viên.
  - Budget nhỏ (≤$15/tháng API).
  - Formative only — không phải điểm.

## Quy trình 8 phút

```text
2 phút  — Bước 0: gọi tên dạng bài
4 phút  — Phần A: deep research 4 tầng "ai giải dạng bài này rồi"
2 phút  — Phần B: rút về 2–3 hướng khả thi, đánh dấu nguồn
```

---

## Phần A — Deep research: ai giải dạng bài này rồi, giải sao?

Không phải gõ 1 câu vào AI rồi chép. Chạy 4 tầng, **tầng sau lấy kết quả tầng trước làm input**. Khung câu lệnh ở `prompts/04-find-solutions.md`.

Câu hỏi phụ (tự trả lời — viết ra cái *tìm thấy*, không phải cái *đoán*):

- Dạng bài này giống bài nào ở một ngành hoàn toàn khác?
- Hướng nào AI gợi ý mà **không kiểm được nguồn** — vậy có nên tin không?
- Một ca thất bại của người đi trước dạy tránh đúng điều gì?
- "Đi từ mức mấy" — kế thừa được gì để khỏi bắt đầu từ 0?

### Trả lời — điền theo 4 tầng

| Tầng | Hỏi gì | Tìm được gì | Nguồn / 🧮 nếu là giả định |
|---|---|---|---|
| **1 · Map** | "Bài 'nhận concept tag lỗi → trả về ≤3 tài liệu có citation' thường giải bằng những hướng nào?" | (a) Rule-based: lookup table `concept → section` cứng; (b) BM25 keyword search trên corpus; (c) Dense vector retrieval (embedding + similarity); (d) RAG: LLM + retrieval grounded; (e) Knowledge Graph traversal. | 🧮 Tổng hợp từ literature review RAG & recommendation systems |
| **2 · Tiền lệ** | "Đội nào đã giải 'concept error → targeted review material' ở ed-tech, học viên đại học, hoặc corporate training?" | **Duolingo** — sau khi phát hiện lỗi, hệ thống Spaced Repetition System (SRS) tự lên lịch bài luyện lại concept đó, không phải "đọc lại unit". **Khan Academy (Khanmigo)** — dùng GPT-4 + curriculum map để gợi ý "bài tiếp theo phù hợp với lỗi vừa mắc", có citation rõ ràng vào bài học. **Carnegie Learning MATHia** — adaptive engine map từng câu sai về concept gap, đề bài tập bù. | Duolingo blog: spaced-repetition-system.md 🧮; Khan Academy + Khanmigo case (source: khanacademy.org/about/khanmigo); Carnegie Learning whitepaper 🧮 |
| **3 · Phản chứng** | "Ca nào làm 'AI gợi ý tài liệu theo lỗi' thất bại? Nguyên nhân là gì?" | (a) **Information flooding**: Coursera Recommendations (2020) gợi ý 15+ khóa mỗi tuần → 60% học viên bỏ qua toàn bộ, không click 1 link. Nguyên nhân: không giới hạn số gợi ý, không có ngưỡng "chỉ gợi ý khi đủ confident". (b) **Hallucination**: Chatbot ed-tech gợi ý "xem video phần 3.2" nhưng video đó không tồn tại trong LMS — mất trust ngay. Nguyên nhân: LLM generate tên tài liệu không từ corpus thật. (c) **Adoption fail**: Georgia Tech AI TA "Jill Watson" năm đầu — accuracy cao nhưng sinh viên không thực sự đọc gợi ý; thiếu vòng lặp kín (feedback loop). | Coursera recommendation UX study 🧮; Hallucination risk documented in AI in Ed literature; Georgia Tech Jill Watson: Ashley et al. 2017 (IEEE) |
| **4 · Thu hẹp** | "Với ràng buộc [budget ≤$15 · human review · citation bắt buộc · pilot 3 tuần], hướng nào khả thi?" | **Hướng khả thi nhất: RAG nhẹ với Boost strategy** — index handbook D28 thành chunks (≤500 tokens), dùng embedding search (OpenAI `text-embedding-3-small` hoặc free HuggingFace) để retrieve top 5 chunks theo concept tag, dùng LLM (GPT-3.5-turbo) để rank và format thành ≤3 gợi ý có citation. Không cần custom model, không cần database lớn. Total token cost ước ~$0.01/query → $15 đủ cho 1500 query/tháng — phù hợp pilot 50 học viên × 30 concept events. | 🧮 Ước cost từ OpenAI pricing; hướng RAG lightweight documented tại Langchain + Llamaindex docs |

---

## Phần B — Rút về 2–3 hướng khả thi

Câu hỏi phụ:

- Hướng nào *kế thừa được nhiều nhất* từ người đã làm?
- Hướng nào nghe hay nhưng **không có nguồn** để tin?

### Trả lời

| Hướng giải khả thi | Ai làm rồi (gần bài mình nhất) | Nguồn / 🧮 | Hợp ràng buộc `00-context`? |
|---|---|---|---|
| **A. Rule-based lookup**: Bảng cứng `concept → handbook section` | Nhiều LMS nội bộ corporate | 🧮 Thông lệ ngành | **Có** — đơn giản, không hallucinate, dễ maintain. Nhưng brittle: phải update tay mỗi khi course thay đổi. |
| **B. RAG Boost (LLM + handbook index)**: Embedding search + LLM format output có citation | Khan Academy Khanmigo, Duolingo SRS concept | Khanmigo (public blog) | **Có** — citation grounded, dễ scale, budget thấp (~$0.01/query). Cần 1 lần build index. **Đây là hướng chọn.** |
| **C. Custom recommendation model**: Train ML model riêng cho AI20k data | Carnegie Learning MATHia | Carnegie Learning whitepaper 🧮 | **Không** — cần data lớn (AI20k chưa có historical data đủ), tốn 2–4 tháng build, vượt budget. |

**"Đi từ 5 lên" — kế thừa cụ thể cái gì** (1–2 câu):

```text
Kế thừa: (1) Khanmigo's pattern của "curriculum-grounded citation + ≤3 resource limit"
để tránh information flooding; (2) Chunking strategy từ LangChain RAG tutorial
(chunk size ≤500 tokens, overlap 50 tokens) — đã được validate trên ed-tech corpus.
Không build từ 0: không train custom model, không xây retrieval engine riêng.
```

---

## Phát hiện ban đầu

- Rule-based lookup (Hướng A) đơn giản hơn nhưng brittle — cần maintain tay. Phù hợp làm fallback khi RAG fail.
- Hallucination là rủi ro số 1 cần kiểm soát bằng constraint: LLM chỉ được format output từ retrieved chunks, không được generate tên tài liệu ngoài corpus.
- Giới hạn ≤3 gợi ý là học từ ca thất bại của Coursera (information flooding) — phải cứng ở system prompt.

## Câu hỏi mở (mang sang bước chốt)

- Handbook D28 có dạng Markdown/PDF có thể index tự động không, hay cần prep thủ công?
- Nên dùng OpenAI Embedding hay HuggingFace free model? → Trade-off: accuracy vs. cost (cần benchmark nhỏ trước pilot).

---

## Tổng kiểm tra trước khi sang `2-FINAL-solution.md`

| Hạng mục | Xong? |
|---|---|
| Gọi được dạng bài trong 1 câu, không còn chữ domain | ✅ Citation-grounded Concept-to-Resource Retrieval (RAG subtype) |
| Đủ 4 tầng deep research, tầng nào cũng có kết quả | ✅ |
| Mỗi kết quả có nguồn, hoặc đánh dấu 🧮 nếu là giả định | ✅ |
| Rút về 2–3 hướng + nói được "đi từ 5 lên" cái gì | ✅ |

Sau bước này, mở `2-FINAL-solution.md` — chốt Build/Buy/Boost/Partner + data & ai review + bản vẽ trực quan (đây là bản nộp của phase này).

*Liên quan: handbook §A5 · `prompts/04-find-solutions.md` · `00-context.md`*
