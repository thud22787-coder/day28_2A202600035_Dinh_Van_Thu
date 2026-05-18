---
title: 00 — Context (bối cảnh cá nhân + track)
section: Day 28 — điền 1 lần đầu buổi, dùng lại cho mọi lần hỏi AI
format: Cá nhân (1 người)
time: Điền ~5 phút đầu buổi
---

# 00-context.md — Context cá nhân + track

Điền file này một lần ở đầu buổi. Mỗi lần dùng AI ở các bước sau, paste nguyên nội dung file này vào đầu cuộc trò chuyện. AI không tự nhớ context giữa các lần — context khác nhau thì câu trả lời cũng lệch.

---

## 1. Bối cảnh AI20k (đọc, không sửa)

Khóa **AI Thực Chiến** có ~500 học viên (sinh viên năm cuối + người đi làm), đang chuẩn bị cho giai đoạn 6 tuần thực chiến sau Day 28. Lab này do track Product (~80 học viên, nhóm 3) làm. Hoạt động cả khóa nằm trên Discord, LMS, lớp live, lab, nộp bài, coaching — ở quy mô ~500 người.

Lãnh đạo chương trình muốn xây **AI20k Learning OS** — một hệ công cụ AI hỗ trợ học và vận hành khóa. Chính quy mô ~500 người là lý do **không build hết cùng lúc** được: mỗi nhóm nhận 1 track (1 công cụ lớn), tách nhỏ, chọn Quick Win, viết AI Pilot Plan để xin pilot.

Việc của nhóm hôm nay đúng là việc một PM/PO AI làm ngoài doanh nghiệp thật: stakeholder giao một "công cụ AI" quá lớn — bạn phải tách nhỏ, chọn đúng phần làm trước, và bảo vệ lựa chọn bằng lập luận chứ không bằng slide đẹp.

---

## 2. Track của cá nhân (đã điền)

- **Track số / tên**: Track 1 — Lộ trình học cá nhân hóa
- **Người nộp bài**: Đinh Văn Thư — MSSV: 2A202600035
- **Big Ask — nguyên văn yêu cầu trong track card**:

```text
Xây hệ thống cá nhân hóa lộ trình học cho từng học viên dựa trên mục tiêu,
level, tiến độ, điểm yếu, hành vi học. Người dùng: học viên, coach, instructor.
```

- **Công cụ lớn này phục vụ ai**: Học viên (chính), Coach (review & can thiệp), Instructor (quan sát tổng thể)
- **2 Red Flag đáng lo nhất (từ track card)**:
  1. **Cá nhân hóa giả** — AI chỉ đổi tên học viên, nội dung khuyến nghị vẫn như nhau cho mọi người → học viên không cảm nhận được giá trị thật.
  2. **Khuyến nghị quá nhiều gây quá tải** — Gợi ý 10–15 tài liệu/tuần khiến học viên không biết bắt đầu từ đâu, bỏ qua hết.

---

## 3. Ràng buộc mọi track phải tôn trọng (đọc, không sửa)

- **Privacy** — data học viên/submission/Discord nhạy cảm; trong lab dùng data mẫu/giả định, nói rõ dùng cái gì.
- **Human review** — output rủi ro cao phải có người review, AI không tự quyết việc quan trọng.
- **Citation** — trả lời dựa trên tài liệu khóa thì phải có nguồn; thiếu nguồn thì nói "không biết", không bịa.
- **Budget nhỏ** — ưu tiên tool/API có sẵn, prototype nhanh, không xây platform lớn.
- **Formative ≠ summative** — feedback/chấm bằng AI là formative, chưa phải điểm chính thức nếu chưa có người calibrate.
- **Adoption** — tool không ai dùng = $0 dù accuracy 99%.
- **Pilot đủ nhỏ** — chạy được trong bối cảnh khóa hiện tại.

---

## 4. Ghi chú thêm (cá nhân)

- **Hạn chót**: 23:59 hôm nay (18/05/2026).
- **Quy mô data giả định**: Sử dụng 50 học viên track AI Product làm pilot mẫu (không dùng data Discord cá nhân thật; dùng bài quiz/lab đã ẩn danh hoá).
- **Ví dụ câu hỏi thật**: *"Học viên A sai 3/5 câu quiz về Build/Buy/Boost — họ cần xem lại phần nào trong handbook D28?"*
- **Hướng tiếp cận cốt lõi**: Boost (LLM API sẵn có + handbook D28 đã index + quiz concept tag) — không tự build model, không Buy tool đắt tiền.
- **Constraint bổ sung**: Mọi gợi ý đều phải trích dẫn đúng mục handbook/slide (không bịa tài liệu); Coach phải review trước khi gửi cho học viên.

---

## Cách dùng

```text
1. Đầu buổi: mục 2 và 4 đã điền sẵn. Mục 1 và 3 chỉ để đọc.
2. Mỗi lần mở AI ở một bước: paste nguyên file này vào đầu chat trước.
3. Chọn prompt trong ../prompts/ hợp bước đang làm, chỉnh lại theo track.
4. Đọc kỹ bản nháp AI ra → sửa cho đúng context → lưu vào đúng file worksheet/.
```

