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

Nhánh điều khiển: Master -> I2C Slave -> Frame -> Motor Channel -> PWM

1. Bài toán là gì? --> Xây dựng thư viện cho một thiết bị I2C Slave có khả năng: 

    a. nhận từ 1 đến 4 frame, mỗi frame 6 byte;

    b. kiểm tra tính hợp lệ của frame;

    c. giải mã dữ liệu trong frame;

    d. điều khiển 2 kênh động cơ theo nội dung frame;

    e. có thể tái sử dụng trên nhiều board slave khác nhau.
2. Có những đối tượng nào trong chương trình? --> Frame, MotorChannel, I2CSlaveController, BoardConfig (setup)
3. Mỗi đối tượng lưu dữ liệu gì? -->

    a. Frame: dạng struct {addr, mode, motor, pwm, dir, crc}

    b. MotorChannel: pin1, pin2, PWMpin

    c. I2CSlaveController: slaveAddress, rxBuffer, frameQueue, motor1, motor2

    d. BoardConfig: I2C pins, PWM pins, GPIO pins
4. Mỗi đối tượng làm được gì? --> 

    a. Frame: parse() //tính lại CRC, isValid() //kiểm tra CRC nhận trùng với CRC tính lại không

    b. MotorChannel: setDirection(), setPWM(), stop()
    
    c. I2CSlaveController: begin(), receive(), decode(), execute()

    d. BoardConfig: initPins()
5. Các đối tượng liên hệ với nhau thế nào? --> 
```
I2CSlaveController
        |
        +---- MotorChannel motorA
        |
        +---- MotorChannel motorB
        |
        +---- Frame frames[4]
```
6. Phần nào có thể thay đổi trong tương lai? --> 
    
    a. Độ dài frame, số lượng frame
    
    b. Số lượng kênh motor 

    c. Giao thức sẽ sử dụng: UART, CAN, RS485

    d. Loại IC Driver sẽ sử dụng: L298/ TB6612/ DRV8833
7. Có thật sự cần class không? --> Có, vì bài toán có nhiều đối tượng phần mềm có trạng thái và hành vi riêng (Frame, MotorChannel, I2CSlaveController, BoardConfig). Việc đóng gói thành class giúp tách trách nhiệm, tái sử dụng trên nhiều board và dễ mở rộng khi thay đổi số frame, số motor hoặc loại driver.
