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

*(Phần phụ trách của Đào Kiên Cường — thay thế 2 dòng này bằng nội dung Phần 2 ở Commit 2)*

---

## 3. Khối A, workflow AS-IS/TO-BE, kiểm soát tin cậy và lộ trình 30–60–90 ngày

*(Phần phụ trách của Nguyễn Hải Anh — thay thế 2 dòng này bằng nội dung Phần 3 ở Commit 3)*

---

## 4. Khối B · Đo lường hai cấp chỉ số và luật quyết định

*(Phần phụ trách của Bùi Văn Lâm — thay thế 2 dòng này bằng nội dung Phần 4 ở Commit 4)*
