# Ngày 2 · Lab 2 · Phiên hội đồng dữ liệu

Nhóm 2 · ngày 2026-12-01 · ví dụ hư cấu ở CaseCo, hồ sơ đề xuất MKT-07.

## Phân vai

| Vai | Người giữ vai |
| --- | --- |
| Chủ tịch hội đồng (trưởng văn phòng governance) | mynameduyjob |
| Trưởng Marketing | buiquyanh9-ai |
| Trưởng khối Vận hành (owner dữ liệu chuyến đi) | emvuthosan |
| Steward dữ liệu chuyến đi | hoangngochieu10012000 |
| DPO (nhân sự bảo vệ dữ liệu cá nhân) | danh1126 |
| Trưởng Data Engineering (custodian) | LETHESHIYING |
| Quan sát viên | nguyenhung1901 |

## Ghi chép phiên họp

- **Chủ tịch** (mở phiên, đọc nghị trình và quy chế): Chốt quyết định trong vòng 15 phút. Chia sẻ dữ liệu ra ngoài do hội đồng quyết, việc sử dụng dữ liệu do owner quyết. Có vấn đề gì không quyết sẽ họp lại.
- **Trưởng Marketing** (trình bày hai phần của đề xuất): Gửi tin nhắn khuyến mại cho hành khách đi lặp lại, mục tiêu tăng 10% chuyến lặp lại trong quý đầu 2027. Nếu khách có chuyến đi sân bay 2 lần mỗi tháng, bán thông tin tên, số điện thoại cho bên bảo hiểm, giá 15k một khách
Duyệt trong hôm nay và triển khai từ 15/12.
- **Steward** (dữ liệu có dùng được không): Dữ liệu có dùng được, chỉ 7% số điện thoại sai định dạng.
Trường "đồng ý nhận khuyến mại" từ 3/2026  chỉ có 55% hành khách chấp nhận
Địa chỉ đầy đủ nhưng rủi ro về lộ thông tin cá nhân, đề nghị phụ trách thông tin cá nhân xem xét lại có khả thi không.
- **DPO** (căn cứ pháp lý cho từng phần): Phần B: 
2 căn cứ pháp lý: 
- Cấm mua bán dl cá nhân
- Dùng cho mục đích mới phải thông báo cho khách hàng
Khách hàng thường chỉ chấp nhận cho dùng để di chuyển, không chấp nhận mua bán chia sẻ
Phần A:
Phân tích thói quen di chuyển của khách dùng với mục đích mới rủi ro giống B
Đây cũng là thông tin nhạy cảm theo pháp luật.
- **Data Engineering** (phương án kỹ thuật): Chỉ liên quan về việc phân biệt khách hàng qua SMS.
Bất kỳ thông tin nào đều cần khách hàng đồng ý mới được dùng, công cụ dùng lọc thông tin mất khoảng 3 ngày
- **Owner (trưởng khối Vận hành)** (ý kiến của owner): Hỗ trợ marketing, data của mảng được giao
- **Cả hội đồng** (thảo luận; chủ tịch hỏi từng người): DPO chịu trách nhiệm pháp lý liên quan đến data
Marketing chịu trách nhiệm doanh số
Owner chịu trách nghiệm liên quan đến quyền hạn dữ liệu cá nhân

- **Chủ tịch chốt:** Phần A: Owner
Phần B: Hội đồng dữ liệu

## Hai quyết định

- Phần A: `capstone/quyet-dinh/0002-sms-khuyen-mai-theo-tuyen.md`, người ký: Trưởng khối Vận hành
- Phần B: `capstone/quyet-dinh/0003-chia-se-doi-tac-bao-hiem.md`, người ký: Chủ tịch hội đồng dữ liệu

## RACI 5 quyết định

| Quyết định | TGĐ | CT HĐ | TK VH | TK TC | MKT | Steward | DPO | DE |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Đổi hệ số cước theo tuyến | I | I | A | C | I | R |  | C |
| Đổi đơn vị tiền hoặc cách tổng hợp doanh thu theo kênh | I | I | C | A | C | R |  | C |
| Dùng số điện thoại hành khách cho SMS khuyến mãi |  | I | A |  | R | C | C | C |
| Chia sẻ dữ liệu chuyến đi cho đối tác bên ngoài | I | A | C |  | R | C | C | I |
| Mua công cụ catalog 2 tỷ đồng mỗi năm | A | R | I | C | I | I | I | C |

TGĐ tổng giám đốc · CT HĐ chủ tịch hội đồng dữ liệu · TK VH, TK TC trưởng khối Vận hành, Tài chính · MKT trưởng Marketing · Steward steward của mảng · DE trưởng Data Engineering.

## Phiếu chấm của quan sát viên

| Tiêu chí | Điểm | Ghi chú |
| --- | --- | --- |
| Tách đúng hai tầng | 2 | Phần A: Owner. Phần B: Hội đồng dữ liệu. Đúng quyết định của Chủ tịch. |
| Mỗi quyết định một người ký | 2 | Phần A: Trưởng khối Vận hành. Phần B: Chủ tịch hội đồng dữ liệu. |
| Căn cứ pháp lý cho Phần B | 2 | Đã viện dẫn Điều 7 khoản 6 về cấm mua bán dữ liệu cá nhân. |
| Điều kiện cho Phần A | 2 | Có 3 điều kiện kiểm tra được và ngày xem xét lại 31/03/2027. |
| RACI 5 quyết định | 2 | Cả 5 dòng đều có đúng một A và đúng người chịu trách nhiệm. |
| Tổng | 10/10 | |
