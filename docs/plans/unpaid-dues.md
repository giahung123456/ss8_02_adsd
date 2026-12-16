# Chưa nộp quỹ Implementation Plan

> Plan lập từ spec đã duyệt. Mỗi bước có ô đánh dấu (`- [ ]`); làm xong một task thì dừng để Nam đọc diff và commit (agent không tự commit).

**Goal:** Thêm lệnh `node src/app.js unpaid <YYYY-MM>` in danh sách thành viên đang hoạt động chưa nộp đủ quỹ của một tháng kèm số tiền còn thiếu để chị Linh nhắn nhắc.

**Architecture:** Tạo tệp tính toán riêng `src/dues.js` (CommonJS) gồm `findUnpaid` (lọc và cộng dồn khoản nộp dương theo thành viên `active: true`) và `unpaidLines` (định dạng các dòng xuất). `src/app.js` chỉ đọc đối số, kiểm tra tháng bằng `parseMonth`, gọi `unpaidLines`, in kết quả và đặt mã thoát. Sổ `data/` chỉ đọc.

**Tech Stack:** Node 22, CommonJS (không thêm gói npm).

**Spec:** `docs/specs/unpaid-dues.md`

## Global Constraints

- CommonJS (`require`, `module.exports`); tái sử dụng `parseMonth`, `monthLabel` (`src/month.js`), `loadEntries`, `loadMembers`, `entriesOfMonth`, `MONTHLY_DUES` (`src/ledger.js`), `vnd` (`src/format.js`) và `samePerson` (`src/people.js`), không viết hàm trùng.
- Phần tính toán nằm trong `src/dues.js`; `src/app.js` chỉ nối lệnh và xử lý đối số/mã thoát.
- Lỗi in bằng `console.error`, mã thoát `1`.
- Không sửa `data/`; không cài thêm gói npm; không tự commit.
- `npm test` phải qua hết sau mỗi task.

---

### Task 1: Tạo hàm tính khoản đã nộp và phần còn thiếu trong `src/dues.js`

**Files:**
- Create: `src/dues.js`
- Create: `test/dues.test.js`

**Interfaces:**
- Consumes: `MONTHLY_DUES`, `entriesOfMonth` từ `src/ledger.js`; `samePerson` từ `src/people.js`.
- Produces: `findUnpaid(entries, members, month)` trả về `{ hasPayments, unpaid }`, trong đó `hasPayments` là `true` khi tháng có ít nhất một khoản `amount > 0`, còn `unpaid` là mảng `{ name, remaining }` theo thứ tự `data/members.json` gồm thành viên `active: true` có tổng nộp dương `< MONTHLY_DUES`.

- [ ] **Step 1: Viết `findUnpaid` trong `src/dues.js`**

Lọc các khoản trong tháng bằng `entriesOfMonth(entries, month)`, chỉ giữ khoản nộp dương (`amount > 0`, bỏ qua khoản chi âm). Nếu không có khoản nộp dương nào thì trả `{ hasPayments: false, unpaid: [] }`. Ngược lại, duyệt từng thành viên có `active === true` theo đúng thứ tự mảng `members`, cộng dồn các khoản dương khớp tên bằng `samePerson(entry.name, member.name)`, nếu tổng nhỏ hơn `MONTHLY_DUES` thì thêm `{ name: member.name, remaining: MONTHLY_DUES - paid }` vào `unpaid`. Export `{ findUnpaid }`.

- [ ] **Step 2: Viết unit test trong `test/dues.test.js`**

Kiểm `findUnpaid` trên dữ liệu thật (`loadEntries()`, `loadMembers()`):
- Tháng `2026-11`: `hasPayments === true`, `unpaid` gồm `[{ name: 'Nam', remaining: 100000 }, { name: 'Hà', remaining: 50000 }]` (xác nhận cộng dồn `"bình "` + `"Bình"`, không trừ khoản chi `-120000` của Linh, bỏ An `active: false`).
- Tháng `2026-10`: `hasPayments === true`, `unpaid` rỗng `[]`.
- Tháng `2026-12`: `hasPayments === false`, `unpaid` rỗng `[]`.

- [ ] **Step 3: Kiểm bằng test tự động**

Run: `npm test`
Expected (mã thoát 0): `# fail 0` (6 test cũ và các test `findUnpaid` trong `test/dues.test.js` đều qua)

---

### Task 2: Viết hàm định dạng dòng xuất `unpaidLines` trong `src/dues.js`

**Files:**
- Modify: `src/dues.js`
- Modify: `test/dues.test.js`

**Interfaces:**
- Consumes: `findUnpaid` (Task 1), `MONTHLY_DUES` từ `src/ledger.js`, `monthLabel` từ `src/month.js`, `vnd` từ `src/format.js`.
- Produces: `unpaidLines(entries, members, month)` trả về `string[]` đúng từng chữ cho cả ba nhánh: chưa có khoản nộp, mọi người đã nộp đủ, và có người còn thiếu.

- [ ] **Step 1: Thêm `unpaidLines` vào `src/dues.js`**

Gọi `findUnpaid(entries, members, month)` và `const label = monthLabel(month)`:
- Nếu `!hasPayments`: trả về mảng 1 phần tử `` [`Tháng ${label} chưa có khoản nộp nào trong sổ quỹ.`] ``.
- Nếu `unpaid.length === 0`: trả về mảng 1 phần tử `` [`Tháng ${label}: mọi người đã nộp đủ.`] ``.
- Ngược lại: dòng đầu là `` `Tháng ${label}: ${unpaid.length} người chưa nộp đủ (mức ${vnd(MONTHLY_DUES)})` ``, tiếp theo mỗi phần tử là `` `- ${item.name}: còn thiếu ${vnd(item.remaining)}` ``. Export `{ findUnpaid, unpaidLines }`.

- [ ] **Step 2: Bổ sung test định dạng dòng xuất trong `test/dues.test.js`**

Kiểm kết quả mảng dòng trả về từ `unpaidLines` cho các tháng `2026-11`, `2026-10`, `2026-12` khớp từng ký tự với `docs/specs/unpaid-dues.md`.

- [ ] **Step 3: Kiểm bằng test tự động**

Run: `npm test`
Expected (mã thoát 0): `# fail 0` (toàn bộ test cũ và test `unpaidLines` cho 3 tháng đều qua)

---

### Task 3: Nối lệnh `unpaid` vào `src/app.js` cho các tháng hợp lệ

**Files:**
- Modify: `src/app.js`

**Interfaces:**
- Consumes: `parseMonth` (`src/month.js`), `loadEntries`, `loadMembers` (`src/ledger.js`), `unpaidLines` (`src/dues.js`).
- Produces: nhánh `command === 'unpaid'` trong `main(args)` của `src/app.js` in từng dòng từ `unpaidLines` bằng `console.log` và trả mã thoát `0`; cập nhật danh sách lệnh ở dòng báo lệnh không có thành `total, unpaid`.

- [ ] **Step 1: Nối nhánh `unpaid` vào `src/app.js`**

Import `loadMembers` từ `./ledger` và `unpaidLines` từ `./dues`. Trong `main(args)`, khi `command === 'unpaid'` và `parseMonth(monthText)` hợp lệ, gọi `unpaidLines(loadEntries(), loadMembers(), month)` rồi in từng dòng bằng `console.log` và trả về `0`.

- [ ] **Step 2: Kiểm trên dữ liệu thật với tháng còn người thiếu, tháng đủ và tháng trống**

Run: `node src/app.js unpaid 2026-11`
Expected (mã thoát 0):
```text
Tháng 11/2026: 2 người chưa nộp đủ (mức 100.000 đ)
- Nam: còn thiếu 100.000 đ
- Hà: còn thiếu 50.000 đ
```

Run: `node src/app.js unpaid 2026-10`
Expected (mã thoát 0): `Tháng 10/2026: mọi người đã nộp đủ.`

Run: `node src/app.js unpaid 2026-12`
Expected (mã thoát 0): `Tháng 12/2026 chưa có khoản nộp nào trong sổ quỹ.`

---

### Task 4: Xử lý lỗi thiếu tháng hoặc tháng sai dạng và kiểm hồi quy phần cũ

**Files:**
- Modify: `src/app.js`

**Interfaces:**
- Consumes: `parseMonth` từ `src/month.js`.
- Produces: báo lỗi chuẩn bằng `console.error` kèm mã thoát `1` khi thiếu đối số tháng hoặc tháng sai dạng `YYYY-MM` trong nhánh `unpaid`.

- [ ] **Step 1: Thêm kiểm tra thiếu tháng và tháng sai dạng trong `src/app.js`**

Trong nhánh `command === 'unpaid'`:
- Nếu `monthText === undefined`: in `Cách dùng: node src/app.js unpaid <YYYY-MM>` bằng `console.error` và trả về `1`.
- Nếu `!month` (`parseMonth(monthText)` trả `null`): in `` `Tháng không hợp lệ: ${monthText} (cần dạng YYYY-MM, ví dụ 2026-11)` `` bằng `console.error` và trả về `1`.

- [ ] **Step 2: Kiểm hai trường hợp báo lỗi và kiểm hồi quy phần cũ**

Run: `node src/app.js unpaid`
Expected (mã thoát 1): `Cách dùng: node src/app.js unpaid <YYYY-MM>`

Run: `node src/app.js unpaid 2026-13`
Expected (mã thoát 1): `Tháng không hợp lệ: 2026-13 (cần dạng YYYY-MM, ví dụ 2026-11)`

Run: `node src/app.js total 2026-11`
Expected (mã thoát 0): `Tháng 11/2026: thu 300.000 đ, chi 120.000 đ (5 khoản)`

Run: `npm test`
Expected (mã thoát 0): `# fail 0`

Run: `git diff -- data/`
Expected (mã thoát 0): không in dòng nào (sổ quỹ trong `data/` không bị thay đổi)
