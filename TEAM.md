# TEAM — Danh sách thành viên nhóm

- **Tên nhóm:** Gahuhu
- **Nhóm trưởng:** Lê Quang Huy (`@huylq2002-art`)
- **Link repo nộp bài:** https://github.com/huylq2002-art/K5-L3-Track1-Day26-Gahuhu-AIAdoptionChangeManagement

## Thành viên

| STT | Họ và tên | MSSV | Vai trò | Phân công |
|---:|---|---|---|---|
| 1 | Lê Quang Huy | 2A202603470 | Nhóm trưởng · Điều phối | Khởi tạo fork, phân công và quản lý nhánh; cập nhật `README.md` và khung `TEAM.md`; viết Phần 1 `report/dashboard-v2.md` (khóa phạm vi, 3 workflow `W1`–`W3`, triệu chứng và đơn vị quan sát); rà soát chéo toàn bộ hồ sơ theo rubric và nộp link fork trên LMS |
| 2 | Đào Kiên Cường | 2A202603396 | Bằng chứng & QA | Quét năm vùng chẩn đoán, chọn 2 nguyên nhân gốc (`A1`, `A2`) kèm bằng chứng kiểm chứng được từ hồ sơ P-018 và lựa chọn framework phù hợp ở Phần 2 `report/dashboard-v2.md`; kiểm tra giới hạn dữ liệu và tính nhất quán bằng chứng |
| 3 | Nguyễn Hải Anh | 2A202603398 | Thiết kế Workflow & Can thiệp | Hoàn thiện Khối A, thiết kế workflow AS-IS/TO-BE cho `W1`–`W3`, phân định người–AI và điểm bàn giao, cơ chế kiểm soát tin cậy 3 thời điểm và lộ trình 30–60–90 ngày ở Phần 3 `report/dashboard-v2.md` |
| 4 | Bùi Văn Lâm | 2A202603400 | Đo lường & Quyết định | Xây Khối B gồm 6 chỉ số hai cấp (`M1`–`M6`), quy tắc so sánh trước–sau và luật quyết định Tiếp tục/Sửa/Dừng ở Phần 4 `report/dashboard-v2.md`; soạn `report/decision-memo.md` và đối chiếu phản biện chéo giữa memo với dashboard |

## INDIVIDUAL — Đóng góp của từng thành viên

### LeQuangHuy-2A202603470

- **Công việc đã làm:** Fork repo đề bài, phân chia bốn đầu việc theo vai trò buổi học, cập nhật liên kết nộp bài trong `README.md` và dựng khung `TEAM.md`. Trực tiếp khóa phạm vi tình huống P-018 Onboarding Buddy ở Phần 1 `report/dashboard-v2.md`: chốt một công cụ AI, một nhóm người dùng chính (Chuyên viên HR vận hành hội nhập), mô tả đủ sáu trường cho ba workflow độc lập (`W1`–`W3`), xác định dấu hiệu hiện trạng và chốt đơn vị quan sát cùng quy tắc loại trừ. Cuối buổi rà soát chéo toàn bộ hồ sơ (có dùng AI hỗ trợ rà thiếu sót theo rubric và kiểm tra mâu thuẫn chéo), đồng bộ Mục 1, 3, 4 và memo theo bảng bằng chứng `E1`–`E5` ở Mục 2, hoàn thiện checklist nộp bài và nộp link fork trên LMS.
- **Minh chứng:** `README.md`, `TEAM.md`, `report/dashboard-v2.md` (Mục 1 và đồng bộ cuối buổi), `report/decision-memo.md` (rà soát chéo và tổng hợp mục ghi chú AI).
- **Điều đã học:** Khóa phạm vi hẹp về đúng một vai trò người dùng và quy ước đơn vị ca ngay từ đầu giúp nhóm phân biệt rõ triển khai kỹ thuật với adoption; khâu rà soát đồng bộ cuối buổi rất quan trọng để loại bỏ mâu thuẫn số liệu và suy diễn “chưa đo = 0” giữa các phần ghép lại.

### DaoKienCuong-2A202603396

- **Công việc đã làm:** Hoàn thiện Mục 2 của dashboard: quét đủ năm vùng, đánh dấu phần chưa đủ dữ liệu, chọn hai giả thuyết nguyên nhân ưu tiên `A1`/`A2` kèm bằng chứng, giới hạn, giải thích thay thế và cách kiểm lại. Với hỗ trợ AI, đối chiếu phạm vi dự án với hồ sơ P-018 và đầu vào Day 23/Day 25; sửa cách diễn giải số kiểm thử, OCR và luồng sửa nguồn `#129`. Xác nhận nhóm chưa thu thập dữ liệu vận hành, ghi `Chưa đo` thay vì suy ra `0` ca. Chọn Readiness Check, Mollick và chuỗi kiểm soát tin cậy, giải thích vì sao chưa chấm ADKAR; nêu các điểm cần đồng bộ cho người phụ trách Mục 1, 3, 4 và memo.
- **Minh chứng:** [Dashboard, Mục 2](report/dashboard-v2.md#2-chẩn-đoán-năm-vùng-nguyên-nhân-gốc-và-lựa-chọn-framework), gồm bảng nguồn `E1`–`E5`, quét năm vùng, `A1`/`A2` và lựa chọn framework. Phạm vi thực hiện là rà tài liệu và biên soạn; chưa phỏng vấn HR, đo pilot hoặc chạy lại kiểm thử P-018.
- **Điều đã học:** Chưa có dữ liệu không có nghĩa là kết quả bằng 0; kiểm thử kỹ thuật đạt không chứng minh adoption hay loại trừ lỗi trên ca thật. Framework chỉ hữu ích khi làm rõ điểm cần kiểm và thay đổi thiết kế: điều kiện trước pilot, người nhận ngoại lệ, ranh giới AI tạo nháp–HR duyệt và phép đo kết quả. Khi chưa biết thái độ/kỹ năng HR, cần thu bằng chứng trước khi chấm ADKAR hoặc đề xuất đào tạo.

### NguyenHaiAnh-2A202603398

- **Công việc đã làm:** Hoàn thiện bảng Khối A nối trực tiếp `A1`, `A2` với can thiệp cụ thể và các mã chỉ số `M1`–`M6` ở Phần 3 `report/dashboard-v2.md`. Thiết kế chi tiết bảng so sánh AS-IS/TO-BE kèm sơ đồ Mermaid cho cả ba workflow `W1`–`W3` theo ranh giới `Just Me / Delegated / Automated`, quy định rõ người nhận bàn giao, hạn phản hồi và đường lui; xây dựng bảng kiểm soát tin cậy ba thời điểm (Trước – Trong – Sau) kiểm chứng qua ba ca biên và hoàn thiện lộ trình triển khai 30–60–90 ngày có đủ điều kiện qua mốc lẫn xử lý khi trượt mốc.
- **Minh chứng:** `report/dashboard-v2.md` (Mục 3: Khối A, AS-IS/TO-BE, Kiểm soát tin cậy 3 thời điểm và Lộ trình 30–60–90 ngày).
- **Điều đã học:** Vẽ workflow mới mà chỉ thêm bước AI không giải quyết được adoption; yếu tố khiến HR dám sử dụng là điểm bàn giao có người nhận, SLA cụ thể và đường lui an toàn khi AI thiếu nguồn hoặc trả lời sai nghe hợp lý.

### BuiVanLam-2A202603400

- **Công việc đã làm:** Xây dựng toàn bộ Khối B gồm 6 chỉ số hai cấp (`M1`, `M2` cấp sản phẩm và `M3`, `M4`, `M5`, `M6` cấp workflow) ở Phần 4 `report/dashboard-v2.md`, chuẩn hóa công thức, mẫu số, trạng thái `Chưa đo` kèm kế hoạch đo baseline, ngưỡng xấu và hành động khắc phục cụ thể cho từng chỉ số; thiết lập quy tắc so sánh trước–sau và bảng luật quyết định Tiếp tục / Sửa / Dừng có thứ tự ưu tiên rủi ro. Trực tiếp soạn `report/decision-memo.md` đủ năm ý cùng phần phản biện chéo đối chiếu khớp toàn bộ mã `W#`, `A#`, `M#` và ngưỡng từ dashboard.
- **Minh chứng:** `report/dashboard-v2.md` (Mục 4: Khối B, quy tắc đo và luật quyết định), `report/decision-memo.md`.
- **Điều đã học:** Một dashboard chỉ hữu ích khi mỗi dòng chỉ số đều gắn được với người hành động và điều kiện đổi quyết định; giữ nguyên trạng thái `Chưa đo` và tách rõ đầu ra AI thô với đầu ra sau HR duyệt giúp kết luận trung thực và bảo vệ được trước phản biện.
