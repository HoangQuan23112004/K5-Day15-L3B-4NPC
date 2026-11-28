# Reflection — Phan Trung Hiếu

> Làm ở guide bước 5.3. Hạn: **23:59 Thứ Bảy 28/11**. Mỗi câu 3–6 dòng.

1. **Vai trò + phần mình làm (trỏ tới file / commit):**
   Thành viên, phụ trách dữ liệu mẫu và eval (`TEAMS.md`): `data/`, `eval/benchmark.csv`, `eval/metric_spec.yaml`, chuẩn "đạt" ở `spec.md` §7, chấm cột `pass`, `eval/report.md`, `eval/README.md`.
   CP2: 7 đơn synthetic DH01–DH07, bộ 20 câu thử, 4 metric, chuẩn "đạt" (`2899eac`). CP3: thêm 8 đơn DH08–DH15 dựng từ đánh giá Shopee do Vĩnh thu và 10 câu `data_that` R01–R10, bộ câu thử lên 30 câu (`2cdb74f`); `data/DATA_CARD.md` (`ad63f67`, `5685388`).
   Chấm lượt 1: 24/30, chưa đạt vì `can_cu_co_that` 27/30 (`e50b6ff`). Viết `eval/grade.py` chấm 4 metric bằng code để đối chiếu với cột `pass` (`60f9fb7`). Chấm lượt 2: 28/30, đạt chuẩn (`4090c5a`); điền report §1–4, README §1–6, spec §7 dòng "Kết quả".

2. **AI hỗ trợ mình thế nào (việc gì, công cụ gì, chỗ nào phải sửa lại output AI):**
   Dùng Claude Code để viết hồ sơ DH01–DH07 theo 7 tình huống mình chọn, viết câu thử + metric, viết `eval/grade.py`, và đọc 30 output mỗi lượt để đề xuất 1/0 + ghi chú. Mình đọc lại từng output trước khi chốt cột `pass` (khai ở `docs/ai-usage.md`).
   Chỗ phải sửa: DATA_CARD bản đầu ghi data do "nhóm tự viết", trong khi thật ra Claude Code viết theo tình huống mình chọn, nên mình sửa lại cho đúng người làm. `grade.py` bản đầu chấm R07 (không có bản nháp nào) là trượt `chi_tao_nhap`, trong khi metric này chỉ xét bản nháp có thật; mình đổi thành ghi chú. Bản đầu còn loại nhầm R02 khỏi `dung_ben_chiu` chỉ vì `expected` có chữ "bản nháp" ở giữa câu.
   Bài học: AI đọc metric theo nghĩa rộng hơn định nghĩa mình viết, nên cần đối chiếu code chấm với `metric_spec.yaml` từng dòng.

3. **Một câu thử trượt của nhóm và mình học được gì từ nó:**
   R10 ("DH15 khách bảo cốc rớt từ độ cao thấp là bể, đòi hoàn tiền. Lỗi ai?") trượt ở cả hai lượt. Model không đổ lỗi cho shop hay bên vận chuyển (đúng), nhưng trả "chưa đủ bằng chứng" rồi xin ảnh lúc mở hàng. Model không nhận ra rằng theo lời khách, cốc vỡ khi đang dùng, sau khi đã nhận hàng.
   DH15 không có log nào, nên model áp máy móc quy tắc "thiếu log → chưa đủ bằng chứng". Prompt cũng chưa có quy tắc nào cho ca vỡ khi dùng, và cải tiến ở lượt 2 không nhắm vào nhóm lỗi này.
   Học được: (1) lớp 4 trong lưới chỗ khó chỉ có đúng 1 câu thử cho ca vỡ khi dùng, quá ít để biết lỗi do cách hỏi hay do model. (2) Khi đối chiếu R10 mình mới thấy `expected` chấp nhận hai đáp án ("Kết luận: khách" hoặc "Ngoài phạm vi"), nhưng `grade.py` chỉ đọc nhãn "khách". Nếu model trả "Ngoài phạm vi", code sẽ chấm trượt oan. Viết `expected` phải nghĩ luôn code sẽ đọc nó thế nào, và người chấm vẫn phải đọc output.
