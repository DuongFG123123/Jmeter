Performance Testing with JMeter
1. Mục tiêu

Sử dụng Apache JMeter để kiểm thử hiệu năng của website, đo các chỉ số như Response Time, Throughput và Error Rate khi có nhiều người dùng truy cập cùng lúc.

2. Website được kiểm thử

Website: https://www.example.com

(hoặc trang web mà cậu chọn)

Công cụ sử dụng:

Apache JMeter 5.6.3

3. Kịch bản kiểm thử
Thread Group 1 – Basic Load Test

Number of Threads (Users): 10

Loop Count: 5

Hành vi:

Gửi HTTP GET request đến trang chủ website

Mục đích:

Kiểm tra phản hồi khi có lượng người dùng nhỏ.

Thread Group 2 – Heavy Load Test

Number of Threads: 50

Ramp-up Period: 30 seconds

Hành vi:

HTTP GET đến:

Trang chủ

Một trang con của website

Mục đích:

Kiểm tra khả năng chịu tải của hệ thống.

Thread Group 3 – Custom Scenario

Number of Threads: 20

Duration: 60 seconds

Hành vi:

Gửi request đến 2 trang con khác nhau của website.

Mục đích:

Mô phỏng hành vi người dùng truy cập nhiều trang.

4. Kết quả kiểm thử

Ví dụ từ Summary Report:

Metric	Value
Samples	390
Average Response Time	117 ms
Min Response Time	49 ms
Max Response Time	2544 ms
Error Rate	0 %
Throughput	12.8 requests/sec

Nhận xét:

Thời gian phản hồi trung bình 117 ms → khá nhanh.

Error Rate = 0% → không có lỗi khi gửi request.

Throughput 12.8 request/giây → hệ thống xử lý ổn định.

5. Kết luận

Website có khả năng xử lý nhiều request cùng lúc với thời gian phản hồi ổn định và không xảy ra lỗi. Tuy nhiên khi tải cao hơn, thời gian phản hồi tối đa có thể tăng lên.