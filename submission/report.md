# Báo cáo Day 21 DMS · Nhóm g01

Nhóm chuẩn hóa 3 video ở 30 fps với tổng cộng 1.440 frame và 12 ảnh landmark. Bộ After có đầy đủ 12 face box và 600 điểm. Kiểm tra tự động giảm từ **19 mục** ở Before xuống **1 mục review** ở After. Mục còn lại là một sự kiện nhắm mắt bị cắt ở cuối clip và được giữ ở trạng thái `pending`. [Before](qc/before/summary.json) · [After](qc/after/summary.json)

## Ca khó và cách xử lý

- **`c3` — xác định điểm bị che.** Ở ảnh frame 170, tay che kín mắt bên trái ảnh. Before ghi tám điểm 14–21 là `occluded` và kích hoạt `VISIBILITY_MIN`. After giữ đủ tám ID ở trạng thái `outside` có lý do, vì ảnh không đủ căn cứ để đặt vị trí các điểm đó. Đoạn nhắm mắt frame 15–29 dài đúng 15 frame, dưới ngưỡng 16 frame của sự kiện `eyes_closed`. Đoạn ngáp frame 282–311 dài đúng 30 frame và đạt ngưỡng của `yawn`. [Landmark After](normalized/landmarks.csv) · [State After](normalized/states.csv) · [Sự kiện After](normalized/events.csv)
- **`c2` — nhóm landmark và ngưỡng thời gian.** Before có bốn ảnh với nhóm landmark chưa hợp lệ và mã tài xế trên track khác `drv-g01`. After ghép đúng một face box `driver` với bảy skeleton trên mỗi ảnh, đồng thời sửa `driver_id`. Đoạn `phone` ở frame 267–295 dài 29 frame và được loại khỏi danh sách sự kiện After vì ngưỡng là 30 frame. [Nhật ký review](qc/review_log.csv) · [Sự kiện After](normalized/events.csv)
- **`c1` — phân xử đoạn bị cắt.** Mắt còn mở ở frame 467, đã nhắm ở frame 468 và vẫn nhắm tại frame cuối 479. Cả TV1 và TV4 đều ghi đoạn 468–479 là `pending`. Nhóm giữ nhãn này và loại đoạn bị cắt khỏi mẫu đo F1. Hai bản gán khớp 480/480 frame trên các trường được so sánh. Hai sự kiện đủ điều kiện trùng cả biên đầu và cuối, cho F1 = 1,00. Trên ba ảnh overlap, 150/150 điểm khớp trạng thái và nằm trong dung sai tọa độ, với NME bằng 0,32% đường chéo face box tham chiếu. [Ghi chú phân xử](qc/phan_xu_c1.txt) · [Kết quả đồng thuận](qc/agreement.json)

## Số liệu trước và sau

| Chỉ số | Before | After |
|---|---:|---:|
| Lỗi quy tắc do checker báo | 5 | 0 |
| Mục checker yêu cầu review | 14 | 1 (`pending`) |
| Frame trạng thái có lỗi đã xác định | 472/1.432 (32,96%) | 0/1.432 |
| Vị trí điểm không đạt về nhóm hoặc visibility | 208/600 (34,67%) | 0/600 |
| Ứng viên sự kiện xử lý sai | 1/4 (25,00%) | 0/4 |
| Quyết định QC trong phạm vi đã xét | `Rework (batch)` | `Release` |

Mẫu số trạng thái chỉ gồm frame nhìn thấy tài xế. Tỷ lệ điểm tính 200 vị trí thuộc bốn ảnh có nhóm landmark sai và tám vị trí mắt bị che đã được phân xử trên `c3`. Bốn ứng viên sự kiện gồm hai đoạn nhắm mắt, một đoạn ngáp và đoạn `phone` 29 frame đưa vào để kiểm ngưỡng. Mỗi tầng có mẫu số riêng. [Tóm tắt QC](qc/qc_summary.json) · [Cách tính](qc/ghi_chu_tv5.txt)

## Phạm vi kết luận

Overlap chỉ bao phủ `c1` và ba ảnh tổng hợp của clip đó. Các số liệu đo mức đồng thuận và các lỗi đã xác định trong mẫu kiểm. Gói đề không có gold để chấm độ chính xác toàn bộ. Phần nhãn After ngoài các phép kiểm và mẫu xem trực tiếp được chấp nhận theo giả định của nhóm. `Release` áp dụng cho phạm vi bài lab và bộ dữ liệu đã xét. [Phiếu QC](qc/qc_form.csv) · [Ghi chú phạm vi](qc/ghi_chu_tv5.txt)
