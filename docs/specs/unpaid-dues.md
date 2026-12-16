# Spec: lệnh in người chưa nộp quỹ tháng

Ngày: 17/12/2026 · Người viết: agent (Antigravity, sau buổi hỏi đáp) · Người duyệt: Nam · Trạng thái: đã duyệt
Yêu cầu gốc của chị Linh: "Cuối tháng chị phải dò sổ xem ai chưa nộp quỹ. Thêm lệnh in ra ai chưa nộp quỹ tháng."

## User story
Là người giữ quỹ của nhóm, mình muốn in danh sách người đang trong nhóm chưa nộp đủ quỹ của một tháng kèm số tiền còn thiếu, để nhắn nhắc riêng từng người trước ngày 05 tháng sau.

## Tiêu chí chấp nhận
Chạy ở thư mục `group-fund`, trên dữ liệu thật `data/ledger.json` và `data/members.json` (mức quỹ `MONTHLY_DUES` là 100.000 đ; chỉ tính thành viên có `active: true` theo thứ tự trong `data/members.json`; cộng dồn nhiều lần nộp dương theo `samePerson`; bỏ qua khoản chi số âm). Mỗi tiêu chí gồm lệnh, các dòng in ra đúng từng chữ và mã thoát:

1. `node src/app.js unpaid 2026-11` → `Tháng 11/2026: 2 người chưa nộp đủ (mức 100.000 đ)`, `- Nam: còn thiếu 100.000 đ`, `- Hà: còn thiếu 50.000 đ` → mã thoát 0. (Bình nộp 50.000 đ hai lần với tên khác hoa thường và khoảng trắng thừa nên đủ; Linh nộp 150.000 đ và có khoản chi âm không bị trừ nên đủ; An đã rời nhóm nên không tính.)
2. `node src/app.js unpaid 2026-10` → `Tháng 10/2026: mọi người đã nộp đủ.` → mã thoát 0.
3. `node src/app.js unpaid 2026-12` → `Tháng 12/2026 chưa có khoản nộp nào trong sổ quỹ.` → mã thoát 0.
4. `node src/app.js unpaid` → `Cách dùng: node src/app.js unpaid <YYYY-MM>` → mã thoát 1 (in ra stderr).
5. `node src/app.js unpaid 2026-13` → `Tháng không hợp lệ: 2026-13 (cần dạng YYYY-MM, ví dụ 2026-11)` → mã thoát 1 (in ra stderr).
6. Phần cũ không đổi: `npm test` qua hết (`# fail 0`), `node src/app.js total 2026-11` in `Tháng 11/2026: thu 300.000 đ, chi 120.000 đ (5 khoản)` và `git diff -- data/` trống (sổ `data/` không đổi) → mã thoát 0.

## Ngoài phạm vi
- Gửi tin nhắn nhắc tự động (lệnh chỉ in ra màn hình để chị Linh tự nhắn).
- Ghi hay sửa sổ quỹ trong `data/` (`data/ledger.json`, `data/members.json`).
- Chuyển tiền nộp dư sang tháng sau (phần nộp dư tháng này không cấn trừ sang tháng khác).
- Tính thành viên theo ngày vào hoặc ngày rời nhóm (chỉ xét trạng thái `active` lúc chạy lệnh).
- Giao diện web.

## Ràng buộc (từ AGENTS.md)
CommonJS; lệnh mới tính trong tệp riêng ở `src/`, `src/app.js` chỉ nối lệnh; dùng `parseMonth`, `monthLabel`, `vnd`, `samePerson` có sẵn; lỗi in bằng `console.error`, mã thoát 1; không sửa `data/`; không cài thêm gói npm; agent không tự commit.

## Các cách đã cân nhắc
- Chọn: lệnh riêng `unpaid <YYYY-MM>` in ra màn hình. Nhỏ nhất, đúng việc nhắn nhắc.
- Bỏ: thêm vào lệnh `total`. Báo cáo thu chi dài thêm mà vẫn phải chọn tháng.
- Bỏ: tự gửi tin nhắn nhắc. Cần tài khoản nhắn tin, chị Linh không cần.

## Để người làm tự chọn
Tên hàm, tên tệp tính toán mới trong `src/`.
