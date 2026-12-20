# Review chéo: Nhóm 05 đánh giá Nhóm 06

- **Nhóm được review:** 173820_n06, CS-10 `tra_cuu_thuoc`, sản phẩm ThamThuoc v1.1
- **Nguồn review:** PR #60 trên fossbk-spec/ktpmud-project, commit `2a38ab4` (20/12/2026), thư mục `submissions/tra_cuu_thuoc_173820_n06`
- **Phân công:** theo bảng của thầy, chuỗi N01 → N05 → N06 → N28 → N10 → N37 → N01
- **Cách làm:** đọc README, các báo cáo trong `report/`, minh chứng trong `report/evidence/`, AI_USAGE.md, CONTRIBUTIONS.md và cấu trúc mã nguồn; đối chiếu với yêu cầu Bài kiểm tra 3. Nhóm 05 không chạy lại bộ test của Nhóm 06 vì cần file CSDL lấy từ Google Drive.

## 1. Nhận xét chung

ThamThuoc giải quyết một bài toán có ích: giúp người dùng phổ thông tra cứu thuốc, đọc đơn thuốc từ ảnh và rà soát tương tác thuốc dựa trên CSDL tham chiếu. Bài nộp có đủ hầu hết các hồ sơ thầy yêu cầu và trình bày rõ giới hạn của sản phẩm (chỉ để tham khảo, không thay thế bác sĩ hay dược sĩ). Điểm nổi bật nhất là các số liệu đều có file minh chứng đi kèm.

## 2. Điểm mạnh

1. **Minh chứng kiểm thử đầy đủ và trung thực.** Có log pytest trước và sau khi sửa lỗi (97/99 lên 99/99), file JUnit XML, coverage XML; nhóm ghi rõ coverage 60,8% và lỗi frontend FE12 chưa sửa thay vì che đi (`report/Test_Report_Final.md`, `report/evidence/backend/`).
2. **Đánh giá AI có số đo cụ thể.** OCR được thử trên 4 ảnh tổng hợp, tính Recall 69,2%, Precision 81,8%, F1 75,0%, kèm ảnh đầu vào và kết quả từng ca (`report/evidence/ocr/`). AI không được dùng để tự tạo bản ghi tương tác thuốc, chỉ hỗ trợ đọc ảnh.
3. **Tài liệu thiết kế và truy vết phong phú.** RTM 199 dòng truy vết 35 yêu cầu chức năng và 26 yêu cầu phi chức năng; có ADR, ERD, OpenAPI JSON kèm Swagger UI trực tuyến, query plan cho các index (`report/RTM.md`, `report/architecture/`, `report/evidence/database/query_plan.txt`).
4. **Tuân thủ dữ liệu cá nhân tốt.** `submission.json` đã dùng mã `173820_n06_tv1`, `tv2`; báo cáo Word bản GitHub đã ẩn MSSV; ảnh đơn thuốc dùng dữ liệu tổng hợp.
5. **AI_USAGE.md chi tiết** theo từng công đoạn, có phần kiểm chứng và giới hạn.

## 3. Vấn đề cần sửa trước hạn 23:59 20/12

| # | Vấn đề | Vị trí | Đề xuất |
|---|---|---|---|
| 1 | README liệt kê và đặt link tới `report/REVIEW_N62.md`, nhưng file thực tế trong PR là `report/REVIEW_N28.md`. Link review chéo trong README đang hỏng | README, mục "Cấu trúc thư mục bài nộp" và bảng "Danh mục tài liệu" | Sửa tên và link thành `REVIEW_N28.md`; thầy yêu cầu tên dạng `ReviewCheo_N28.md`, nên đổi tên file cho đúng mẫu |
| 2 | Tên file slide chứa họ tên đầy đủ của thành viên | `slides/N06_06_...Final.pdf` | Đổi tên file thành dạng `N06_Slide_Final.pdf` cho thống nhất với việc đã ẩn MSSV |
| 3 | `submitted_at` vẫn là `2026-11-25` | `submission.json` | Cập nhật ngày nộp bản cuối |
| 4 | Bài review N28 chỉ dựa trên video demo, chưa có minh chứng hay vị trí file cụ thể | `report/REVIEW_N28.md` | Bổ sung link PR, commit và vị trí từng góp ý để thầy đối chiếu được |

## 4. Góp ý cải thiện chất lượng

1. **Khảo sát chưa mô tả cách chọn người tham gia.** Báo cáo khảo sát có 24 phản hồi và điểm trung bình 8 tiêu chí, nhưng chưa nêu đối tượng là ai, tuyển chọn thế nào, họ đã thực hiện nhiệm vụ gì trên sản phẩm trước khi chấm điểm và có đồng ý tham gia không. Câu 6 của đề yêu cầu các thông tin này. Nên bổ sung một đoạn ngắn về đối tượng, cách tuyển và nhiệm vụ dùng thử (`report/Survey_Report.md`, mục 1).
2. **Lỗi FE12 và bản vá bảo mật chưa được tích hợp.** Đã có `fix_FE12.patch` và `fix_upload_validation.patch` nhưng README ghi "chờ tích hợp" và "chưa xác nhận build sau vá". Nếu kịp, nên áp dụng hai bản vá vào `src/`, chạy lại test và cập nhật số liệu 103/103 cùng coverage mới.
3. **Coverage tầng services còn thấp (55,5%)** trong khi đây là phần chứa parser và logic rà soát tương tác, tức phần rủi ro nhất. Nên ưu tiên thêm test cho parser đơn thuốc và luật trùng hoạt chất.
4. **Dữ liệu lịch sử và hồ sơ không bền vững** do dùng SQLite trên Render Free (mất dữ liệu khi khởi động lại). Nhóm đã ghi nhận giới hạn này; hướng cải tiến có thể là chuyển sang PostgreSQL miễn phí (Neon, Supabase) cho phần dữ liệu người dùng.
5. **Khả năng tái lập phụ thuộc file `catalog.db.gz` trên Google Drive** và repo triển khai riêng "có thể cần quyền truy cập". Nên kiểm tra lại quyền xem công khai của link Drive và cung cấp một bộ dữ liệu mẫu nhỏ ngay trong PR để người chấm chạy được ba kịch bản chính mà không cần tải file 25 MiB.

## 5. Đánh giá tổng thể

Bài nộp của Nhóm 06 đầy đủ, minh bạch và có minh chứng tốt, đặc biệt ở phần kiểm thử và đánh giá AI. Các vấn đề ở mục 3 đều nhỏ và sửa nhanh được trong ngày; các góp ý ở mục 4 chủ yếu giúp tăng điểm Câu 4 (tái lập) và Câu 6 (khảo sát người dùng).
