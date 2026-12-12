# Memo Quyết Định — Triển Khai Công Cụ AI "Sổ Họp"

> **Gửi:** Sponsor / Lãnh đạo đơn vị duyệt Pilot  
> **Người lập:** Nguyễn Văn Quốc (`2A202603864` · Nhóm 1 thành viên — xem [TEAM.md](../TEAM.md))  
> **Tài liệu đối chiếu:** [Dashboard Hành Động v2](dashboard-v2.md)  
> **Phạm vi:** Công cụ AI **Sổ họp** cho **Thành viên nhận việc** (nhóm dự án 3–5 người) trên 3 workflow `W1`–`W3`.

---

## Quyết định đề xuất: **SỬA** *(Chuẩn hóa nền & Chạy Pilot có điều kiện Mức 0→1 trên 15 nhóm — KHÔNG mở rộng ngay)*

**Tính chất kết luận:** Đây là **đề xuất có điều kiện**, **không phải** kết luận pilot đã thành công. Toàn bộ 7 chỉ số định lượng vận hành (`M1`–`M7`) hiện ở trạng thái **`Chưa đo`** trên cuộc họp thật; quyết định được rút ra từ bằng chứng định tính ban đầu (`n = 3` phỏng vấn, `n = 1` phiên thử prototype hoàn chỉnh) và kết quả kiểm kê mức độ sẵn sàng trước Pilot.

---

### 1. Triệu chứng và nguyên nhân gốc

Trong quy trình chốt và theo dõi đầu việc sau họp online (`W1`, `W2`, `W3`), dù nhóm đã tóm tắt miệng nhiều lần hoặc có bảng phân công rời rạc, **thành viên nhận việc** vẫn nhớ nhầm/hiểu lệch phạm vi, làm trùng việc với người khác (ghi nhận 1 sự cố làm **mất thêm 2 ngày công** và chặn người làm bước kế tiếp; 1 trưởng nhóm khác phải tự sửa toàn bộ bài sát hạn). Khi đưa bản thử nghiệm Sổ họp vào kiểm thử, người thử **bỏ qua phần trích dẫn nguồn ở cả 3/3 phương án**, hiểu sai rằng AI *"tự gợi ý chia việc"* và nêu thẳng có thể quay về NotebookLM nếu thao tác xác nhận rườm rà.

Từ quét đủ 5 vùng, hai nguyên nhân gốc được ưu tiên xử lý là:
- **`A1` (Workflow + Tin cậy):** Thiếu ranh giới rõ giữa `Bản nháp AI` với `Đã chốt chung` và thiếu điểm kiểm soát–bàn giao bắt buộc tại bước xác nhận sau họp (`W1`–`W3`).
- **`A2` (Sẵn sàng + Đo lường):** Thiếu điều kiện nền tuân thủ–đánh giá (5/6 tài sản nền chưa có: bộ đề chuẩn 200 ca, baseline trước can thiệp, thẩm định đồng ý ghi âm/tách dữ liệu, log đo 2 cấp) nên chưa chứng minh được giá trị vượt trội so với cách làm cũ/NotebookLM.

### 2. Bằng chứng đi trước và vai trò của framework

- **Bằng chứng (đã ẩn danh):** (1) **3 phỏng vấn định tính** (2 thành viên nhận việc, 1 trưởng nhóm) cho thấy nguyên nhân không phải thiếu ý thức làm bài mà là *"cam kết bằng mồm"* không có điểm khóa phạm vi; (2) **1 phiên kiểm thử prototype A/B/C hoàn chỉnh** ghi nhận `0/3` phương án có mở nguồn, hiểu nhầm vai trò AI ở phương án C và phản chứng so sánh với NotebookLM *(giới hạn: mẫu nhỏ, chưa chạy họp thật 30–60 phút)*; (3) **Kiểm kê sẵn sàng dự án** cho thấy **5/6 đầu vào bắt buộc ở trạng thái `Chưa có`**.
- **Framework đã làm thay đổi thiết kế/quyết định thế nào:**
  - **Mollick (`Just Me` / `Delegated` / `Automated`):** Buộc tách cứng AI chỉ làm nháp & gắn cờ (`Delegated`), còn **xác nhận phạm vi (`W1`) và phân xử ca trùng (`W2`) phải do người giữ (`Just Me`)**, không áp dụng tự động (`Automated = 0%`) ở Mức 0→1.
  - **Chuỗi kiểm soát tin cậy 3 thời điểm:** Định hình 3 lớp chặn cụ thể: cổng đồng ý ghi âm trước họp, đặt trích dẫn mốc giây cạnh cờ vàng + khóa nút xác nhận nhanh cho mục cờ vàng khi có đầu ra, và nút báo lỗi 1 chạm + QA mẫu 10% + cài 5% ca sai chủ đích sau khi dùng.
  - **Readiness Check:** Chỉ rõ *Điều kiện nền* và *Khả năng duy trì* đều **Chưa đạt** → trực tiếp bác bỏ phương án mở rộng sớm và khóa lộ trình ở nhánh **Sửa nền 30 ngày trước khi Pilot**. *(Chưa chấm điểm ADKAR do thiếu mẫu khảo sát diện rộng; bổ sung đo nhanh sau 2 tuần đầu Pilot).*

### 3. Can thiệp chính *(khớp Khối A trong Dashboard v2)*

- **Xử lý `A1` (Owner: Chủ dự án + Trưởng nhóm Pilot):**
  1. Thiết kế lại `W1`: tách 3 trạng thái (`Bản nháp AI` → `Chờ xác nhận` → `Đã chốt chung`), gắn nhãn AI không tự chia việc, hiển thị trích dẫn mốc giây ngay cạnh cờ vàng và khóa nút xác nhận nhanh cho mục cờ vàng cho đến khi mở nguồn.
  2. Thiết lập tuyến bàn giao `W2`: mọi mục trùng/thiếu người nhận đẩy về Trưởng nhóm + thành viên liên quan (SLA 24h; quá hạn khóa thẻ đỏ và chốt trực tiếp trên kênh nhóm).
  3. Bổ sung nút **"Từ chối & Báo lỗi"** 1 chạm (`W3`, Trưởng nhóm sửa tay trong 4h, Chủ dự án/QA đóng lỗi trong 24h) và đường lui mẫu chốt việc thủ công 3 phút khi không đồng ý ghi âm hoặc AI trả sai.
  - *Điều kiện hoàn thành:* Chạy thông 3 kịch bản kiểm thử (ca chuẩn / thiếu dữ liệu / AI trả sai nghe hợp lý) trước Ngày 30.
- **Xử lý `A2` (Owner: Chủ dự án, phối hợp Pháp chế, IT Admin & CTV chấm chéo):**
  1. Hoàn tất thẩm định mẫu đồng ý ghi âm, nhãn thông báo AI và phân tách dữ liệu theo từng nhóm.
  2. Xây **bộ đề chuẩn 200 đầu việc** từ 30 cuộc họp mẫu có ≥ 2 người chấm độc lập đạt đồng thuận ≥ 90%.
  3. Đo **baseline 2 tuần** cho `M5`, `M6` theo quy trình hiện tại và gắn log tách bạch **đầu ra AI thô (`M1`, `M2`)** với **kết quả sau người kiểm (`M6`)**.
  - *Điều kiện hoàn thành:* Có xác nhận bằng văn bản từ Pháp chế & IT, xong bộ đề chuẩn 200 ca và bảng baseline hợp lệ trước Ngày 30.

### 4. Căn cứ quyết định, giới hạn đo và điều kiện đổi quyết định

- **Vì sao chốt SỬA (chưa Tiếp tục mở rộng, chưa Dừng ngay):** Vấn đề làm lệch phạm vi có thiệt hại thực tế rõ (~2 ngày làm lại), nhưng cả 7 chỉ số `M1`–`M7` đều **`Chưa đo`** trên họp thật và điều kiện nền chưa đạt. Theo luật ưu tiên trong [Dashboard v2](dashboard-v2.md#53-luật-quyết-định-tiếp-tục--sửa--dừng--quy-tắc-ưu-tiên-d3), không được phép mở rộng khi chưa có số liệu đo kiểm.
- **Quy tắc khi chỉ số trái chiều:** Ưu tiên cứng **`M3` (An toàn/Tuân thủ) > `M1`, `M2`, `M4` (Chất lượng & Kiểm nguồn) > `M6` (Giảm làm trùng) > `M5`, `M7` (Tốc độ & Tỷ lệ dùng)**. Nếu xác nhận 24h nhanh hơn (`M5 ≥ 70%`) nhưng người duyệt bỏ qua nguồn (`M4 < 80%`) hoặc làm trùng (`M6`) không giảm → **bắt buộc giữ nhánh SỬA** (lùi về Mức 0 duyệt 100%).
- **Điều kiện chuyển sang TIẾP TỤC:**
  - *Vào Pilot 15 nhóm (Ngày 30):* Pháp chế & IT duyệt tuân thủ, bộ đề 200 ca đồng thuận ≥ 90%, test offline `M1 ≥ 80%`, `M2 ≥ 80%`, `M3 = 0`, có baseline `M5` & `M6`.
  - *Giữ Pilot sang chặng 61–90 (Ngày 60, trên ≥ 200 đầu việc thật):* `M3 = 0`, `M1 ≥ 85%`, `M2 ≥ 80%`, `M4 ≥ 80%`, `M5 ≥ 70%`, chi phí ≤ 600.000 đ/tháng.
  - *Chỉ xem xét Mở rộng (Ngày 90, trên ≥ 500 đầu việc / ≥ 80 cuộc họp):* Đạt đủ `M3 = 0`, `M1 ≥ 85%`, `M2 ≥ 85%`, `M4 ≥ 80%`, `M5 ≥ 70%`, `M6` giảm ≥ 30% so với baseline, `M7 ≥ 65%`, và có nhân sự QA độc lập.
- **Điều kiện buộc DỪNG & trách nhiệm bàn giao:** Dừng ngay nếu xảy ra **bất kỳ sự cố `M3 ≥ 1`** (AI tự chốt chưa duyệt, ghi âm không xin phép, lộ dữ liệu); HOẶC sau gia hạn Ngày 44 vẫn không vượt cổng tuân thủ; HOẶC tại Ngày 90 có **`M7 < 50%`** (≥ 50% nhóm quay về NotebookLM/cách cũ), **`M5 < 40%`**, `M6` không giảm hoặc chi phí vượt trần 600.000 đ/tháng. Khi dừng, **Chủ dự án** chịu trách nhiệm tắt thu âm trong 48h, xuất toàn bộ thẻ `Đã chốt chung` sang mẫu bảng thủ công 4 trường bàn giao từng Trưởng nhóm và hoàn tất kiểm tra bàn giao sau 7 ngày; chỉ được thử lại khi chứng minh đã xử lý tận gốc nguyên nhân dừng.

### 5. Kế hoạch hành động tiếp theo *(0–30 ngày)*

| Việc cần làm cụ thể | Người thực hiện | Hạn hoàn thành | Cách kiểm lại & Mốc đổi quyết định |
|---|---|---|---|
| 1. Trình Sponsor phê duyệt phạm vi Pilot 15 nhóm (trần 600.000 đ/tháng · 1,8 triệu đ/3 tháng) và điều kiện dừng cứng | Chủ dự án *(trình)* · **Sponsor** *(duyệt)* | Ngày 5 | Biên bản/email xác nhận 3 hạng mục (phạm vi, trần chi phí, luật dừng) trước khi mở thử nghiệm. |
| 2. Gửi hồ sơ mẫu đồng ý ghi âm, nhãn AI và kiến trúc tách dữ liệu theo nhóm để thẩm định | Chủ dự án · **Pháp chế & IT Admin** | Ngày 14 | Văn bản duyệt tuân thủ; nếu không đạt sau gia hạn Ngày 44 → chuyển quyết định sang **DỪNG**. |
| 3. Chốt 1 cộng tác viên chấm chéo, thu thập 30 cuộc họp mẫu có đồng ý và xây bộ đề chuẩn 200 đầu việc | Chủ dự án · **CTV chấm chéo** · 3 Trưởng nhóm | Ngày 25 | Độ đồng thuận 2 người chấm **≥ 90%**; chạy đo offline `M1`, `M2`, `M3` (phải đạt `M1 ≥ 80%`, `M2 ≥ 80%`, `M3 = 0`). |
| 4. Đo baseline 2 tuần (`M5`, `M6`) theo quy trình hiện tại trên các nhóm dự kiến Pilot (≥ 20 cuộc họp) | Chủ dự án · **Trưởng nhóm dự kiến Pilot** | Ngày 25 | Bảng số liệu baseline ẩn danh đủ mẫu số `N_họp`, `N_việc` theo cùng định nghĩa ca sẽ dùng trong Pilot. |
| 5. Hoàn thiện luồng TO-BE 3 trạng thái, mốc giây cạnh cờ vàng, hàng chờ `W2`, nút báo lỗi `W3` và kiểm thử 3 ca biên | Chủ dự án | Ngày 28 | Biên bản chạy đạt cả 3 kịch bản (ca chuẩn / thiếu dữ liệu / AI trả sai) và log tách `ai_raw_card` vs `user_confirmed_card`. |
| 6. Họp rà soát Cổng Ngày 30 quyết định mở Pilot 15 nhóm hay gia hạn/dừng | Chủ dự án · **Sponsor** | **Ngày 30** | Đối chiếu đủ 4 điều kiện cổng Ngày 30; đạt đủ mới chuyển sang **TIẾP TỤC TRONG PILOT** (Mức 0). |

---

## Tự phản biện kiểm chứng *(4 câu hỏi chốt trước khi nộp)*

*(Do làm bài cá nhân 1 thành viên, người thực hiện tự đóng vai người phản biện độc lập lần từ `A1`/`A2` → `M1`–`M7` → Memo theo 4 câu hỏi ở hướng dẫn Day 26):*

1. **Điều gì chứng minh `A1`, `A2` là nguyên nhân gốc chứ không chỉ là triệu chứng?** Triệu chứng là thành viên làm trùng việc và bỏ qua nguồn khi thử bản mẫu. Phỏng vấn đã loại trừ giả thuyết "thiếu ý thức" và chỉ ra cơ chế gây lỗi thực sự: thiếu ranh giới trạng thái chốt + thiếu điểm kiểm nguồn/bàn giao (`A1`) và chưa đo kiểm được chất lượng/tuân thủ trên họp thật (`A2`).
2. **Nếu không có quyền ghi âm hoặc AI trả sai nghe hợp lý, ca đi đâu và ai duyệt?** Không có đồng ý ghi âm → bị chặn ngay ở cổng trước họp, chuyển sang đường lui **mẫu chốt việc thủ công 3 phút cuối họp** do **Trưởng nhóm** chốt. AI trả sai nghe hợp lý → bị chặn nhờ khóa mở nguồn ở mục cờ vàng và nút **"Từ chối & Báo lỗi"** (`W3`): thẻ bị gỡ ngay, **Trưởng nhóm** sửa tay trong ≤ 4h để không tắc việc, **Chủ dự án/QA** đóng lỗi trong ≤ 24h và kích hoạt lùi về Mức 0 nếu lỗi lặp ≥ 2 lần/tuần.
3. **Ngưỡng nào làm đổi quyết định, đo trên mẫu nào và vào lúc nào?** Mọi sự cố `M3 ≥ 1` đổi ngay sang **DỪNG** theo thời gian thực. Tại **Ngày 60** (mẫu `≥ 200` đầu việc), bất kỳ chỉ số nào dưới ngưỡng (`M1 < 85%`, `M2 < 80%`, `M4 < 80%`, `M5 < 70%`) đều giữ ở nhánh **SỬA**. Tại **Ngày 90** (mẫu `≥ 500` đầu việc / `≥ 80` cuộc họp), nếu `M7 < 50%` hoặc `M5 < 40%` hoặc `M6` không giảm so với baseline thì đổi sang **DỪNG**; chỉ xem xét **Mở rộng** khi tất cả `M1`–`M7` cùng đạt ngưỡng và đã có nhân sự QA độc lập.
4. **Nếu kết quả nhanh hơn (`M5` cao) nhưng phải làm lại nhiều hơn (`M6` tăng) hoặc bỏ qua nguồn (`M4` thấp), xử lý ra sao?** Áp dụng quy tắc ưu tiên cứng **`M3` > `M1`, `M2`, `M4` > `M6` > `M5`, `M7`**: lập tức từ chối mở rộng, chuyển về nhánh **SỬA** và lùi toàn bộ về Mức 0 (duyệt 100% có đối chiếu nguồn bắt buộc).

---

## Khai báo sử dụng AI *(theo RULES.md)*

- **Đã dùng AI vào việc gì:** Sử dụng trợ lý AI (Antigravity / Gemini) để rà soát yêu cầu đề bài và rubric 100 điểm, gợi ý cấu trúc bảng biểu Markdown cho Dashboard v2 và Memo, kiểm tra tính nhất quán chéo giữa các mã `W1`–`W3`, `A1`–`A2`, `M1`–`M7`, đơn vị đo, mẫu số và luật quyết định.
- **Đã giữ hoặc sửa gì:** Giữ nguyên cấu trúc trình bày rõ ràng theo 2 khối A–B và 5 ý của memo; tự đối chiếu chặt lại hồ sơ các buổi trước để sửa đúng cỡ mẫu thực tế (`n = 3` phỏng vấn Day 17 và chỉ `n = 1` phiếu thử prototype Day 19 có ghi chép đầy đủ, không gộp 2 phiếu trống thành 3 phiên), ẩn danh toàn bộ mã người tham gia và giữ trạng thái `Chưa đo` cho toàn bộ chỉ số vận hành Pilot (`M1`–`M7`).
- **Cách kiểm lại:** Tự soát từng tiêu chí P1–M2 trong [RUBRIC.md](../RUBRIC.md), lần ngược từng dòng `A#` → `M#` → Memo, kiểm tra không có số liệu bịa đặt, không còn thông tin định danh cá nhân hay dữ liệu nhạy cảm trước khi commit.
