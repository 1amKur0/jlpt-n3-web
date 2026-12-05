# Ôn tập JLPT N5–N3

Trang dùng HTML, CSS và JavaScript thuần. Mở `index.html` để xem thử. Tiến độ được lưu theo địa chỉ web, trình duyệt và thiết bị. Tiến độ từ file offline sẽ không tự chuyển sang địa chỉ GitHub Pages.

## Đưa repo lên GitHub

Tạo repo trống tên `jlpt-n3-web` trên GitHub. Bỏ chọn các tùy chọn tạo README, .gitignore và license khi tạo repo. Với GitHub Free, chọn **Public** để dùng GitHub Pages.

Mở PowerShell rồi chạy các lệnh sau. Thay `TEN_GITHUB` bằng tên tài khoản của bạn.

```powershell
Set-Location -LiteralPath 'C:/Users/ADMIN/Desktop/Tiếng nhật/jlpt-n3-web'
git add -- index.html .nojekyll README.md
git commit -m "Add JLPT study website"
git remote add origin https://github.com/TEN_GITHUB/jlpt-n3-web.git
git push -u origin main
```

## Bật GitHub Pages

1. Trong repo trên GitHub, mở **Settings → Pages**.
2. Ở **Build and deployment**, chọn **Deploy from a branch**.
3. Chọn nhánh **main**, thư mục **/(root)** rồi bấm **Save**.
4. Khi trang triển khai xong, dùng **Visit site** để lấy địa chỉ mở trên máy tính hoặc điện thoại. Với tên repo trên, địa chỉ thường là `https://TEN_GITHUB.github.io/jlpt-n3-web/`.

Các lần cập nhật sau chỉ cần commit và push lên `main`. [Hướng dẫn GitHub Pages](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)

Trang đã nhúng dữ liệu ôn tập. Tên PDF và ảnh nguồn trong giao diện dùng để đối chiếu với tài liệu ở bản offline.
