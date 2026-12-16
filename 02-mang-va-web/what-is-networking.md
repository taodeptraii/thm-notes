# What is Networking?

- Path/level: Level 6
- Độ khó cảm nhận: vừa

## Room này dạy gì
Giới thiệu nền tảng của mạng máy tính: mạng là gì, Internet được hình thành ra sao, cách các thiết bị nhận diện nhau bằng IP và MAC address, và cách kiểm tra kết nối bằng lệnh ping.

## Khái niệm chính
- **Network**: mạng, tập hợp các thiết bị được kết nối
- **Internet**: mạng khổng lồ gồm nhiều mạng nhỏ
- **ARPANET**: mạng tiền thân của Internet
- **WWW (World Wide Web)**: hệ thống web do Tim Berners-Lee tạo ra (1989)
- **Private / Public network**: mạng riêng / mạng công cộng
- **IP address**: địa chỉ định danh trên mạng, IPv4 gồm 4 octet
- **Octet**: mỗi nhóm số (0-255) trong địa chỉ IPv4
- **Private IP / Public IP**: IP nội bộ / IP trên Internet
- **ISP (Internet Service Provider)**: nhà cung cấp dịch vụ Internet
- **IPv4 / IPv6**: hai phiên bản của giao thức địa chỉ IP
- **MAC address**: địa chỉ vật lý do nhà sản xuất gán cho card mạng, 12 ký tự hex
- **Hexadecimal**: hệ cơ số 16
- **MAC spoofing**: giả mạo địa chỉ MAC, vì MAC dù được gán sẵn nhưng phần mềm vẫn đổi được
- **Firewall**: tường lửa lọc lưu lượng mạng
- **ICMP**: giao thức mà `ping` dùng
- **Packet loss**: tỷ lệ gói tin bị mất

## Lệnh đã dùng
- `ping`: gửi gói tin tới một địa chỉ để kiểm tra thiết bị đó có phản hồi không, và đo gói tin có bị mất không

## Điều mình học được
- IP là địa chỉ trên mạng, có thể đổi khi chuyển mạng; MAC gắn với card mạng của thiết bị
- Private IP dùng trong mạng nội bộ, Public IP là địa chỉ ra ngoài Internet
- `ping` giúp kiểm tra kết nối và phát hiện mất gói tin

## Liên hệ thực tế
Người làm SOC đọc log và cảnh báo toàn bằng IP và MAC, nên phải hiểu IP private/public mới biết một kết nối là nội bộ hay đến từ Internet, và hiểu MAC spoofing mới biết vì sao không được coi "đúng MAC" là "đúng người": kẻ tấn công chỉ cần giả MAC của admin là qua mặt được firewall cấu hình yếu. Còn ping là bước đầu tiên để kiểm tra một thiết bị có còn kết nối hay đã bị cô lập khi xử lý sự cố.

## Chỗ mình bị kẹt và cách gỡ
Không có
