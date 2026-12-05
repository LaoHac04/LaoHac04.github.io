# LaoHac04.github.io - WannaPlay PayOS App Links

Site tĩnh phục vụ Android App Links cho ứng dụng **WannaPlay** (`com.example.wannaplay`).

## Cấu trúc
- `.nojekyll`: Đảm bảo GitHub Pages publish thư mục `.well-known/`.
- `.well-known/assetlinks.json`: Khai báo xác minh Android App Links cho `com.example.wannaplay`.
- `payment/result/index.html`: Trang dự phòng cho `https://laohac04.github.io/payment/result/`.
- `payment/cancel/index.html`: Trang dự phòng cho `https://laohac04.github.io/payment/cancel/`.

## Lưu ý trước khi publish
1. Thay `REPLACE_WITH_RELEASE_SHA256_CERT_FINGERPRINT` trong `.well-known/assetlinks.json` bằng SHA-256 fingerprint của chứng chỉ ký bản **release** (định dạng `AA:BB:CC:...`, chữ in hoa).
2. Không dùng fingerprint của `debug.keystore` cho cấu hình production.
3. Push nội dung thư mục này lên repository `https://github.com/LaoHac04/LaoHac04.github.io` (nhánh `main`, thư mục gốc `/`) và bật GitHub Pages.
