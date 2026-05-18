---
artifact: 7 — AI Pilot Plan core
bai-tap: Pilot Plan — cam kết hai chiều: xin – hứa – đo – dừng
phase: Double Diamond vòng 2 · ◇ giãn → ◆ siết (liệt kê hết rồi chốt gọn)
time: ~10 phút (xem deck để biết khung giờ chính xác trong buổi)
input: 02-solution/2-FINAL-solution.md · 00-context.md · prompts/06-pilot-plan-challenge.md
nop-cuoi: Không — file trung gian (bản nộp ở 2-FINAL-pitch.md)
---

# 1 — AI Pilot Plan core

Mục tiêu: viết phần kế hoạch xin pilot — scope, người, data, budget, timeline, metric, exit criteria, adoption, lời hứa, lời xin. Bước này giãn ra (liệt kê hết những thứ cần) rồi siết lại (chốt bản gọn đủ để stakeholder quyết).

Lý do làm bước này: đây là thứ stakeholder dùng để **quyết approve hay dừng**. AI Pilot Plan **không phải proposal xin tiền** — là *cam kết hai chiều*: nhóm xin nguồn lực, đổi lại hứa giao evidence + chấp nhận dừng nếu metric fail. Demo đẹp mà không nói được "xin gì, hứa gì, đo gì, dừng khi nào" → trượt Gate 5.

Quy tắc: **budget tách từng hạng mục, không gộp 1 cục; không có mục "miscellaneous".** Exit criteria phải có người có quyền thực thi, không chỉ trên giấy.

## Quy trình 10 phút

```text
6 phút  — Điền 10 mục core (kéo nguyên liệu từ 00 + 01-frame + 02-solution)
3 phút  — Phần exit criteria + adoption (chỗ hay bỏ quên)
1 phút  — Tự phản biện
```

---

## 10 mục core

Câu hỏi phụ (tự trả lời):

- Nếu tóm vấn đề không gọn trong 1 câu → chưa hiểu vấn đề.
- Exit criteria của mình có ai DÁM thực thi khi sếp vẫn thích pilot không?
- Adoption: ai dùng đầu tiên — không phải "cả khóa ~500 người"?

### Trả lời

1. **Tóm vấn đề** (1 câu, từ Problem Framing):
   > Học viên track AI Product có concept sai sau quiz mất trung bình 4h/tuần tìm lại tài liệu đúng, trong khi coach mất 5h/tuần trả lời cùng 1 nhóm câu hỏi lặp — cần AI gợi ý ≤3 tài liệu có citation từ handbook ngay sau khi quiz, có coach review.

2. **Cách làm + lý do** (từ 02-solution, 1 câu):
   Boost: dùng LLM API + FAISS embedding index trên handbook D28 để retrieve ≤3 tài liệu có citation theo concept tag bị sai trong quiz, vì corpus sẵn có và không cần custom model.

3. **Scope pilot**:
   - Phục vụ: 50 học viên track AI Product (trong tổng ~80) có ≥1 concept sai sau quiz D28 bất kỳ.
   - Thời lượng: **3 tuần**.
   - Phase: 2 phase — Phase 1 (tuần 1): calibration nội bộ (coach review 100%, không gửi học viên); Phase 2 (tuần 2–3): formative delivery thực tế (coach review → approve → gửi học viên).

4. **Người**:
   - Nhóm làm: Đinh Văn Thư (MSSV 2A202600035) — build index, prompt engineering, batch pipeline.
   - Review output rủi ro cao: **1 Coach** (từ AI20k coach team) — review citation accuracy trước khi deliver.
   - Quyết định approve/dừng: **Lead Instructor** của track AI Product.

5. **Data**:
   - Dùng: Handbook D28 (corpus thật, không chứa data học viên); 50 quiz results ẩn danh hóa (giữ concept_failure_tags, xóa tên/email/student_id thật — thay bằng anon_001…anon_050).
   - Privacy: Không dùng Discord message, submission content, hay bất kỳ PII nào. Chỉ dùng concept tag list và quiz score per concept. Coach review kết quả AI trước khi bất kỳ thứ gì đến tay học viên.
   - Citation: Mọi gợi ý kèm `{section, page}` từ handbook. Nếu không đủ confidence → trả "Không đủ tài liệu, hỏi coach".

6. **Budget** (tách hạng mục):
   - **API - Embedding (1 lần)**: `text-embedding-3-small` index handbook D28 ~200 trang ≈ **$0.50** (one-time).
   - **API - Generation (3 tuần)**: `gpt-3.5-turbo` ~1500 queries × $0.01 ≈ **$15.00**.
   - **Thời gian người - Build & maintenance**: ~8 giờ setup (index, prompt, pipeline) + 1 giờ/tuần maintain = ~11 giờ tổng (🧮 không tính $, đây là thời gian lab).
   - **Thời gian người - Coach review**: ~2 phút/học viên × 50 học viên × 3 tuần = **~5 giờ coach** (3 tuần).
   - **Hạng mục ẩn**: 1 buổi (30 phút) brief coach về cách review và pass/fail criteria; storage FAISS index (local, miễn phí).
   - **Tổng cash**: **~$15.50** — trong budget.

7. **Timeline + cổng giữa phase**:
   - **Phase 1 (Tuần 1): Calibration** — build index, test 10 bài mẫu ẩn danh, coach review 100% output. Cổng Phase 1: Citation accuracy ≥80% so với coach judgment (nếu <80% → sửa prompt trước Phase 2).
   - **Phase 2 (Tuần 2–3): Formative delivery** — chạy thực tế với 50 học viên. Coach review → approve → gửi Discord DM. Thu phản hồi từ coach (log) và học viên (optional rating). Cổng Phase 2 (cuối tuần 3): Xem kết quả metrics — quyết định mở rộng, điều chỉnh, hay dừng.

8. **Metrics** (SMART + baseline + ngưỡng + ai đo):

   | Metric | Đo bằng gì · ai đo | Baseline | Ngưỡng đạt |
   |---|---|---|---|
   | Citation accuracy (gợi ý trích đúng handbook) | Coach review log (Y/N per recommendation) · Lead Coach đo | 🧮 Chưa có baseline — đo từ Phase 1 (10 bài calibration) | ≥80% trong Phase 1 (cổng); ≥85% trong Phase 2 |
   | Thời gian học viên tìm tài liệu/tuần | Survey 3 câu (tự khai) gửi đầu và cuối pilot · Lead Coach thu | 🧮 Giả định: 4h/tuần/học viên (từ Problem Framing) | Giảm xuống <1h/tuần |
   | Tỷ lệ coach thấy gợi ý hữu ích | Coach review log "Helpful? Y/N" mỗi batch · Lead Coach đo | 🧮 Chưa có — đo từ tuần 1 Phase 2 | ≥70% trong 2 tuần |
   | Thời gian coach review/học viên | Tự log bởi coach (timestamp approve) | 🧮 Giả định: ~20 phút (trả lời thủ công hiện tại) | ≤2 phút/học viên |

   **Leading indicator** (biết kết quả sớm trong 1–2 tuần): Citation accuracy từ Phase 1 calibration (10 bài mẫu) — nếu <70% thì không cần chờ Phase 2, sửa prompt ngay.

9. **Exit criteria** (định trước, ≥2 mức):

   | Mức | Điều kiện | Hành động | Ai có quyền dừng |
   |---|---|---|---|
   | **Cảnh báo** | Citation accuracy 70–80% HOẶC coach review mất >2 phút/học viên HOẶC ≥1 gợi ý hallucinate (tài liệu không tồn tại trong corpus) | Dừng Phase 2, review lại prompt + chunking strategy, thử lại với 10 bài mẫu mới | Lead Coach (có thể quyết không cần Lead Instructor) |
   | **Nghiêm trọng** | Citation accuracy <70% SAU 2 lần điều chỉnh HOẶC học viên báo cáo gợi ý dẫn nhầm (đọc sai concept) HOẶC coach quyết định không dùng tool vì overhead review quá cao | Dừng pilot hoàn toàn. Viết báo cáo bằng chứng (kể cả "nên dừng"). Không mở rộng. | **Lead Instructor** — người duy nhất có quyền dừng Phase 2 |

   *Liên hệ 2 Red Flag ở `00-context.md`: "Cá nhân hóa giả" được chặn bằng exit criteria citation accuracy (nếu gợi ý không khớp concept thật → fail). "Khuyến nghị quá nhiều" được chặn bằng hard limit ≤3 gợi ý trong system prompt.*

10. **Adoption** (tool không ai dùng = $0):
    - **Ai dùng đầu tiên**: 1 Coach từ AI20k team (người review batch) — họ là adoption gateway. Nếu coach không dùng → học viên không nhận gì.
    - **Workflow đổi ở đâu**: Coach hiện trả lời Discord thủ công → với tool, coach mở batch dashboard (web/Google Sheet đơn giản) mỗi ngày, click Y/N/Edit cho mỗi gợi ý, approve → system gửi Discord DM tự động. Net change: -18 phút/ngày thay vì 20 phút/lần × n lần.
    - **Ai train/support**: Đinh Văn Thư brief coach 1 lần (30 phút) về interface + criteria. Tài liệu 1 trang.
    - **Nếu không ai dùng thì sao**: Thu phản hồi lý do từ coach (survey 3 câu). Nếu vấn đề là UX → đơn giản hóa interface. Nếu vấn đề là "không đủ tin tưởng AI" → tăng Phase 1 calibration lên 20 bài. Nếu vấn đề là workload vẫn cao → điều chỉnh batch size, gộp approval thành 1 lần/ngày.

---

## Tự phản biện

- **Budget thiếu hạng mục ẩn nào không?** Đã tính: setup cost, API monthly, coach time, brief session. Chưa tính: contingency nếu cần chuyển sang GPT-4 (cost x20) khi accuracy thấp hơn kỳ vọng.
- **Exit criteria đủ mạnh để THẬT SỰ dừng không?** Mức Nghiêm trọng giao Lead Instructor — người không có conflict of interest với pilot. Nếu Lead Instructor cũng muốn pilot thành công, cần thêm 1 người neutral làm "audit".
- **Giả định quan trọng nhất sai → plan gì?** Giả định chính: quiz AI20k có concept tag. Nếu sai → Phase 1 trước đó phải bao gồm 1 sprint "AI tự label concept từ câu quiz" (thêm ~3 ngày, thêm ~$2 API). Timeline vẫn trong tầm.

---

## Tổng kiểm tra trước khi sang `2-FINAL-pitch.md`

| Hạng mục | Xong? |
|---|---|
| Tóm vấn đề trong 1 câu | ✅ |
| Budget tách hạng mục, không "miscellaneous" | ✅ (4 hạng mục rõ ràng) |
| Metric có baseline + ngưỡng + ai đo | ✅ (4 metric, baseline ghi rõ 🧮) |
| Exit criteria có người có quyền thực thi (≥2 mức) | ✅ (Lead Coach + Lead Instructor) |
| Adoption: chỉ rõ ai dùng đầu tiên (không "cả khóa") | ✅ (1 Coach cụ thể) |

⚑ Coach kiểm tra ở Mốc 4: *"Xin gì? Hứa gì? Đo gì? Dừng khi nào?"*

Sau bước này, mở `2-FINAL-pitch.md` — dồn tất cả thành 5-slide pitch + AI Support Log.

*Liên quan: handbook §A7+§A8 · `templates/ai-pilot-plan-core.md` · `prompts/06-pilot-plan-challenge.md`*

