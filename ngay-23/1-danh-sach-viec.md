# 1–2 · Danh sách việc theo giả thuyết và chấm điểm ưu tiên

> Bảng 1 theo [Nhiệm vụ 1](../docs/04-nhiem-vu-1-gia-thuyet.md), bảng 2 theo [Nhiệm vụ 2](../docs/05-nhiem-vu-2-uu-tien.md). Ít nhất **5 việc**; tối đa 10. Việc không dùng thì để trống cả dòng ở hai bảng. Không xuống dòng và không dùng dấu `|` trong ô.

## Bảng 1 · Giả thuyết (Nhiệm vụ 1)

Mẫu câu: *Ta tin rằng [làm X] cho [ai] sẽ [đạt kết quả Y]. Ta biết mình đúng khi [chỉ số] đạt [ngưỡng] trước [ngày].*

| # | Việc, cho ai | Kết quả muốn đạt | Giả thuyết: Ta tin rằng … sẽ … | Chỉ số, ngưỡng, ngày kiểm chứng |
|---|---|---|---|---|
| 1 | Trả lời câu hỏi chính sách nhân sự (nghỉ phép, phụ cấp) có trích nguồn, cho nhân viên công ty | Giảm nửa số câu hỏi chính sách phòng HR phải trả lời tay | Ta tin rằng cho nhân viên hỏi AI và nhận câu trả lời kèm trích dẫn tài liệu gốc sẽ giúp họ tự giải quyết phần lớn câu hỏi chính sách | AI tự trả lời ≥ 50% câu hỏi chính sách, đúng ≥ 95% trên bộ đề, trước ngày 90 |
| 2 | Trả lời câu hỏi quy trình (xin mua sắm, hoàn ứng) có trích nguồn, cho nhân viên | Giảm thời gian nhân viên chờ hướng dẫn quy trình | Ta tin rằng trả lời quy trình kèm bước làm và biểu mẫu sẽ rút ngắn thời gian nhân viên hoàn thành thủ tục | AI tự trả lời ≥ 45% câu hỏi quy trình, đúng ≥ 95% trên bộ đề, trước ngày 90 |
| 3 | Xây bộ đề chuẩn 200 câu hỏi có đáp án tham chiếu, cho đội sản phẩm | Đo được tỷ lệ đúng trước khi bật cho nhân viên | Ta tin rằng bộ đề 200 câu có đáp án từ tài liệu gốc sẽ cho phép đo đúng/sai của AI trước khi phát hành | 2 người chấm khớp ≥ 90% trên 200 ca, bộ đề xong trước ngày 30 |
| 4 | Làm sạch và gắn nhãn kho tài liệu nội bộ, xin quyền dùng, cho đội sản phẩm | Dữ liệu đủ sạch và được phép dùng để AI trả lời đúng | Ta tin rằng kho tài liệu được dọn trùng, cập nhật và gắn nhãn phòng ban sẽ nâng tỷ lệ AI dẫn đúng nguồn | Tỷ lệ tài liệu lỗi thời hoặc trùng < 5% trên 100 tài liệu rà soát, trước ngày 45 |
| 5 | Phân loại rủi ro và rà soát dữ liệu cá nhân trong tài liệu, cho đội sản phẩm và tuân thủ | Đủ điều kiện pháp lý để lên Mức 2 | Ta tin rằng phân loại rủi ro theo Luật TTNT và che dữ liệu cá nhân sẽ cho phép mở rộng tự động mà vẫn tuân thủ | 100% tài liệu có nhãn mức rủi ro, 0 trường dữ liệu cá nhân lộ trên 200 ca kiểm, trước ngày 60 |
| 6 | Tóm tắt tài liệu dài thành câu trả lời ngắn, cho nhân viên | Câu trả lời ngắn gọn, dễ đọc trên điện thoại | Ta tin rằng tóm tắt tài liệu dài sẽ giảm thời gian đọc mà vẫn giữ ý chính | Độ dài câu trả lời giảm ≥ 40%, người đọc chấm giữ đủ ý ≥ 90% trên 100 ca, trước ngày 90 |
| 7 | Tự động chuyển câu hỏi phức tạp đến đúng phòng ban, cho nhân viên và các phòng | Giảm số lần chuyển nhầm phòng | Ta tin rằng khi AI không chắc thì chuyển đúng phòng sẽ giảm thời gian chờ và chuyển qua lại | Tỷ lệ chuyển đúng phòng ≥ 90% trên 300 ca, trước ngày 120 |
| 8 | | | | |
| 9 | | | | |
| 10 | | | | |

## Bảng 2 · Chấm điểm ưu tiên (Nhiệm vụ 2)

Cột **Điểm** và **Hạng** để trống: chạy `python3 scripts/tinh_diem.py --ghi` để script điền. Cột **Chọn** ghi một trong: `Tự làm`, `Mua`, `Chờ`, `Không làm`. Chọn `Chờ` thì cột Lý do phải có ngày xem lại.

| # | Độ phủ (1–5) | Tác động (1–5) | Tự tin (0,5 / 0,8 / 1) | Công sức (1–5) | Sẵn sàng dữ liệu (0–1) | Sẵn sàng đánh giá (0–1) | Rủi ro bị nuốt (0–1) | Điểm | Hạng | Chọn | Lý do |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 5 | 4 | 0,8 | 2 | 0,6 | 0,3 | 0,3 | 4,93 | 2 | Tự làm | Dựa trên tài liệu nội bộ riêng của công ty nên khó bị mô hình nền nuốt; là phần khác biệt cần kiểm soát chất lượng và chi phí |
| 2 | 4 | 4 | 0,8 | 2 | 0,5 | 0,3 | 0,3 | 3,81 | 3 | Tự làm | Cùng dữ liệu quy trình riêng như việc 1; tận dụng chung hạ tầng nhật ký và hàng chờ duyệt |
| 3 | 5 | 5 | 0,8 | 2 | 0,6 | 0,4 | 0,2 | 6,75 | 1 | Tự làm | Việc chìm nền cho mọi việc: chưa có bộ đề thì không đo được đúng/sai; đội tự kiểm soát hoàn toàn |
| 4 | 5 | 4 | 0,8 | 3 | 0,4 | 0,3 | 0,2 | 3,24 | 4 | Tự làm | Việc chìm về dữ liệu riêng; chất lượng câu trả lời phụ thuộc trực tiếp vào kho tài liệu sạch |
| 5 | 3 | 3 | 0,8 | 2 | 0,5 | 0,3 | 0,2 | 2,27 | 5 | Tự làm | Hạn cứng tuân thủ: phải xong trước khi lên Mức 2, nên đẩy lên dù điểm không cao nhất |
| 6 | 3 | 2 | 0,8 | 1 | 0,6 | 0,3 | 0,8 | 2,09 | 6 | Mua | Việc chung, rủi ro bị nuốt 0,8: dùng tính năng tóm tắt có sẵn của mô hình nền thay vì tự xây |
| 7 | 4 | 3 | 0,5 | 3 | 0,4 | 0,3 | 0,5 | 1,01 | 7 | Chờ | Cần Mức 2 ổn định và sơ đồ phòng ban rõ; xem lại ngày 120 sau khi qua cổng Mức 1 |
| 8 | | | | | | | | | | | |
| 9 | | | | | | | | | | | |
| 10 | | | | | | | | | | | |

- Vì sao việc hạng 1 đứng đầu: Việc 3 (xây bộ đề 200 câu) đứng đầu vì Độ phủ 5 và Tác động 5 (nó mở khóa việc đo đúng/sai cho mọi việc khác) với Công sức chỉ 2, lại có Rủi ro bị nuốt thấp nhất (0,2) do đội tự kiểm soát hoàn toàn; chưa có bộ đề thì không việc AI nào chứng minh được là đạt cổng.
