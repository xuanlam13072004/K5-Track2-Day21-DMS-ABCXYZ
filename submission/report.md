# Báo cáo QC — Day 21 DMS (bản nháp, chưa phải kết luận Release)

## 1. Phạm vi và dữ liệu đầu vào
Đã tiếp nhận 6 ZIP annotations-only từ ba annotator A/B/C của nhóm g03:
- `day21-g03-state-g03-c1.zip`, `day21-g03-landmark-g03-c1.zip`
- `day21-g03-state-g03-c2.zip`, `day21-g03-landmark-g03-c2.zip`
- `day21-g03-state-g03-c3.zip`, `day21-g03-landmark-g03-c3.zip`

Mỗi ZIP state khai báo 480 frame và có một track `face_state`. Mỗi ZIP landmark có 4 ảnh; trên mỗi ảnh thấy các skeleton cụm landmark. Bộ đầu vào hiện có là lượt **Before**. Chưa có package manifest của nhóm, các ZIP **After**, hoặc hai ZIP **Overlap -r2** trong các tệp đã gửi để lập kết quả cuối.

## 2. Kiểm tra cấu trúc sơ bộ
Kiểm tra trực tiếp `annotations.xml` trong 6 ZIP cho thấy:
- 3 task state: mỗi task 480 frame, một track `face_state`.
- 3 task landmark: mỗi task 4 ảnh, tổng cộng 12 ảnh; các ảnh có 7 cụm skeleton theo schema bài lab.
- Một số điểm cần reviewer xác minh trên CVAT trước khi ghi nhận là lỗi:
  - Landmark c1: các bản ghi ảnh được xem sơ bộ có dấu hiệu thiếu face rectangle và group liên kết theo yêu cầu.
  - Landmark c2: cấu trúc sơ bộ có face box và các cụm landmark được group.
  - Landmark c3: cần xác minh group của các cụm và metadata `face_uid` của face box.
  - State c2: có nhiều frame được gắn `can_review=true` cùng `gaze=unknown`; đây là dấu hiệu cần xem xét ngữ cảnh và `review_reason`, không tự động kết luận sai.
  - State c3: có các khoảng `yawn_event=true` và `eyes_closed_event=true`; cần đối chiếu state liên tục, ngưỡng thời lượng và biên event theo guideline 30 fps.

Các gạch đầu dòng trên là **candidate review points**, không phải lỗi đã xác nhận. Theo STUDENT_LAB.md, flag của công cụ chỉ là đề nghị kiểm tra; reviewer phải mở đúng task/frame/ảnh trên CVAT và ghi quyết định cùng bằng chứng.

## 3. Quy trình QC cần hoàn tất
1. Làm sạch thông tin cá nhân trong XML trước khi normalize, giữ nguyên task name, frame và nhãn.
2. Chạy `normalize` và `check` cho Before; lưu `issues.csv`, `summary.json`, `report.html`.
3. Reviewer xem từng flag; ghi ít nhất 3 flag khác nhau vào `qc/review_log.csv` với status `confirmed`, `fixed`, `false_positive` hoặc `unresolved`, kèm `decision` và `evidence_ref`.
4. Annotator sở hữu clip sửa nhãn thật trên CVAT, Save và export 6 ZIP After. Nếu không có gì cần sửa, vẫn cần đủ 6 ZIP After, không tạo khác biệt giả.
5. Chạy normalize/check After; người gán độc lập cung cấp 2 ZIP c1-r2; chạy compare với `--intersect`.
6. Tính tỷ lệ lỗi đã xác nhận theo từng tầng riêng: frame state, landmark points, events. Không cộng các mẫu số khác loại.

## 4. Kết quả định lượng và quyết định
Chưa thể báo cáo tỷ lệ lỗi Before/After, agreement, số lỗi đã sửa hoặc quyết định Release/Hold/Rework vì chưa có manifest, report do toolkit sinh ra, review log đã hoàn thành, After và Overlap. Không điền số liệu ước đoán vào báo cáo.

| Hạng mục | Trạng thái hiện tại |
|---|---|
| 6 ZIP Before | Đã nhận |
| Normalize/check Before | Chưa chạy đầy đủ do thiếu manifest nhóm |
| Review log có ≥3 flag được xem và bằng chứng | Chưa hoàn tất |
| 6 ZIP After | Đã nhận c3, chưa có c1, c2 |
| 2 ZIP Overlap -r2 | Đã nhận |
| Agreement | Chưa tính |
| QC form và QC summary | Khung đã tạo, cần điền bằng chứng/số liệu |
| Release / Hold / Rework | Chưa kết luận |

## 5. Hạn chế
Bản đánh giá này chỉ dựa trên 6 ZIP Before và tài liệu hướng dẫn/toolkit được gửi. Không có video/ảnh nguồn, manifest, CVAT task trên máy annotator, lượt After hoặc lượt gán độc lập để xác minh trực quan. Vì vậy không kết luận độ chính xác ngữ nghĩa của state/event hoặc vị trí landmark chỉ từ XML.

## 6. Kết luận tạm thời
Bộ Before đã được tập hợp đủ 6 ZIP theo cấu trúc yêu cầu. Cần hoàn tất review có bằng chứng, After, Overlap, QC form và chạy lại toolkit trước khi phát hành quyết định QC cuối cùng.
