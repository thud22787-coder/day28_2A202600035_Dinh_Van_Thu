---
artifact: 1 — Track & Big Ask + 2 — Tool Breakdown
bai-tap: Frame — nghe đúng đề rồi tách nhỏ
phase: Double Diamond vòng 1 · ◇ giãn (nghe rộng, chưa chốt)
time: ~12 phút (xem deck để biết khung giờ chính xác trong buổi)
input: 00-context.md · track card · prompts/01-breakdown.md
nop-cuoi: Không — file trung gian (bản chốt phase này ở 3-FINAL-problem-framing.md)
---

# 1 — Intake & Breakdown: nghe đúng đề, tách nhỏ

Mục tiêu: hiểu "công cụ lớn stakeholder muốn", rồi tách nó thành 5–8 use case nhỏ làm được riêng. Đây là nửa "giãn ra" của [Double Diamond](https://www.thefountaininstitute.com/blog/what-is-the-double-diamond-design-process) vòng 1 — nghe rộng, tách rộng, chưa chọn.

Lý do làm bước này: hai cái bẫy chết người ở đây. Một, nhận đề literal ("làm con chatbot") rồi nhảy vào build — trong khi yêu cầu mơ hồ thường chỉ là triệu chứng. Hai, ôm cả công cụ lớn đi pitch "build cả platform" → trượt Gate 1 ngay. Tách nhỏ là động tác bắt buộc để từ "một ý tưởng to" sang "danh sách phần làm được".

Quy tắc: **nghe trước, tách trước, chưa chọn.** Bước này không được chốt Quick Win (việc đó ở file `2`).

## Bước 0 — Đọc track card + 00-context (2 phút)

Đọc track card được giao và `00-context.md` (mục 2 đã điền). Đừng lướt.

## Quy trình 12 phút

```text
2 phút  — Bước 0: đọc track card + context
4 phút  — Phần A: phát biểu lại Big Ask bằng lời mình
6 phút  — Phần B: tách 5–8 use case + check độc lập
```

---

## Phần A — Phát biểu lại Big Ask bằng lời mình

Đừng chép lại đề. Nói lại "công cụ lớn stakeholder muốn" bằng lời mình.

Câu hỏi phụ (tự trả lời):

- Stakeholder nói họ muốn gì, và họ thực sự *cần* gì — có khác nhau không?
- "Tại sao bây giờ?" — ở quy mô ~500 người, cái gì đang đau khiến phải làm công cụ này lúc này?
- Ai là người dùng đầu tiên thật sự, không phải "cả khóa"?

### Trả lời

- **Big Ask, viết lại bằng lời mình (2–3 câu)**: Stakeholder muốn mỗi học viên có một lộ trình học riêng thay vì dùng chung một bản cứng. Ở quy mô 500 người, background cực kỳ khác nhau (freshgrad vs. senior engineer; PM vs. founder) nhưng tất cả đang học cùng một sequence — điều này gây lãng phí thời gian và mất động lực với những người đã biết phần đó, hoặc bị bỏ lại với những người chưa đủ nền. Công cụ cần tự nhận ra "học viên này đang yếu chỗ nào" và gợi ý bước tiếp theo phù hợp — không phải "tiếp theo trong danh sách".

- **Tại sao bây giờ**: Khóa chuẩn bị bước vào 6 tuần thực chiến. Học viên nào không bắt kịp các concept cốt lõi (Build/Buy/Boost, Problem Framing, AI Economics) sẽ bị tụt hậu hẳn khi gặp bài toán thật. Mốc chuyển tiếp này là thời điểm tốt nhất để can thiệp — trước khi lỗ hổng trở nên quá lớn. Ngoài ra, data quiz và bài nộp lab hiện đã có sẵn, đây là cơ hội để dùng ngay.

- **Người dùng đầu tiên cụ thể**: Học viên track AI Product (khoảng 80 người) vừa hoàn thành quiz D28 và có ít nhất 1 concept bị sai — họ biết mình sai nhưng không biết nên đọc lại phần nào.

## Phần B — Tách công cụ lớn thành 5–8 use case

Nhìn mục **Big Vision Modules** trong track card. Mỗi dòng = 1 use case làm được riêng, viết dạng *"AI làm X cho ai để họ Y"* — không phải tính năng mơ hồ. Cần 5–8 dòng.

| # | Use case (AI làm gì · cho ai · để họ làm được gì) | Người dùng | Làm được độc lập? |
|---|---|---|---|
| 1 | AI chẩn đoán kỹ năng đầu khóa từ bài tự đánh giá + background để học viên biết mình đang ở đâu | Học viên mới vào | **Có** |
| 2 | AI gợi ý tối đa 3 mục tài liệu cần xem lại dựa trên concept bị sai trong quiz/lab, có trích dẫn đúng handbook | Học viên sau mỗi quiz | **Có** |
| 3 | AI sinh lộ trình bù kiến thức cho học viên sai nhiều ở một nhóm concept (vd: toàn bộ phần economics) | Học viên sau milestone thất bại | **Có** |
| 4 | AI gợi ý peer phù hợp để học viên kẹt concept X được ghép với người đã thành thạo X | Học viên & coordinator | **Có** (nếu có dữ liệu profile) |
| 5 | AI sinh lộ trình riêng theo mục tiêu nghề nghiệp (PM / Founder / Engineer / Operator) từ tự đánh giá | Học viên | Không — phụ thuộc #1 |
| 6 | AI tạo dashboard "ai cần can thiệp ngay" cho coach, xếp hạng học viên theo nguy cơ tụt hậu | Coach | **Có** |
| 7 | AI tóm tắt tiến độ theo concept cho instructor: concept nào cả lớp đang yếu nhất | Instructor | **Có** |

Cần ít nhất **4 use case thật sự độc lập**: Các UC #1, #2, #3, #6, #7 đều độc lập — làm được mà không cần cái khác xong trước. UC #4 cần data profile sẵn nhưng không phụ thuộc vào UC khác. UC #5 phụ thuộc #1 (cần kết quả chẩn đoán trước).

---

## Phát hiện ban đầu

- UC #2 (gợi ý tài liệu cá nhân hóa theo concept sai) là lát cắt nhỏ nhất và có data sẵn ngay (quiz concept tag + handbook đã có sẵn) — đây là ứng viên Quick Win mạnh nhất.
- UC #6 (dashboard cảnh báo coach) cũng khả thi nhưng phụ thuộc vào việc AI chấm đúng concept — nếu dùng label từ quiz thì độ chính xác phụ thuộc vào thiết kế quiz sẵn có.
- UC #1 (chẩn đoán đầu khóa) hấp dẫn về impact nhưng data đầu vào (background, resume) chưa chuẩn hóa → khó scale trong pilot ngắn.

## Câu hỏi mở (mang sang bước chọn Quick Win)

- Quiz AI20k hiện có tag concept theo từng câu chưa, hay chỉ có tổng điểm? → Nếu chưa có tag thì UC #2 cần bước tiền xử lý thêm.
- Coach có thể review và approve gợi ý trong bao nhiêu phút/học viên để adoption thực tế? → Ảnh hưởng đến feasibility của loop human review.

---

## Tổng kiểm tra trước khi sang `2-quick-win.md`

| Hạng mục | Xong? |
|---|---|
| Phát biểu lại Big Ask bằng lời mình, không cần nhìn card | ✅ |
| Có 5–8 use case dạng "AI làm X cho ai để Y" | ✅ (7 use case) |
| Có ≥4 use case thật sự độc lập | ✅ (6 độc lập) |
| Không còn ý định pitch "build cả platform" | ✅ |

Sau bước này, mở `2-quick-win.md` — chấm điểm chọn 1 lát cắt làm trước.

*Liên quan: handbook §A1+§A2 · `prompts/01-breakdown.md` · `00-context.md`*
