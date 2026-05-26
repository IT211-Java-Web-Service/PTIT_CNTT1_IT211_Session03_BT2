# BTTH2: HTTP Message, Method và Status Code

## Mục Tiêu

Hiểu cấu trúc HTTP message, các method và status code.

---

## Câu 1: Thành Phần HTTP Request

**Các thành phần:**

| Thành phần | Giá trị |
|------------|---------|
| Method | POST |
| URL | /api/sanpham |
| HTTP Version | HTTP/1.1 |
| Headers | Host, Content-Type, Authorization, Content-Length |
| Body | `{"ten":"Laptop","gia":15000000,"tonkho":10}` |

**Ý nghĩa các Header:**

| Header | Ý nghĩa |
|--------|---------|
| `Host` | Xác định domain/server nhận request |
| `Content-Type` | Cho biết dữ liệu gửi lên có định dạng JSON |
| `Authorization` | Chứa thông tin xác thực Bearer Token |
| `Content-Length` | Kích thước dữ liệu body gửi lên |

---

## Câu 2: Thành Phần HTTP Response

**Các thành phần:**

| Thành phần | Giá trị |
|------------|---------|
| Status Line | HTTP/1.1 201 Created |
| Headers | Date, Content-Type, Location |
| Body | `{"id":101,"ten":"Laptop","gia":15000000,"tonkho":10}` |

**Ý nghĩa các Header Response:**

| Header | Ý nghĩa |
|--------|---------|
| `Date` | Thời gian server gửi response |
| `Content-Type` | Định dạng dữ liệu trả về là JSON |
| `Location` | URL của tài nguyên mới được tạo |

**Mã trạng thái 201 Created:**

- Thuộc nhóm: **2xx Success**
- Request đã được xử lý thành công
- Server đã tạo mới tài nguyên thành công

---

## Câu 3: Sản Phẩm Không Tồn Tại

Khi client gửi `GET /api/sanpham/999` nhưng sản phẩm không tồn tại, server trả về:

```
404 Not Found
```

- Thuộc nhóm lỗi phía client **(4xx)**
- Tài nguyên được yêu cầu không tồn tại trên server
- Sản phẩm ID = 999 không có trong hệ thống nên server không thể trả dữ liệu

---

## Câu 4: Lỗi Server Không Xác Định

Khi server gặp lỗi xử lý không xác định, mã trạng thái trả về là:

```
500 Internal Server Error
```

- Mã lỗi phổ biến nhất trong nhóm **5xx**
- Cho biết server gặp lỗi nội bộ khi xử lý request
- Nguyên nhân thường gặp: exception chưa xử lý, lỗi database, lỗi logic hệ thống, cấu hình sai
