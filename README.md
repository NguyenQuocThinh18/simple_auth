# a ,imple_auth

## Cách chạy ứng dụng

Chạy lệnh sau trong terminal để khởi động server:

node basic_auth.js
![alt text](public/images/image.png)
## Hướng dẫn kiểm tra API bằng POSTMAN

### Các API công khai

- **GET** `http://localhost:3000/`
![alt text](public/images/image1.png)

- **GET** `http://localhost:3000/public`
![alt text](public/images/image3.png)
### API bảo vệ

- **GET** `http://localhost:3000/secure`
![alt text](public/images/image4.png)
#### Cách thêm trường Authorization

Vào **Authorization** của POSTMAN:
- Type: Basic Auth
- Username: `admin`
- Password: `12345`
![alt text](public/images/image5.png)

--------------------
# b,cookie_auth

## Cách chạy ứng dụng

Chạy lệnh sau trong terminal để khởi động server:

node cookie_auth.js
![alt text](public/images/image6.png)
## Hướng dẫn kiểm tra API bằng POSTMAN

### 1. Đăng nhập và nhận cookie

- **POST** `http://localhost:3001/login`
- Body (JSON):
  ```json
  {
    "username": "admin",
    "password": "12345"
  }
  ```
![alt text](public/images/image7.png)
![alt text](public/images/image9.png)
Sau khi đăng nhập thành công, server sẽ trả về cookie `auth_cookie_token`.  
**Trong POSTMAN:**  
- Vào tab **Cookies** để xem cookie nhận được từ server.
![alt text](public/images/image8.png)
---

### 2. Kiểm tra thông tin người dùng (yêu cầu cookie)

- **GET** `http://localhost:3001/profile`
![alt text](image.png)
POSTMAN sẽ tự động gửi cookie nếu đã đăng nhập thành công.
![alt text](public/images/image10.png)
---

### 3. Đăng xuất

- **POST** `http://localhost:3001/logout`
![alt text](public/images/image11.png)
---

## Lưu ý

- Để xem cookie trong POSTMAN, sau khi gửi request đăng nhập, nhấn vào biểu tượng **Cookies** ở góc phải của cửa sổ POSTMAN để kiểm tra cookie đã nhận.
- Cookie sẽ được gửi tự động trong các request tiếp theo nếu bạn không xóa hoặc thay đổi nó.

---

## File mã nguồn

Xem file `cookie_auth.js` để biết chi tiết cách triển khai.
