# SOC Fundamentals

- Path/level: Level 1
- Độ khó cảm nhận: vừa

## Room này dạy gì
Giới thiệu nhiệm vụ cốt lõi của SOC và ba trụ cột tạo nên nó: con người, quy trình và công nghệ, cùng vai trò của từng trụ cột.

## Khái niệm chính
- **SOC (Security Operations Center)**: bộ phận chuyên trách với đội ngũ bảo mật giám sát liên tục 24/7 mạng và tài nguyên của tổ chức, nhằm phát hiện hoạt động đáng ngờ và ngăn thiệt hại
- **CISO (Chief Information Security Officer)**: Giám đốc An toàn Thông tin, người chịu trách nhiệm cao nhất về bảo mật thông tin của cả tổ chức
- **SIEM (Security Information and Event Management)**: hệ thống thu thập log từ nhiều nguồn về một chỗ, phân tích và cảnh báo khi có dấu hiệu bất thường
- **EDR (Endpoint Detection and Response)**: phần mềm cài trên máy người dùng và máy chủ để theo dõi hành vi đáng ngờ, và hỗ trợ xử lý khi có sự cố

## Điều mình học được
- SOC có hai nhiệm vụ cốt lõi: **Detect** (phát hiện) và **Respond** (phản ứng)
- Ba trụ cột của SOC: **People**, **Process**, **Technology**

### People: các vai trò trong SOC
Thứ bậc từ trên xuống: CISO → SOC Manager → các vị trí còn lại.
- **SOC Analyst Level 1**: người phản ứng đầu tiên với mọi cảnh báo, làm triage cơ bản để xác định cảnh báo có độc hại không, rồi báo cáo qua đúng kênh
- **SOC Analyst Level 2**: điều tra sâu những cảnh báo L1 chuyển lên, đối chiếu dữ liệu từ nhiều nguồn
- **SOC Analyst Level 3**: chuyên gia giàu kinh nghiệm, chủ động săn tìm dấu hiệu đe dọa và hỗ trợ ứng phó sự cố nghiêm trọng (ngăn chặn, loại bỏ, khôi phục)
- **Security Engineer**: triển khai, cấu hình các giải pháp bảo mật và đảm bảo chúng chạy ổn định
- **Detection Engineer**: viết luật phát hiện (detection rules) cho các giải pháp bảo mật, L2 và L3 đôi khi kiêm nhiệm
- **SOC Manager**: quản lý quy trình của đội, hỗ trợ đội và cập nhật tình hình bảo mật cho CISO

### Process: quy trình xử lý cảnh báo
1. **Alert Triage**: trả lời 5W (Who, What, Where, When, Why) để xác định mức độ nghiêm trọng và thứ tự ưu tiên
2. **Reporting**: cảnh báo có hại được chuyển (escalate) lên analyst cấp cao hơn dưới dạng ticket, kèm đủ 5W và ảnh chụp màn hình làm bằng chứng
- Sự cố nghiêm trọng còn có thêm **Incident Response** và **Forensics** (phân tích artifact để tìm nguyên nhân gốc)

### Technology: công cụ ngoài SIEM và EDR
- **Firewall**: rào chắn giữa mạng nội bộ và Internet, giám sát lưu lượng vào/ra, chặn traffic trái phép
- **Antivirus**: phát hiện và loại bỏ phần mềm độc hại
- **EPP (Endpoint Protection Platform)**: nền tảng bảo vệ máy đầu cuối, gom các công cụ phòng ngừa như antivirus
- **IDS/IPS**: hệ thống phát hiện (IDS) / ngăn chặn (IPS) xâm nhập
- **XDR (Extended Detection and Response)**: mở rộng EDR ra nhiều nguồn hơn như mạng, email, đám mây
- **SOAR (Security Orchestration, Automation and Response)**: tự động hóa các bước xử lý sự cố

## Liên hệ thực tế
Một cảnh báo từ SIEM thường đi qua các bước: SIEM khớp luật (do Detection Engineer viết) và phát cảnh báo → L1 triage bằng 5W → nếu có hại thì tạo ticket escalate lên L2/L3 kèm bằng chứng → L2/L3 điều tra, ngăn chặn và khôi phục; người làm SOC mỗi ngày chủ yếu lặp lại vòng này để tách cảnh báo thật ra khỏi hàng loạt cảnh báo giả.

## Chỗ mình bị kẹt và cách gỡ
Không có
