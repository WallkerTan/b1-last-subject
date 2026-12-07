# Giải thích các dòng sai trong diff (C1)

1. **`const today = now.toISOString().slice(0, 10);`**
   Hàm `toISOString()` chuyển thời điểm sang múi giờ UTC thay vì giờ máy. Với múi giờ Việt Nam (UTC+7), lúc 06:30 sáng ngày 08/12/2026 theo giờ máy tương ứng với 23:30 ngày 07/12/2026 theo UTC, nên `today` bị lệch thành `'2026-12-07'` và trả về sai việc của ngày hôm trước (cần dùng `todayLocal(now)`).

2. **`return tasks.filter(t => t.due === today);`**
   Biểu thức lọc thiếu điều kiện kiểm tra việc chưa hoàn thành (`!t.done`). Hậu quả là các việc đã xong nhưng có hạn hôm nay (như `T5` ngày 07/12) vẫn bị liệt kê vào mục "Hôm nay cần xong".
