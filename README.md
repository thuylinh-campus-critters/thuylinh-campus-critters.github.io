# Campus Critters

Game khám phá khuôn viên trường cùng các bạn thú: nhiệm vụ, câu đố, mã QR check-in, huy hiệu, ba ngôn ngữ (Việt, Anh, Hàn).
캠퍼스 탐험 게임 · Campus exploration game. Chạy hoàn toàn trên trình duyệt, không cần máy chủ hay đăng nhập.

## Chạy thử trên máy

```bash
python3 -m http.server 8000
```

Mở http://localhost:8000

## Đăng lên GitHub Pages (tên miền miễn phí `thuylinh-campus-critters.github.io`)

1. Repo công khai tên `thuylinh-campus-critters.github.io` thuộc tổ chức `thuylinh-campus-critters`.
2. Đẩy mã lên nhánh `main`.
3. Vào Settings, Pages, Source chọn "Deploy from a branch", nhánh `main`, thư mục `/ (root)`, bấm Save.
4. Sau 1 đến 2 phút, game chạy ở `https://thuylinh-campus-critters.github.io/`.

Mã QR trong game tự lấy địa chỉ trang đang mở, nên hãy in mã QR sau khi trang đã chạy ở địa chỉ thật.

## Cần thay bằng thông tin thật

- `index.html`, hằng `INFO`: giờ đóng cửa thư viện và mã ở ký túc xá hiện là dữ liệu mẫu.
- `photos/b<số tòa>.jpg`: ảnh thật của từng tòa (xem `photos/README.md`).

## Ghi chú

- Điểm, huy hiệu và ảnh check-in chỉ lưu trên trình duyệt của người chơi.
- Bảng xếp hạng chung cần máy chủ lưu điểm; bản này chỉ lưu điểm trên máy.
- `qrcode.js` là thư viện qrcode-generator 1.4.4 (MIT, Kazuhiko Arase).
