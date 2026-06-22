# Các bước thực hiện trong trong chương trình 
- Bước 1: Yêu cầu đọc 6 bytes từ master
- Bước 2: Tính toán và kiểm tra CRC. CRC là tổng các dữ liệu truyền đi: [ADDRESS_ID] + [MODE_ID] + [INDEX] + [PWM] + [DIR]
- Bước 3: Chuyển đổi speedPWM sang speedPercent
    - PWM: kiểm tra nằm trong 0-255? Chuyển đổi thành 0-100% để phù hợp với thư viện SimpleMotor
- Bước 4: Hiển thị frame đã nhận được
- Bước 5: Điều khiển motor theo lệnh của Master
    - Index: Điều khiển motorA hay motorB
    - dir: 1 = quay thuan -> motorA_fw hoặc motorB_fw

### DC Motor
- Address: 0x40 = 64
- ModeId: 1
- Index: 0 (MA) va 1 (MB)
- PWM: 0 -> 255
- Dir: 1 (thuan) va 0 (nghich)
- [CHECKSUM_LOWBYTE] = [ADDRESS_ID] + [MODE_ID] + [INDEX] + [PWM] + [DIR]

# Cấu trúc chung của 1 thư viện
_Slave nên khai báo biến dạng cấu trúc như của master_

- Đã Phân tích thư viện Makerlabvn_SimpleMotor trong Google Sheet [Phân tích thư viện](https://docs.google.com/spreadsheets/d/1pauv_eXI9WxPK2DNi59jDcf7WH-pYOTJTPTRPNfatLw/edit?usp=sharing)
- Đã phân tích thư viện Makerlabvn_I2C_Motor_Drive trong [Issue 10](https://github.com/Khuuxuanngoc/Long_BaoCaoCongViec_I2C_Motor/issues/10)

# Ghi chú các bước trong lúc soạn thư viện 2026-06-23
1. Bài toán là gì? --> Đóng vai Slave để giao tiếp I2C với Master. Slave nhận 1-4 frame dài 6 byte từ Master lần lượt trong 1 thời điểm, Slave điều khiển 2 kênh Motor theo dữ liệu nhận từ các frame Master gửi.
2. Có những đối tượng nào trong chương trình? --> MKE Creator và PY32 L9110
3. Mỗi đối tượng lưu dữ liệu gì? -->

   a. Các chân sẽ sử dụng (MKE creator 6 pin và PY32 L9110 4 pin)
   
   b. Biến lưu thông tin của frame truyền nhận: địa chỉ, chế độ, kênh động cơ, pwm, dir, crc


4. Mỗi đối tượng làm được gì? --> 2 đối tượng thực hiện công việc giống nhau: cài đặt trạng thái, nhận frame dữ liệu từ master, xử lý thông tin từ frame, điều khiển động cơ
5. Các đối tượng liên hệ với nhau thế nào? --> 2 đối tượng độc lập với nhau. Mục đích tạo đối tượng để có thể tái sử dụng thư viện trên nhiều board slave khác nhau.
6. Phần nào có thể thay đổi trong tương lai? --> Cách cấu hình chân để sử dụng thư viện. Nhưng gán tên chân vào biến lưu dữ liệu thì thay đổi tùy theo chương trình thực tế. Thư viện chỉ thiết kế khung để người dùng nhập dữ liệu.
7. Có thật sự cần class không? --> Có vì đây là 2 class/ đối tượng cơ bản và phổ biến nhất. Viết thành thư viện để tạo khung và có thế sử dụng lại trên nhiều board tương thích.
