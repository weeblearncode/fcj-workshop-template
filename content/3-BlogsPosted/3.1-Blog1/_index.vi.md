---
title: "Blog 1"
date: 2026-12-25
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
---

# AWS FAULT INJECTION SERVICE: NÂNG CAO KHẢ NĂNG CHỊU LỖI THÔNG QUA CHAOS ENGINEERING CÓ KIỂM SOÁT

![Blog 1](/fcj-workshop-template/images/Blog1.jpg)

**Ngày đăng:** 25/12/2026

**Nền tảng đăng tải:** AWS Study Group (Facebook Group)

**Đóng góp của nhóm:** Em phối hợp với các thành viên để tìm hiểu chủ đề và biên soạn bài viết. Bản hoàn chỉnh được Hoàng Nguyễn, thành viên trong nhóm, đăng lên AWS Study Group.

## 1. Giới thiệu

Với hệ thống phân tán, các tình huống như máy chủ gặp lỗi, kết nối mạng chậm đi hoặc truy vấn cơ sở dữ liệu mất nhiều thời gian hơn đều có thể làm giảm trải nghiệm người dùng và ảnh hưởng đến tính liên tục của dịch vụ.

Kiểm thử chức năng thông thường xác nhận các luồng nghiệp vụ hoạt động đúng, nhưng chưa chắc cho thấy hạ tầng và ứng dụng sẽ xử lý ra sao khi có lỗi phát sinh.

AWS Fault Injection Service (AWS FIS) là dịch vụ được quản lý để chạy các thử nghiệm đưa lỗi vào workload trên AWS. Dịch vụ này hỗ trợ Chaos Engineering: chủ động tạo sự cố trong giới hạn xác định để tìm ra điểm yếu kiến trúc trước khi chúng tác động đến người dùng.

## 2. Kiến trúc tổng thể

Thông thường, một thử nghiệm AWS FIS được cấu thành từ những phần sau:

- **Experiment Template:** Xác định các hành động thử nghiệm, tài nguyên mục tiêu và điều kiện dừng.
- **AWS Fault Injection Service:** Quản lý trình tự và chạy kịch bản sự cố được cấu hình.
- **Tài nguyên mục tiêu:** Những tài nguyên AWS nằm trong phạm vi thử nghiệm, ví dụ các instance Amazon EC2.
- **AWS Identity and Access Management (IAM) Role:** Cấp quyền để AWS FIS thao tác trong thử nghiệm; nên giới hạn quyền ở mức tối thiểu cần dùng.
- **Amazon CloudWatch:** Ghi nhận metrics và quan sát hệ thống trong lúc thử nghiệm. Có thể dùng CloudWatch Alarm để kích hoạt điều kiện dừng.

Luồng hoạt động tổng quát:

**Experiment Template → AWS FIS → Tài nguyên mục tiêu → Amazon CloudWatch Monitoring**

Nhờ mô hình này, nhóm có thể chủ động gây ra tình huống lỗi trong phạm vi cho phép và theo dõi phản ứng của hệ thống.

## 3. Quy trình thực hiện

Có thể tiến hành một thử nghiệm AWS FIS cơ bản theo trình tự dưới đây:

1. **Xác định trạng thái ổn định (Steady State):** Mô tả hoạt động bình thường của hệ thống và chọn chỉ số theo dõi, chẳng hạn độ trễ và tỷ lệ lỗi.
2. **Đưa ra giả thuyết (Hypothesis):** Nêu rõ kết quả mong đợi, ví dụ ứng dụng vẫn truy cập được khi một EC2 instance bị dừng.
3. **Thiết lập Experiment Template:** Khai báo hành động, tài nguyên sẽ chịu tác động và các điều kiện kết thúc.
4. **Chạy và quan sát:** Bắt đầu thử nghiệm, đồng thời theo dõi metrics bằng công cụ như Amazon CloudWatch.
5. **Phân tích kết quả:** Đối chiếu phản ứng thực tế với giả thuyết, tìm điểm cần khắc phục rồi cải tiến trước lần thử tiếp theo.

Các bước trên cho phép nhóm kiểm tra khả năng duy trì chất lượng dịch vụ của hệ thống khi xuất hiện lỗi.

## 4. Lựa chọn môi trường: Test hay Production?

Chọn đúng môi trường là một phần quan trọng của việc tiến hành thử nghiệm đưa lỗi vào hệ thống.

### Môi trường Test, Staging hoặc QA

Thông thường nên bắt đầu ở môi trường ngoài production để hạn chế khả năng gây ảnh hưởng đến người dùng thật.

Môi trường này có thể được sử dụng để:

- Thực hành sử dụng AWS FIS và thiết lập cấu hình thử nghiệm.
- Xác nhận Experiment Template cùng CloudWatch Alarm hoạt động như dự kiến.
- Tìm ra rủi ro có thể có trước khi thử nghiệm trên production.

Điểm hạn chế là môi trường thử nghiệm có thể không tương đồng với production về quy mô, tải và traffic. Do đó, kết quả thu được chưa chắc đại diện hoàn toàn cho tình hình thực tế.

### Môi trường Production

Thực hiện thử nghiệm trên production giúp quan sát hệ thống trong điều kiện tải và lưu lượng thực tế hơn.

Chỉ nên tiến hành khi các cơ chế an toàn cần thiết đã sẵn sàng, chẳng hạn:

- Hệ thống giám sát và cảnh báo đáng tin cậy.
- Quy trình rollback và khôi phục phù hợp.
- Sự phê duyệt và phối hợp với các bên liên quan.
- Khung thời gian thử nghiệm có lưu lượng thấp và đội ngũ trực sẵn sàng xử lý sự cố.

Quyết định chọn môi trường nên căn cứ vào mục tiêu thử nghiệm và mức độ sẵn sàng ứng phó rủi ro của nhóm.

## 5. Ứng dụng thực tế và lưu ý triển khai

Một số cách dùng AWS FIS để đánh giá khả năng chống chịu của hệ thống gồm:

- Kiểm tra Auto Scaling có xử lý đúng khi một instance ngừng hoạt động.
- Đo khoảng thời gian cần thiết để database chuyển đổi dự phòng.
- Đánh giá cảnh báo giám sát có phát ra nhanh khi phát hiện dấu hiệu bất thường.
- Diễn tập quy trình xử lý sự cố bằng những tình huống lỗi được giới hạn trước.

Khi thực hiện, cần áp dụng các biện pháp giảm thiểu rủi ro sau:

- Nếu phù hợp, thiết lập CloudWatch Alarm để làm Stop Condition.
- Thu hẹp Blast Radius bằng cách chỉ đưa vào thử nghiệm các tài nguyên cần thiết.
- Gắn resource tags để khoanh vùng đúng các đối tượng mục tiêu.
- Lưu báo cáo và ghi nhận quan sát để phân tích sau khi chạy.
- Chuẩn bị phương án phục hồi từ trước. Dừng thử nghiệm AWS FIS không bảo đảm mọi tài nguyên chịu tác động tự trở lại trạng thái cũ; có thể cần khôi phục bằng tay hoặc qua quy trình tự động.

Những biện pháp trên giúp giới hạn thử nghiệm và giảm khả năng phát sinh ảnh hưởng ngoài kế hoạch.

## 6. Kết luận

AWS Fault Injection Service giúp nhóm chủ động đánh giá khả năng chống chịu của hệ thống bằng cách chạy các kịch bản lỗi được kiểm soát. Thay vì đợi sự cố thực tế bộc lộ vấn đề, Chaos Engineering cho phép xem hệ thống ứng phó thế nào trước nhiều dạng gián đoạn.

Nên khởi đầu bằng các kịch bản nhỏ, nắm rõ cách dùng dịch vụ và cơ chế bảo vệ, rồi tăng dần phạm vi khi nhóm đã tích lũy kinh nghiệm. Dựa trên dữ liệu thử nghiệm, nhóm có thể ưu tiên cải tiến phù hợp thay vì chỉ suy luận từ thiết kế.

## Bài viết đã đăng

Hoàng Nguyễn, thành viên trong nhóm, đã đăng bài viết lên AWS Study Group.

[Xem bài viết trên Facebook](https://web.facebook.com/groups/awsstudygroupfcj/permalink/2382576232507335/?rdid=AJsGSGAEqwwkr5JE)

<!-- Thêm hình ảnh bài viết hoặc sơ đồ kiến trúc tại đây. -->

## Tài liệu tham khảo

- [AWS Fault Injection Service - What is AWS FIS?](https://docs.aws.amazon.com/fis/latest/userguide/what-is.html#AWS)
