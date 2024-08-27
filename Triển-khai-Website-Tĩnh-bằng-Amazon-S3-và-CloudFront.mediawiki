Triển khai Website Tĩnh bằng Amazon S3 và CloudFront

Mục tiêu của Workshop
Trong workshop này, bạn sẽ học cách triển khai một website tĩnh lên Amazon S3 và sử dụng Amazon CloudFront để tăng tốc độ truy cập toàn cầu. Bạn cũng sẽ tìm hiểu cách cấu hình tên miền tùy chỉnh và sử dụng SSL để đảm bảo an toàn cho website của mình.

- Triển khai một website tĩnh (HTML, CSS, JavaScript) lên S3.
- Sử dụng CloudFront để tăng tốc website.
- Thiết lập tên miền tùy chỉnh và SSL cho website (tùy chọn).

1. Giới thiệu về Amazon S3
**Amazon S3** (Simple Storage Service) là dịch vụ lưu trữ đối tượng trên nền tảng đám mây của AWS. Bạn có thể sử dụng S3 để lưu trữ bất kỳ loại dữ liệu nào, từ các tệp nhỏ như tài liệu văn bản đến các đối tượng lớn như video hoặc hình ảnh chất lượng cao. S3 cung cấp khả năng mở rộng không giới hạn và đảm bảo độ bền dữ liệu với khả năng sao chép dữ liệu trên nhiều khu vực địa lý.

Các khái niệm cơ bản:

- **Bucket**: Đây là một thùng chứa trong S3, nơi bạn có thể lưu trữ các đối tượng (files). Mỗi bucket là duy nhất trong hệ thống toàn cầu của AWS.
- **Object**: Là đơn vị dữ liệu thực tế được lưu trữ trong bucket. Mỗi object bao gồm dữ liệu và metadata (thông tin liên quan đến dữ liệu).
- **Region**: Là vị trí địa lý nơi bucket của bạn được lưu trữ. Chọn region gần với khách hàng của bạn để giảm độ trễ khi truy cập.

Lợi ích khi sử dụng Amazon S3 cho Website Tĩnh

- Đơn giản và dễ sử dụng: Bạn có thể dễ dàng tải lên các file HTML, CSS, JS và lưu trữ chúng trên S3.
- Chi phí thấp: Bạn chỉ phải trả tiền cho dung lượng lưu trữ và băng thông sử dụng.
- Khả năng mở rộng: S3 có khả năng mở rộng gần như vô hạn, phục vụ hàng triệu yêu cầu cùng một lúc mà không ảnh hưởng đến hiệu suất.
- An toàn: S3 cung cấp nhiều tùy chọn bảo mật như mã hóa dữ liệu và kiểm soát truy cập.

2. Triển khai Website Tĩnh lên S3

Bước 1: Tạo Bucket trong Amazon S3
Đăng nhập vào **AWS Management Console**:

Mở trình duyệt và đăng nhập vào tài khoản AWS của bạn.

Trong AWS Management Console, tìm kiếm dịch vụ S3.

Tạo một bucket mới:

Chọn Create bucket.
![](https://drive.google.com/file/d/1N4HPKYBZu01BTMdkwTulSaHDe_3g2i0x/view?usp=drive_link)

Trong phần Bucket name, nhập tên bucket của bạn. Tên này phải là duy nhất trong toàn bộ hệ thống S3.
Chọn Region gần với người dùng mục tiêu của bạn nhất để tối ưu hóa tốc độ tải trang.


Cấu hình quyền truy cập:

Trong phần **Block Public Access settings** for this bucket, bỏ chọn tùy chọn Block all public access. Điều này cho phép mọi người truy cập vào website của bạn.
AWS sẽ yêu cầu bạn xác nhận rằng bạn muốn cho phép truy cập công khai vào bucket của mình. Đảm bảo rằng bạn hiểu các rủi ro bảo mật trước khi tiếp tục.


Tạo bucket:

Sau khi hoàn tất các tùy chọn, chọn Create bucket. Bucket của bạn bây giờ đã sẵn sàng để sử dụng.

Bước 2: Tải lên các file của website tĩnh
Chọn bucket vừa tạo:

Trong danh sách các bucket, chọn tên bucket mà bạn đã tạo.
Tải lên file:

Trong tab Objects, chọn Upload.
Kéo và thả hoặc chọn thủ công các file HTML, CSS, JavaScript của website tĩnh mà bạn muốn triển khai.


Đặt quyền công khai:

Để người dùng có thể truy cập website của bạn, các file phải được đặt quyền công khai.
Chọn từng file, đi tới Permissions, và chọn Make public. Bạn cũng có thể thiết lập quyền truy cập công khai trong quá trình tải lên bằng cách chọn tùy chọn tương ứng.

Bước 3: Cấu hình Bucket thành Website tĩnh

Bật tính năng "Static website hosting":

Trong bucket của bạn, chọn tab Properties.
Cuộn xuống và tìm mục Static website hosting.
Chọn Enable và nhập tên file index.html (trang chính) và error.html (trang lỗi, nếu có).


Lưu thay đổi:

Sau khi cấu hình, chọn Save changes.
Bạn sẽ thấy một URL được tạo tự động, cho phép bạn truy cập trực tiếp vào website tĩnh của mình thông qua trình duyệt.
Lưu ý:
Website của bạn hiện đã có thể truy cập được từ bất kỳ đâu trên thế giới thông qua URL mà S3 cung cấp. Tuy nhiên, để cải thiện tốc độ tải trang và khả năng phục vụ người dùng toàn cầu, bạn nên sử dụng Amazon CloudFront.

3. Sử dụng CloudFront để Tăng Tốc Website

Bước 1: Tạo CloudFront Distribution
Amazon CloudFront là một dịch vụ phân phối nội dung (CDN) giúp cung cấp nội dung web một cách nhanh chóng cho người dùng trên toàn thế giới. Nó hoạt động bằng cách phân phối nội dung từ các edge locations gần người dùng nhất.

Mở dịch vụ CloudFront:

Tìm CloudFront trong AWS Management Console.
Tạo Distribution mới:

Chọn Create Distribution và chọn Web cho loại nội dung bạn muốn phân phối.


Cấu hình Origin:

Trong phần Origin Domain Name, chọn bucket S3 mà bạn vừa tạo.
Các tùy chọn mặc định khác thường phù hợp, nhưng bạn có thể tùy chỉnh theo nhu cầu của mình.
Cấu hình tùy chọn SSL (tùy chọn):

Nếu bạn muốn sử dụng HTTPS, chọn Viewer Protocol Policy là Redirect HTTP to HTTPS.
Bạn có thể sử dụng chứng chỉ SSL miễn phí từ AWS Certificate Manager (ACM).
Tạo Distribution:

Sau khi hoàn tất các tùy chọn, chọn Create Distribution.
Distribution của bạn sẽ mất một chút thời gian để triển khai. Khi đã sẵn sàng, bạn có thể truy cập website của mình qua URL của CloudFront.

Bước 2: Cấu hình SSL cho CloudFront (Tùy chọn)
SSL (Secure Sockets Layer) giúp bảo mật dữ liệu truyền tải giữa người dùng và server bằng cách mã hóa thông tin. Để cấu hình SSL cho website của bạn:

Sử dụng AWS Certificate Manager (ACM):

Truy cập AWS Certificate Manager trong AWS Management Console.
Chọn Request a certificate và nhập tên miền của bạn.
ACM sẽ gửi email xác minh tới địa chỉ email đã đăng ký tên miền. Xác nhận để hoàn tất quá trình yêu cầu chứng chỉ.
Liên kết chứng chỉ với CloudFront:

Trong CloudFront Distribution, vào tab General và chọn Edit.
Trong phần SSL Certificate, chọn Custom SSL Certificate và chọn chứng chỉ bạn vừa tạo.
Sau khi hoàn tất, website của bạn sẽ hỗ trợ HTTPS, tăng cường bảo mật cho người dùng.

4. Thiết lập Tên Miền Tùy Chỉnh (Tùy chọn)
Nếu bạn muốn sử dụng một tên miền tùy chỉnh (ví dụ: [www.example.com](http://www.example.com/)) thay vì URL mặc định của S3 hoặc CloudFront, bạn có thể thực hiện theo các bước sau:

Bước 1: Mua tên miền (nếu chưa có)

Sử dụng Amazon Route 53:
Mở Route 53 trong AWS Management Console.
Chọn Domains và chọn Register Domain để mua một tên miền mới.

Bước 2: Cấu hình DNS
Tạo một DNS record:

Trong Route 53, tạo một A record hoặc CNAME record cho tên miền của bạn và trỏ nó đến URL của CloudFront Distribution.


Liên kết tên miền với CloudFront:

Trong CloudFront Distribution, vào tab General và chọn Edit.
Trong phần Alternate Domain Names (CNAMEs), nhập tên miền của bạn.

Bước 3: Kiểm tra và hoàn tất
Kiểm tra kết nối:

Mở trình duyệt và nhập tên miền tùy chỉnh của bạn. Nếu mọi thứ đã được cấu hình chính xác, bạn sẽ thấy website của mình hiển thị thông qua CloudFront.
Bảo mật website với HTTPS (tùy chọn):

Đảm bảo rằng bạn đã liên kết chứng chỉ SSL với tên miền trong CloudFront như đã hướng dẫn ở phần trên.