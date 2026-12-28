# Trả lời — IT104 Session 11 (N2: Nhà thi đấu cầu lông Lông Vũ)

## 1. Chiều cao phần đầu trang (`.site-header`)
- Ở `390 px`: `167.2 px` (đo từ Computed của `header.site-header`)[cite: 23].
- Ở `768 px`: `112.8 px` (đo từ Computed của `header.site-header`, ba khối chưa đủ chỗ nằm gọn một hàng)[cite: 20].
- Ở `1024 px`: `71.2 px` (đo từ Computed của `header.site-header`, ba khối nằm một hàng)[cite: 21].
- Ở `1280 px`: `71.2 px` (đo từ Computed của `header.site-header`, ba khối nằm một hàng)[cite: 22].

## 2. Bề rộng nhỏ nhất (từ 768 px kéo dần) để ba khối nằm gọn một hàng
- Giá trị đo: khoảng `800 px` (theo nhận xét đối chiếu của giảng viên; bạn chưa gửi ảnh chụp lúc dừng kéo ở đúng ngưỡng `px` trên thanh Responsive).
- Giải thích: Ở `768 px`, `.site-header` áp dụng `flex-direction: row` và `flex-wrap: wrap`, nhưng tổng bề rộng tối thiểu của `.site-name`, `.search-form` (nhãn, ô nhập, nút, `gap`) và `.site-nav` lớn hơn bề rộng khả dụng trừ `padding` ở `768 px`, nên khối điều hướng bị xuống hàng; chỉ khi kéo rộng tới ngưỡng trên mới đủ chỗ cho cả ba khối nằm chung một hàng[cite: 20].