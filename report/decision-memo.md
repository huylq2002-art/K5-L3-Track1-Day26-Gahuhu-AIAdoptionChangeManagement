# Memo Quyết Định · Triển khai P-018 Onboarding Buddy (Nhóm Gahuhu)

- **Người nhận:** Giám đốc Nhân sự, Trưởng nhóm HR (Lead HR), Phụ trách An toàn dữ liệu & IT nội bộ
- **Người gửi:** Nhóm sản phẩm P-018 (Nhóm Gahuhu)
- **Phạm vi đối chiếu:** [Dashboard Hành Động Cho AI Adoption v2](dashboard-v2.md) · Công cụ: P-018 Onboarding Buddy · Nhóm người dùng chính: Chuyên viên HR vận hành hội nhập · Workflow: `W1`, `W2`, `W3`

---

## QUYẾT ĐỊNH: SỬA *(Đề xuất có điều kiện — chưa mở rộng; giữ Mức 0 và hoàn tất điều kiện nền trước khi mở pilot)*

> **Trạng thái căn cứ:** Đây là **đề xuất có điều kiện**, không phải kết luận dựa trên kết quả pilot đã chạy. Toàn bộ chỉ số trên người dùng thật (`M1`–`M5`) hiện ở trạng thái **`Chưa đo`**; hồ sơ hiện có mới dừng ở kết quả kiểm thử kỹ thuật trên môi trường giả lập.

### 1. Triệu chứng và nguyên nhân gốc đang xử lý

Dù P-018 Onboarding Buddy đã hoàn thành kiểm thử kỹ thuật trên dữ liệu giả lập (`842` ca `pytest` đạt, `133` ca bỏ qua ở `SDD-208`, `12/12` ca eval Q&A ở `SDD-049`, `94` ca `HR Helper Buddy` đạt ở `SDD-216` và `44` ca kiểm thử RAG đạt ở `SDD-215`), **nhóm chưa thu thập dữ liệu vận hành nên số ca thật hoàn tất qua hệ thống ở ba workflow `W1` (nạp–duyệt nguồn Four C), `W2` (duyệt nháp–lộ trình trước cấp tài khoản) và `W3` (hỏi đáp RAG–xử lý nguồn sai) hiện là `Chưa đo`** (không phải số đo `0`); chưa đủ căn cứ kết luận HR đang làm hoàn toàn thủ công hay đã từ chối dùng AI.

Qua quét năm vùng, nhóm chốt hai nguyên nhân gốc trực tiếp giải thích triệu chứng:
- **`A1` (Vùng Tin cậy & Sẵn sàng):** Thiếu bộ kiểm định chất lượng theo vị trí đủ cỡ mẫu và chưa đóng điều kiện quản trị dữ liệu trước vận hành.
- **`A2` (Vùng Workflow & Đo lường):** Thiết kế quy trình còn hở ở điểm bàn giao ngoại lệ–sửa nguồn và thiếu phân định ranh giới người–AI cùng phép đo trước–sau.

### 2. Bằng chứng đi trước và vai trò của framework

- **Bằng chứng kiểm chứng được:** Kiểm kê hồ sơ dự án P-018 đến ngày 09/12/2026 cho thấy bộ đề chuẩn `eval/golden_dataset.yaml` mới có `10` ca khung chung, đợt đánh giá `SDD-049` mới có `12` ca trên `2` workspace giả lập và `SDD-215` có `15` câu thử ứng dụng (`0` ca thật do HR chấm chéo). Trên `docs/product-requirements.md` (04/12/2026), các mục `OPEN QUESTION PR-Q1` (chủ sở hữu và lưu/xóa dữ liệu email thật), `AUTH-01` (khôi phục mất quyền truy cập) và `COR-TECH (#129)` (quy trình ẩn nguồn sai và chuyển lộ trình đồng thời) vẫn đang mở; chức năng OCR bản scan (`PR-02`) đang tắt không có đường lui và chưa có số đo baseline thủ công (`ngay-23/0-dau-vao.md`). Vùng Con người được đánh dấu rõ là `Chưa đủ dữ liệu` vì chưa phỏng vấn trực tiếp HR ngoài nhóm.
- **Tác động của framework lên thiết kế:**
  - **Readiness Check** cho thấy 2/3 nhóm điều kiện (điều kiện nền và khả năng duy trì) chưa đạt, nên chặn đề xuất mở rộng sớm và buộc tách chặng **0–30 ngày** làm cổng đóng nền bắt buộc.
  - **Mollick (`Just Me` / `Delegated` / `Automated`)** khóa rạch ròi bước tạo nháp với bước phê duyệt trên cả `W1`–`W3`: HR giữ toàn quyền duyệt xuất bản nguồn, duyệt lộ trình và ẩn nguồn lỗi (`Just Me`); AI chỉ soạn nháp kèm trích dẫn ở Mức 0 (`Delegated`); hệ thống chỉ tự thực hiện các bước rủi ro thấp như kiểm định dạng, rà PII sơ bộ, tái sử dụng bài đã duyệt và tự từ chối khi thiếu nguồn (`Automated`).
  - **Chuỗi kiểm soát tin cậy 3 thời điểm** bổ sung cổng chặn đầu vào bản scan/dữ liệu chưa duyệt, cổng kiểm trích dẫn 100% ở đầu ra và hậu kiểm QA mẫu tuần kèm đường lui ẩn nguồn trong `≤ 4 giờ`.
  - Nhóm chủ động **chưa áp ADKAR** để tránh gán điểm khi chưa có dữ liệu phỏng vấn HR; ADKAR chỉ kích hoạt ở Ngày 30–60 nếu sau khi thông bàn giao mà HR vẫn không dùng nháp.

### 3. Can thiệp chính (khớp Khối A trong dashboard)

1. **Xử lý `A1` (Chặn nền dữ liệu & kiểm định):** Hoàn tất ký duyệt `PR-Q1` và `AUTH-01` (Phụ trách ATDL & Trưởng nhóm HR); xây bộ đề chuẩn `≥ 200` ca cho 2 vị trí thí điểm gồm `≥ 40` ca cài bẫy sai quyền có 2 HR chấm chéo khớp `≥ 90%` (Chuyên viên HR & Kỹ sư AI), sau đó mở rộng `≥ 500` ca trước Ngày 60; áp chuỗi kiểm soát 3 thời điểm kèm diễn tập nút lùi khẩn về Mức 0.
2. **Xử lý `A2` (Khép kín bàn giao & đo hai cấp):** Áp dụng luồng TO-BE cho `W1`–`W3` gồm đường lui thủ công khi gặp bản scan ở `W1`, hàng chờ HR trực ca theo SLA `≤ 4 giờ làm việc` khi AI từ chối ở `W3`, và quy trình ẩn nguồn sai `#129` trong `≤ 4 giờ` (Trưởng nhóm HR & Trưởng nhóm sản phẩm); đo baseline thủ công `14` ngày trên `≥ 30` ca và gắn trường ghi nhãn mức HR sửa nháp + thời gian duyệt vào log hệ thống để theo dõi đủ năm chỉ số `M1`–`M5`.

### 4. Quyết định, căn cứ ngưỡng và giới hạn dữ liệu

Nhóm đề xuất chốt **Sửa** ở thời điểm hiện tại: **chưa bật tự trả lời và chưa mở rộng toàn công ty**; triển khai theo cổng **30–60–90 ngày** cho tối đa `20–30` nhân viên mới (2 vị trí thí điểm, trần `1.000` lượt thử và chi phí trực tiếp tối đa `3,4` triệu đồng):

- **Điều kiện chuyển sang Tiếp tục trong pilot (lên Mức 1 hẹp tại Ngày 60):** Phải đạt đồng thời `M2 = 0` ca sai quyền trên `≥ 500` ca, `M1 ≥ 95%` (citation `100%`, auto-check `≥ 80%`, judge `≥ 4,0/5`), `M3a < 15%` trên `≥ 500` lượt Mức 0, `M4b ≥ 90%` đúng SLA `≤ 4 giờ`, `M5a ≥ 98%` và dự báo `M5b ≤ 2.200 đ/ca`.
- **Điều kiện chốt Mở rộng (đầu tư tầng Tiếp theo tại Ngày 90):** Duy trì `M2 = 0`, `M1 ≥ 95%` trên `≥ 500` ca, tỷ lệ tự xử lý không cần HR sửa `≥ 40%`, đạt `≥ 60` lượt đúng/tuần, `M4a ≤ 3 phút`, `M4b ≥ 90%`, `M5b ≤ 2.200 đ/ca` và đủ người vận hành.
- **Điều kiện buộc Dừng / Lùi khẩn cấp:** Phát sinh `M2 ≥ 1` ca rò rỉ tài liệu sai quyền ở bất kỳ thời điểm nào, HOẶC quá hạn Ngày 30 (+14 ngày gia hạn) không ký được `PR-Q1`/`AUTH-01`, HOẶC Ngày 90 trượt ngưỡng chất lượng/chi phí sau khi đã chỉnh sửa. Khi dừng, hệ thống khóa ngay tự trả lời về Mức 0 hoặc chuyển toàn bộ `W3` về hộp phản hồi HR thủ công, tạm ẩn nguồn lỗi trong `≤ 4 giờ` và giữ nguyên kho tài liệu tĩnh cùng lịch sử học cũ của nhân viên.
- **Ưu tiên khi chỉ số trái chiều:** `M2` (an toàn phân quyền) > `M1`, `M3` (chất lượng & tỷ lệ sửa lại) > `M4b`, `M5` (SLA & chi phí) > `M4a` (tốc độ & lượt dùng). Do đó tốc độ nhanh hay lượt hỏi cao không bao giờ được dùng để bỏ qua lỗi phân quyền hoặc tỷ lệ làm lại cao.

### 5. Kế hoạch việc tiếp theo (chặng 0–30 ngày)

| Việc cụ thể | Người thực hiện | Hạn hoàn thành | Cách kiểm lại | Điều kiện đổi quyết định |
|---|---|---|---|---|
| 1. Chốt và ký duyệt hồ sơ dữ liệu `PR-Q1` cùng quy tắc xác thực `AUTH-01` | Phụ trách ATDL & Trưởng nhóm HR | Trước Ngày 20 | Đối chiếu chữ ký hoàn tất `100%` bảng kiểm `PR-Q1`/`AUTH-01` | Không ký được trước Ngày 30 (+14 ngày gia hạn) → chuyển quyết định sang **Dừng** triển khai dữ liệu thật. |
| 2. Đo baseline quy trình hỏi đáp thủ công của HR trên `≥ 30` ca ẩn danh | Chuyên viên HR vận hành | Ngày 1–14 | Kiểm bảng log mã ca, nhóm Four C, trung vị thời gian xử lý (`M4a`) | Làm mốc gốc so sánh trước–sau cho Ngày 60; thiếu baseline thì chưa đánh giá hiệu quả năng suất. |
| 3. Chốt 2 vị trí thí điểm, xuất bản bộ nguồn Four C hiệu lực (`W1`) và xây bộ đề `≥ 200` ca (gồm `≥ 40` ca sai quyền) | Chuyên viên HR vận hành & Kỹ sư AI | Trước Ngày 30 | Hai HR chấm chéo khớp `≥ 90%`; chạy eval kiểm chứng `M1`, `M2 = 0` | Trượt `M2 = 0` hoặc chưa đủ 200 ca → giữ nhánh **Sửa**, lùi mở pilot Mức 0. |
| 4. Ban hành SOP bàn giao hàng chờ (`≤ 4 giờ`), quy trình ẩn nguồn `#129` (`≤ 4 giờ`), cập nhật trường log gắn nhãn sửa nháp & thời gian duyệt | Trưởng nhóm HR, Trưởng nhóm sản phẩm & Kỹ sư AI | Trước Ngày 30 | Diễn tập 3 ca biên (ca chuẩn, ca thiếu nguồn/scan, ca AI trả sai) và xác nhận `M5a ≥ 98%` | Đạt đủ cả 4 hạng mục → mở pilot **Mức 0** (Ngày 31–60) cho 20–30 nhân viên mới và đánh giá lại cổng Ngày 60. |

---

## Phụ lục ngắn · Kết quả phản biện chéo trước khi chốt

1. **Vì sao `A1`, `A2` là nguyên nhân gốc chứ không chỉ lặp lại triệu chứng?** Triệu chứng là chưa có ca vận hành thật nào được ghi nhận (`Chưa đo`) dù kiểm thử kỹ thuật đạt (842 ca `pytest` đạt, 133 bỏ qua). `A1` chỉ đúng lỗ hổng quản trị và kiểm định (mới có `10` ca khung chung, `PR-Q1`/`AUTH-01` chưa ký) còn `A2` chỉ đúng đứt gãy thiết kế bàn giao (OCR tắt, chưa nghiệm thu bàn giao và SLA hàng chờ ngoài thực địa, quy trình sửa nguồn `#129` đã có kiểm thử nhưng chưa nghiệm thu vận hành) — cả hai đều đã đối chiếu loại trừ giả thuyết "AI nền yếu" và tách rõ phần chưa đủ dữ liệu ở vùng Con người.
2. **Nếu thiếu quyền dữ liệu hoặc AI trả sai thì ca đi đâu và ai duyệt?** Thiếu nguồn hoặc không có quyền dữ liệu bị hệ thống chặn trước ở `W1`/`W3` và chuyển về hàng chờ Chuyên viên HR trực ca (SLA `≤ 4 giờ`, quá hạn lên Trưởng nhóm HR). Nếu AI trả sai nghe hợp lý, Mức 0 chặn tại bước HR duyệt nháp; ở Mức 1 nếu lọt qua QA tuần/báo lỗi, Trưởng nhóm HR duyệt tạm ẩn nguồn trong `≤ 4 giờ` và Phụ trách ATDL nắm quyền khóa/mở lại hệ thống.
3. **Ngưỡng nào làm đổi quyết định, đo trên mẫu nào và lúc nào?** Phát sinh `M2 ≥ 1` ca sai quyền trên bất kỳ mẫu nào (kiểm hằng ngày) buộc **Dừng/Lùi** ngay. Ngược lại, để đổi từ **Sửa** sang **Tiếp tục trong pilot (Mức 1)** cần đạt đồng thời `M1 ≥ 95%`, `M2 = 0` trên `≥ 500` ca, `M3a < 15%` trên `≥ 500` lượt Mức 0, `M4b ≥ 90%`, `M5a ≥ 98%` và `M5b ≤ 2.200 đ/ca` tại mốc Ngày 60.
4. **Nếu trả lời nhanh hơn nhưng phải làm lại nhiều hơn thì xử lý ra sao?** Theo quy tắc ưu tiên ở Mục 4.3 của dashboard, `M1` và `M3` đứng trên `M4a`. Nếu `M4a ≤ 3 phút` nhưng `M3a ≥ 25%` trong 2 tuần liên tiếp, nhóm giữ nguyên Mức 0 (không mở Mức 1), rà 10 ca sửa nhiều nhất để vá tài liệu gốc ở `W1` hoặc chuyển chủ đề lỗi sang mẫu trả lời thủ công.

---

## Ghi chú sử dụng AI

- **Đã dùng vào việc gì:** AI hỗ trợ soạn khung Khối B (`M1`–`M5`), luật quyết định và memo, đồng thời rà đối chiếu mã `W#`, `A#`, `M#` với dashboard.
- **Đã giữ hoặc sửa gì:** Giữ nguyên toàn bộ ngưỡng và công thức; sửa các câu nói “`0` ca vận hành thật” thành `Chưa đo` và chỉnh số kiểm thử (`842` đạt, `133` bỏ qua) cho khớp Mục 2 dashboard. Không có số liệu pilot, phỏng vấn hay log nào do AI tạo; mọi số kiểm thử là mốc kỹ thuật từ hồ sơ P-018.
- **Kiểm lại bằng cách nào:** Đối chiếu từng mã và ngưỡng giữa memo và Mục 3–4 dashboard; các trạng thái `Chưa đo` được giữ nguyên.

