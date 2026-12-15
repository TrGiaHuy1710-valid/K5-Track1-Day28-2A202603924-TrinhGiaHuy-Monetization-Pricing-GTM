# Trạm 3 · Chi phí và giá

## Kết quả từ Excel

| Chỉ số | Kết quả |
|---|---:|
| Chi phí / job hoàn thành | 9.886đ |
| Giá sàn / job | 29.658đ |
| Giá sàn / seat / tháng | 211.755đ |
| Giá trần / tháng | 47.040.000đ |
| Giá trần / seat / tháng | 1.176.000đ |
| Giá bán đề xuất | 250.000đ/seat/tháng |
| Biên lãi gộp | 71,8% |
| Ngưỡng sống còn | 28,2 seat hoạt động |

## Giả định và phép tính

- 336 job thử/tháng, containment 85%, nên có 285,6 (xấp xỉ 286) job hoàn thành.
- Tổng chi phí tháng là 2.823.396đ; chi phí AI khác là 0,1325 USD/job, retry 5%, hạ tầng 400.000đ và QA 200.000đ.
- Chi phí được chia cho job hoàn thành, không chia cho job thử. Giá bán 250.000đ × 40 seat = 10.000.000đ doanh thu; lợi nhuận gộp = 7.176.604đ.
- HITL chọn biến thể B: vendor nhận phần escalation, gồm 6 phút chuyển việc/job khi cần; người duyệt vẫn kiểm tra tên, số liệu và nội dung nhạy cảm.
- Giá trần lấy theo 50–70% giá trị nhân công (336 cuộc họp × 1 giờ × 200.000đ/giờ = 67.200.000đ/tháng), nên khoảng 33,6–47,04 triệu; giá đề xuất nằm trong vùng này.
- Với 40 seat hiện tại và ngưỡng 28,2 seat, còn đệm 11,8 seat. Nếu active seat xuống dưới 28,2, phải tăng usage/giá hoặc dừng mở rộng.

+
## Sáu con số

| Chỉ số | Giá trị |
|---|---:|
| Chi phí mỗi job (chia cho job hoàn thành) | 9.886đ |
| Giá sàn (3 ×) | 29.658đ/job; 211.755đ/seat/tháng |
| Giá trần (cách bạn chọn) | 47.040.000đ/tháng; 1.176.000đ/seat |
| Giá bán đề xuất | 250.000đ/seat/tháng |
| Biên lãi gộp | 71,8% |
| Ngưỡng sống còn | containment ≥ 70,5% (eval hiện tại: 85%) |
| Eval hiện tại | 40 active seat |

**Biến thể HITL — Chọn: B.** Harbor Docs bán dịch vụ trọn gói nên vendor nhận escalation; 6 phút chuyển việc/job được đưa vào chi phí.  
**Giá trần:** chọn cách theo nhân công vì khách dễ tự kiểm nhất bằng giờ công 67,2 triệu/tháng.  
**Ngưỡng sống còn:** eval hiện tại 85% cao hơn ngưỡng containment 70,5%; 40 seat cũng cao hơn ngưỡng 28,2 seat, còn đệm 11,8 seat.

## Biến thể HITL
Chọn: B
Lý do (một câu): Harbor Docs bán dịch vụ trọn gói nên vendor nhận escalation và phải tính 6 phút chuyển việc vào chi phí.

## Giá trần
Lý do chọn: Chọn cách theo nhân công vì khách dễ tự kiểm nhất bằng giờ công 67,2 triệu đồng mỗi tháng.

## Ngưỡng sống còn
Một câu: Ngưỡng sống còn là 28,2 seat, trong khi eval hiện tại là 40 seat hoạt động và containment 85%, nên còn đệm 11,8 seat.

