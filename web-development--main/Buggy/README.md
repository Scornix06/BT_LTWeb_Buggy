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

REPORT
- Lỗi syntax:
   + `/?page=settings` dòng 5, thiếu dấu ","
   + `/?page=customers` dòng 3, thiếu dấu ";"
   + `/?page=reports` dòng 15, thiếu dấu ")" sau chữ total
- Lỗi logic:
   + `/?page=checkout` dòng 15, mình đang tính giá trị giảm giá nên phải chia 100 ($subtotal * $discountPercent=>$subtotal * ($discountPercent / 100))
   + `/?page=checkout` dòng 16, 50 ? 5 : 0 phải đổi thành 50 ? 0 : 5 vì đơn hàng trên 50 thì freeship
   + `/?page=orders` dòng 11, 12, mới nhất lên đầu nên phải là return $right['id'] <=> $left['id']
   + `/?page=orders` dòng 6 vì là pendingOnly(chỉ cần pending) nên ta sửa điều kiện completed=>pending
   + `/?page=dashboard` dòng 19, điều kiện ngược, mục đích là lọc những món có tồn kho từ 5 trở xuống
   +  `/?page=dashboard` $totalRevenue += ($item['qty']*$item['price']) => $totalRevenue += ($item['qty']*$item['price']); vì cái trước là tổng số lượng hàng đã bán trong khi ta cần tổng doanh thus
