# **1. Mong đợi của khách hàng đối với sản phẩm**
* Khách hàng sunwon muốn xây dựng giải pháp thanh toán máy massage tự động thông qua các cổng thanh toán (trước mắt là tích hợp Momo Payment) thay cho phương pháp truyền thống là sử dụng máy nhét tiền mặt
* Hệ thống thanh toán tự động sau khi nhận thanh toán của khách hàng sử dụng dịch vụ của Sunwon sẽ tự động mở máy massage thời gian theo số tiền khách hàng đã thanh toán sau khi hết thời gian sẽ tự động ngắt máy masage
* Hệ thống không chỉ áp dụng cho máy massage mà còn áp dụng cho các dịch vụ tự động khác của Sunwon
* Hệ thống không chỉ dừng lại ở tính năng thanh toán tự động mà còn có những tính năng quản lí nâng cao ví dụ như quản lí đến từng chi nhánh, thiết bị trong chi nhánh, hiệu suất thiết bị, báo cáo thống kê hiệu suất sử dụng của từng thiết bị, từng chi nhánh
# 2. Mô tả nghiệp vụ cơ bản và tính năng của sản phẩm – User story
* Thanh toán online - tích hợp với Momo Payment trước tiên
   * Khách hàng khi đến sử dụng dịch vụ sẽ quét qrcode được dán trên mỗi thiết bị massage bằng mobile (sử dụng camera, zalo hay bất kì ứng dụng hỗ trợ nào)
   * Hệ thống sẽ điều hướng người dùng đến giao diện lựa chọn thời gian tương ứng với số tiền mà khách hàng muốn phục vụ
   * Người dùng sau khi lựa chọn sẽ được điều hướng đến giao diện thanh toán của Momo app
   * Khách hàng khi đến sử dụng dịch vụ sẽ quét qrcode được dán trên mỗi thiết bị massage bằng mobile (sử dụng camera, zalo hay bất kì ứng dụng hỗ trợ nào)
* Quản lí hệ thống
   * Quản lí chi nhánh, dịch vụ, thiết bị của Sunwon
   * Xây dựng hệ thống báo cáo nâng cao cho từng chi nhánh, thiết bị
# 3. Mô tả các điều kiện ràng buộc đối với sản phẩm (đường truyền, mô hình mạng, luật pháp)
* Không có
# 4.  Mô tả yêu cầu về triển khai và cài đặt hệ thống
*Tài khoản business Momo cấp cho vendor
*Cloud server (centos 7) cài đặt hệ thống trung gian
*Tên miền (nếu cần)
*Thiết bị phần cứng giao tiếp vs server để đóng ngắt máy massage tự động
# 5.  Mô tả các yêu cầu về giao tiếp trong hệ thống và với hệ thống khác
* Các giao thức sử dụng trong hệ thống
   * Sunwon server với Momo: HTTPS
   * Sunwon server với thiết bị phần cứng: MQTT
   * Sunwon payment web: HTTP
# 6.  Thông tin dự án
* [Kế hoạch dự án Sunwon ](https://github.com/trunglv2018/sunwon/milestones?direction=asc&sort=due_date&state=open)
* Mô tả tính năng
   * [Tích hợp thanh toán với Momo](https://github.com/trunglv2018/sunwon/wiki/M%C3%B4-t%E1%BA%A3-h%E1%BB%87-th%E1%BB%91ng-thanh-to%C3%A1n-Sunwon)