---
artifact: 3 — Quick Win Selection
bai-tap: Frame — chọn lát cắt làm trước
phase: Double Diamond vòng 1 · ◆ siết (hội tụ về 1 lựa chọn)
time: ~10 phút (xem deck để biết khung giờ chính xác trong buổi)
input: 1-intake-breakdown.md · prompts/02-quick-win-challenge.md
nop-cuoi: Không — file trung gian (bản chốt phase này ở 3-FINAL-problem-framing.md)
---

# 2 — Quick Win: chọn lát cắt làm trước

Mục tiêu: từ 5–8 use case ở file `1`, chấm điểm nhanh và chốt **1 Quick Win** để pilot đầu tiên — kèm lý do chọn và lý do *không* chọn các phần khác. Đây là nửa "siết lại" của [Double Diamond](https://www.thefountaininstitute.com/blog/what-is-the-double-diamond-design-process) vòng 1.

Lý do làm bước này: đây là quyết định quan trọng nhất của phase Frame. Quick Win **không phải** phần dễ nhất hay nghe hay nhất — là phần *chứng minh được giá trị nhanh và có người ủng hộ*. Chọn sai → pilot fail → mất uy tín → khó xin pilot tiếp. Phải chọn được *và bảo vệ được bằng lý do*, không bằng cảm tính.

Quy tắc: **điểm số chỉ là gợi ý, không phải đáp án.** Đừng để con số quyết thay — nó chỉ giúp so sánh.

## Bước 0 — Lấy 4–6 use case mạnh nhất từ file `1` (1 phút)

Ứng viên lấy từ `1-intake-breakdown.md`: UC #1, #2, #3, #6 (loại UC#4 vì cần data profile phức tạp; loại UC#5 vì phụ thuộc UC#1; loại UC#7 vì phục vụ instructor, không phải học viên — ưu tiên impact trực tiếp với user đang đau nhất).

## Quy trình 10 phút

```text
1 phút  — Bước 0: chọn 4–6 ứng viên
5 phút  — Phần A: chấm điểm 4 trục
3 phút  — Phần B: 1 lý do nên / 1 lý do không cho top 2
1 phút  — Phần C: chốt + ai ủng hộ + cái KHÔNG chọn
```

---

## Phần A — Chấm điểm 4 trục (1–5 mỗi trục)

Câu hỏi phụ (tự trả lời):

- "Risk" ở đây là *sai thì mất gì* — chọn đúng việc chính của user (task centrality) thì sai cũng đỡ đau; chọn việc lớn nhất thì sai rất đắt. Use case nào risk thấp thật?
- Use case nào có sẵn data + có người trong AI20k thật sự muốn dùng?

*(Thang điểm chi tiết: `templates/quick-win-scoring.md`. Trục Risk: điểm cao = an toàn hơn.)*

| Use case | Impact (×.30) | Feasibility (×.25) | Evidence nhanh (×.25) | Risk an toàn (×.20) | Tổng |
|---|:--:|:--:|:--:|:--:|:--:|
| UC#1 — Chẩn đoán kỹ năng đầu khóa | 4 | 2 | 2 | 3 | 2.85 |
| UC#2 — Gợi ý tài liệu theo concept sai | 4 | 5 | 5 | 5 | **4.70** |
| UC#3 — Sinh lộ trình bù kiến thức | 4 | 3 | 3 | 4 | 3.55 |
| UC#6 — Dashboard cảnh báo coach | 3 | 4 | 3 | 4 | 3.50 |

**Ghi chú chấm điểm**:
- UC#2 dẫn đầu: data sẵn (quiz concept tag + handbook), output nhỏ (3 gợi ý), biết hiệu quả sau 1 tuần (quiz lại), sai thì không gây hậu quả nghiêm trọng.
- UC#1 bị kéo xuống vì data đầu vào (background form) chưa chuẩn hoá, không đo được trong 1–2 tuần.
- UC#3 phụ thuộc vào việc "milestone thất bại" được define rõ — pipeline phức tạp hơn UC#2.

## Phần B — 1 lý do nên / 1 lý do không, cho top 2

**Ứng viên A — UC#2: Gợi ý tài liệu ôn tập theo concept bị sai**

```text
Nên chọn vì: Data sẵn có ngay (quiz concept tag), output nhỏ (≤3 gợi ý có citation),
  bằng chứng hiệu quả rõ trong 1 tuần (quiz lại concept đó), rủi ro thấp
  (formative, không ảnh hưởng điểm chính thức).

Không nên vì: Nếu quiz AI20k chưa có tag concept từng câu (chỉ có tổng điểm)
  thì cần bước label thủ công hoặc AI-tag trước — tốn thêm 1–2 ngày prep.
```

**Ứng viên B — UC#3: Sinh lộ trình bù kiến thức**

```text
Nên chọn vì: Impact cao hơn cho học viên thất bại nặng — thay vì 3 tài liệu,
  cung cấp một roadmap hoàn chỉnh để "cứu vớt" trước 6 tuần thực chiến.

Không nên vì: Cần define "milestone thất bại" (>50% sai? fail lab?), pipeline
  phức tạp hơn, khó chứng minh hiệu quả trong 1–2 tuần (cần theo dõi dài hơn).
```

## Phần C — Chốt Quick Win

- **Quick Win chọn**: **UC#2 — AI gợi ý tối đa 3 mục tài liệu cần xem lại, dựa trên concept bị sai trong quiz, có trích dẫn đúng handbook D28.**

- **Vì sao chọn cái này trước** (bám điểm + impact + evidence nhanh): Điểm tổng cao nhất (4.70/5.00). Quan trọng hơn, data đầu vào sẵn có (quiz concept tag + handbook đã có), output đủ nhỏ để review được (coach chỉ cần 1–2 phút/học viên), và có thể đo hiệu quả trong đúng 1 tuần bằng cách cho học viên làm lại quiz concept đó. Đây là lát cắt nhỏ nhất có thể chứng minh giá trị cá nhân hoá thật — không phải "nghe hay", là "chứng minh được sớm".

- **Ai trong AI20k sẽ ủng hộ pilot này**: Coach là người ủng hộ mạnh nhất — họ đang tốn 5 giờ/tuần trả lời câu hỏi "tôi sai chỗ nào, đọc lại gì?" lặp đi lặp lại. UC#2 không thay thế coach, mà giúp họ trả lời câu này trong 30 giây thay vì 20 phút. Học viên cũng ủng hộ vì họ muốn gợi ý cụ thể, không phải "đọc lại cả handbook".

- **Không chọn gì + vì sao**:
  1. **UC#1 (Chẩn đoán đầu khóa)**: Data đầu vào (background, resume) chưa chuẩn hóa, không thể scale trong pilot ngắn. Impact ở đầu khóa, nhưng bây giờ đã là cuối khóa — timing sai.
  2. **UC#5 (Lộ trình theo mục tiêu nghề nghiệp)**: Phụ thuộc vào kết quả UC#1 (chẩn đoán trước), pipeline phức tạp, và chưa rõ ai sẽ validate chất lượng lộ trình theo từng career path.

---

## Phát hiện ban đầu

- Cần xác nhận sớm: quiz AI20k có tag concept theo từng câu không — đây là điều kiện tiên quyết để UC#2 hoạt động đúng.

## Câu hỏi mở (mang sang Problem Framing)

- Có bao nhiêu học viên/tuần thực sự có ≥1 concept sai trong quiz? → Cần để estimate scope pilot.
- Coach hiện mất trung bình bao nhiêu phút để trả lời 1 câu "tôi sai chỗ này, đọc lại gì"? → Baseline để tính ROI.

---

## Tổng kiểm tra trước khi sang `3-FINAL-problem-framing.md`

| Hạng mục | Xong? |
|---|---|
| Có bảng chấm 4 trục cho ≥4 use case | ✅ |
| Chốt 1 Quick Win, lý do bám số/impact (không "nghe hay") | ✅ |
| Nêu rõ ai ủng hộ pilot này | ✅ (Coach) |
| Ghi rõ ≥2 phần KHÔNG chọn + lý do | ✅ (UC#1, UC#5) |

⚑ Đây là phần coach kiểm tra ở Mốc 1: *"Vì sao không làm full tool? Vì sao chọn lát cắt này trước?"*

Sau bước này, mở `3-FINAL-problem-framing.md` — đóng khung vấn đề thật (bản nộp của phase Frame).

*Liên quan: handbook §A3 · `templates/quick-win-scoring.md` · `prompts/02-quick-win-challenge.md`*
