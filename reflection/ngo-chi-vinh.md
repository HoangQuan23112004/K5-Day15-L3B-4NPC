# Reflection — Ngô Chí Vĩnh

1. **Vai trò + phần mình làm (trỏ tới file / commit):**
   Thành viên, phụ trách bằng chứng pain và `spec.md` §1–§2; nhận thêm §0, §9 và người chấm thứ hai vì chưa ai làm. BTC không cấp data cho Track D và nhóm không liên hệ được chủ shop, nên mình đào review công khai: viết giả thuyết trước (`evidence/hypothesis.md`, `7457ab9`), tự chọn 9 sản phẩm hàng dễ vỡ trên Shopee và copy 61 đánh giá 1–2 sao (Bộ A), 20 review 1 sao app GHTK làm nguồn thứ hai (Bộ B) — `evidence/data-mining.md`, `count.py` (`f265084`, `d5d9e2f`); Khoa kiểm chéo nhãn khớp 20/20 (`f9a3082`).
   Kết quả chính: 21/61 đánh giá xấu là hàng vỡ khi giao, 0/10 shop nhắc đòi bồi thường, 6/21 ca khách chịu — tổng hợp ở `evidence/summary.md` (`e9c4cc3`). Trong `spec.md`: §0 (`6fdf49b`), §1–§2 (`6a95740`, `4902250`), §9 (`ba93ecc`). Chấm thứ hai 5 output lượt 1, khớp 5/5 (`14c3a3d`). Trình bày slide trang 1–2.

2. **AI hỗ trợ mình thế nào (việc gì, công cụ gì, chỗ nào phải sửa lại output AI):**
   Dùng Claude Code: đọc đề, đề xuất cách đếm, viết `count.py`, chuyển đánh giá mình copy thành CSV ẩn danh và gợi ý nhãn (mình kiểm tay 21/21 dòng hàng vỡ); soạn nháp `summary.md`, `spec.md` §0–§2, §9 và lời nói slide (mình đọc, duyệt từng phần trước khi commit); đề xuất đạt / trượt cho 5 output khi chấm thứ hai, mình đọc từng câu và quyết (khai ở `docs/ai-usage.md`).
   Chỗ phải sửa: AI ban đầu lấy bài tìm trên Google làm nguồn chính — mình thấy "sai sai", đọc lại đề thì đào data phải có cách chọn mẫu cố định, nên đổi sang đánh giá Shopee làm nguồn chính và review GHTK làm nguồn thứ hai; AI ghi giờ ước lượng sai trong cách đếm; script đếm có lỗi đọc thiếu bảng sản phẩm. Mình tự quyết bỏ trang Viettel Post, giảm mẫu từ 20 xuống 9 sản phẩm trước khi đọc, và chốt nhãn A021, A042, A035.

3. **Một câu thử trượt của nhóm và mình học được gì từ nó:**
   Câu R02 dựng từ chính đánh giá mình thu (`A006` → đơn DH08), hồ sơ chỉ có lời khách, không có log. Lượt 1 model kết luận đúng "chưa đủ bằng chứng" nhưng viết `[DG-DH08 không có]` — mã không tồn tại — nên trượt `can_cu_co_that`; 6 câu trượt lượt 1 đều là ca dựng từ đánh giá thật, 20 câu tự viết qua hết. Quân sửa prompt và thêm code chặn mã không có thật → lượt 2 R02–R04 đều đạt, tổng 24/30 → 28/30.
   Mình học được: data thật "bẩn" hơn data tự viết, nên nó vừa chứng minh pain vừa là bài kiểm tra khó nhất cho sản phẩm. Và metric chỉ kiểm "mã có thật", chưa kiểm "mã có đúng ý" — lượt 2, R04 vẫn gắn `[KH-DH10]` vào câu "hồ sơ không có log đóng gói", qua metric nhưng chưa thật sự đúng.
