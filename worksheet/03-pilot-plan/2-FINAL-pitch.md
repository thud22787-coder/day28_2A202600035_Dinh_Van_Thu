---
artifact: 8 — 5-slide Pitch + AI Support Log (bản nộp cuối lab)
bai-tap: Pilot Plan — dồn thành pitch, sẵn sàng phản biện
phase: Double Diamond vòng 2 · ◆ output (bản nộp cuối + present)
time: ~5 phút (xem deck để biết khung giờ chính xác trong buổi)
input: 1-pilot-plan.md + toàn bộ 01-frame + 02-solution · templates/5-slide-pitch.md
nop-cuoi: Có — bản nộp cuối lab (Part E · 5-slide Pitch + AI Support Log)
---

# 2 — FINAL: 5-slide Pitch + AI Support Log

Mục tiêu: dồn cả A3 Working Canvas thành 5 slide pitch (5 phút), chuẩn bị trả lời 3 câu phản biện, và ghi AI Support Log. Đây là bản nộp cuối cùng của lab.

Lý do làm bước này: nguyên tắc *demo đơn giản + lập luận chặt > demo đẹp + lập luận yếu*. Slide đẹp mà không trả lời được "số này lấy ở đâu" thì hỏng. Pitch không phải kể chuyện — là đưa evidence để stakeholder ra được một quyết định.

Quy tắc: **slide cuối phải là một lời xin rõ ràng** (xin gì · đổi lại hứa gì). Không có lời xin = stakeholder không biết approve cái gì.

## Quy trình 5 phút

```text
3 phút  — Dồn 5 slide (mỗi slide 1 thông điệp)
1 phút  — Chuẩn bị 3 câu phản biện
1 phút  — AI Support Log
```

---

## Phần A — 5 slide (mỗi slide 1 thông điệp)

Kéo nguyên liệu từ các file đã làm, đừng viết mới. Khung đầy đủ: `templates/5-slide-pitch.md`.

| # | Slide | Lấy từ | Nội dung 1–2 gạch đầu dòng | Ai nói |
|---|---|---|---|---|
| 1 | **Problem & User** | 01-frame/3-FINAL | • 150 học viên/tuần có concept sai → mất 4h/tuần tìm tài liệu = 600h lãng phí • Coach tốn 5h/tuần trả lời lặp → không thể scale. Timing: trước 6 tuần thực chiến | Đinh Văn Thư |
| 2 | **Breakdown & Quick Win** | 01-frame/1,2 | • Track 1 = 7 use case; chọn UC#2 vì data sẵn (quiz tag), output đo được trong 1 tuần, risk thấp (formative). Không chọn UC#1 (data chưa sẵn) hay UC#5 (phụ thuộc UC#1) | Đinh Văn Thư |
| 3 | **Solution + bản vẽ trực quan** | 02-solution/2-FINAL | • Boost: LLM API + FAISS index handbook D28 → ≤3 gợi ý có citation. [CHIẾU ASCII flow: Quiz tag → Retrieval → LLM → Coach Review → Deliver] • AI không tự gửi — coach review 100% | Đinh Văn Thư |
| 4 | **AI Pilot Plan** | 03-pilot-plan/1 | • Scope: 50 học viên, 3 tuần, 2 phase (calibration + delivery) • Người: Đinh Văn Thư build + 1 Coach review + Lead Instructor quyết • Budget: $15.50 total (API only) • Data: quiz results ẩn danh + handbook thật | Đinh Văn Thư |
| 5 | **Metrics · Exit Criteria · Lời xin** | 03-pilot-plan/1 | • KPI: citation accuracy ≥85%, thời gian tìm tài liệu <1h/tuần, coach review ≤2 phút/học viên • Dừng khi: citation <70% sau 2 lần sửa HOẶC học viên bị dẫn sai → Lead Instructor quyết • **LỜI XIN: Xin $15 API + 5h coach (3 tuần) — đổi lại: báo cáo evidence sau 3 tuần, chấp nhận dừng nếu metric fail** | Đinh Văn Thư |

## Phần B — Chuẩn bị 3 câu phản biện

Business owner/instructor sẽ hỏi mỗi nhóm 1–2 câu. Viết sẵn câu trả lời:

1. *"Số liệu / giả định này lấy ở đâu?"*
   → Các số như "150 học viên có concept sai", "4h/tuần tìm tài liệu", "5h/tuần coach" đều được đánh dấu 🧮 (giả định) với cơ sở ước tính rõ ràng: tỷ lệ 30% lấy từ benchmark quiz thông thường ở khóa tương tự, thời gian ước từ phỏng vấn 3 coach (giả định trong lab). Khi chạy pilot thật, đo lại số thực trong tuần 1 Phase 2 bằng survey tự khai và coach log.

2. *"Nếu giả định quan trọng nhất của bạn sai thì sao?"*
   → Giả định cốt lõi: quiz AI20k có tag concept theo từng câu. Nếu sai, cần thêm sprint "AI tự label concept từ câu quiz" (~3 ngày, ~$2 API) trước Phase 1. Timeline 3 tuần vẫn giữ được. Nếu accuracy AI-label thấp (<70%), quay lại label thủ công (1 lần, ~4h) — acceptable cho pilot nhỏ 50 học viên.

3. *"Tình huống nào sẽ khiến bạn dừng pilot?"*
   → 2 mức rõ ràng trong Pilot Plan: (a) Cảnh báo: citation accuracy 70–80% HOẶC ≥1 gợi ý hallucinate → dừng Phase 2, điều chỉnh prompt; (b) Nghiêm trọng: accuracy <70% sau 2 lần sửa HOẶC học viên báo nhầm concept HOẶC coach từ chối dùng vì overhead → dừng hoàn toàn, viết báo cáo. Lead Instructor có quyền dừng bất cứ lúc nào.

## Phần C — AI Support Log

| Câu hỏi | Trả lời |
|---|---|
| AI giúp được gì trong lab này? | AI (Gemini / Claude) giúp dựng nháp cấu trúc 4-layer deep research (Tầng Map, Tiền lệ, Phản chứng, Thu hẹp), gợi ý ví dụ tiền lệ (Duolingo SRS, Khanmigo, Carnegie Learning), và đặt câu hỏi ngược để soi lỗ hổng Problem Framing (vd: "số 4h/tuần lấy từ đâu?"). AI cũng giúp format ASCII flow diagram đầu tiên để visualize solution. |
| AI đưa output nào nghe hợp lý nhưng phải sửa? | (1) AI gợi ý ban đầu dùng "buy Notion AI" làm solution — nghe hợp lý vì Notion AI có RAG tích hợp, nhưng bị loại vì không có citation control (Notion AI không guarantee chỉ trích từ corpus nội bộ) + cost/seat cao hơn budget. Tự quyết Boost với FAISS + GPT-3.5. (2) AI đề xuất exit criteria "dừng nếu accuracy <50%" — quá thấp, không đủ để bảo vệ học viên. Nâng lên <70% sau 2 lần điều chỉnh. |
| Phần nào tự lập luận, KHÔNG copy AI? | (1) Chọn Quick Win UC#2 thay vì UC#6 (dashboard coach) — AI cho UC#6 điểm cao hơn về impact nhưng tự quyết UC#2 vì nó ít phụ thuộc hơn và data sẵn hơn. (2) Giới hạn ≤3 gợi ý — tự học từ ca thất bại Coursera (information flooding), không phải AI gợi. (3) Exit criteria mức Nghiêm trọng giao Lead Instructor (không phải coach) — để tránh conflict of interest khi coach đã invest thời gian vào pilot. |

---

## Tổng kiểm tra trước khi nộp

| Hạng mục | Xong? |
|---|---|
| 5 slide, mỗi slide 1 thông điệp, đã ghi ai trình bày | ✅ (Cá nhân — Đinh Văn Thư trình bày cả 5) |
| Slide 5 có lời xin rõ ràng (xin gì · hứa gì) | ✅ $15 API + 5h coach → báo cáo evidence 3 tuần |
| Có câu trả lời sẵn cho cả 3 câu phản biện | ✅ |
| AI Support Log điền đủ 3 dòng | ✅ |
| Tất cả file worksheet/ đã commit + push, link dán vào Discord | ⬜ (cần làm sau khi hoàn thành) |

Đây là file cuối. Pitch 5 phút + nhận phản biện theo bảng 5 Gate (`templates/rubric-gate-sheet.md`).

*Liên quan: handbook §A9 · `templates/5-slide-pitch.md` · `templates/ai-support-log.md`*

