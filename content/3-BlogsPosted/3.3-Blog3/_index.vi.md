---
title: "Blog 3"
date: 2026-12-25
weight: 3
chapter: false
pre: " <b> 3.3. </b> "
---

# AMAZON BRAKET: TIẾP CẬN TÍNH TOÁN LƯỢNG TỬ TRÊN NỀN TẢNG ĐIỆN TOÁN ĐÁM MÂY

![Blog 3](/fcj-workshop-template/images/Blog3.jpg)

**Ngày đăng:** 25/12/2026

**Nền tảng đăng tải:** AWS Study Group (Facebook Group)

**Đóng góp của nhóm:** Em phối hợp cùng các thành viên nghiên cứu chủ đề và biên soạn nội dung. Hoàng Nguyễn, thành viên trong nhóm, đã đăng bài hoàn chỉnh lên AWS Study Group.

## 1. Giới thiệu

Điện toán lượng tử thường gắn liền với phòng thí nghiệm chuyên dụng và thiết bị đắt đỏ. Tuy nhiên, người mới tìm hiểu lĩnh vực này không cần phải tự sở hữu một máy tính lượng tử.

Amazon Braket cho phép truy cập khi cần (on-demand) đến các trình mô phỏng lượng tử (simulators) và bộ xử lý lượng tử (QPUs). Trong cùng một môi trường, lập trình viên, sinh viên và nhà nghiên cứu có thể viết thuật toán, chạy thử và so sánh kết quả.

## 2. Kiến trúc tổng thể

Quy trình cơ bản có thể biểu diễn như sau:

**Notebook hoặc Braket SDK → Amazon Braket → Simulator hoặc QPU → Kết quả lưu trữ tại Amazon S3**

Các thành phần chính bao gồm:

- **Notebook / Braket SDK:** Môi trường để viết chương trình và gửi yêu cầu tính toán.
- **Amazon Braket:** Nhận quantum task rồi chuyển tác vụ đến thiết bị đã chọn.
- **Simulator:** Chạy mô phỏng mạch lượng tử bằng máy tính cổ điển, thích hợp ở giai đoạn phát triển và thử nghiệm ban đầu.
- **QPU:** Thiết bị lượng tử vật lý được cung cấp và vận hành bởi bên thứ ba.
- **Amazon S3:** Lưu kết quả đầu ra để phân tích và kiểm tra lại.

Kiến trúc trên kết nối các bước xây dựng mạch lượng tử, gửi tác vụ chạy và lưu kết quả trong cùng một luồng làm việc.

## 3. Quy trình hoạt động

Một quy trình làm việc phổ biến với Amazon Braket gồm:

1. **Tạo mạch lượng tử:** Viết thuật toán bằng Python với Braket SDK.
2. **Thử nghiệm cục bộ:** Dùng local simulator để kiểm tra logic mạch.
3. **Gửi quantum task:** Chọn thiết bị cần chạy và gửi tác vụ qua Amazon Braket.
4. **Chờ và chạy:** Đợi tài nguyên được cấp, điều này thường đáng lưu ý hơn khi chọn QPU.
5. **Lấy dữ liệu kết quả:** Đọc đầu ra trên Amazon S3 để phân tích và đánh giá.

Nhờ vậy, người dùng có thể xác nhận thuật toán trước khi thử trên phần cứng lượng tử đòi hỏi nhiều tài nguyên hơn.

## 4. Lựa chọn thiết bị: Simulator hay QPU?

**Simulator:**

Simulator thường hữu ích cho học tập, debugging và kiểm tra thuật toán vì có thể trả kết quả khá nhanh. Dù vậy, yêu cầu về bộ nhớ và năng lực xử lý tăng mạnh khi số qubit lớn hơn.

**QPU:**

QPU chạy mạch trên thiết bị lượng tử thật, giúp người dùng quan sát ảnh hưởng của noise và giới hạn thiết bị. Kết quả có thể không giống simulator và thời gian chờ thường lâu hơn; vì vậy nên kiểm tra mạch kỹ trước khi gửi tác vụ đến QPU.

## 5. Ứng dụng thực tế và lưu ý triển khai

Amazon Braket có thể được dùng trong giảng dạy, nghiên cứu tối ưu hóa, hóa học tính toán và mô hình hóa vật liệu. Phần lớn ứng dụng vẫn mang tính thử nghiệm, chưa thay thế máy tính cổ điển cho các công việc thông dụng.

Trước và trong khi chạy thử, cần xem xét:

- Dự toán chi phí cho các tác vụ QPU và đặt cảnh báo ngân sách.
- Đánh giá yêu cầu tuân thủ và bảo mật, vì tác vụ QPU chạy trên hạ tầng của nhà cung cấp bên ngoài.
- Xem lại danh sách thiết bị và tài liệu hiện hành trước mỗi lần thử, do mức hỗ trợ có thể thay đổi.

## 6. Kết luận

Amazon Braket tạo điều kiện để tìm hiểu điện toán lượng tử mà không cần đầu tư ngay vào hạ tầng riêng. Đội ngũ có thể bắt đầu bằng mạch nhỏ trên simulator, quan sát phân bố kết quả rồi mới chuyển sang thiết bị thật, từng bước xây dựng kiến thức khi công nghệ vẫn đang phát triển.

## Bài viết đã đăng

[Xem bài viết đã đăng](https://www.facebook.com/groups/awsstudygroupfcj/permalink/2382637115834580/?rdid=xX9qRZb0GC2zrAcl&_rdc=1&_rdr#)

## Tài liệu tham khảo

- [How Amazon Braket works - AWS Documentation](https://docs.aws.amazon.com/braket/latest/developerguide/braket-how-it-works.html)
