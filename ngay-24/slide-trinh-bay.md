# Ba slide trình bày · Nhiệm vụ 5

Tự viết bằng lời của bạn, kể cả khi nhóm chiếu chung một bộ slide: trên lớp ai cũng có thể bị bốc thăm trình bày. Mọi số lấy từ file Excel của bạn; chạy `python3 scripts/tom_tat.py` (Windows: `py scripts/tom_tat.py`) để xem số. Cách viết: [docs/08](../docs/08-nhiem-vu-5-trinh-bay-va-nop.md).

## Slide 1 · Kết luận

**Đề xuất Thử nghiệm nhỏ: 6 văn phòng kế toán trong 3 tháng, giá gói kết hợp 1,99 triệu/tháng gồm 1.000 hoá đơn, vượt hạn mức 2.200 đồng/hoá đơn (giá sàn 2.113 đồng), vì kịch bản cơ sở có NPV 24 tháng +935 triệu nhưng kịch bản xấu hết tiền ở tháng 7.**

- Chỉ mở rộng khi doanh thu bình quân đạt từ 3,97 triệu/khách/tháng.
- Nếu kịch bản xấu xảy ra, từ tháng 4 hoãn tuyển và thu hẹp đội để giảm chi phí cố định 200 triệu/tháng.


## Slide 2 · Bằng chứng

Số của kịch bản cơ sở, trừ dòng ghi "xấu". Giữ nguyên chữ ở cột "Con số" để script đối chiếu được.

| Con số | Giá trị | Ở đâu trong file |
|---|---|---|
| Chi phí mỗi việc | 704 đ | Sheet 1, B24 |
| Biên lợi nhuận gộp | 68,8% | Sheet 4, C7 |
| LTV ÷ CAC | 10,1 | Sheet 4, C11 |
| LTV ÷ CAC, kịch bản xấu | 2,6 | Sheet 4, D11 |
| Hoàn vốn CAC (tháng) | 3,3 | Sheet 4, C12 |
| Hoàn vốn CAC (tháng), kịch bản xấu | 8,0 | Sheet 4, D12 |
| NPV 24 tháng | +935,5 triệu | Sheet 5, C44 |
| NPV 24 tháng, kịch bản xấu | −5.001,5 triệu | Sheet 5, D44 |
| Tháng hết tiền, kịch bản xấu | 7 | Sheet 5, D47 |

## Slide 3 · Rủi ro

**Biến nguy hiểm nhất: doanh thu bình quân mỗi khách.** Giảm 20% thì NPV từ +935 xuống −1.965 triệu; chỉ giảm 6,5% (còn 3,71 triệu) là về hoà vốn. Dễ giảm vì khách dùng nhiều chiếm 64,9% doanh thu, mất vài khách lớn là kéo tụt trung bình.

**Luật xử lý:** NẾU doanh thu bình quân dưới 3,71 triệu/khách/tháng, TRONG 2 tháng liên tiếp trên ít nhất 4 trong 6 văn phòng thử nghiệm, THÌ dừng mở rộng và thiết kế lại hạn mức, phí vượt của gói. KHÔNG THÌ không hạ phí vượt hạn mức xuống dưới giá sàn 2.113 đồng để giữ văn phòng lớn.

**Mức cảnh báo theo dõi:** doanh thu bình quân tối thiểu 3,71 triệu (mức "nguy"), biên gộp tối thiểu 62,3%, chi phí có khách tối đa 11,1 triệu, chi phí cố định tối đa 245 triệu/tháng. Trưởng nhóm sản phẩm xem mỗi tháng.


## Link slide của nhóm (nếu có)

<!-- Dán link Google Slides / Canva / PDF ở chế độ ai có link cũng xem được. Không có thì để trống. -->
