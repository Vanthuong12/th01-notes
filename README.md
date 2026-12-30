# TH01 - Ứng dụng ghi chú đa màn hình (th01-notes)

## Nhật ký quá trình học (PLAI)

- **PC1 (Hiểu đề bài):** Xác nhận luồng 3 màn hình (Danh sách, Chi tiết, Thêm/Sửa); mô hình dữ liệu tối thiểu gồm `id`, `title`, `content`; hiển thị danh sách bằng `FlatList`; tách component `NoteCard` nhận dữ liệu qua props.
- **Trả lời gợi mở PC1:**
  1. **Danh sách linh hoạt:** Sử dụng `FlatList` để render danh sách ghi chú thay vì lặp thủ công.
  2. **Thuộc tính tối thiểu:** Mỗi ghi chú có `id` duy nhất, `title`, `content`.
  3. **Kiểm tra rỗng:** Validate bằng `.trim()` trước khi cập nhật state `useState`.
- **PC2 (Tìm cách giải quyết):** Quản lý state tập trung tại `App.js` (`notes`, `currentScreen`, `selectedNoteId`); điều hướng bằng render có điều kiện; tách `src/components/NoteCard.js` và `src/screens/` (`NotesListScreen.js`, `NoteDetailScreen.js`, `NoteFormScreen.js`); kiểm tra `.trim()` và `Alert` khi lưu.
- **Trả lời gợi mở PC2:**
  1. **Xóa ghi chú:** Dùng `setNotes((prev) => prev.filter((n) => n.id !== selectedNoteId))`, reset `selectedNoteId` về `null` và quay về màn hình danh sách.
  2. **Phân biệt Thêm / Sửa:** Dựa vào `selectedNoteId` (hoặc ghi chú đang chọn); nếu `null` thì tạo mới, nếu có thì cập nhật bằng `.map()`.
  3. **Điều hướng không dùng thư viện:** Render có điều kiện theo `currentScreen` tại `App.js` kèm các hàm chuyển màn hình tập trung.

## Minh chứng

### PC1 - Cấu trúc thư mục dự án
![Cấu trúc dự án TH01](images/pc1-explorer.png)

### PC2 - Giao diện ứng dụng (Danh sách, Chi tiết, Thêm/Sửa)
![Giao diện ứng dụng ghi chú TH01](images/pc2-screens.png)