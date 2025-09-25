# simple_auth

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
