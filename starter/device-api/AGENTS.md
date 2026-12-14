## Lệnh

- Chạy test: `npm test`
- Kiểm tra test và đặt tên: `npm run check`
- Chạy API: `npm start`
- Xem trạng thái git: `git status --short`

## Cấu trúc thư mục

- `src/server.js`: khởi tạo HTTP server và bảng `routes`
- `src/routes/devices.js`: các hàm xử lý route cho `/devices`
- `src/store/device_store.js`: đọc ghi dữ liệu thiết bị
- `src/lib/text.js`: hàm dùng chung `normalizeCode`, `compareCode`, `sameName`
- `src/lib/reply.js`: hàm trả JSON `reply` và `replyError`
- `scripts/check_names.js`: script kiểm tra quy ước đặt tên
- `data/devices.json`: dữ liệu sổ mượn thiết bị thật
- `test/start_server.js`: mở API cho các tệp test

## Quy ước code

- Tên tệp mã nguồn và test dùng chữ thường, nối bằng dấu `_`, ví dụ `device_store.js`, `devices.test.js`.
- Đường dẫn API dùng chữ thường, nối bằng dấu `-`, ví dụ `/devices/:code/borrow`.
- Hàm xử lý route đặt tên bắt đầu bằng `on` + việc (như `onListDevices`), viết trong `src/routes/devices.js` và khai báo trong `routes` ở `src/server.js`.
- Luôn gọi `normalizeCode`, `compareCode`, `sameName` trong `src/lib/text.js`, không viết lại hàm trùng chức năng.
- Trả kết quả bằng `reply` (`{ "ok": true, "data": ... }`) và trả lỗi bằng `replyError` (`{ "ok": false, "code", "message" }`) trong `src/lib/reply.js`.

## Không được làm

- Không sửa `data/devices.json` bằng tay hoặc để code/test ghi vào đó (đây là sổ mượn thật của nhóm).
- Không sửa `scripts/check_names.js` cho qua lỗi (đây là luật kiểm tên chung của nhóm).
- Không cài thêm gói npm ngoài (dự án dùng Node thuần `node:http`).
- Không tự `git commit` thay Nam (Nam đọc diff rồi mới commit).
