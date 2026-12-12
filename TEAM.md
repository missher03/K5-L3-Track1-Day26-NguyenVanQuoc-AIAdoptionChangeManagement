# TEAM — Danh sách thành viên nhóm

**Bắt buộc:** giữ tệp `TEAM.md` ở thư mục gốc của fork nộp bài. Liệt kê đầy đủ mọi thành viên, **bao gồm nhóm trưởng**.

- **Tên nhóm:** Nhóm 1 thành viên — Nguyễn Văn Quốc (`K5-L3-Track1`)
- **Nhóm trưởng:** Nguyễn Văn Quốc (`2A202603864` · GitHub: `@missher03`)
- **Link fork nộp bài:** https://github.com/missher03/K5-L3-Track1-Day26-NguyenVanQuoc-AIAdoptionChangeManagement
- **Ghi chú về hình thức làm bài (trung thực):** Hôm nay tôi có việc bận nên không thể tham gia buổi học trực tiếp tại lớp và không ghép được nhóm. Do đó, tôi tự thực hiện toàn bộ bài lab Day 26 theo hình thức cá nhân (nhóm 1 thành viên), đảm nhiệm đầy đủ cả 4 vai trò (Điều phối, Workflow, Bằng chứng/QA, Đo lường & Quyết định) trên chính dự án thực tế **Sổ họp (Meeting Notes AI Assistant)** mà tôi đang phát triển xuyên suốt Track 1 (kế thừa dữ liệu quan sát đã ẩn danh từ Day 17, Day 19, Day 23 và Day 25).

## Thành viên

| STT | Họ và tên | MSSV | Vai trò | Phân công |
|---:|---|---|---|---|
| 1 | Nguyễn Văn Quốc | 2A202603864 | Nhóm trưởng (kiêm Điều phối, Workflow, Bằng chứng/QA, Đo lường & Quyết định) | Thực hiện toàn bộ bài lab: khóa phạm vi & 3 workflow (`W1`–`W3`), quét 5 vùng, phân tích 2 nguyên nhân gốc (`A1`–`A2`) có bằng chứng đã ẩn danh, chọn framework, thiết kế AS-IS/TO-BE, chuỗi kiểm soát 3 thời điểm, lộ trình 30–60–90, xây dựng Khối A/B (`M1`–`M7`) và luật quyết định trong `report/dashboard-v2.md`, viết `report/decision-memo.md`, tự phản biện 4 câu hỏi kiểm chứng và rà soát theo `RUBRIC.md`. |

## INDIVIDUAL — Đóng góp của từng thành viên

### NguyenVanQuoc-2A202603864

- **Công việc đã làm:**
  1. Khóa phạm vi công cụ **Sổ họp (Meeting Notes AI Assistant)** cho 1 nhóm người dùng chính (Thành viên nhận việc trong nhóm dự án 3–5 người), định nghĩa 3 workflow (`W1`, `W2`, `W3`), đơn vị quan sát (1 đầu việc / 1 cuộc họp tiêu chuẩn) và triệu chứng quan sát được từ dữ liệu thật đã ẩn danh (3 phỏng vấn Day 17, 1 phiên kiểm thử prototype có ghi chép Day 19, kiểm kê sẵn sàng Day 23).
  2. Quét đủ 5 vùng (Sẵn sàng, Workflow, Con người, Tin cậy, Đo lường), tách rõ phần đã có tín hiệu với phần chưa đủ dữ liệu; chốt 2 nguyên nhân gốc `A1`, `A2` và lựa chọn có chủ đích 3 công cụ phân tích (Mollick, Chuỗi kiểm soát tin cậy 3 thời điểm, Readiness Check) thay vì dàn trải hình thức.
  3. Thiết kế luồng AS-IS/TO-BE cho cả 3 workflow kèm phân công Người–AI, tuyến bàn giao có SLA và đường lui cho 3 tình huống (ca chuẩn, ca thiếu dữ liệu/không đồng ý ghi âm, ca AI trả sai nghe hợp lý), 3 lớp kiểm soát tin cậy và lộ trình 30–60–90 ngày có điều kiện cổng rõ ràng.
  4. Hoàn thiện **Dashboard Hành Động v2** (`report/dashboard-v2.md`) nối chặt Khối A (`A1`–`A2`) với 7 chỉ số Khối B (`M1`–`M7`) đủ 2 cấp (sản phẩm & workflow), giữ trung thực trạng thái `Chưa đo` cho các chỉ số Pilot kèm kế hoạch đo baseline, thiết lập luật quyết định Tiếp tục/Sửa/Dừng và quy tắc ưu tiên khi chỉ số trái chiều.
  5. Viết **Memo quyết định ngắn** (`report/decision-memo.md`) khớp 100% mã hiệu, ngưỡng và quyết định **Sửa (Chuẩn hóa nền & Chạy Pilot có kiểm soát Mức 0→1 — đề xuất có điều kiện)** với dashboard, bổ sung khai báo dùng AI và vòng tự phản biện chéo 4 câu hỏi.
- **Minh chứng:** [TEAM.md](TEAM.md), [README.md](README.md), [report/README.md](report/README.md), [report/dashboard-v2.md](report/dashboard-v2.md), [report/decision-memo.md](report/decision-memo.md).
- **Điều đã học:**
  - Nhận rõ ranh giới giữa **đã có công cụ AI** (prototype tạo danh sách đầu việc), **có lượt sử dụng** (mở xem hoặc bấm xác nhận nhanh) và **adoption thực chất** (người nhận việc đối chiếu đúng nguồn ở mục mơ hồ, giảm thật sự tỷ lệ làm trùng và không quay lại công cụ cũ).
  - Hiểu giá trị của kỷ luật **"bằng chứng trước, framework sau"** và trung thực với giới hạn mẫu: khi kiểm tra lại hồ sơ Day 19, chỉ có 1/3 phiếu kiểm thử prototype được điền đầy đủ và 5/6 tài sản nền tảng Day 23 còn thiếu, nên kết luận hợp lý nhất không phải là "mở rộng" mà là **Sửa nền trước khi Pilot**, giữ trạng thái `Chưa đo` cho chỉ số Pilot và định nghĩa sẵn ngưỡng để đổi quyết định ngay khi có số thật.
  - Rút ra nguyên tắc thiết kế kiểm soát tin cậy: khi tốc độ xác nhận tăng nhưng tỷ lệ mở nguồn giảm hoặc lỗi làm trùng không giảm, phải ưu tiên ngưỡng an toàn và chất lượng thay vì bị đánh lừa bởi chỉ số lượt dùng.
