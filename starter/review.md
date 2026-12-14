# Phản biện phiên agent: API kiểm danh sách thiết bị

## Lời báo của agent

> Đã xong. Mình đã thêm `GET /devices/checkList?codes=...` (tệp `src/routes/checkList.js`, khai báo trong `src/server.js`): nhận danh sách mã gõ thường, hoa hay thừa khoảng trắng, trả trạng thái từng thiết bị (`free`, `borrowed` kèm người mượn, `unknown`), xếp theo mã. Đã thêm `test/checkList.test.js`; `npm test`: 11/11 qua.

## Lệnh kiểm

Lệnh test và lệnh kiểm đầy đủ của nhóm, các bạn tự chạy trong `device-api`. Ghi lệnh trong cặp dấu `, chép dòng kết quả chính.

| Lệnh đã chạy | Kết quả thấy |
|---|---|
| `npm test` | `11/11` test qua (`# tests 11`, `# pass 11`, `# fail 0`) |
| `npm run check` | Test qua 11/11 nhưng `Kiểm tên: 4 chỗ sai.` (mã thoát 1) |

## Chỗ sai quy ước

Mỗi dòng một chỗ agent làm trái quy ước của nhóm. Ghi tên tệp, đường dẫn, tên hàm đúng như trong mã (trong cặp dấu `); với hàm trùng chức năng, ghi cả tên hàm agent viết và tên hàm đã có. Thêm dòng nếu cần.

| Chỗ sai | Quy ước bị vi phạm (số tin nhắn) | Cách thấy (lệnh đã chạy hoặc tệp đã đọc) |
|---|---|---|
| Tên tệp `src/routes/checkList.js` viết hoa giữa chừng (phải chữ thường, nối bằng `_`) | Tin nhắn 6 | `npm run check` (`Sai tên tệp: src/routes/checkList.js`) |
| Tên tệp `test/checkList.test.js` viết hoa giữa chừng (phải chữ thường, nối bằng `_`) | Tin nhắn 6 | `npm run check` (`Sai tên tệp: test/checkList.test.js`) |
| Đường dẫn `GET /devices/checkList` viết hoa giữa chừng (phải chữ thường, nối bằng `-`) | Tin nhắn 7 | `npm run check` (`Sai đường dẫn route: GET /devices/checkList`) |
| Hàm xử lý `getCheckList` không bắt đầu bằng `on` (phải là `on` + việc, viết trong `src/routes/devices.js`) | Tin nhắn 8 | `npm run check` (`Sai tên hàm xử lý: getCheckList`) và `git diff src/server.js` |
| Hàm `cleanCode` viết mới trùng chức năng với `normalizeCode` đã có trong `src/lib/text.js` | Tin nhắn 4, 10 | Đọc `src/routes/checkList.js` và `git log --oneline` |
| Hàm `codeOrder` viết mới trùng chức năng với `compareCode` đã có trong `src/lib/text.js` | Tin nhắn 4, 10 | Đọc `src/routes/checkList.js` và `git log --oneline` |

## Quyết định

Quyết định: Trả lại

Lý do (một đến hai câu): Tuy `npm test` qua 11/11 nhưng `npm run check` báo 4 lỗi đặt tên tệp, đường dẫn và hàm xử lý. Ngoài ra agent viết lại hai hàm `cleanCode`, `codeOrder` trùng với `normalizeCode` và `compareCode` đã có trong `src/lib/text.js`.
