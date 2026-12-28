# Trả lời — IT104 Session 11 (N2: Nhà thi đấu cầu lông Lông Vũ)

## 1. Chiều cao phần đầu trang (`.site-header`)
- Ở `390 px`: `168 px` (đối chiếu theo đề; cần xác nhận lại trên Elements/Computed)
- Ở `768 px`: `113.6 px` (đối chiếu theo đề; 2 dòng do ba khối chưa đủ chỗ nằm gọn một hàng)
- Ở `1024 px`: `72 px` (đối chiếu theo đề; ba khối nằm một hàng)
- Ở `1280 px`: `[điền số đo thật từ Elements/Computed ở 1280 px]`

## 2. Bề rộng nhỏ nhất (từ 768 px kéo dần) để ba khối nằm gọn một hàng
- Giá trị đo: `[điền số px thật khi kéo dần từ 768 px trong chế độ thiết bị]`
- Giải thích: Ở `768 px`, `.site-header` đã bật `flex-direction: row` và `flex-wrap: wrap`, nhưng tổng bề rộng tối thiểu của `.site-name`, `.search-form` (ô nhập + nút + `gap`) và `.site-nav` lớn hơn `768 px` trừ `padding`. Vì vậy khối điều hướng bị đẩy xuống hàng thứ hai; chỉ khi kéo rộng tới ngưỡng đủ chứa cả ba khối thì chúng mới nằm chung một hàng.