# 8-Puzzle Solver & Visualizer 🧩

Đây là một ứng dụng giao diện đồ họa (GUI) được xây dựng bằng Python và Tkinter, dùng để mô phỏng và giải quyết bài toán 8-Puzzle (Trò chơi xếp số 8 ô). Ứng dụng không chỉ tự động tìm đường đi tối ưu mà còn cung cấp khả năng trực quan hóa chi tiết quá trình tìm kiếm của hàng loạt thuật toán Trí tuệ Nhân tạo (AI) khác nhau.

## 🌟 Tính năng nổi bật

* **Trực quan hóa bảng Puzzle:** Giao diện trực quan mô phỏng bảng 3x3, hỗ trợ xem lại từng bước di chuyển (Prev, Next, Auto-play).
* **Hỗ trợ hơn 20 thuật toán AI:** Từ tìm kiếm cơ bản, tìm kiếm heuristic, tìm kiếm cục bộ, cho đến các phương pháp giải quyết bài toán thỏa mãn ràng buộc (CSP) và môi trường không chắc chắn.
* **Chế độ tự chơi (Manual Mode):** Cho phép người dùng tự giải puzzle bằng cách click chuột, có tích hợp bộ đếm thời gian và đếm số bước di chuyển.
* **Bảng theo dõi (Search Trace):** Hiển thị chi tiết từng bước của thuật toán, bao gồm trạng thái Node đang xét, tập danh sách chờ (Frontier), tập đã duyệt (Reached), và các Node con cùng giá trị Heuristic tương ứng.
* **Hỗ trợ Môi trường không chắc chắn (Uncertain Environment):** Có khả năng giải quyết bài toán với tập trạng thái Belief (Belief States) khi không biết chính xác trạng thái bắt đầu.

## 🧠 Các thuật toán được tích hợp

Ứng dụng chia các thuật toán thành nhiều nhóm để bạn dễ dàng thử nghiệm và so sánh:

### 1. Tìm kiếm mù (Uninformed Search)

* BFS (Breadth-First Search) - Hỗ trợ 2 cách cài đặt (kiểm tra đích sớm và kiểm tra đích muộn)
* DFS (Depth-First Search)
* IDS (Iterative Deepening Search)
* UCS (Uniform Cost Search)

### 2. Tìm kiếm có thông tin (Informed / Heuristic Search)

* Greedy Search (Tìm kiếm tham lam)
* A* Search
* IDA* (Iterative Deepening A*)

### 3. Tìm kiếm cục bộ (Local Search)

* Simple Hill Climbing (Leo đồi đơn giản)
* Steepest Ascent Hill Climbing (Leo núi dốc nhất)
* Stochastic Hill Climbing (Leo núi ngẫu nhiên)
* Random-Restart Hill Climbing (Leo núi lặp lại ngẫu nhiên)
* Local Beam Search
* Simulated Annealing (Luyện kim)

### 4. Bài toán thỏa mãn ràng buộc (CSP)

* Backtracking (Quay lui thuần)
* Forward Checking (Quay lui kết hợp kiểm tra trước)
* AC-3 (Arc Consistency 3)
* Min-Conflicts

### 5. Môi trường không chắc chắn (Uncertainty)

* AND-OR Graph Search
* Belief State Search (Tìm kiếm trên tập trạng thái)

## 📏 Các hàm Heuristic được sử dụng

Bạn có thể tùy chọn hàm đánh giá (Heuristic/Metric) cho các thuật toán có thông tin:

* **Manhattan:** Tổng khoảng cách di chuyển dự kiến của các ô về đúng vị trí đích.
* **Số ô sai (Misplaced Tiles):** Số lượng ô đang đứng sai vị trí so với đích.
* **Dãy ngược (Inversion):** Dựa trên số lượng cặp ô bị ngược thứ tự.
* **Swap:** Đếm số phép hoán đổi cần thiết để đưa mảng về đích (bỏ qua quy tắc chỉ được đổi với ô trống).

## 🚀 Hướng dẫn Cài đặt & Chạy chương trình

Chương trình chỉ sử dụng các thư viện chuẩn của Python, không yêu cầu cài đặt thêm các gói bên ngoài (như `pip install`).

1. **Yêu cầu hệ thống:** Có cài đặt Python 3.x trên máy.
2. **Cách chạy:**
Mở terminal hoặc command prompt tại thư mục chứa file code và chạy lệnh:
```bash
python 8puzzle_buoi13.py

```



## 🎮 Cách sử dụng

### 1. Chế độ Tự động giải (Auto-Solver)

* **Initial state / Goal state:** Nhập chuỗi 9 ký tự (từ 0 đến 8), trong đó `0` đại diện cho ô trống. (Ví dụ mặc định: Start = `531620478`, Goal = `012345678`).
* **Chọn Thuật toán:** Chọn thuật toán muốn chạy trong mục *Search algorithm*.
* **Chọn Heuristic:** Tùy thuộc vào thuật toán, bạn có thể chọn hàm `g(n)` hoặc `h(n)`.
* Bấm **Solve Puzzle**. Bảng bên phải sẽ hiển thị các chỉ số (Runtime, Nodes expanded, Search depth...) và bảng Trace sẽ cập nhật bên dưới. Quá trình di chuyển sẽ được mô phỏng tự động ở bảng trung tâm.

### 2. Chế độ Tự chơi (Manual Mode)

* Bấm nút **Manual Play** ở khu vực điều khiển dưới bảng Puzzle.
* Click vào các ô nằm kề với ô trống (ô màu xám) để di chuyển chúng.
* Ứng dụng sẽ tự động tính thời gian (giây) và số bước bạn đã đi. Nếu mảng khớp với Goal State, hệ thống sẽ thông báo chiến thắng. Bấm **Reset** để chơi lại từ đầu.

### 3. Phân tích Trace

* Bạn có thể dùng nút **Prev trace** và **Next trace** ở cuối màn hình để xem hệ thống đã duyệt cây như thế nào (Node nào được lấy ra, Node nào được thêm vào Frontier, Node nào bị loại...).
* Nhấn phím tắt **T** (trên bàn phím) để mở một cửa sổ mới hiển thị bảng log chi tiết toàn bộ quá trình tìm kiếm của thuật toán.
