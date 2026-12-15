# Nhà mình 3D

Website tĩnh dùng HTML, CSS, JavaScript và Three.js CDN.

## Chạy thử
Mở `index.html` bằng trình duyệt có kết nối Internet. Three.js được tải từ CDN.

## Tính năng đã nâng cấp
- Tìm đường A* có xét nội thất/vật cản và nhân vật khác ở cùng tầng.
- Lưu tự động trong bộ nhớ trình duyệt (`localStorage`): nhân vật, nội thất, cây, xe, cửa và góc camera.
- Khôi phục trạng thái đã lưu khi mở lại trên cùng trình duyệt/thiết bị.
- Nút “Chế độ xem” và đường dẫn `?view=1` để chia sẻ ở chế độ chỉ xem.
- Giữ lại cảnh sinh nhật và các hoạt động trong bản gốc.

## Đưa lên GitHub và Netlify
1. Tạo repository GitHub mới, ví dụ `nhaminh3d`.
2. Upload `index.html` lên thư mục gốc repository và commit.
3. Trên Netlify chọn **Add new site → Import an existing project**, kết nối GitHub và chọn repository.
4. Build command để trống; Publish directory đặt `.`; bấm Deploy.
5. Trong **Site configuration → Domain management**, đổi subdomain Netlify nếu tên còn trống (ví dụ `nhaminh3d.netlify.app`).
6. Link chỉ xem: thêm `?view=1` vào URL, ví dụ `https://TEN-SITE.netlify.app/?view=1`.

## Vercel thay cho Netlify
Import repository trên Vercel, Framework Preset chọn **Other**, Build Command để trống, Output Directory đặt `.` rồi Deploy.

## Lưu ý về dữ liệu
Bản này tự lưu cục bộ trong trình duyệt của từng người xem. Dữ liệu không tự đồng bộ giữa nhiều điện thoại/máy tính và không có tài khoản hoặc database chung. Muốn nhiều người cùng chỉnh sửa một thế giới trực tuyến, cần bổ sung backend (ví dụ Supabase/Firebase), xác thực người dùng và quy tắc quyền truy cập.