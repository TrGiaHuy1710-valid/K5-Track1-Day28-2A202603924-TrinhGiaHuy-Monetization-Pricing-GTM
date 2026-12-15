# Trạm 1 · Ai trả tiền (ô 1)

## Hai câu định vị

| Kiểu | Câu định vị | Túi tiền (phần mềm / nhân sự / vận hành) | Ai duyệt chi | Khách đem bạn ra so với |
|---|---|---|---|---|
| Câu A · công cụ, nền tảng | Harbor Docs là nền tảng AI ghi biên bản và tóm tắt cuộc họp cho doanh nghiệp. | Ngân sách phần mềm/IT | Trưởng phòng vận hành hoặc IT, sau khi phòng mua hàng duyệt | Otter.ai, Fireflies.ai hoặc nhân viên tự ghi chú |
| Câu B · nhận một phần việc đang có người làm | Harbor Docs nhận phần ghi biên bản cuộc họp: tạo bản nháp, tóm tắt quyết định và gửi cho nhóm sau cuộc họp. | Chi phí nhân sự ghi chép và rà biên bản | Trưởng phòng vận hành hoặc trưởng bộ phận sử dụng | Nhân viên ghi chú thủ công, trợ lý hành chính |

## Câu được chọn

- Chọn: **B**
- Lý do theo túi tiền: Chọn B vì khách đang trả bằng giờ công của người ghi biên bản; mức giá 250.000đ/ghế/tháng có thể so với chi phí họp và thời gian ghi chép, thay vì bắt người duyệt mua thêm một nền tảng AI chung khó quy trách nhiệm.
- Túi tiền được chọn: **nhân sự**, cụ thể là giờ công ghi chép và rà biên bản; người duyệt có thể đối chiếu thêm với ngân sách phần mềm vận hành.

## Lần ngược 4 bước

| Bước | Câu trả lời |
|---|---|
| 1. Việc nào | Ghi biên bản, tóm tắt quyết định và việc cần làm sau cuộc họp. |
| 2. Hôm nay ai làm | Trợ lý hành chính, thư ký cuộc họp hoặc chính nhân viên tham dự; trưởng nhóm thường rà trước khi chia sẻ. |
| 3. Đang tốn bao nhiêu (tiền, giờ công, khách mất) | Giả định tính giá: 336 cuộc họp/tháng × 1 giờ ghi chép × 200.000đ/giờ = 67.200.000đ giá trị nhân công/tháng cho một khách 40 ghế. Sẽ xác minh bằng timestamp và phỏng vấn 5 khách pilot. |
| 4. Ai duyệt khoản đó | Trưởng phòng vận hành là người đề xuất; trưởng phòng IT/phòng mua hàng duyệt ngân sách phần mềm và hợp đồng năm. |

## Phạm vi: nói thật

| Việc người đang làm | Sản phẩm nhận / Vẫn để người | Ghi chú |
|---|---|---|
| Ghi âm/chuyển lời nói thành transcript | **Sản phẩm nhận** | Harbor Docs xử lý và trả transcript/tóm tắt nháp. |
| Tóm tắt quyết định, action item và người phụ trách | **Sản phẩm nhận** | AI tạo bản nháp theo mẫu; người dùng có thể sửa. |
| Kiểm tra tên người, số liệu, quyết định nhạy cảm và bấm chia sẻ | **Vẫn để người** | Người chủ trì hoặc trợ lý chịu trách nhiệm cuối. |
| Quyết định lưu trữ, quyền xem và xử lý nội dung nhạy cảm | **Vẫn để người** | IT/owner dữ liệu phê duyệt chính sách. |

## Định nghĩa một job

- Một job là: **một cuộc họp đã kết thúc và Harbor Docs tạo được bản biên bản/tóm tắt có thể mở hoặc chia sẻ cho nhóm trong vòng 24 giờ.**

| Phép kiểm | Trả lời |
|---|---|
| Khách có coi đó là giá trị không (không phải “một lần gọi API”)? | Có; khách nhận được biên bản dùng cho giao việc và truy lại quyết định. |
| Đếm tự động được không? Đếm bằng gì? | Có; đếm trạng thái `Completed` khi biên bản được mở hoặc chia sẻ, loại job lỗi và bản test. |
| Viết thành câu chặt được không? | Có; một job chỉ tính một cuộc họp hoàn tất, có đầu ra và timestamp mở/chia sẻ. |
