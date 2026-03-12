# Buggy PHP Lab

Project PHP mini cho sinh viên thực hành tìm lỗi và sửa lỗi.

## Mục tiêu bài tập

Sinh viên cần:

1. Chạy được project trong môi trường local.
2. Tìm tối thiểu 8 lỗi trong source code.
3. Phân loại mỗi lỗi vào 1 trong 2 nhóm:
   - `syntax`
   - `logic`
4. Sửa tất cả lỗi để các trang hoạt động đúng.

## Cách chạy

Yêu cầu:

- PHP 8.1 trở lên

Chạy built-in server:

```bash
php -S localhost:8000
```

Mở trình duyệt:

```text
http://localhost:8000
```

## Các trang cần kiểm tra

- `/` hoặc `/?page=dashboard`
- `/?page=orders`
- `/?page=checkout`
- `/?page=customers`
- `/?page=reports`
- `/?page=settings`

## Gợi ý

- Có cả lỗi khiến trang bị `parse error`.
- Có lỗi không làm crash trang, nhưng trả ra kết quả sai.
- Không cần database, dữ liệu mẫu nằm trong thư mục `data/`.
- Nên dùng `php -l <file>` để kiểm tra syntax từng file.

## Kết quả mong đợi

Sau khi sửa xong:

- Tất cả route đều mở được.
- Số liệu trên dashboard hợp lý.
- Danh sách đơn hàng hiển thị đúng.
- Tính toán checkout đúng logic.
- Báo cáo và cài đặt không còn lỗi syntax.

## Bug 1 - Syntax
- Dòng 3 $activeCustomers = [] trong trang customers thiếu dấu ";"
## Bug 2 - Syntax
- Dòng 15 thiếu dấu ")" sau foreach ($totalsByCategory as $category => $total trong trang report
## Bug 3 - Syntax
- Dòng 5 thiếu dấu "," sau 'Asia/Ho_Chi_Minh' trong trang settings
## Bug 4 - Logic
- Dòng 14 trong trang checkout phần trăm giảm phải là 0.1 không phải là 10
## Bug 5 - Logic
- Dòng 17 trong trang checkout VAT phải lấy giá tổng trừ đi giảm giá rồi mới được tính sửa thành $vat = ($subtotal - $discountValue) * 0.1;
## Bug 6 - Logic
- Dòng 16 trong trang checkout đơn hàng trên 50 mới được free ship sửa thành $shippingFee = $subtotal >= 50 ? 0 : 5;
## Bug 7 - Logic
- Dòng 19 trong trang dashboard vì tìm đơn hàng còn ít hàng nhất nên phải check bé hơn thay vì lớn hơn sửa thành if ($product['stock'] < 5)
## Bug 8 - Logic
- Dòng 12 trong trang orders vì làm newest frist thì phải lấy các đơn hàng theo thứ tự giảm dần sửa thành return $right['id'] <=> $left['id'];
## Bug 9 - Logic
- Dòng 12 trong trang dashboard lợi nhuận phải tính thêm tiền chứ không tính chỉ có số lượng sửa thành $totalRevenue += $item['qty'] * $products[$item['sku']]['price'];