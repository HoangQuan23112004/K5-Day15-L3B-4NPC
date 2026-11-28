# Reflection — Lê Viết Khoa

1. **Vai trò + phần mình làm (trỏ tới file / commit):**
   Mình là thành viên nhóm 4NPC, phụ trách mô phỏng chi phí: xây dựng ba persona trong `cost/personas.yaml`, tổng hợp kết quả ở `cost/cost-estimate.md` và `spec.md` §8 (commit `57223c0`, `969d0d3`).
   Mình chạy thử 10 phiên, sau đó hoàn tất mô phỏng 50 phiên dựa trên lượt eval 2 đạt 28/30; kết quả 0/50 phiên lỗi, chi phí AI khoảng $0.0010/phiên theo cấu hình giá đã ghi trong repo.
   Ngoài ra, mình hoàn thiện các tình huống khó ở `spec.md` §5, kiểm chéo 20 dòng bằng chứng trong `evidence/kiem-cheo.md` và chuẩn bị phiếu 5 output để Vĩnh chấm độc lập (`e5e1567`).
   Với phần dùng thử, mình mới chuẩn bị kịch bản và mẫu ghi ở `validation/log.md`; nhóm chưa thực hiện phiên thử với người ngoài nên chưa có phản hồi thực tế để báo cáo.

2. **AI hỗ trợ mình thế nào (việc gì, công cụ gì, chỗ nào phải sửa lại output AI):**
   Mình dùng Codex hỗ trợ xây dựng persona, mô tả tình huống khó, gợi ý nhãn kiểm chéo và chuẩn bị phiếu chấm; Antigravity hỗ trợ chạy mô phỏng 50 phiên và tổng hợp bảng chi phí (`docs/ai-usage.md`).
   Khi gộp nhánh, tài liệu đang tham chiếu lượt chạy của nhánh mình (`run-1@20261127-223619`); mình cập nhật sang lượt chính thức đã được Hiếu chấm (`run-1@20261127-222917`) và chuẩn bị lại phiếu cho Vĩnh để tránh so kết quả của hai lượt khác nhau.
   Mình cũng đối chiếu lại token, số phiên lỗi và nguồn tỉ lệ đạt. Các giả định về số shop, số đơn và tần suất sử dụng phải ghi rõ là tự ước tính; so giá hai model chưa chứng minh chất lượng của cả hai.
   Qua đó, mình học được rằng AI giúp tổng hợp nhanh, nhưng người phụ trách vẫn phải kiểm nguồn và tính nhất quán giữa các file; chi phí API thấp chưa đủ để kết luận sản phẩm có giá trị với chủ shop.

3. **Một câu thử trượt của nhóm và mình học được gì từ nó:**
   Câu R06: “DH12 khách báo thiếu ống hút và bể 1 cốc. Xem giúp.” trượt ở cả hai lượt (`eval/run-1.csv`, `eval/run-2.csv`); ở lượt 2, model đưa cả khiếu nại vào “Ngoài phạm vi”, bỏ mất kết luận riêng cho phần cốc bể.
   Theo tiêu chí đã chốt, phần bể cốc phải kết luận “chưa đủ bằng chứng” vì thiếu log, còn phần thiếu ống hút mới nằm ngoài phạm vi. Đây cũng là kiểu ca lẫn đã được mô tả trong `spec.md` §5 mà mình tham gia hoàn thiện.
   Mình học được rằng mô tả đúng tình huống trong đặc tả chưa bảo đảm model xử lý đúng; cần đối chiếu output với từng phần yêu cầu. Nếu cải tiến tiếp, mình sẽ đề xuất tách các phần khiếu nại và kiểm lại nhóm ca lẫn bằng câu thử bổ sung.
   Với phần chi phí, lỗi này nhắc mình phân biệt “phiên chạy không lỗi kỹ thuật” với “xử lý đúng yêu cầu”: 50 phiên không lỗi không có nghĩa 50 ca đều thành công; chi phí/task thành công hiện chỉ là ước tính dựa trên tỉ lệ đạt eval.
