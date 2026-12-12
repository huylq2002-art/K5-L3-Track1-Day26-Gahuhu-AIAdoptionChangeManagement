# Memo Quyết Định · Triển khai P-018 Onboarding Buddy (Nhóm Gahuhu)

- **Người nhận:** Giám đốc Nhân sự, Trưởng nhóm HR (Lead HR), Phụ trách An toàn dữ liệu & IT nội bộ
- **Người gửi:** Nhóm sản phẩm P-018 (Nhóm Gahuhu)
- **Tài liệu đối chiếu:** [Dashboard Hành Động Cho AI Adoption v2](dashboard-v2.md) · Công cụ: P-018 Onboarding Buddy · Nhóm người dùng chính: Chuyên viên HR vận hành hội nhập · Workflow: `W1`, `W2`, `W3`

---

## QUYẾT ĐỊNH: SỬA *(Đề xuất có điều kiện — hoàn thiện nền dữ liệu, bàn giao và thu bằng chứng trước khi mở pilot; chưa mở rộng)*

> **Trạng thái dữ liệu:** Đây là **đề xuất có điều kiện**, không phải kết luận dựa trên kết quả pilot đã chạy. Nhóm chưa thu thập dữ liệu vận hành thực tế nên toàn bộ chỉ số `M1`–`M6` trên người dùng thật hiện ở trạng thái **`Chưa đo`** (không suy ra `0` ca và không khẳng định adoption đã đạt hay thất bại).

### 1. Triệu chứng và hai nguyên nhân ưu tiên xử lý

P-018 Onboarding Buddy đã có các kết quả kiểm thử kỹ thuật trên phạm vi và môi trường giới hạn (`SDD-208`: `842` ca `pytest` đạt, `133` ca bỏ qua; `SDD-049`: `12/12` ca trên 2 workspace tổng hợp; `SDD-215`: `15` câu hướng dẫn ứng dụng và `44` kiểm thử đạt; `SDD-216`: `94` kiểm thử đạt cho phân hệ `HR Helper Buddy`), nhưng **quy trình vận hành của Chuyên viên HR vận hành hội nhập vẫn đang bị nghẽn ngay tại ba điểm chuyển giao của `W1` (xuất bản nguồn Four C), `W2` (duyệt lộ trình & cấp tài khoản) và `W3` (hỏi đáp RAG & xử lý nguồn sai), với toàn bộ dữ liệu vận hành thực tế hiện ở trạng thái `Chưa đo`** (không suy ra `0` ca; các biểu hiện thực địa như ca chờ hay làm lại sẽ được đo trực tiếp qua 14 ngày baseline).

Qua quét đủ năm vùng (trong đó vùng Con người đánh dấu rõ `Chưa đủ dữ liệu`), nhóm chốt hai nguyên nhân gốc ưu tiên kiểm chứng:
- **`A1` (Tin cậy & Sẵn sàng):** Thiếu bộ bằng chứng chất lượng theo đúng 2 vị trí thí điểm và chưa có xác nhận điều kiện dùng dữ liệu pilot.
- **`A2` (Workflow & Đo lường):** Thiếu bằng chứng bàn giao ngoại lệ có người chịu trách nhiệm/SLA và thiếu sổ ca đo kết quả xuyên suốt `W1`–`W3`.

### 2. Bằng chứng đi trước và vai trò của framework

- **Bằng chứng rà soát từ hồ sơ P-018 (`E1`–`E5`, đối chiếu ngày 12/12/2026):**
  - `E1`, `E2`: Bộ `eval/golden_dataset.yaml` mới gồm `10` ca kỹ thuật chung; `SDD-049` (`12/12` ca trên 2 workspace tổng hợp gồm `11` ca qua judge, `1` ca PII kiểm định tất định), `SDD-208` (`842` đạt, `133` bỏ qua), `SDD-215` (`15` câu fixture/`44` test) và `SDD-216` (`94` test cho HR Helper Buddy) có mục đích và phạm vi khác nhau, không cộng thành mẫu pilot và không loại trừ rủi ro trên câu hỏi thật.
  - `E3`, `E4`: Hồ sơ yêu cầu còn câu hỏi mở về chủ dữ liệu, lưu/xóa và khôi phục truy cập (`PR-Q1`, `AUTH-01`) và chưa thấy biên bản duyệt dữ liệu pilot. Hệ thống đã có quy tắc báo lý do và yêu cầu tệp thay thế khi tắt OCR (`W1`), đồng thời đã triển khai cơ chế sửa nguồn `#129` (`6/6` ca source-correction, `18/18` suite đạt ở `FIT-09`, 05/12/2026), nhưng chưa nghiệm thu E2E thật (browser–backend–provider) và chưa xác nhận lịch trực, SLA hay phương án quá hạn cho pilot.
  - `E5`: Chưa có phỏng vấn HR hay dữ liệu baseline vận hành; các con số như `20–30` nhân viên, `200` ca hay `10 giờ/tuần` từ Day 25 là mục tiêu/giả định đề xuất, chưa phải số đo thực tế.
- **Tác động của framework lên thiết kế:**
  - **Readiness Check** chỉ ra điều kiện nền và khả năng duy trì chưa đủ bằng chứng đạt → buộc chặng **0–30 ngày** làm cổng đóng nền trước khi xem xét mở pilot ở Ngày 31 (đến ngày không tự động mở nếu chưa qua cổng).
  - **Mollick (`Just Me` / `Delegated` / `Automated`)** tách rõ tạo nháp với phê duyệt trên cả `W1`–`W3`, chốt đề xuất **Mức 0** (HR duyệt 100% câu trả lời nghiệp vụ trước khi gửi, kèm bước kỹ sư xác nhận/bổ sung đường giữ nháp `W3` trước khi áp dụng) và chỉ để hệ thống tự thực hiện các bước rủi ro thấp.
  - **Chuỗi kiểm soát tin cậy 3 thời điểm** nối kiểm soát kỹ thuật sẵn có (`E1`, `E3`, `E4`) với owner, hạn phản hồi và đường lui ở Trước – Trong – Sau; bổ sung chỉ số chặn cứng `M2` đếm riêng sự cố sai quyền.
  - **Chưa chấm ADKAR** do vùng Con người đang `Chưa đủ dữ liệu`; chỉ phân tích ADKAR ở Ngày 30–60 nếu sau khi đóng nền và thông bàn giao mà HR vẫn ít sử dụng.

### 3. Can thiệp chính (khớp Khối A trong dashboard)

1. **Xử lý `A1`:** Lead HR cùng ATDL/IT ký xác nhận điều kiện dữ liệu pilot (`PR-Q1`, `AUTH-01`); QA cùng 2 HR lập và chấm chéo bộ đề đề xuất `≥ 200` ca theo 2 vị trí thí điểm (gồm `≥ 40` ca ngoại lệ/sai quyền, tách riêng 4 loại lỗi: trích dẫn, chính sách, phân quyền, thiếu nguồn) trước Ngày 30 và mở rộng `≥ 500` ca trước Ngày 60; áp chuỗi kiểm soát 3 thời điểm.
2. **Xử lý `A2`:** Áp luồng TO-BE `W1`–`W3` kèm owner và SLA (đầu mối cấp bản thay thế `≤ 24 giờ` ở `W1`, lịch trực hàng chờ HR `≤ 4 giờ làm việc` ở `W3`, diễn tập SOP sửa nguồn `#129` trong `≤ 4 giờ` tách khỏi mẫu vận hành); xác nhận đường giữ nháp `W3` cho Mức 0; lập sổ ca ẩn danh đầu–cuối (áp bộ 7 trường cho ca AI và bộ 5 trường + `N/A_manual` cho ca thủ công) đo `14` ngày baseline và theo dõi đủ 6 chỉ số `M1`–`M6`.

### 4. Quyết định, ngưỡng đổi quyết định và giới hạn

Nhóm đề xuất chốt **Sửa** ở hiện tại: **chưa bật tự trả lời, chưa đưa dữ liệu thật vào trước khi qua cổng Ngày 30 và chưa mở rộng toàn công ty**. Kế hoạch pilot đề xuất giới hạn `20–30` nhân viên mới (2 vị trí), trần `1.000` lượt và tổng chi phí trực tiếp tối đa `3,4` triệu đồng trong 90 ngày:

- **Chuyển sang Tiếp tục trong pilot (bật Mức 1 hẹp tại Ngày 60):** Chỉ khi đạt đồng thời `M2 = 0` sự cố sai quyền trên `≥ 500` ca, `M1 ≥ 95%` (citation `100%`, bộ `eval/` đạt `auto-check ≥ 80%`, `judge ≥ 4,0/5`), `M3a < 15%` trên `≥ 500` lượt Mức 0, `M4b ≥ 90%` đúng SLA `≤ 4 giờ`, `M5a ≥ 98%` và dự báo `M5b ≤ 2.200 đ/ca`.
- **Chốt Mở rộng (đầu tư tầng Tiếp theo tại Ngày 90):** Chỉ khi duy trì `M2 = 0`, `M1 ≥ 95%` trên `≥ 500` ca, `M6a ≥ 40%` (tỷ lệ tự xử lý Mức 1 trên tổng ca `W3` hợp lệ), `M6b ≥ 60` lượt đúng/tuần (tính theo `floor(N_auto × p_QA)` từ mẫu QA ngẫu nhiên `≥ 15%` và tối thiểu `30` ca/tuần, hoặc chấm `100%` nếu `< 30` ca), `M4a ≤ 3 phút`, `M4b ≥ 90%`, `M5b ≤ 2.200 đ/ca` và đủ chủ sở hữu vận hành.
- **Buộc Dừng / Cô lập khẩn cấp:** Bất kỳ lúc nào phát sinh `M2 ≥ 1` sự cố sai quyền, HOẶC quá Ngày 30 (+14 ngày gia hạn) không ký duyệt được điều kiện dữ liệu pilot, HOẶC Ngày 90 trượt ngưỡng chất lượng/sản lượng/chi phí (`M1`, `M6a`, `M6b`, `M4b`, `M5b`) sau 1 vòng chỉnh sửa. Đường lui khi dừng: khóa ngay luồng AI bị ảnh hưởng về Mức 0 hoặc hàng chờ HR thủ công, cô lập nguồn lỗi trong `≤ 4 giờ` bằng `#129`, bảo toàn tài liệu tĩnh và lịch sử học cũ của nhân viên.
- **Quy tắc ưu tiên khi chỉ số trái chiều:** `M2` (an toàn phân quyền) > `M1`, `M3` (chất lượng & công sửa) > `M4b`, `M5` (SLA & chi phí) > `M6`, `M4a` (tỷ lệ tự xử lý, sản lượng & tốc độ).

### 5. Việc tiếp theo trong 30 ngày tới

| Việc cụ thể | Người thực hiện | Hạn hoàn thành | Cách kiểm lại | Điều kiện đổi quyết định |
|---|---|---|---|---|
| 1. Rà và ký xác nhận điều kiện dữ liệu pilot (`PR-Q1`, `AUTH-01`, phạm vi tài liệu được phép) | ATDL/IT & Lead HR | Trước Ngày 20 | Biên bản ký xác nhận đủ 100% bảng kiểm dữ liệu | Không ký duyệt được trước Ngày 30 (+14 ngày gia hạn) → chuyển quyết định sang **Dừng** triển khai dữ liệu thật. |
| 2. Lập sổ ca ẩn danh xuyên `W1`–`W3`, thu baseline `14` ngày (cả hệ thống và kênh ngoài) + khảo sát ngắn tải việc/rào cản HR | Lead HR, Chuyên viên HR & Owner đo lường | Ngày 1–14 | Kiểm tra sổ ca (`M4`, `M5a ≥ 98%`); thiếu ca thì ghi rõ `Chưa đủ mẫu` | Tạo mốc đối chiếu trước–sau cho Ngày 60 và bằng chứng quyết định có cần phân tích ADKAR hay không. |
| 3. Chốt 2 vị trí thí điểm, kiểm kê tỷ lệ bản scan, xuất bản nguồn Four C và lập bộ đề `≥ 200` ca (gồm `≥ 40` ca sai quyền/ngoài phạm vi) | QA, Chuyên viên HR & Kỹ sư AI | Trước Ngày 30 | Hai HR chấm độc lập khớp `≥ 90%`; tách 4 nhóm lỗi; kiểm chứng `M2 = 0` trên tập test | Trượt `M2 = 0` hoặc chất lượng thấp → giữ nhánh **Sửa** trên dữ liệu tổng hợp, thêm việc chỉnh truy xuất/mô hình trước khi mở pilot. |
| 4. Xác nhận đường giữ nháp `W3` cho Mức 0, ban hành SOP/lịch trực SLA `≤ 4 giờ` và diễn tập 3 ca biên (`#129`, bản scan, thiếu nguồn) | Kỹ sư AI, Lead HR & Trưởng nhóm sản phẩm | Trước Ngày 30 | Biên bản diễn tập 3 ca biên (gắn nhãn diễn tập, không nhập mẫu vận hành) | Đạt đủ cả 4 hạng mục → mở pilot **Mức 0** (Ngày 31–60) cho 20–30 nhân viên và đánh giá lại tại cổng Ngày 60. |

---

## Phụ lục ngắn · Kết quả phản biện chéo trước khi chốt

1. **Điều gì cho thấy `A1`, `A2` là nguyên nhân ưu tiên chứ không chỉ nhắc lại triệu chứng?** Dấu hiệu quan sát được trên hồ sơ là có kết quả kiểm thử kỹ thuật (`E2`) nhưng chưa có dữ liệu vận hành chứng minh HR hoàn tất `W1`–`W3` (`Chưa đo`). `A1` chỉ rõ khoảng trống kiểm định theo vị trí và phê duyệt dữ liệu (`E1`–`E3`), `A2` chỉ rõ khoảng trống SLA bàn giao và sổ ca đo đầu–cuối (`E2`–`E5`), đồng thời ghi rõ giải thích thay thế (mô hình có thể yếu trên câu thật; HR có thể vướng kỹ năng/tải việc) và cách kiểm phân biệt trong 30 ngày đầu.
2. **Nếu thiếu quyền dữ liệu hoặc AI trả sai thì ca đi đâu và ai duyệt?** Thiếu dữ liệu hoặc không đọc được tệp bị chặn trước và chuyển về đầu mối phòng ban (`W1`, `24 giờ`) hoặc hàng chờ Chuyên viên HR trực ca (`W3`, `≤ 4 giờ làm việc`, quá hạn báo Lead HR). Nếu AI trả sai nghe hợp lý, Mức 0 chặn tại bước HR duyệt nháp; nếu phát hiện sau khi gửi qua QA tuần hoặc phản hồi nhân viên, Lead HR duyệt cô lập nguồn trong `≤ 4 giờ` bằng cơ chế `#129` và ATDL/IT giữ quyền dừng/mở lại luồng.
3. **Ngưỡng nào làm đổi quyết định, đo trên mẫu nào và vào lúc nào?** Phát sinh `M2 ≥ 1` sự cố sai quyền trên bất kỳ mẫu nào (theo dõi hằng ngày) buộc **Dừng/Cô lập** ngay. Để chuyển từ **Sửa** sang **Tiếp tục trong pilot (Mức 1 hẹp)** phải đạt đồng thời `M1 ≥ 95%`, `M2 = 0` trên `≥ 500` ca, `M3a < 15%` trên `≥ 500` lượt Mức 0, `M4b ≥ 90%`, `M5a ≥ 98%` và `M5b ≤ 2.200 đ/ca` tại mốc Ngày 60.
4. **Nếu trả lời nhanh hơn nhưng phải làm lại nhiều hơn thì xử lý ra sao?** Theo quy tắc ưu tiên ở Mục 4.3 của dashboard, `M1` và `M3` đứng trên `M4a`. Nếu `M4a ≤ 3 phút` nhưng `M3a ≥ 25%` trong 2 tuần liên tiếp, nhóm giữ nguyên Mức 0 (không lên Mức 1), rà 10 ca sửa nhiều nhất để sửa tài liệu gốc ở `W1` hoặc chuyển chủ đề lỗi sang trả lời thủ công.

---

## Ghi chú sử dụng AI

Theo [quy định sử dụng AI](../RULES.md#sử-dụng-ai), nhóm ghi nhận phạm vi hỗ trợ của AI trong quá trình làm bài:

- **Đã dùng vào việc gì:**
  - *Lê Quang Huy (Mục 1 & rà soát tổng thể):* Dùng AI hỗ trợ rà thiếu sót theo rubric, kiểm tra tính nhất quán giữa 4 mục của dashboard với memo và đối chiếu liên kết/quy cách nộp bài.
  - *Đào Kiên Cường (Mục 2):* Dùng AI hỗ trợ đối chiếu rubric, rà các hồ sơ nguồn P-018 nêu trong `E1`–`E5` và biên soạn Mục 2.
  - *Bùi Văn Lâm (Mục 4 & Memo):* Dùng AI hỗ trợ soạn khung Khối B (`M1`–`M6`), luật quyết định, memo và rà đối chiếu mã `W#`, `A#`, `M#` với dashboard.
- **Đã giữ hoặc sửa gì:** Giữ nguyên phạm vi, ngưỡng quyết định và toàn bộ trạng thái `Chưa đo` của nhóm. Đã chủ động sửa suy diễn “chưa đo = `0` ca” sang `Chưa đo`, đính chính số kiểm thử `SDD-208` (`842` đạt, `133` bỏ qua), cập nhật đúng hiện trạng đã triển khai kỹ thuật của `#129` và cơ chế yêu cầu tệp thay thế khi tắt OCR (`PR-02`), tách rõ log HR Helper Buddy (`SDD-216`) khỏi sổ ca xuyên `W1`–`W3`, bổ sung chỉ số `M6` (`M6a`, `M6b`) cùng quy ước `N/A_manual` ở `M5a` và giờ hành chính ở `M4a` để bảo đảm đo lặp lại được, đồng thời gỡ các ghi chú bàn giao nội bộ khỏi bản nộp cuối. Không nhờ AI tạo phỏng vấn, log, trích dẫn hay kết quả pilot giả; mọi số kiểm thử đều lấy từ hồ sơ P-018.
- **Kiểm lại bằng cách nào:** Thành viên tự đọc đối chiếu trực tiếp từng nguồn `E1`–`E5` trong hồ sơ P-018 và đầu vào Day 23/Day 25, xác nhận trạng thái dữ liệu vận hành hiện tại, rà khớp toàn bộ mã `E#`, `W#`, `A#`, `M#`, công thức, đường lui ngoại lệ và checklist trong `RUBRIC.md`/`SUBMISSION.md` trước khi chốt nộp.
