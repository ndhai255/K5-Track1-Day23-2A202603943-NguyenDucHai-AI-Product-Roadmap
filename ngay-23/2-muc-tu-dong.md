# 3 · Các mức tự động và cổng đánh giá

> Điền theo [Nhiệm vụ 3](../docs/06-nhiem-vu-3-muc-tu-dong.md). Mức được định nghĩa theo **người làm gì**, không theo độ "thông minh" của AI. Cổng đánh giá đủ 4 phần: **chỉ số, ngưỡng, cỡ mẫu, người xác nhận**.

## A · Bốn mức tự động của sản phẩm

Cột "% việc có người duyệt" ghi số phần trăm, ví dụ `25%`. Mức 0 là điểm xuất phát nên không cần cổng.

Việc chính được chọn để thiết kế 4 mức: **Trả lời câu hỏi chính sách và quy trình nội bộ có trích nguồn** (việc 1–2, hạng cao nhất trong nhóm việc AI trực tiếp làm). "Việc" = một câu hỏi được trả lời.

| Mức | AI làm gì | Người làm gì | Cổng để lên mức này | Điều kiện cần: dữ liệu, hạ tầng, tuân thủ, con người | % việc có người duyệt | Ai duyệt |
|---|---|---|---|---|---|---|
| Mức 0 · Gợi ý | Soạn sẵn câu trả lời kèm trích dẫn tài liệu, không tự gửi | Đọc, sửa và quyết định gửi mọi câu trả lời | Không cần: điểm xuất phát | Dữ liệu: kho tài liệu đã gom. Hạ tầng: nhật ký từng lượt hỏi–đáp. Tuân thủ: báo nhân viên đang trao đổi với AI (Luật TTNT, Điều 11). Con người: nhân viên hành chính trực đọc | 100% | Nhân viên hành chính |
| Mức 1 · Hỗ trợ có duyệt | Tự gửi câu trả lời cho nhóm câu hỏi dễ đã qua cổng, kèm trích dẫn; chuyển người khi không chắc | Duyệt mẫu 25% và mọi ca AI báo không chắc | Tỷ lệ nhân viên hành chính phải sửa < 15% trên ≥ 500 hội thoại và sai dẫn chiếu tài liệu = 0; trưởng nhóm sản phẩm xác nhận, ghi ngày và bộ đề đã dùng | Dữ liệu: kho tài liệu đã làm sạch (việc 4) + bộ đề 200 câu (việc 3). Hạ tầng: hàng chờ duyệt, lưu vết. Tuân thủ: Điều 11. Con người: nhân viên hành chính duyệt | 25% | Nhân viên hành chính, trưởng nhóm sản phẩm ký cổng |
| Mức 2 · Tự động một phần | Tự xử lý 3 nhóm câu hỏi (nhân sự, quy trình, CNTT), tự chuyển người khi không chắc | Xử lý ca chuyển lên; kiểm tra ngẫu nhiên 10% | Tỷ lệ trả lời đúng ≥ 97% trên ≥ 500 ca của bộ đề và tỷ lệ chuyển đúng ≥ 90%; trưởng phòng vận hành xác nhận | Dữ liệu: bộ đề mở rộng 500 ca. Hạ tầng: bảng giám sát theo thời gian thực. Tuân thủ: phân loại rủi ro Điều 9 (việc 5) đã xong. Con người: người trực ca chuyển lên | 10% | Trưởng phòng vận hành |
| Mức 3 · Tự động có giám sát | Tự trả lời trọn trong phạm vi đã duyệt, tự điền sẵn biểu mẫu quy trình đơn giản | Theo dõi bảng số liệu, xử lý ngoại lệ, có quyền dừng hệ thống | Tỷ lệ đúng ≥ 99% và 0 lỗi nghiêm trọng trên ≥ 1.000 ca (lỗi thật < 0,3%); so sánh với nhóm không dùng; chủ sản phẩm xác nhận | Dữ liệu: dữ liệu tự cập nhật. Hạ tầng: cài sẵn ca lỗi để đo thiên lệch tự động. Tuân thủ: quy trình pháp lý cho hành động tự động. Con người: kế hoạch giữ kỹ năng người duyệt | 5% | Chủ sản phẩm |

## B · Số đầu vào để tính chi phí mỗi việc

Ghi số, đơn vị đồng (hoặc đổi tất cả sang cùng một đơn vị). Viết `80.000`, `80k` hoặc `80 nghìn`; đừng viết `80` khi ý là 80 nghìn. "Việc" là một đơn vị công việc AI xử lý, ví dụ một hội thoại, một hồ sơ.

- Chi phí mô hình mỗi việc: 500
- Chi phí hạ tầng, công cụ khác mỗi việc: 300
- Số phút mỗi lần duyệt: 3
- Chi phí một giờ của người duyệt: 100.000
- Doanh thu hoặc giá trị mỗi việc: 10.000
- Nguồn các số trên: Ước lượng của nhóm, chưa có file CS9. Chi phí mô hình và hạ tầng ước theo đơn giá gọi API và máy chủ cho một lượt hỏi–đáp có trích nguồn. Sản phẩm nội bộ không có doanh thu: giá trị mỗi việc = 6 phút nhân viên tự phục vụ thay vì chờ hỏi HR ÷ 60 × 100.000 đồng/giờ ≈ 10.000 đồng. Để mức tự tin thấp cho tới khi có CS9.

## C · Chi phí mỗi việc và biên lợi nhuận theo mức

Để trống: chạy `python3 scripts/tinh_diem.py --ghi`. Công thức: chi phí = mô hình + hạ tầng + % duyệt × (phút ÷ 60 × chi phí giờ); biên = 1 − chi phí ÷ doanh thu.

| Mức | % duyệt | Chi phí mỗi việc | Biên lợi nhuận |
|---|---|---|---|
| Mức 0 | 100% | 5.800 | 42% |
| Mức 1 | 25% | 2.050 | 80% |
| Mức 2 | 10% | 1.300 | 87% |
| Mức 3 | 5% | 1.050 | 90% |

- Kết luận từ bảng C: Nhóm cần biên ≥ 60%. Mức 0 chỉ đạt 42% vì mỗi câu trả lời đều phải có người duyệt (5.800 đồng/việc), nên Mức 0 phải ngắn và chỉ chạy ở 1–2 phòng ban. Biên ≥ 60% đạt từ Mức 1 trở lên (80%), và Mức 2 (87%) là đích vận hành bền vững. Vì là ước lượng, số tuyệt đối sẽ được chốt lại khi có CS9; nhưng trình tự "Mức 0 lỗ công duyệt → Mức 1–2 có lãi" không đổi.
