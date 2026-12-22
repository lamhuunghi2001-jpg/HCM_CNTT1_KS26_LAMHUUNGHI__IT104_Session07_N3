# Trả lời bài N3

- `header`: `position: sticky`, điểm tựa là khung cuộn của trang (viewport), `top: 0`, `z-index: 10`.
- `.menu-item`: `position: relative`, tạo điểm tựa cho nhãn tuyệt đối.
- `.new-tag`: `position: absolute`, `top: 0.75rem`, `right: 0.75rem`, `margin: 0`; điểm tựa là `.menu-item`.
- `.call-button`: `position: fixed`, `right: 1rem`, `bottom: 1rem`, `z-index: 20`; điểm tựa là khung nhìn.
- `footer`: tăng đệm dưới lên `5rem`.

Nếu bỏ `z-index` của nút cố định, phần tử vẫn bám khung nhìn nhưng thứ tự xếp lớp chỉ được quyết định theo thứ tự mã và vị trí của phần tử. Nút đứng trước `main` trong HTML, vì vậy thẻ món trong `main` có thể nằm sau nút trong thứ tự xếp lớp và che nút. `z-index` cho nút một giá trị nhỏ (1–100) đưa nút lên trên các thẻ món.
