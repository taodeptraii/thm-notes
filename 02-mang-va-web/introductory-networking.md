# Introductory Networking

- Path/level: Level 6
- Độ khó cảm nhận: vừa

## Room này dạy gì
Room giới thiệu hai mô hình nền tảng của mạng là OSI (7 tầng) và TCP/IP (4 tầng), cách dữ liệu được đóng gói khi truyền đi, rồi cho thực hành các công cụ mạng cơ bản: ping, traceroute, whois và dig.

## Khái niệm chính
- OSI model: mô hình 7 tầng (Application, Presentation, Session, Transport, Network, Data Link, Physical) để hiểu dữ liệu đi qua mạng theo từng bước. Nhớ bằng câu "Anxious Pale Shakespeare Treated Nervous Drunks Patiently".
- TCP/IP model: mô hình 4 tầng gọn hơn (Application, Transport, Internet, Network Interface), là cái mạng thực tế dùng.
- TCP và UDP: TCP đảm bảo gói tin đến đủ (tải file, mở web), UDP nhanh hơn nhưng có thể mất gói (xem video trực tiếp).
- Encapsulation / De-encapsulation: máy gửi thêm header ở mỗi tầng khi đi xuống, máy nhận bóc dần header khi đi lên. Tên dữ liệu đổi theo tầng: data, segment/datagram, packet, frame, bits.
- Three-way handshake: SYN, SYN/ACK, ACK. Ba bước để TCP thiết lập kết nối trước khi gửi dữ liệu.
- DNS: hệ thống dịch tên miền thành IP, hỏi lần lượt qua: file Hosts, cache, recursive server, root server, TLD server, authoritative server.
- TTL: thời gian (tính bằng giây) một bản ghi DNS được giữ trong cache trước khi phải hỏi lại.
- Hop: một chặng trung gian trên đường gói tin đi tới đích.
## Lệnh đã dùng
- `ping` <target>: kiểm tra có kết nối tới một máy hoặc website không, dùng ICMP. Còn dùng để biết IP của một tên miền. Các switch đã dùng: -i (đổi khoảng cách giữa các request), -4 (chỉ IPv4), -v (output chi tiết).
- `traceroute` <destination>: xem đường đi và các hop giữa máy mình và đích, dùng khi muốn biết kết nối bị chậm hoặc đứt ở chặng nào.
- `whois` <domain>: tra xem tên miền đăng ký cho ai, qua nhà đăng ký nào, ngày đăng ký và hết hạn, name server.
- `dig` <domain> @<dns-server>: truy vấn DNS thủ công, xem ANSWER SECTION để biết IP và TTL; dùng khi gỡ lỗi DNS.
- `man` <lệnh>: xem hướng dẫn và các switch của một lệnh (ví dụ man ping, man traceroute).

## Điều mình học được
- Mỗi tầng OSI có một nhiệm vụ riêng, và dữ liệu được đóng gói thêm header từng tầng rồi bóc ra ở máy nhận.
- TCP chắc chắn nhưng chậm hơn, UDP nhanh nhưng có thể mất gói, nên mỗi loại hợp với một tình huống.
- Gõ tên website thì phải qua cả một chuỗi truy vấn DNS mới ra được IP, và kết quả được cache theo TTL.
- Khi không nhớ switch của lệnh nào thì dùng man để tra, không cần đoán.

## Liên hệ thực tế
Người làm SOC dùng OSI để xác định sự cố hoặc tấn công nằm ở tầng nào, và dùng whois, dig để kiểm tra tên miền đáng ngờ trong email lừa đảo (đăng ký khi nào, ai đăng ký, trỏ về IP nào). Hiểu bắt tay 3 bước còn giúp nhận ra dấu hiệu tấn công SYN flood trong log.

## Chỗ mình bị kẹt và cách gỡ
Không có
