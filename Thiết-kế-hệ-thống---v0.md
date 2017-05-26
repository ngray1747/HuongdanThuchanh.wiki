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
- isset($this->request->post['username']) || !isset($this->request->post['password']) || !$this->user->login($this->request->post['username'], html_entity_decode($this->request->post['password'], ENT_QUOTES, 'UTF-8'))
+ Đăng kí. 
- $this->model_account_activity->addActivity('register', $activity_data);

+ Tìm lại mật khẩu đã quên. 
- $message = $this->url->link('common/reset', 'code=' . $code, true) . "\n\n";

+ Tìm kiếm sản phẩm theo từ khóa, danh mục, giá.
- $this->request->get['loại cần tìm'];

+ Xem hình ảnh sản phẩm dạng slide show.
$results = $this->model_design_banner->getBanner($setting['banner_id']);
foreach ($results as $result) {
			if (is_file(DIR_IMAGE . $result['image'])) {
				$data['banners'][] = array(
					'title' => $result['title'],
					'link'  => $result['link'],
					'image' => $this->model_tool_image->resize($result['image'], $setting['width'], $setting['height'])
				);
			}
		}

+ Cho phép zoom ảnh khi xem sản phẩm.

+ Cho phép chọn hình thức vận chuyển.
- $this->request->post['shipping_method'] trong ControllerApiOrder class

+ Thêm sản phẩm vào danh sách mua hàng. 
- $this->cart->add($product['product_id'], $product['quantity'], $option);

+ Xóa sản phẩm ra khỏi danh sách mua hàng. 
- public function remove() trong class ControllerApiCart{}

+ Thanh toán sản phẩm ( Visa, Thanh toán khi nhận hàng,v..v..).
- $this->session->data['payment_method']

+ Ngoài các chức năng hiển thị các sản phẩm, trang web còn có các chức năng mua hàng và kho hàng. 
- class ControllerSaleOrder

+ Đánh giá, review sản phẩm.

- public function addReview($data) {
$this->db->query("INSERT INTO " . DB_PREFIX . "review SET author = '" . $this->db->escape($data['author']) . "', product_id = '" . (int)$data['product_id'] . "', text = '" . $this->db->escape(strip_tags($data['text'])) . "', rating = '" . (int)$data['rating'] . "', status = '" . (int)$data['status'] . "', date_added = '" . $this->db->escape($data['date_added']) . "'");
		$review_id = $this->db->getLastId();
		$this->cache->delete('product');
		return $review_id;
	}
public function editReview($review_id, $data) {}
public function deleteReview($review_id){}
...

+ So sánh sản phẩm đang xem với một sản phẩm tương đương khác.
- foreach ($this->session->data['compare'] as $key => $product_id) {
			$product_info = $this->model_catalog_product->getProduct($product_id);
...}

+ Thêm sản phẩm vào mục yêu thích.
+ Xem giá trị đơn hàng.
- $this->load->model('extension/extension');
   $totals = array();
   $taxes = $this->cart->getTaxes();
   $total = 0;
   $total_data = array('totals' => &$totals,'taxes'  => &$taxes,'total'  => &$total);

+ Xác nhận hủy đơn hàng.
- $data['cancel'] = $this->url->link('sale/order', 'token=' . $this->session->data['token'] . $url, true);

+ Xử lý khiếu nại.

+ Xác nhận đơn hàng.
- public function paymentRequestInfo() {

+ Hỗ trợ đa ngôn ngữ.
- class ModelLocalisationLanguage {}

+ Chat hỗ trợ khi truy cập vào web.
- Google Hangouts

+ Bảo mật thông tin khách hàng.
*** Về phần quản lý website bán hàng.
+ Thêm, xóa, sửa sản phẩm trong trang web, Thiết lập các thông số cho sản phẩm.

- public function addCategory($data) {}
  public function editCategory($category_id, $data) {}
  public function deleteCategory($category_id) {}
  public function repairCategories($parent_id = 0) {}

+ Thiết lập tình trạng còn hàng/ hết hàng.
- $this->cart->hasStock()

+ Cảnh báo khi sản phẩm hết hàng.
- $this->language->get('entry_stock_status');

+ Thêm mới, xóa, sửa thông tin khách hàng.
- public function edit() {} trong class ControllerCustomerCustomer của admin

+ Tìm kiếm theo tên, email, điện thoại, nhóm.

// Search and replace
if ($operation->getElementsByTagName('search')->item(0)->getAttribute('regex') != 'true') 
{
// Search
$search = $operation->getElementsByTagName('search')->item(0)->textContent;
$trim = $operation->getElementsByTagName('search')->item(0)->getAttribute('trim');
$index = $operation->getElementsByTagName('search')->item(0)->getAttribute('index');
}
*** Website được sử dụng thư viện mã nguồn mở Opencart.




 