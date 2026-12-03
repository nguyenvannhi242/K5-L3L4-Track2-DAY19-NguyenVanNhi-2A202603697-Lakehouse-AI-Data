# Báo cáo cá nhân — Lab 19

## 1. Thông tin

- Họ và tên: Nguyễn Văn Nhi
- MSSV: 2A202603697
- Lớp: L3L4 - Track 2
- Repo bài nộp: [Repo Lab Day 19](https://github.com/nguyenvannhi242/K5-L3L4-Track2-DAY19-NguyenVanNhi-2A202603697-Lakehouse-AI-Data)
- Mốc bài nộp: Mã nguồn đã kiểm thử ở `24a6089`, bằng chứng ở `3c3dca7`, báo cáo ở commit `Finalize Lab 19 individual report`.
- Python, hệ điều hành và phiên bản dependency thực tế: Python 3.12.16 trên Windows, pytest 8.4.2, NumPy 2.0.2.

## 2. Tóm tắt cách làm

M1–M5 và S1 đã qua autograder. Run manifest ghim snapshot và cấu hình của lượt chạy để đọc lại dữ liệu v1 sau khi cập nhật v2. Thử nghiệm xóa theo dõi khả năng đọc snapshot và sự tồn tại của file qua ba bước: xóa logic, expire snapshot và dọn file orphan. Các vector cũ được giữ lại và chỉ các khóa nội dung, model và dimension mới cần tính vector. Truy vấn theo depot và region dùng thông tin phân vùng để bỏ qua file. Lab mô phỏng các thao tác này bằng engine JSON/JSONL và embedder xác định từ hash.

## 3. Kết quả và bằng chứng

Kết quả kiểm thử ứng với commit mã nguồn `24a6089`. Commit `3c3dca7` lưu bốn tệp bằng chứng. FROZEN khớp 17/17 tệp. Autograder core đạt 8/8 test, edge và FROZEN đạt 20/20 test, stretch đạt 2/2 test. [Mã nguồn](../../lab/src/template.py) · [Log core](../../lab/results/pytest-core.txt) · [Log edge và FROZEN](../../lab/results/pytest-edge.txt) · [Log stretch](../../lab/results/pytest-stretch.txt)

### M1 — Time Travel và Run Manifest

Manifest ghim snapshot v1 `1001`. Đọc lại theo manifest trả về phí COD **1,5%** cho `CHUNK-COD-01A` và đủ 8 hash của corpus v1. Snapshot mới nhất cho phí **2,0%**, và con trỏ hiện tại vẫn ở v2 sau lần đọc lịch sử. Hai test M1 đạt. [Run manifest](../../lab/results/run_manifest.json)

### M2 — Direct Path và Catalog

Direct path đọc được **8 dòng** từ metadata. Thử ghi qua direct path trả về `PermissionError`. Ghi qua catalog tạo snapshot mới với **9 dòng**. Một test M2 đạt.

### M3 — Delete-But-Still-There

Sau xóa logic, `CHUNK-RECALL-01` biến mất khỏi snapshot mới nhất nhưng vẫn đọc được từ snapshot cũ, và file vẫn tồn tại. Sau expire, đọc snapshot cũ qua catalog trả về `KeyError` trong khi file vẫn còn. Dọn orphan xóa file thu hồi khỏi đĩa. Hai test M3 đạt.

### M4 — Hash-Keyed Incremental Re-Embed

Khóa `(chunk_hash, model_id, dimension)` cho phép giữ lại vector đã tính. Embedder được gọi **8 lần** khi nạp v1 ở 64 chiều, **2 lần** khi cập nhật v2 ở 64 chiều và **8 lần** khi chuyển v2 sang 128 chiều. Kết quả có **18 hàng vector**, gồm cả 64 và 128 chiều. Hai test M4 đạt.

### M5 — Partition Pruning

Bộ lọc depot `HN-CG` và tiền tố region `HN` quét **1/4 file**, bỏ qua **3/4 file** và trả đúng `CHUNK-COD-01A`, `CHUNK-COD-01B`. Một test M5 đạt.

### Stretch S1: v2→v3 (tùy chọn, +5)

Sau nâng cấp lên format v3 và xóa logic `CHUNK-SLA-04B`, snapshot v2 vẫn đọc được **8 dòng**, còn snapshot v3 đọc được **7 dòng**. Bảy dòng có `_row_id` riêng biệt và engine tạo file JSON `puffin/dv-*.json` mô phỏng deletion vector. Hai test S1 đạt. S1 được chấm bonus riêng. [Log stretch](../../lab/results/pytest-stretch.txt)

## 4. Quyết định kỹ thuật

Dùng khóa `(chunk_hash, model_id, dimension)` để quyết định vector nào có thể tái sử dụng. Đầu vào là các chunk hiện tại và danh sách vector đã tính. Đầu ra giữ toàn bộ hàng cũ và bổ sung vector cho các khóa còn thiếu. Khi cập nhật v1 lên v2 ở 64 chiều, sáu chunk dùng lại vector và hai chunk đổi nội dung được tính lại. Việc giữ hàng cũ làm tăng dung lượng lưu trữ, đồng thời cho phép hai dimension cùng tồn tại trong giai đoạn chuyển đổi. Embedder của lab sinh vector xác định từ hash để kiểm số lần gọi và kích thước vector. Chất lượng truy hồi ngữ nghĩa nằm ngoài phạm vi kiểm thử này.

## 5. Khó khăn và cách xử lý

Trong PowerShell ban đầu, `python --version` báo không tìm thấy lệnh và `py -0p` không liệt kê bản Python nào. Môi trường `.venv` được tạo bằng Python 3.12.16 đi kèm Codex. Lần cài requirements đầu tiên bị chặn khi kết nối PyPI với lỗi `WinError 10013`. Cài lại với quyền truy cập mạng đã lấy đúng phiên bản pytest và NumPy theo requirements. Sau đó, `pip check` thành công, FROZEN khớp 17/17 tệp và smoke chạy với mã thoát 0.

## 6. Tự đánh giá và sử dụng AI

Codex đã hỗ trợ lập kế hoạch, thiết lập môi trường, triển khai TODO 1–7, chạy kiểm thử và tóm tắt kết quả từ các log.

CP0 đạt kiểm tra môi trường và smoke. Với CP1–CP5, kết quả tự kiểm theo thứ tự là 2/2, 1/1, 2/2, 2/2 và 1/1 test. Các milestone bắt buộc M1, M3 và M4 đều qua autograder. S1 qua cả hai test stretch. Điểm chính và bonus do TA xác nhận khi đối chiếu code, bằng chứng và phần giải thích. [Rubric](../../docs/RUBRIC.md)

Việc kiểm chứng trong phiên thực hiện dùng checker FROZEN, autograder core và stretch, cùng bộ test edge và FROZEN. Manifest được đối chiếu với snapshot v1 và sao chép nguyên trạng từ lần chạy M1. Các lần kiểm thử này do Codex thực hiện.

## 7. Tài liệu tham khảo

- Hướng dẫn triển khai và cách lưu bằng chứng. [Student Guide](../../docs/student_guide.md)
- Yêu cầu từng bài tập và tiêu chí chấm. [Bài tập](../../docs/exercises.md) · [Rubric](../../docs/RUBRIC.md)
- Chi tiết triển khai và giới hạn của engine mô phỏng. [Lakehouse engine](../../lab/src/lakehouse_engine.py) · [Phạm vi mô phỏng](../../docs/references/README.md)
- Quy định sử dụng AI và danh mục bài nộp. [Quy định](../../docs/RULES.md) · [Hướng dẫn nộp](../../docs/SUBMISSION.md)
