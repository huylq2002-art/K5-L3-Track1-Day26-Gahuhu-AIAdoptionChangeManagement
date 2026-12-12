# Dashboard Hành Động Cho AI Adoption v2 · P-018 Onboarding Buddy (Nhóm Gahuhu)

> **Trạng thái dữ liệu:** Các số kiểm thử kỹ thuật (`pytest`, eval trên workspace giả lập, cấu hình ngưỡng) lấy trực tiếp từ hồ sơ dự án P-018 của nhóm tính đến ngày 09/12/2026. Toàn bộ chỉ số vận hành trên nhân viên thật hiện ở trạng thái **`Chưa đo`** và có kế hoạch đo cụ thể; mọi mốc triển khai 30–60–90 ngày là kế hoạch đề xuất sau khi được phê duyệt, không phải kết quả pilot đã diễn ra.

---

## 1. Khóa phạm vi, 3 workflow và triệu chứng

### 1.1. Công cụ AI, nhóm người dùng chính và mục tiêu công việc

- **Công cụ AI (chọn 1 công cụ):** **P-018 Onboarding Buddy** — phân hệ trợ lý RAG hỏi đáp theo phân quyền và sinh/sửa bản nháp bài học Four C (kèm quiz 5–7 câu) dựa trên kho tài liệu nội bộ do HR duyệt. Các tính năng mở rộng ngoài phạm vi v1 (đọc CV cá nhân hóa, tìm nguồn ngoài, trợ lý Tutor kiến thức chung, tích hợp lương/chấm công/HRIS) không nằm trong bài phân tích này.
- **Nhóm người dùng chính (chọn 1 nhóm theo công việc):** **Chuyên viên HR vận hành hội nhập** (đầu mối trực tiếp nạp tài liệu Four C, duyệt bài học/lộ trình và xử lý câu hỏi phát sinh của nhân viên mới cho 2 vị trí tuyển dụng nhiều nhất trong đợt thí điểm dự kiến 20–30 nhân viên mới).
- **Phân biệt các vai trò liên quan:**
  - *Người thụ hưởng đầu ra:* Nhân viên mới thuộc 2 vị trí thí điểm (người học trên lộ trình Four C và đặt câu hỏi hội nhập).
  - *Người quyết định phạm vi & duyệt vận hành:* Trưởng nhóm HR (Lead HR) và Giám đốc Nhân sự.
  - *Người chịu trách nhiệm dữ liệu & tuân thủ:* Phụ trách An toàn dữ liệu và IT nội bộ (phê duyệt hồ sơ dữ liệu `PR-Q1` và quy tắc xác thực `AUTH-01`).
  - *Người nhận ca chuyển cấp:* Trưởng nhóm HR (khi có mâu thuẫn chính sách giữa các tài liệu) và Kỹ sư hệ thống P-018 (khi phát sinh lỗi kỹ thuật, lỗi phân quyền hoặc sự cố truy xuất nguồn).
- **Mục tiêu công việc:** Chuẩn hóa kho tài liệu nội bộ thành lộ trình học Four C theo đúng vị trí và giải đáp câu hỏi hội nhập của nhân viên mới đúng phiên bản tài liệu được phân quyền, giảm công soạn giáo trình và trả lời lặp lại cho HR mà không gây sai lệch chính sách hay rò rỉ dữ liệu sai quyền.

### 1.2. Danh sách 3 workflow trong phạm vi (`W1`–`W3`)

Ba workflow dưới đây tương ứng ba tuyến xử lý có đầu vào, sự kiện kích hoạt và điểm kết thúc tách biệt theo thiết kế v1 (`DEC-054`) của P-018:

| Trường | `W1` · Tiếp nhận, rà duyệt và xuất bản tài liệu nguồn Four C | `W2` · Chuẩn bị, sinh nháp và duyệt lộ trình học Four C trước khi cấp tài khoản | `W3` · Xử lý câu hỏi hội nhập qua RAG Buddy và xử lý nguồn sai nghiêm trọng |
|---|---|---|---|
| **Điểm bắt đầu** | HR nhận tài liệu nội bộ mới hoặc bản chính sách cập nhật (cấp công ty, phòng ban hoặc vị trí) cần đưa vào kho hội nhập. | HR tạo bản ghi nhân viên mới ở trạng thái chờ (`pending`) gắn với một vị trí đang hoạt động. | Nhân viên mới gửi câu hỏi trên RAG Buddy cạnh bài học, hoặc HR phát hiện tài liệu/câu trả lời sai chính sách nghiêm trọng. |
| **Đầu vào** | 1 tệp tài liệu gốc dạng văn bản số (PDF văn bản, DOCX, Markdown) được phòng ban/HR phê duyệt nội bộ; nhóm Four C dự kiến, phạm vi áp dụng và ngày hiệu lực. | Bản ghi vị trí công việc, email tài khoản (bản thử nghiệm dùng dữ liệu tổng hợp/ẩn danh), tập nguồn nội bộ đã duyệt của công ty, phòng ban và đúng vị trí. | Câu hỏi gắn `employee_id` và bài học hiện tại; tập nguồn đã duyệt thuộc quyền nhân viên và phiên bản bài học đã ghim. |
| **Các bước chính hiện tại** | HR chọn nhóm Four C và tải 1 tệp → hệ thống trích xuất văn bản, rà PII và nhờ AI tóm tắt/kiểm tra khớp nhóm → nếu lệch nhóm thì dừng chờ HR xác nhận cảnh báo → lập chỉ mục → HR kiểm tra metadata, ngày hiệu lực, xung đột rồi bấm "Duyệt và lưu". | Hệ thống kiểm kê độ phủ Four C và tái sử dụng bài học/quiz đã duyệt khớp nguồn → AI chỉ sinh bản nháp slide + quiz (5–7 câu) cho phần Four C còn thiếu → HR xem nguồn, chat sửa nháp từng slide (`@` tham chiếu đúng nhóm Four C), xem diff và duyệt bài mới → HR duyệt lộ trình đã ghim exact version → cấp tài khoản và mật khẩu tạm một lần. | Buddy truy xuất đúng nguồn được ghim trong quyền nhân viên → tạo câu trả lời kèm trích dẫn hoặc từ chối rõ nếu thiếu nguồn → câu hỏi ngoài phạm vi/báo lỗi đẩy về hộp phản hồi HR → nếu nguồn sai nghiêm trọng, HR tạm ẩn riêng nguồn/bài bị ảnh hưởng, duyệt bản sửa rồi chuyển lộ trình bị ảnh hưởng. |
| **Đầu ra & điểm kết thúc** | Tài liệu đạt trạng thái xuất bản bất biến theo phiên bản, gắn đúng phạm vi và sẵn sàng truy xuất. Ca tính là xong khi xuất hiện trong danh sách nguồn hiệu lực và có bản ghi trên `/hr/audit`. | Lộ trình Four C đã ghim phiên bản được HR phê duyệt, tài khoản nhân viên chuyển từ `pending` sang kích hoạt kèm mật khẩu tạm. Ca tính là xong khi tài khoản đăng nhập lần đầu và đổi mật khẩu thành công. | Nhân viên nhận câu trả lời có trích dẫn đúng phiên bản hoặc phản hồi chính thức từ HR; với sự cố nguồn, bản thay thế được duyệt và lộ trình bị ảnh hưởng được chuyển xong có ghi log `/hr/audit`. |
| **Ngoài phạm vi** | Tài liệu scan PDF/ảnh cần OCR (chức năng OCR đang tắt theo `PR-02`); tài liệu lương, thưởng, chấm công, phép hoặc nguồn ngoài công ty chưa duyệt. | Đọc CV để tự động miễn bài, gợi ý nguồn học ngoài công ty (đã hoãn khỏi v1 theo `DEC-054`), xử lý miễn trừ (waiver) và nhắc quá hạn tự động. | Câu hỏi kiến thức chuyên môn chung ngoài tài liệu công ty (Tutor, `PR-10`); xử lý hồ sơ nhân sự cá nhân thật khi chưa ký duyệt `PR-Q1`. |

### 1.3. Triệu chứng quan sát được và đơn vị quan sát

- **Triệu chứng quan sát được:** Tính đến ngày 09/12/2026, dù P-018 Onboarding Buddy đã qua kiểm thử kỹ thuật trên môi trường giả lập (đạt `842/842` ca `pytest` backend tại `SDD-208`, `12/12` ca eval Q&A RAG trên 2 workspace giả lập tại `SDD-049`, `94/94` ca kiểm thử `HR Helper Buddy` tại `SDD-216` và `44/44` ca kiểm thử RAG Q&A/feedback tại `SDD-215`), **nhóm Chuyên viên HR vận hành hội nhập vẫn ghi nhận `0` ca vận hành thật hoàn tất qua hệ thống ở cả ba luồng `W1`, `W2`, `W3`** và vẫn xử lý toàn bộ tài liệu, giáo trình cũng như câu hỏi hội nhập bằng kênh thủ công (gửi tệp rời, nhắn tin trực tiếp). Cụ thể tại các bước:
  - Ở bước xuất bản nguồn (`W1`), chưa có lối xử lý chuẩn cho tài liệu scan bị tắt OCR và chưa chốt chính sách dữ liệu `PR-Q1` để đưa hồ sơ nhân viên thật vào luồng `W2`.
  - Ở bước hỏi đáp và xử lý lỗi (`W3`), bộ đề kiểm định hiện mới có `10` ca khung chung (`eval/golden_dataset.yaml`) cùng `12` ca giả lập (`SDD-049`), chưa có bộ đề theo vị trí do HR chấm chéo và chưa khóa quy tắc bàn giao khi Buddy từ chối trả lời hoặc khi cần ẩn/chuyển nguồn sai nghiêm trọng (`COR-TECH #129`).
- **Phân biệt triển khai – sử dụng – adoption:** P-018 mới ở mức **triển khai kỹ thuật trên dữ liệu giả lập**, chưa đạt **sử dụng thực tế** và chưa đạt **adoption** (thói quen làm việc có quy trình bàn giao, kiểm soát tin cậy và kết quả đo được trên ca thật).
- **Đơn vị quan sát và quy tắc đưa vào / loại ra:**
  - *Đơn vị quan sát chính (dùng cho `W3` và đo lường Khối B):* **1 ca hỏi đáp hội nhập** (1 câu hỏi độc lập do nhân viên mới gửi lên Buddy hoặc phát sinh trong kênh hỗ trợ hội nhập của HR).
  - *Đơn vị quan sát bổ trợ:* **1 tệp tài liệu nạp kho** (cho `W1`) và **1 lộ trình hội nhập theo vị trí** (cho `W2`).
  - *Quy tắc đưa vào:* Mọi ca phát sinh thuộc 2 vị trí thí điểm và 4 nhóm Four C trong từng kỳ đo (mốc 14 ngày baseline và các chặng 30–60–90 ngày).
  - *Quy tắc loại ra:* Không đưa vào mẫu số chính các lượt kiểm thử kỹ thuật của đội phát triển, các câu hỏi gửi trùng lặp trong vòng 2 phút do lỗi mạng/bấm đúp và các câu hỏi nằm ngoài phạm vi đã khóa (lương, chấm công, kiến thức chuyên môn ngoài tài liệu công ty).
  - *Theo dõi ngoại lệ riêng:* Mọi ca trích dẫn sai phiên bản, rò rỉ tài liệu sai phân quyền hoặc sự cố phải tạm ẩn nguồn ở `W3` đều được tách bảng đếm riêng theo số tuyệt đối để không bị làm mờ trong số trung bình.

---

## 2. Chẩn đoán năm vùng, nguyên nhân gốc và lựa chọn framework

> **Giới hạn chẩn đoán, xác nhận ngày 12/12/2026:** Nhóm **chưa thu thập được dữ liệu vận hành**. Vì vậy số ca thật hoàn tất ở `W1`–`W3`, mức sử dụng và thời gian xử lý đều là **`Chưa đo`**, không phải số đo `0`. Chưa đủ căn cứ xác nhận HR đang làm toàn bộ công việc bằng kênh thủ công hoặc đã từ chối dùng AI. Các mô tả luồng ở Mục 1 là hợp đồng/thiết kế sản phẩm, chưa phải quan sát thực địa. `A1`, `A2` dưới đây là hai giả thuyết nguyên nhân được ưu tiên từ khoảng trống trong hồ sơ; quan hệ nhân quả với adoption phải kiểm lại trong pilot.

**Phép rà soát:** Đối chiếu bản giao việc với hồ sơ P-018 tại commit `71e39751ae4198b2221c90e4e8b628ab9aa92574`, các kết quả QA được ghi đến 09/12/2026 và đầu vào Day 23/Day 25; thực hiện ngày 12/12/2026. Đây là rà tài liệu và cấu hình, không phải chạy lại kiểm thử hay đo production. Các đường dẫn nguồn dưới đây tính từ gốc repo P-018, trừ khi ghi rõ Day 23/Day 25. Chỉ trích số tổng hợp và giới hạn cần cho chẩn đoán.

| Mã bằng chứng | Nguồn, thời điểm và cách kiểm | Kết quả liên quan và giới hạn |
|---|---|---|
| `E1` · Bộ đề và cổng kỹ thuật | Đếm mục `id` trong `eval/golden_dataset.yaml`; đọc `eval/thresholds.yaml` tại bản nguồn nêu trên. | Có **10 ca kỹ thuật chung**, gồm AI20K/LangGraph, an toàn, trích dẫn và độ bền; chưa phải bộ đề hội nhập cho 2 vị trí. `safety_zero_fail: true` và `citation_min_for_kb_cases: 1.0` là **ngưỡng cấu hình**, không phải tỷ lệ chất lượng đã đo. |
| `E2` · Kiểm thử có phạm vi giới hạn | `implementation/QA-REPORT.md`: `SDD-049` (26/11), `SDD-208` (07/12), `SDD-215` và `SDD-216` (08/12/2026). | `SDD-049`: **12/12 ca** trên 2 workspace tổng hợp; 11 ca qua judge, 1 ca PII kiểm định tất định. `SDD-208`: **842 passed, 133 skipped**, không phải 842/842 bao phủ toàn bộ hệ thống. `SDD-215`: bộ fixture 15 câu hướng dẫn ứng dụng và 44 kiểm thử đạt. `SDD-216`: 94 kiểm thử đạt cho HR Helper Buddy; không suy rộng sang mọi câu trả lời của Employee Buddy. Các tập có mục đích khác nhau, không cộng thành mẫu pilot hay coi là toàn bộ bằng chứng của dự án. |
| `E3` · Điều kiện dữ liệu và đầu vào | `docs/product-requirements.md`: `PR-02`, `PR-Q1`, `AUTH-01`; `docs/specs/02-document-intake.md`, mục 4 và 12. | Hồ sơ còn ghi câu hỏi mở về chủ dữ liệu, lưu/xóa, khôi phục truy cập và phiên. Chưa thấy hồ sơ phê duyệt dữ liệu pilot trong tập đã rà. OCR đang tắt, **đã có quy tắc báo lý do và yêu cầu tệp thay thế** khi không trích xuất được văn bản; điều cần xác nhận là người cung cấp bản thay thế, hạn và cách xử lý quá hạn trong ca thật. Không kết luận toàn bộ cơ chế xác thực chưa triển khai. |
| `E4` · Sửa nguồn và chuyển cấp | `implementation/QA-REPORT.md`, mục **FIT-09 / #129 isolated-schema repair and expanded acceptance**, 05/12/2026; đối chiếu dòng `OPEN QUESTION COR-TECH` trong yêu cầu sản phẩm. | Sửa nguồn đã có triển khai, **6/6 ca source-correction**, suite liên quan **18/18** đạt và kiểm tra giao diện Employee với HTTP giả lập; QA ghi chủ dự án yêu cầu đóng issue theo phạm vi này. Dòng câu hỏi mở trong tài liệu yêu cầu chưa đủ để kết luận `#129` vẫn chưa làm. QA cũng nêu chưa phải một giao dịch browser–backend–provider E2E thật; cần nghiệm thu quy trình bàn giao và SLA của pilot. |
| `E5` · Dữ liệu vận hành còn thiếu | Day 23: `ngay-23/0-dau-vao.md`, A.2–A.6; Day 25: `report/team/01-stakeholder.md`; xác nhận của người phụ trách bằng chứng ngày 12/12/2026. | Day 23 phân biệt tài liệu sản phẩm với phỏng vấn khách và QA với bảng chỉ số pilot. Day 25 ghi rõ thái độ stakeholder, **10 giờ/tuần**, **200 ca**, **20–30 người** là giả thuyết/mục tiêu đề xuất. Nhóm xác nhận chưa thu thập dữ liệu vận hành; chưa có baseline để kết luận adoption hoặc hiệu quả. |

### 2.1. Quét năm vùng chẩn đoán

Quét đủ năm vùng trước khi chọn nguyên nhân. `Có tín hiệu` nghĩa là thấy khoảng trống hoặc giới hạn trong bằng chứng, không đồng nghĩa đã quan sát thấy thất bại vận hành. Không đánh dấu “không vấn đề” chỉ vì chưa có dữ liệu.

| Vùng | Trạng thái | Tín hiệu đã thấy và căn cứ | Điều chưa biết / cách kiểm tiếp |
|---|---|---|---|
| **Sẵn sàng** *(Readiness)* | `Có tín hiệu` | Phạm vi `W1`–`W3` đã được mô tả, nhưng chưa có baseline và hồ sơ phê duyệt dữ liệu pilot trong tập đã rà (`E3`, `E5`). OCR tắt là giới hạn đã công bố, không tự nó chứng minh workflow thất bại. | Lead HR cùng ATDL/IT xác nhận chủ dữ liệu, quyền dùng, lưu/xóa, phục hồi truy cập và tài liệu được phép đưa vào pilot; kiểm kê tỷ lệ scan trong lô nguồn của 2 vị trí trước mốc ngày 30. |
| **Workflow** | `Có tín hiệu` | Đã có tuyến yêu cầu tệp thay thế, hộp phản hồi HR và cơ chế sửa nguồn (`E3`, `E4`; `SDD-215`). Chưa tìm thấy lịch trực, hạn phản hồi và người nhận ca quá hạn được xác nhận cho nhóm pilot; kiểm thử tính năng chưa chứng minh bàn giao ngoài thực địa chạy thông. | Lead HR đi xuyên 3 tình huống ở `W1`–`W3`: ca chuẩn, thiếu nguồn/scan và nguồn sai. Ghi người nhận, thời điểm chuyển/nhận/đóng, phương án quá hạn; kiểm lại trước ngày 30. |
| **Con người** *(People)* | `Chưa đủ dữ liệu` | Lo ngại tăng việc duyệt và trách nhiệm khi AI sai trong bài Day 25 là **giả thuyết của nhóm**, chưa phải lời phỏng vấn hay thái độ được stakeholder xác nhận (`E5`). | Trong 14 ngày baseline, hỏi Lead HR và HR vận hành về quyền truy cập, mong muốn, kỹ năng, tải việc; quan sát thao tác nếu được phép. Không gán điểm ADKAR hoặc khẳng định HR chống thay đổi trước khi có căn cứ. |
| **Tin cậy** *(Trust)* | `Có tín hiệu` | Có ngưỡng, kiểm soát trích dẫn/phân quyền, kiểm thử và đường sửa nguồn (`E1`, `E2`, `E4`). Bằng chứng đang rà chủ yếu là dữ liệu tổng hợp hoặc fixture; chưa tìm thấy bộ đề theo 2 vị trí có HR chấm chéo và QA đầu ra trong ca thật. | Lead HR và QA lập bộ đề theo vị trí, chấm riêng AI thô và đầu ra sau HR duyệt; kiểm trích dẫn, phiên bản, quyền và từ chối. Thống nhất hậu kiểm tuần, người xử lý lỗi lặp và điều kiện dừng trước pilot. |
| **Đo lường** *(Measurement)* | `Có tín hiệu` | `SDD-216` có log `hr_copilot.turn_completed` với token/độ trễ và `/hr/audit`, nhưng thuộc phân hệ HR Helper Buddy; chưa đủ để đo xuyên suốt `W1`–`W3`. Đầu vào Day 23 và xác nhận hiện tại chưa có baseline hay kết quả pilot (`E2`, `E5`). | Owner đo lường phối hợp HR lập sổ ca ẩn danh: workflow, vị trí, thời điểm bắt đầu/kết thúc, kết quả AI thô/sau duyệt, phút HR, số lần sửa/chuyển cấp. Thu 14 ngày baseline cùng định nghĩa ca với kỳ sau; thiếu ca thì ghi chưa đủ mẫu, không điền 0%. |

### 2.2. Hai nguyên nhân gốc ưu tiên kiểm chứng (`A1`, `A2`)

**Dấu hiệu được hồ sơ hỗ trợ:** đã có kết quả kiểm thử kỹ thuật, nhưng chưa có dữ liệu vận hành để xác nhận chuyên viên HR hoàn tất `W1`–`W3` qua hệ thống, thay đổi hành vi hay tạo giá trị. Không suy ra “không ai dùng” từ dấu hiệu này. Hai nguyên nhân dưới đây giải thích vì sao **chưa đủ căn cứ quyết định mở pilot/mở rộng**; chưa khẳng định chúng đã gây ra việc HR bỏ công cụ.

#### `A1` · Thiếu bộ bằng chứng chất lượng theo vị trí và xác nhận điều kiện dùng dữ liệu pilot

*Vùng Tin cậy & Sẵn sàng · liên quan `W1`, `W2`, `W3`.*

- **Bằng chứng:** `E1` cho thấy bộ 10 ca chung chưa đại diện câu hỏi/chính sách của 2 vị trí. `E2` ghi kiểm thử trên phạm vi và môi trường xác định; chưa thấy kết quả chấm chéo bởi HR trên bộ đề pilot. `E3`, `E5` chưa cung cấp hồ sơ xác nhận chủ dữ liệu, quyền dùng và điều kiện vận hành của pilot. Đây là khoảng trống của tập hồ sơ đã rà, không phải số đo “0 ca chấm chéo” trên toàn dự án.
- **Cơ chế giải thích:** Nếu chưa biết câu trả lời có đúng tài liệu theo vị trí và dữ liệu nào được phép dùng, Lead HR/ATDL chưa có đủ căn cứ trong hồ sơ này để duyệt phạm vi pilot. Kiểm thử kỹ thuật đạt không giải quyết thay cho quyết định nghiệp vụ đó. Khoảng trống này có thể làm chậm chuyển từ thử kỹ thuật sang vận hành, nhưng phải hỏi người có quyền phê duyệt để xác nhận.
- **Giải thích thay thế:** Mô hình hoặc truy xuất có thể chưa đủ tốt trên câu hỏi thật. Kết quả 12/12 của `SDD-049` và 842 ca đạt của `SDD-208` **không loại trừ** khả năng này; 133 ca bỏ qua cũng không được coi là đạt. Không kết luận “mô hình không có vấn đề” chỉ từ các suite này.
- **Phép kiểm phân biệt:** Trước ngày 30, Lead HR cùng ATDL/IT rà hồ sơ dữ liệu và ghi quyết định/phần còn thiếu; QA cùng 2 HR chấm độc lập bộ đề đề xuất **ít nhất 200 ca** theo 2 vị trí và Four C, ghi bất đồng và phân xử. Tách lỗi trích dẫn, sai chính sách, sai quyền, thiếu nguồn; không gộp tất cả vào một điểm trung bình. Nếu hồ sơ phê duyệt đã có thì bỏ phần giả thuyết về thiếu phê duyệt; nếu chất lượng thấp thì thêm việc sửa truy xuất/mô hình trước pilot.
- **Giới hạn và thiết kế kéo theo:** 200 ca là mức chuẩn bị đề xuất, không bảo đảm xác suất lỗi thực thấp hơn một tỷ lệ cụ thể. Bộ đề phải có phiên bản nguồn và ca ngoại lệ; kết quả chỉ áp dụng cho phạm vi đã kiểm. Chưa đạt điều kiện dữ liệu/chất lượng thì tiếp tục thử trên dữ liệu tổng hợp, chưa chuyển sang dữ liệu thật. Kết nối sang kiểm soát chất lượng và rủi ro ở Mục 3–4.

#### `A2` · Thiếu bằng chứng bàn giao ngoại lệ có người chịu trách nhiệm và phép đo kết quả xuyên workflow

*Vùng Workflow & Đo lường · liên quan `W1`, `W2`, `W3`.*

- **Bằng chứng:** `E3` đã quy định báo lỗi/yêu cầu bản thay thế khi không đọc được tệp; `E4` đã có sửa nguồn và kiểm thử. `SDD-215` còn ghi nhận HR mở phản hồi, sửa gợi ý rồi gửi cho Employee. Tuy nhiên tập hồ sơ được rà chưa cho thấy lịch trực, SLA, người nhận quá hạn của pilot hoặc baseline thời gian/công sửa (`E5`). Log token của HR Helper Buddy không thay thế sổ ca đầu-cuối của các workflow này.
- **Cơ chế giải thích:** Khi chưa xác nhận ai tiếp nhận tệp thay thế, câu hỏi bị từ chối hay sự cố nguồn, ca có thể bị chờ hoặc xử lý bên ngoài hệ thống. Nếu không nối câu hỏi, lần chuyển HR, lần sửa và kết quả cuối vào cùng ca, nhóm không biết AI giảm việc hay chỉ chuyển việc cho HR. Đây là rủi ro bàn giao cần kiểm, chưa phải hành vi đã quan sát.
- **Giải thích thay thế:** HR có thể thiếu kỹ năng, chưa được cấp quyền, không thấy lợi ích hoặc đơn giản chưa có đợt nhân viên mới. `E5` chưa phân biệt được các khả năng này. Không gán lỗi cho người dùng, cũng không khẳng định workflow là nguyên nhân duy nhất.
- **Phép kiểm phân biệt:** Trong 14 ngày baseline, Lead HR quan sát các ca thực tế được phép thu thập và ghi cả ca qua hệ thống lẫn kênh ngoài; không có ca thì ghi chưa đủ dữ liệu và hẹn kỳ tiếp theo. Trước ngày 30, diễn tập riêng ca scan/thiếu nguồn/nguồn sai, đánh dấu **diễn tập** để không nhập vào mẫu vận hành; ghi người nhận, hạn, thông tin chuyển, kết quả và cách quá hạn. Nếu đã có SLA ngoài hồ sơ thì đưa bằng chứng đó vào thay cho giả thuyết thiếu SLA; nếu bàn giao thông nhưng sử dụng thấp, kiểm tiếp quyền truy cập, nhu cầu và ADKAR.
- **Giới hạn và thiết kế kéo theo:** Bài này chưa đo được tỷ lệ chờ, thời gian làm lại hay nguyên nhân bỏ qua AI. Mục 3 cần chốt owner ở từng điểm chuyển, tách AI tạo nháp khỏi HR phê duyệt, tận dụng cơ chế sửa nguồn đã có. Mục 4 cần đo thời gian/công HR và chất lượng AI thô so với sau duyệt trên cùng đơn vị ca.

### 2.3. Lựa chọn framework và tác động lên thiết kế

Chọn **Readiness Check**, **Mollick** và **Chuỗi kiểm soát tin cậy** vì chúng xử lý trực tiếp `A1`/`A2`. Chưa dùng ADKAR để kết luận về con người. Các mức tự động hóa, số ca và mốc dưới đây là **đề xuất bàn giao** cho Mục 3–4, chưa phải tính năng đã có hoặc cam kết được HR phê duyệt.

| Công cụ | Vùng áp dụng và lý do chọn | Kết quả phân tích | Thiết kế cần chuyển sang Mục 3–4 |
|---|---|---|---|
| **Readiness Check** | `A1` · Sẵn sàng; xác định điều kiện trước pilot. | **Mục tiêu:** đạt một phần, rõ 3 workflow nhưng baseline chưa đo. **Điều kiện nền:** chưa đủ bằng chứng để đánh giá đạt; cần hồ sơ dữ liệu và bộ đề theo vị trí. **Khả năng duy trì:** chưa đủ dữ liệu về người trực, SLA và đo lường. | Chặng 0–30: Lead HR/ATDL/IT xác nhận quyền dùng dữ liệu, QA hoàn thành và phân xử bộ đề ≥200 ca, HR thu baseline 14 ngày và chốt bàn giao. Chỉ xem xét pilot 20–30 người từ ngày 31 **nếu qua cổng**; đến ngày không tự động có nghĩa là được mở. Thiếu điều kiện thì sửa/đo tiếp trên phạm vi được phép. |
| **Mollick** | `A2` · Workflow; làm rõ việc người giữ, việc AI hỗ trợ và việc được tự động. | **Just Me:** HR duyệt nguồn, bài học và lộ trình, quyết định sửa/ẩn nguồn; Lead HR/ATDL/IT duyệt dữ liệu và dừng theo thẩm quyền. **Delegated:** AI tóm tắt, sinh/sửa nháp bài, gợi ý câu trả lời; HR kiểm nguồn và duyệt trước khi gửi. **Automated:** kiểm định dạng, hỗ trợ rà PII, tái sử dụng artifact đã duyệt khi đủ quyền/phiên bản; thiếu nguồn thì từ chối và chuyển tuyến HR. Rà PII tự động không thay quyền duyệt dữ liệu của người. | Mục 3 ghi người nhận và hạn ở mỗi bước, tách rõ tạo nháp với phê duyệt. Đề xuất **Mức 0 = HR duyệt mọi câu trả lời nghiệp vụ trước khi gửi** trong pilot đến mốc ngày 60. Cần kỹ sư xác nhận/bổ sung đường giữ nháp `W3` trước khi áp dụng; nếu chưa có thì HR xử lý câu hỏi qua kênh được duyệt. Mức 1 chỉ xét sau cổng chất lượng/rủi ro, không bật tự động theo lịch. |
| **Chuỗi kiểm soát tin cậy** | `A1`, `A2` · Tin cậy; nối kiểm soát kỹ thuật với người vận hành. | **Trước:** HR xác nhận quyền, hiệu lực và định dạng; thiếu bản đọc được thì yêu cầu nguồn thay thế theo `E3`. **Trong:** HR đối chiếu nội dung, trích dẫn, phiên bản và quyền; sai/thiếu căn cứ thì chặn và chuyển cấp. **Sau:** Lead HR tổ chức QA mẫu tuần, phân công xử lý lỗi lặp và diễn tập sửa nguồn đã triển khai theo `E4`. | Mục 3 đặt owner, hạn, bằng chứng đóng ca và đường lui ở cả 3 thời điểm. Đề xuất Mục 4 dùng `M2` đếm **số sự cố rò rỉ sai quyền** riêng: phát hiện 1 sự cố thì dừng luồng/phạm vi bị ảnh hưởng, cô lập nguồn và báo ATDL/IT ngay; chỉ mở lại sau xử lý và kiểm lại. `0` sự cố quan sát không bảo đảm hệ thống không có rủi ro. |
| **ADKAR** · Chưa dùng để chấm | Con người đang `Chưa đủ dữ liệu`. | Không gán điểm 1–5 hay biến 10 giờ/tuần giả định thành tải việc đã đo. Phỏng vấn/quan sát phải tách chưa muốn, chưa biết, chưa làm được và chưa có quyền/cơ hội dùng. | Thu thông tin con người từ baseline; tại ngày 30–60, nếu vẫn có ca phù hợp nhưng HR ít dùng sau khi đã xử lý điều kiện nền/bàn giao, phân tích bậc ADKAR có bằng chứng rồi mới chọn can thiệp. Không mặc định đào tạo đại trà. |

### 2.4. Bàn giao để hoàn thiện dashboard và memo

- **Cho Huy — đồng bộ Mục 1 trước chốt nộp:** thay nhận định “0 ca vận hành thật/toàn bộ làm thủ công” bằng `Chưa đo` theo xác nhận ngày 12/12; sửa số `SDD-208` thành 842 đạt, 133 bỏ qua; phân biệt cơ chế sửa nguồn đã triển khai với nghiệm thu vận hành còn thiếu. Mục 2 không dùng các nhận định chưa được xác minh ở Mục 1 làm bằng chứng nhân quả.
- **Cho Hải Anh và Lâm:** nối `A1` với kiểm chất lượng theo vị trí, phê duyệt dữ liệu và chỉ số rủi ro; nối `A2` với owner/SLA, thời gian hoàn tất và công sửa của HR. Chốt mã chỉ số trong Khối B (gợi ý `M2` cho sự cố sai quyền), công thức, mẫu số, kỳ đo và ngưỡng trước khi thử. Mốc 30/60/90 tính từ ngày bắt đầu kế hoạch được duyệt. Khi chưa đo, quyết định là **Sửa/hoàn thiện điều kiện và thu bằng chứng**, chưa kết luận adoption thành công hay thất bại.
- **Ghi nhận hỗ trợ AI cho người viết memo:** AI hỗ trợ đối chiếu rubric, rà các hồ sơ nguồn nêu trong `E1`–`E5` và biên soạn Mục 2; đã sửa suy diễn “chưa đo = 0”, số kiểm thử và nhận định về `#129`/OCR. Đối chiếu bằng đọc nguồn và xác nhận trạng thái dữ liệu từ người phụ trách; chưa thực hiện phỏng vấn, pilot hoặc chạy lại kiểm thử P-018. Nhóm cần đọc và xác nhận nội dung cuối, rồi ghi ngắn việc dùng AI ở cuối memo theo `RULES.md`.

---

## 3. Khối A, workflow AS-IS/TO-BE, kiểm soát tin cậy và lộ trình 30–60–90 ngày

*(Phần phụ trách của Nguyễn Hải Anh — thay thế 2 dòng này bằng nội dung Phần 3 ở Commit 3)*

---

## 4. Khối B · Đo lường hai cấp chỉ số và luật quyết định

*(Phần phụ trách của Bùi Văn Lâm — thay thế 2 dòng này bằng nội dung Phần 4 ở Commit 4)*
