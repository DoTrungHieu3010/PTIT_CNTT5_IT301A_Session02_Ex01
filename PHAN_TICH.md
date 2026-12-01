# Phân tích lỗi: tra cứu đơn hàng theo mã

## 1. Các giá trị của i với danh sách 4 đơn; đơn không bao giờ được xét
các giá trị của i là: 0, 1, 2
đơn không bao giờ được xét là: DH1004
## 2. Bảng chạy tay lần tra DH0903
| Lượt | i | checked | Đơn đang xét | Ghi chú |
|---|---|---|---|---|
| 1 | 0 | 1 | DH0901 | không khớp mã checked + 1, i +1 |
| 2 | 1 | 1 | DH0902 | Gặp đúng đơn nên chạy lệnh continue và giữ nguyên phần còn lại |
| 3 | 1 | 1 | DH0902 | Vẫn ở trường hợp đã hủy nên chạy lệnh continue |

Vì sao vòng lặp không dừng: Do khi gặp đơn ở trạng thái đã hủy thì chạy lệnh continue nên đã không chạy i += 1 và khiến trở thành vòng lặp vô tận

## 3. Dòng lệnh bỏ qua i += 1 và cách viết lại thân vòng lặp
Dòng lệnh đó là:
```
 if orders[i]["status"] == "Đã hủy":
            continue
```
Cách viết lại: 
while i < len(orders):
        checked += 1
        if orders[i]["status"] != "Đã hủy" and orders[i]["code"] == code:
            return i, checked
        i += 1
    return None, checked

## 4. Đơn đã hủy có được cộng vào checked không
Không do dòng lệnh cộng checked ở bên dưới câu lệnh kiểm tra điều kiện

## 5. Tra mã DH0902 phải trả về gì
(none, 3)
đơn hàng có trạng thái đã hủy được coi như không tồn tại trong hệ thống tra cứu nên phải trả về vị trí là none

## 6. Số đơn đã xét trong trường hợp tốt nhất và xấu nhất
Trường hợp tốt nhất: Số đơn đã xét là 1
Trường hợp xấu nhất: Số đơn đã xét là n
Trường hợp xấu nhất xảy ra khi:
Đơn cần tìm nằm ở vị trí cuối cùng của danh sách 
Mã đơn cần tìm không tồn tại trong danh sách

## 7. Ba bộ dữ liệu thử

| Bộ | Dữ liệu | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|---|
| Mã có | orders = [{"code": "DH1001", "status": "Đang giao"}, {"code": "DH1002", "status": "Đã giao"}], code = "DH1002" | (1, 2) | (1, 2) |
| Mã không có | orders = [{"code": "DH1001", "status": "Đang giao"}, {"code": "DH1002", "status": "Đã giao"}], code = "DH9999" | (None, 2) | (None, 2) |
| Danh sách rỗng | orders = [], code = "DH1001" | (None, 0) | (None, 0) |
