# Nhà trọ Meli

Game quản lý nhà trọ nhẹ nhàng, chơi trên trình duyệt điện thoại. Game chạy trên web tại https://haihaung.github.io/nha-tro-meli/ (GitHub Pages, cập nhật từ nhánh `main`).

## Cách làm việc với mình

- Xưng "mình – bạn".
- Nói kết luận trước, lý do sau.
- Viết ngắn gọn, rõ ràng cho người mới, không dùng từ kỹ thuật khi không cần.
- Không xoá hay ghi đè file khi chưa hỏi. Sao lưu trước khi sửa lớn.
- Không bịa số liệu.
- Hỏi trước khi gửi, commit, đẩy lên GitHub hay gộp vào `main`.
- Tên file viết chữ thường, không dấu, nối bằng gạch ngang.

## Tài liệu thiết kế

- `gdd-nha-tro-meli-v2.docx`: GDD (ba trụ cột: cá nhân hoá, tình huống hài hước, chạm để hoàn thành nhiệm vụ). Ý tưởng mới phải phục vụ ít nhất một trụ cột.
- `tham-khao/adorable-home/design.md`: design system tham khảo (viền mực 2px, không bóng đổ, nền kem ấm, cam san hô là điểm nhấn duy nhất).

## Code

- Toàn bộ game nằm trong một file `index.html` (HTML, CSS, JS thuần, không có bước build).
- Trạng thái lưu trong `S`, cất ở localStorage khoá `nha-tro-meli-v1`. Bản lưu cũ được nâng cấp trong `fix()`.
- `const FOOD=true`: bật bếp, siêu thị và khẩu vị khách. Đổi thành `false` để tắt mà vẫn giữ code.
- Ưu tiên bản điện thoại (màn hình ≤ 600px). Bản máy tính tạm để nguyên.
- Thử game: chạy `python3 -m http.server 8123` rồi mở http://localhost:8123/ ở khung điện thoại (375px và 360px).
