# HCMUS HeritageKit – Di sản phường Chợ Quán

Website tĩnh dùng HTML, CSS và JavaScript thuần; phù hợp triển khai bằng **GitHub Pages**.

## Chạy thử
Mở `index.html` bằng trình duyệt. Cần kết nối Internet để tải Google Fonts và các ảnh đang lấy trực tiếp từ máy chủ nguồn.

## Đưa lên GitHub Pages
1. Tạo repository mới trên GitHub, ví dụ `hcmus-heritagekit-cho-quan`.
2. Chọn Public (nếu muốn GitHub Pages miễn phí).
3. Upload `index.html`, `README.md` và thư mục `assets`.
4. Vào **Settings → Pages**.
5. Ở **Build and deployment**, chọn **Deploy from a branch**.
6. Chọn branch `main`, folder `/ (root)`, nhấn **Save**.
7. Đợi GitHub build; website sẽ có địa chỉ dạng:
   `https://TEN-TAI-KHOAN.github.io/hcmus-heritagekit-cho-quan/`

## Về hình ảnh
- Ảnh trong hồ sơ được hiển thị trực tiếp bằng thẻ `<img>`, không cần bấm vào ảnh mới xem.
- Đường dẫn nguồn ảnh và thông tin ghi công/giấy phép được giữ riêng bên dưới ảnh.
- Một số máy chủ ảnh bên ngoài có thể chặn hotlink hoặc thay đổi URL. Để website ổn định lâu dài, nên lưu bản ảnh được phép sử dụng vào `assets/images/` rồi đổi `images[].url` thành đường dẫn tương đối, ví dụ `assets/images/nha-tho-cho-quan.jpg`.
- Không tải và đưa ảnh báo chí/ảnh của tổ chức vào repository công khai nếu chưa có quyền tái sử dụng. Với ảnh Creative Commons, giữ nguyên ghi công và điều kiện giấy phép.

## Cập nhật nội dung
Mở `index.html`, tìm `const records=[...]` để cập nhật hồ sơ. Mỗi ảnh có các trường `url`, `caption`, `credit`, `source`, `rights`.
