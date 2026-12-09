# 4 · Lịch rà soát và khám nghiệm trước

> Điền theo [Nhiệm vụ 4](../docs/07-nhiem-vu-4-lo-trinh.md#lịch-rà-soát). Mỗi lần rà soát ghi rõ: **nhìn chỉ số nào, ra quyết định gì, ai quyết**.

## A · Lịch rà soát

Trên lớp điền 3 dòng Ngày 30, 60, 90. Bốn dòng theo sự kiện và mục B hoàn thiện ở nhà, trước hạn nộp.

| Khi nào | Nhìn chỉ số nào, ngưỡng bao nhiêu | Quyết định có thể | Ai quyết |
|---|---|---|---|
| Ngày 30 | AI tự trả lời ≥ 30% câu hỏi; tỷ lệ đúng sơ bộ ≥ 90% trên bộ đề | Tiếp tục bổ sung tài liệu và bộ đề; dừng nếu tự trả lời < 15% | Quản lý sản phẩm |
| Ngày 60 | Đã qua cổng Mức 1 chưa: nhân viên sửa < 15% trên ≥ 500 hội thoại, sai dẫn chiếu = 0 | Lên Mức 1 nếu đạt; chưa đạt thì báo trước và gia hạn 2 tuần | Trưởng nhóm sản phẩm |
| Ngày 90 | AI tự trả lời ≥ 50%, đúng ≥ 95%, nhân viên sửa < 15% | Đi tiếp lên Mức 2 / sửa / đổi hướng / dừng theo điều kiện dừng | Chủ sản phẩm và trưởng phòng vận hành |
| Có mô hình mới, hoặc mô hình đang dùng bị báo ngừng | Điểm bộ đề trên mô hình mới so với mô hình cũ, chênh ≤ 2% | Chạy lại 5 bước; đổi mô hình nếu tốt hơn, giữ nếu kém | Kỹ sư và quản lý sản phẩm |
| Giá mô hình thay đổi | Biên theo mức ở bảng C; biên Mức 1 còn ≥ 60% không | Tính lại biên; hạ chi phí nội bộ hoặc cân nhắc lên mức sớm hơn | Quản lý sản phẩm |
| Đối thủ hoặc nền tảng lớn ra tính năng tương tự | Mô hình nền có hỏi–đáp tài liệu nội bộ đạt ≥ 95% không | Chuyển việc hỏi–đáp chung và tóm tắt sang Mua; giữ phần dữ liệu riêng | Chủ sản phẩm |
| Quy định mới hoặc hạn tuân thủ | Số biện pháp kiểm soát còn thiếu so với yêu cầu; còn bao nhiêu ngày tới hạn | Thêm kiểm soát và bằng chứng; ghi hạn thành mốc cứng; hoãn lên mức nếu chưa đủ | Phụ trách tuân thủ |

## B · Khám nghiệm trước (ở nhà)

Giả định 12 tháng sau dự án đã thất bại. Mỗi người tự viết lý do, rồi chọn 3 lý do đáng lo nhất. Cột "Xử lý" chọn một: `Điều kiện dừng`, `Việc tầng Bây giờ`, `Rủi ro theo dõi`.

| # | Lý do dự án có thể đã thất bại | Xử lý | Đã đưa vào đâu trong lộ trình |
|---|---|---|---|
| 1 | Nhân viên không tin câu trả lời của AI (sợ sai quy định) nên vẫn hỏi HR, AI tự trả lời dưới 30% | Điều kiện dừng | Dòng 8, tầng Bây giờ (ngưỡng tự trả lời < 30% thì lùi về Mức 0) |
| 2 | Kho tài liệu lỗi thời, trùng lặp hoặc mâu thuẫn khiến AI dẫn sai nguồn | Việc tầng Bây giờ | Dòng 1 và dòng 6, tầng Bây giờ (việc 4 làm sạch dữ liệu và điều kiện cần) |
| 3 | Mô hình nền ra tính năng hỏi–đáp tài liệu nội bộ miễn phí tương đương | Rủi ro theo dõi | Dòng rà soát "Đối thủ hoặc nền tảng lớn ra tính năng tương tự" trong mục A |
