Welcome to the HuongdanThuchanh wiki!
* Nhóm L4 - Freee:
* Người thực hiện : 
* Nguyễn Đặng Hoài Duy - 1412086
* Trần Văn Đạt - 1412125
* Trần Mạc Tiên - 1412545
***********************************************************************************************************************
![](http://sv1.upsieutoc.com/2017/05/24/front.png)
![](http://sv1.upsieutoc.com/2017/05/24/front2.png)
Giao diện khi người dùng đã đăng nhập vào hệ thống. Trang sẽ hiện ra các thông tin sản phẩm cũng như danh mục của các loại sản phẩm.
***********************************************************************************************************************!!!![](http://sv1.upsieutoc.com/2017/05/24/footer.png)
Phần footer của trang gồm các thông tin về người phát triển cũng như về nhà cung cấp dịch vụ, các điều khoản ( khuyến mãi ) và phần sau cùng là tùy chỉnh account của user.
***********************************************************************************************************************
![](http://sv1.upsieutoc.com/2017/05/24/detail.png)
Đây là giao diện khi người dùng bấm vào một sản phẩm. Trang sẽ chuyển đến tran chi tiết của sản phẩm.
***********************************************************************************************************************
![](http://sv1.upsieutoc.com/2017/05/24/add.png)
Giao diện khi người dùng chọn "Add to Cart" *Thêm sản phẩm vào giỏ hàng*
***********************************************************************************************************************
![](http://sv1.upsieutoc.com/2017/05/24/checkout.png)
Giao diện thanh toán sản phẩm có trong giỏ hàng.
***********************************************************************************************************************
![](http://sv1.upsieutoc.com/2017/05/24/register1.png)
![](http://sv1.upsieutoc.com/2017/05/24/register2.png)
Giao diện đăng ký.
***********************************************************************************************************************
![](http://sv1.upsieutoc.com/2017/05/24/login.png)
Giao diện đăng nhập.
***********************************************************************************************************************
![](http://sv1.upsieutoc.com/2017/05/24/search.png)
Giao diện khi  người dùng tìm kiếm một sản phẩm nào đó.
***********************************************************************************************************************
![](http://sv1.upsieutoc.com/2017/05/24/account.png)
Giao diện chỉnh sửa các thông tin người dùng.
***********************************************************************************************************************
![](http://sv1.upsieutoc.com/2017/05/24/admin.png)
Giao diện đăng nhập trang quản lý website bán hàng.
***********************************************************************************************************************
![](http://sv1.upsieutoc.com/2017/05/24/admin1.png)
Giao diện tổng quan trang quản lý website bán hàng.
***********************************************************************************************************************
![](http://sv1.upsieutoc.com/2017/05/24/admin2.png)
Giao diện chức năng thêm,xóa,sửa trên trang quản lý website bán hàng.
***********************************************************************************************************************
*** Các tính năng trong trang web:
+ Đăng nhập.
+ Đăng kí. 
+ Tìm lại mật khẩu đã quên. 
+ Tìm kiếm sản phẩm theo từ khóa, danh mục, giá.
+ Xem hình ảnh sản phẩm dạng slide show.
+ Cho phép zoom ảnh khi xem sản phẩm.
+ Cho phép chọn hình thức vận chuyển.
+ Thêm sản phẩm vào danh sách mua hàng. 
+ Xóa sản phẩm ra khỏi danh sách mua hàng. 
+ Thanh toán sản phẩm ( Visa, Thanh toán khi nhận hàng,v..v..).
+ Ngoài các chức năng hiển thị các sản phẩm, trang web còn có các chức năng mua hàng và kho hàng. 
+ Đánh giá, review sản phẩm.
+ Chỉnh sửa review mà người dùng đã đăng trước đó.
public function editReview($review_id, $data) {}
+ Xóa review mà người dùng đã đăng trước đó.
public function deleteReview($review_id){}
+ So sánh sản phẩm đang xem với một sản phẩm tương đương khác.
+ Thêm sản phẩm vào mục yêu thích.
+ Xem giá trị đơn hàng.
+ Xác nhận hủy đơn hàng.
+ Xử lý khiếu nại.
+ Xác nhận đơn hàng.
+ Hỗ trợ đa ngôn ngữ.
+ Chat hỗ trợ khi truy cập vào web.
+ Bảo mật thông tin khách hàng.
*** Về phần quản lý website bán hàng.
+ Thêm, xóa, sửa sản phẩm trong trang web, Thiết lập các thông số cho sản phẩm.
+ Thiết lập tình trạng còn hàng/ hết hàng.
+ Cảnh báo khi sản phẩm hết hàng.
+ Thêm mới, xóa, sửa thông tin khách hàng.
+ Tìm kiếm theo tên, email, điện thoại, nhóm.

*** Website được sử dụng thư viện mã nguồn mở Opencart, các chức năng trên được liệt kê trong folder opencart/upload/controller. Tùy vào các chức năng tương ứng mà có các hàm xử lý tương ứng được liệt kê trong các folder account,api,affiliate.

*** Các thư viện được sử dụng :
* "cardinity/cardinity-sdk-php": "^1.0".
* "braintree/braintree_php" : "3.2.0".
* "leafo/scssphp": "0.0.12".
* "divido/divido-php": ">=1.1.1".
* "klarna/kco_rest": "^2.2".
* "php": ">=5.4.0".



 