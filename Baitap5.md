                BÀI TẬP 5
Bối cảnh và ý đồ thiết kế quy trình 2 bước:
- Bước 1: Xây dựng Prompt để yêu cầu AI sinh mã nguồn xử lý nghiệp vụ theo quy tắc đã yêu cầu:
    + Xây dựng - Vai trò cho AI đặt AI vào vị trí của 1 Fullstack Developer 
    + Bối cảnh: Đang tham gia phát triển hệ thống bán vé xe khách trực tuyến "GreenBus", với nhiệm vụ được giao là
      ```tính năng Kiểm tra tính hợp lệ của mã số vé (Ticket Code) nhập từ phía người dùng.```
    
  ```
    Quy tắc nghiệp vụ của Mã vé hợp lệ:
    Mã vé bắt buộc phải bắt đầu bằng tiền tố "BUS-".
    Tiếp theo là mã viết tắt của tỉnh/thành phố gồm đúng 2 ký tự chữ in hoa (Ví dụ: "HN" - Hà Nội, "SG" - Sài Gòn, "DN" - Đà Nẵng).
    Tiếp theo là dấu gạch ngang "-" và 6 chữ số biểu diễn ngày đi xe theo định dạng YYMMDD (Năm - Tháng - Ngày).
    Ràng buộc logic: Ngày đi xe này không được là ngày trong quá khứ (phải lớn hơn hoặc bằng ngày hiện tại của hệ thống).
    Ví dụ mã hợp lệ: BUS-HN-260615 (Vé đi từ Hà Nội ngày 15/06/2026).
  ```
    + Yêu cầu tạo ra lớp TicketValidator bằng Java để xử lý 
    + Chặn các lỗi biên (mã vé null, trống, định dạng ngày tháng không hợp lệ như ngày 32 tháng 13, hoặc ngày đi trong quá khứ)
    + Yêu cầu tối ưu và bám sát nghiệp vụ

- Bước 2: Gửi lên prompt thứ 2, yêu cầu AI rà soát lại
  + Kiểm tra các phương thức thư viện sử dụng với tàì liệu chính thức
  + Kiểm tra lại dữ liệu valid với yêu cầu nghiệp vụ 
  + Kiểm thử nghiệp vụ AI đã đề xuất


Minh chứng thực tế:
[Nội dung đoạn chat ứng dụng Prompt được xây dựng với 2 bước](https://chatgpt.com/share/6a33d925-6628-83ec-a102-0c7d1a73a127)