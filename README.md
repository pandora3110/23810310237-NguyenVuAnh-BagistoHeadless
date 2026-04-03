# MSSV: 23810310237 - Họ Tên: Nguyễn Vũ Anh - BagistoHeadless

## I. GIỚI THIỆU
Dự án thực hành cài đặt và khai thác Headless Commerce trên nền tảng Bagisto (Laravel).

## II. MINH CHỨNG THỰC HIỆN
### 1. Quản trị hệ thống (Admin Panel)
- Đã thêm mới 03 sản phẩm định danh: `NguyenVuAnh_Mouse`, `NguyenVuAnh_Phone`, `NguyenVuAnh_Laptop`.
- [Chèn Ảnh 1: Chụp danh sách sản phẩm trong Admin tại đây]

### 2. Khai thác API (Headless Endpoint)
- Endpoint tự xây dựng: `/api/v1/vuanh-products`
- Kết quả truy vấn JSON và Console định danh:
- [Chèn Ảnh 2: Chụp trình duyệt hiện JSON và tab Console có tên bạn tại đây]

### 3. Giao diện Frontend đơn giản
- Sử dụng HTML/JavaScript (Fetch API) để hiển thị danh sách sản phẩm.
- [Chèn Ảnh 3: Chụp giao diện index.html hiện 3 thẻ sản phẩm tại đây]

## III. MÃ NGUỒN API (Custom Route)
Trong file `routes/api.php`, em đã thêm đoạn code sau để tạo Endpoint Headless:
```php
Route::get('/v1/vuanh-products', function () {
    return ProductFlat::where('name', 'like', '%NguyenVuAnh%')
                      ->limit(3)
                      ->get(['id', 'name', 'price', 'description']);
});