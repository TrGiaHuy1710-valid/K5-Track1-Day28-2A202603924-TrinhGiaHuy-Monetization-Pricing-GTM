# Trạm 5 · Vì sao họ tin

## Ba câu người duyệt sẽ hỏi

1. **AI có bịa quyết định không?** Harbor Docs chỉ tạo bản nháp; người chủ trì phải rà tên, số liệu và quyết định trước khi chia sẻ. Có audit trail, đánh dấu phần không chắc và không tự động gửi nội dung nhạy cảm; lỗi được chuyển sang manual review.
2. **Dữ liệu họp có bị dùng để huấn luyện không?** Audio, transcript và note là dữ liệu khách hàng. Mặc định không dùng nội dung khách để train; phải xác nhận chính sách retention, mã hóa và quyền truy cập trong pilot. Nếu vendor chưa xác nhận bằng văn bản trước hạn, không mở rộng.
3. **Nếu công ty dừng dùng thì sao?** Cho export audio/transcript/summary ở định dạng chuẩn, trả dữ liệu trong 30 ngày và xóa sau khi khách xác nhận; ghi rõ trong hợp đồng/SLA.

## Bảng bằng chứng

| Bằng chứng | Trạng thái | Owner | Hạn | Cần có để qua cửa |
|---|---|---|---|---|
| Eval report Day21 | Chưa có | Trịnh Gia Huy | 29/12/2026 | ≥50 cuộc họp, accuracy và defect breakdown |
| Risk/responsibility Day22 | Chưa có | Trịnh Gia Huy | 27/12/2026 | RACI và quyền stop |
| Gates/laws Day23 | Chưa có | Trịnh Gia Huy | 30/12/2026 | Gate dữ liệu và điều kiện dừng |
| Unit economics Day24 + Excel hôm nay | Đã có | Trịnh Gia Huy | 15/12/2026 | Workbook cost/price/channel tự kiểm đạt |
| Operating dashboard Harbor Docs | Chưa có | Trịnh Gia Huy | 02/01/2027 | Dashboard active seats, jobs, containment |
| Báo cáo tháng cho buyer | Chưa có | Trịnh Gia Huy | 05/01/2027 | Mẫu báo cáo và chữ ký owner dữ liệu |

## Mẫu báo cáo tháng đầu (giá trị giả định để pilot)

| Chỉ số | Giá trị |
|---|---:|
| Active seats | 40 |
| Completed meetings | 286/tháng |
| Gross margin | 71,8% |
| Cost / completed job | 9.886đ |

Các số trên là giả định trong workbook, không phải số liệu khách hàng thật; pilot phải thay bằng log có timestamp.

### Ba câu người duyệt mua
1. AI có bịa không, nói sai với khách thì sao? Harbor Docs chỉ tạo bản nháp, người rà tên và số liệu trước khi chia sẻ; audit trail lưu phiên bản và lỗi chuyển sang manual review.
2. Dữ liệu ghi âm và transcript có bị dùng để huấn luyện không? Mặc định không dùng nội dung khách để train; retention, mã hóa và quyền truy cập phải được ghi bằng văn bản trong SLA.
3. Công ty ngừng hoạt động thì dữ liệu ở đâu, lấy lại thế nào? Khách export audio, transcript và summary định dạng chuẩn trong 30 ngày; sau khi xác nhận, vendor xóa dữ liệu theo SLA.

### Bộ bằng chứng
| Tài sản | Trả lời câu gì | Trạng thái | Nội dung cụ thể / owner và deadline |
|---|---|---|---|
| Báo cáo eval | Đúng bao nhiêu %, ca nào chuyển người | Chưa có | Trịnh Gia Huy, deadline 29/12/2026, cần ≥50 cuộc họp |
| Rủi ro và trách nhiệm | Ai chịu khi sai, quyền dừng ở đâu | Chưa có | Trịnh Gia Huy, deadline 27/12/2026, cần RACI |
| Chuỗi cổng, luật dừng | Sai thì rút lại thế nào | Chưa có | Trịnh Gia Huy, deadline 30/12/2026, cần gate dữ liệu |
| Kinh tế đơn vị | Có sống đủ lâu để phục vụ tôi không | Đã có | Workbook: cost/job 9.886đ, margin 71,8% |
| Operating dashboard | Biết đang tốt hay xấu không | Chưa có | Trịnh Gia Huy, deadline 02/01/2027 |
| Báo cáo cho người giữ tiền | Họ thấy giá trị bằng ngôn ngữ của họ | Chưa có | Trịnh Gia Huy, deadline 05/01/2027 |

### Báo cáo tháng
| Chỉ số | Giá trị | Vì sao người giữ tiền quan tâm |
|---|---:|---|
| Active seats | 40 | Biết mức sử dụng trả tiền |
| Completed meetings | 286 | Biết sản lượng đầu ra |
| Gross margin | 71,8% | Biết kênh có nuôi được không |
| Cost/job completed | 9.886đ | Biết hiệu quả vận hành |

+
## Bộ bằng chứng theo khung khóa học

| Tài sản | Trả lời câu gì | Trạng thái | Owner | Deadline |
|---|---|---|---|---|
| Báo cáo eval | Đúng bao nhiêu %, ca nào chuyển người | Chưa có | Trịnh Gia Huy | 29/12/2026 |
| Rủi ro và trách nhiệm | Ai chịu khi sai, quyền dừng ở đâu | Chưa có | Trịnh Gia Huy | 27/12/2026 |
| Chuỗi cổng, luật dừng | Sai thì rút lại thế nào | Chưa có | Trịnh Gia Huy | 30/12/2026 |
| Kinh tế đơn vị | Có sống đủ lâu để phục vụ không | Đã có: cost/job 9.886đ, margin 71,8% | Trịnh Gia Huy | 15/12/2026 |
| Operating dashboard | Biết đang tốt hay xấu không | Chưa có | Trịnh Gia Huy | 02/01/2027 |
| Báo cáo cho người giữ tiền | Thấy giá trị bằng ngôn ngữ của họ | Chưa có | Trịnh Gia Huy | 05/01/2027 |

## Báo cáo tháng cho người giữ tiền

- Active seats: **40** — cho biết mức sử dụng trả tiền.
- Completed meetings: **286/tháng** — cho biết sản lượng đầu ra.
- Gross margin: **71,8%** — cho biết mỗi tháng có nuôi được kênh bán không.
- Cost/job completed: **9.886đ** — cho biết hiệu quả vận hành.

