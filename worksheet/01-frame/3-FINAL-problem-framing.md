---
artifact: 4 — Problem Framing (bản nộp phase Frame)
bai-tap: Frame — đóng khung vấn đề thật
phase: Double Diamond vòng 1 · ◆ output (chốt — owner xác nhận)
time: ~13 phút (xem deck để biết khung giờ chính xác trong buổi)
input: 2-quick-win.md · prompts/03-problem-framing-challenge.md
nop-cuoi: Có — đây là bản nộp của phase Frame (Part A · A3 Working Canvas mục Problem Framing)
---

# 3 — FINAL: Problem Framing

Mục tiêu: đóng khung Quick Win đã chọn cho thật cụ thể. Đây **không phải** bản đề xuất giải pháp — là tài liệu trả lời đúng 1 câu: *"đã hiểu đúng vấn đề chưa?"*. Đây là output chốt của [Double Diamond](https://www.thefountaininstitute.com/blog/what-is-the-double-diamond-design-process) vòng 1, và là một mục trong A3 Working Canvas nộp cuối buổi.

Lý do làm bước này: một AI Pilot Plan cho vấn đề SAI — dù viết hay — vẫn sai. Đa số nhóm trượt Gate 3 vì khung chung chung ("học viên cần học tốt hơn", "coach quá tải") — câu đó không đo được, không ai chịu trách nhiệm, không biết khi nào thành công.

Quy tắc: **pain phải có số.** "Nhiều người phàn nàn" không phải evidence. "150 học viên × 4h tìm tài liệu = 600h/tuần" mới là evidence. Trong lab dùng số giả định cũng được, nhưng phải nói rõ số đến từ đâu.

## Quy trình 13 phút

```text
9 phút  — Điền 9 mục Problem Framing
3 phút  — Tự phản biện
1 phút  — Chốt: owner (giả định) có xác nhận đúng vấn đề không
```

---

## 9 mục Problem Framing

Câu hỏi phụ (tự trả lời trước khi điền):

- Một người ngoài đọc khung này có biết CHÍNH XÁC ai đau, đau cái gì không?
- Nếu KHÔNG có baseline thì đo "tốt hơn" bằng cách nào?
- Mục Open Questions trống = nguy hiểm (chưa nghĩ đủ). Còn chưa biết gì?

### Trả lời

1. **Original Ask** (stakeholder nói gì, nguyên văn):
   > *"Xây hệ thống cá nhân hóa lộ trình học cho từng học viên dựa trên mục tiêu, level, tiến độ, điểm yếu, hành vi học."* — Track Card Track 1, D28.

2. **Reframed problem** (vấn đề thật sau khi tách):
   Học viên track AI Product (khoảng 80 người) sau khi hoàn thành quiz/lab D28 biết mình trả lời sai nhưng **không biết cần xem lại phần nào cụ thể** trong tài liệu khóa học (~200 trang handbook + 28 ngày slide). Họ mất trung bình 4 giờ/tuần để tự tìm lại nội dung, trong khi coach cũng mất ~5 giờ/tuần trả lời cùng một nhóm câu hỏi "tôi sai chỗ nào, đọc lại gì?". Kết quả: học viên không bắt kịp concept trước 6 tuần thực chiến; coach kiệt sức với công việc hành chính.

3. **Current workflow** (hiện tại đang xử lý thế nào):
   Sau khi nhận kết quả quiz, học viên tự mở lại slide/handbook tìm phần liên quan — không có chỉ dẫn nào ngoài tên concept bị sai. Phần lớn hỏi Discord (coach channel) hoặc hỏi trực tiếp coach trong 1:1. Coach trả lời thủ công, gần như cùng 1 tập câu trả lời lặp đi lặp lại, không có cách nào scale. Một số học viên không hỏi gì — âm thầm mang lỗ hổng vào 6 tuần thực chiến.

4. **Pain evidence — bằng SỐ** (ai đau · đau ở khoảnh khắc nào · tần suất · quy mô; số giả định ghi rõ nguồn):

```text
Quy mô: ~500 học viên toàn khóa; ~80 học viên track AI Product.

Pain học viên:
  - 🧮 Giả định (ước từ tỷ lệ quiz thông thường ở khóa tương tự):
    ~150/500 học viên (30%) có ≥1 concept sai sau quiz hàng tuần.
  - Mỗi học viên này mất trung bình 🧮 ~4 giờ/tuần tự tìm lại tài liệu
    (tìm trên slide, handbook, Discord, hỏi coach).
  - Tổng: 150 × 4h = 600 giờ học viên/tuần lãng phí vào tìm đúng tài liệu.
  - Hậu quả: đến 6 tuần thực chiến, học viên thiếu nền sẽ không thể hoàn
    thành bài toán thật — mất tiền, mất thời gian đã đầu tư vào khóa.

Pain coach:
  - 🧮 Giả định: ~30 coach × 5 giờ/tuần trả lời câu hỏi lặp lại về
    "đọc lại phần nào" = 150 giờ coach/tuần bị dùng sai chỗ.
  - Câu hỏi lặp ≥70% là cùng nhóm concept: Build/Buy/Boost, Problem Framing,
    AI Economics — tức là có thể scale bằng AI một cách an toàn.
```

5. **Affected people** (ai dùng · ai quyết · ai là người review/expert):
   - **Ai đau trực tiếp**: Học viên track AI Product (80 người) sau quiz/lab có concept sai.
   - **Ai quyết định dùng tool**: Coach team (người approve gợi ý trước khi gửi học viên).
   - **Ai là expert review**: Lead Instructor — người có thể xác nhận gợi ý đúng concept và không sai tài liệu.
   - **Ai có quyền dừng pilot**: Lead Instructor / Program Director.

6. **Constraints** (từ `00-context.md`):
   - **Privacy**: Không dùng data Discord cá nhân thật; chỉ dùng kết quả quiz (concept tag) đã ẩn danh hóa.
   - **Human review**: Mọi gợi ý AI phải qua coach review trước khi gửi đến học viên — AI không tự push thẳng.
   - **Citation**: Gợi ý chỉ được trích đúng mục trong handbook/slide D28; nếu không tìm được nguồn thì ghi "không đủ tài liệu để gợi ý, hỏi coach".
   - **Budget nhỏ**: Dùng LLM API sẵn có (OpenAI/Gemini), không mua thêm tool. Giới hạn ~$15/tháng pilot.
   - **Formative ≠ summative**: Gợi ý là hỗ trợ ôn tập, không ảnh hưởng điểm.
   - **Adoption**: Cần coach chấp nhận thêm 1 bước "review gợi ý AI" vào workflow hiện tại.

7. **Quick Win đã chọn** (1 dòng, lấy từ file `2`):
   *AI gợi ý tối đa 3 mục tài liệu cần xem lại dựa trên concept bị sai trong quiz, có trích dẫn đúng handbook D28, qua coach review trước khi gửi học viên.*

8. **Open questions** (còn chưa biết gì — không được để trống):
   - Quiz AI20k hiện có tag concept theo từng câu chưa, hay chỉ điểm tổng? → Nếu chưa, cần label thủ công 1 lần trước pilot.
   - Coach mất bao nhiêu phút để review 1 gợi ý? → Ảnh hưởng quyết định adoption: nếu >5 phút/học viên thì workload coach không giảm, họ sẽ bỏ tool.
   - Học viên nhận gợi ý qua kênh nào? (Discord DM? LMS notification? Email?) → Ảnh hưởng adoption rate.

9. **Validation** (đóng vai owner: *"đúng, đây là vấn đề đáng giải"* — Có / Chưa, vì sao):

```text
Đóng vai Program Director (owner giả định):

"Đúng — đây là vấn đề đáng giải *ngay bây giờ*. Chúng tôi đang ở điểm bản lề
trước 6 tuần thực chiến; học viên thiếu concept lúc này sẽ không theo kịp.
Vấn đề này đo được (thời gian tìm tài liệu, số concept sai tái diễn), và giải
pháp trình bày không yêu cầu build platform lớn — chỉ cần kết nối quiz tag
với handbook. Tôi approve tiếp sang phase Solution."
```

---

## Tự phản biện

- Khung này còn câu chung chung kiểu "cần học tốt hơn" không? **Không** — pain có số, người dùng cụ thể (học viên track AI Product sau quiz), khoảnh khắc cụ thể (sau nhận kết quả quiz có concept sai).
- 3 câu sẽ bị hỏi:
  - *"Số/giả định lấy ở đâu?"* → Rõ ràng đánh dấu 🧮 giả định, có ghi cơ sở ước tính (tỷ lệ 30% từ khóa tương tự). Khi pilot thật, đo lại số thực.
  - *"Giả định chính sai thì sao?"* → Nếu thực tế <10% học viên có concept sai (ít hơn giả định nhiều), scope pilot thu nhỏ lại nhưng solution vẫn đúng. Nếu coach không chịu review, cần thiết kế UX review đơn giản hơn (batch review, không phải 1-by-1).
  - *"Tình huống nào khiến dừng?"* → Ghi rõ ở Pilot Plan: nếu gợi ý dẫn sai handbook (hallucination) → dừng ngay; nếu coach không dùng vì quá tốn thời gian → dừng sau 1 tuần đầu.

---

## Tổng kiểm tra trước khi sang `02-solution/`

| Hạng mục | Xong? |
|---|---|
| Chỉ rõ 1 nhóm người + 1 khoảnh khắc cụ thể (không "user nói chung") | ✅ Học viên track AI Product, sau nhận kết quả quiz có concept sai |
| Pain có số (hoặc kế hoạch lấy số), nói rõ số từ đâu | ✅ 600h/tuần (🧮 giả định, ghi rõ cơ sở) |
| Có baseline (hoặc cách đo baseline) + ≥1 chỉ số có ngưỡng | ✅ Baseline: 4h/tuần/học viên tìm tài liệu; ngưỡng: <1h |
| Mục 9: owner (giả định) xác nhận đúng vấn đề = qua cổng phase Frame | ✅ Program Director approve |

⚑ Coach kiểm tra ở Mốc 2: *"Ai đau? Baseline là gì? Không có baseline thì đo thế nào?"*

Owner đã xác nhận → mở `../02-solution/1-find-existing-solutions.md`.

*Liên quan: handbook §A4 · `prompts/03-problem-framing-challenge.md`*
