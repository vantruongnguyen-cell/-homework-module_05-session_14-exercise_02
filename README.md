# Bài 2: Vận dụng cơ bản - "Vẽ biểu đồ sức khỏe VPS" (Grafana & PromQL)

**Môn học:** [BE-105] DevOps — Buổi 14: Tạo dashboard với Grafana  
**Mục tiêu:** Tạo Dashboard giám sát sức khỏe máy chủ (VPS) trên Grafana gồm 2 biểu đồ chính: mức sử dụng CPU (%) và dung lượng RAM còn trống (MB/GB).

---

## 1. Cấu hình Dashboard & Câu truy vấn PromQL

### Biểu đồ 1: Mức sử dụng CPU hiện tại (`Time series`)
- **Tên Panel:** `CPU Usage (%)`
- **Loại biểu đồ (Visualization):** `Time series`
- **Metric gốc:** `node_cpu_seconds_total`
- **Câu truy vấn PromQL:**
  ```promql
  100 - (avg by (instance) (rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)
  ```
- **Giải thích truy vấn:**
  - `node_cpu_seconds_total{mode="idle"}`: Lấy bộ đếm thời gian CPU ở trạng thái nhàn rỗi (`idle`).
  - `rate(...[5m])`: Tính tốc độ tăng trung bình của thời gian nhàn rỗi mỗi giây trong 5 phút gần nhất.
  - `avg by (instance) (...) * 100`: Tính phần trăm trung bình CPU nhàn rỗi trên toàn bộ các nhân CPU của từng máy chủ (`instance`).
  - `100 - ...`: Lấy `100%` trừ đi phần trăm nhàn rỗi để thu được **phần trăm CPU đang sử dụng**.
- **Cấu hình Unit (thanh cài đặt bên phải):**
  - Vào **Standard options** -> **Unit** -> chọn **Misc -> Percent (0-100)**.

---

### Biểu đồ 2: Tổng lượng RAM còn trống (`Stat`)
- **Tên Panel:** `Free Memory`
- **Loại biểu đồ (Visualization):** `Stat` (hiển thị 1 con số lớn)
- **Metric gốc:** `node_memory_MemFree_bytes`
- **Câu truy vấn PromQL:**
  ```promql
  node_memory_MemFree_bytes
  ```
- **Cấu hình Unit (thanh cài đặt bên phải):**
  - Vào **Standard options** -> **Unit** -> chọn **Data -> Bytes** (`bytes`) hoặc **Data -> Megabytes (MB)**.

---

## 2. Giải đáp câu hỏi bẫy: Quy đổi Bytes sang MB / GB trên Grafana

> **Câu hỏi:** Truy vấn `node_memory_MemFree_bytes` trả về dữ liệu tính bằng Bytes. Làm sao để hiển thị đẹp dưới dạng MB hoặc GB trên Grafana mà không cần nhân chia thủ công trong câu truy vấn?

**Đáp án:**
1. Giữ nguyên câu truy vấn PromQL gốc là `node_memory_MemFree_bytes` (không viết thêm phép chia `/ 1024 / 1024` trong PromQL).
2. Trên giao diện chỉnh sửa Panel của Grafana, mở thanh cài đặt bên phải (**Panel options**).
3. Tìm mục **Standard options** -> **Unit**.
4. Chọn đúng đơn vị gốc của metric là **Bytes** (`Data -> Bytes` hoặc `Data -> bytes(IEC)`).
5. **Cơ chế hoạt động:** Khi biết đơn vị đầu vào là **Bytes**, Grafana sẽ tự động quy đổi và hiển thị kèm hậu tố phù hợp (`KB`, `MB`, `GB`, `TB`...) theo độ lớn thực tế của con số một cách trực quan, gọn đẹp và chính xác. (Nếu muốn cố định luôn đơn vị Megabytes, có thể chọn trực tiếp **Data -> Megabytes (MB)** tại mục **Unit** này).

---

## 3. Các bước thực hiện trên Grafana

1. Mở Grafana, vào **Dashboards** -> **New** -> **New dashboard**.
2. Tạo Panel 1 (**Add visualization**), chọn Data Source **Prometheus**, chuyển query sang chế độ **Code**, dán truy vấn tính `% CPU`, chọn Visualization là **Time series** và chỉnh **Unit** thành **Percent (0-100)**.
3. Tạo Panel 2 (**Add** -> **Visualization**), chọn Data Source **Prometheus**, nhập truy vấn `node_memory_MemFree_bytes`, chọn Visualization là **Stat** và chỉnh **Unit** thành **Bytes** (hoặc **Megabytes (MB)**).
4. Bấm **Save** để lưu Dashboard (ví dụ: `VPS Health Dashboard`).
