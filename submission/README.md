# Day 21 DMS · Nhóm g01

Nhóm gán nhãn trạng thái và sự kiện trên ba clip cabin ở 30 fps, cùng 50 điểm mốc trên mỗi ảnh trong bộ 12 ảnh. Bản gán độc lập `c1-r2` dùng để đo đồng thuận trên clip `c1` và ba ảnh tổng hợp của clip đó. Bản After, ca khó và quyết định QC được mô tả trong [báo cáo nhóm](report.md).

## Phiên bản và dữ liệu

| Thành phần | Phiên bản hoặc phạm vi |
|---|---|
| CVAT Community | `2.75.0` theo môi trường của bài lab. ZIP xác nhận định dạng `CVAT XML 1.1`. Phiên bản server của từng bản xuất chưa được xác minh riêng. |
| Bộ công cụ | `dms_lab 1.1.0`, kiểm tra lại với Python `3.12.10`. |
| Guideline | `dms-lab-v1.1`. |
| Đầu vào | 6 ZIP Before, 6 ZIP After và 2 ZIP overlap. Mỗi ZIP chỉ chứa `annotations.xml` đã làm sạch thông tin tài khoản. |

Giữ `assignments.csv` cùng `clips.csv` và `frame_map.csv`. Bộ công cụ dùng bảng này để ánh xạ những bản xuất ở cấp Job sang clip tương ứng. Ảnh và video gốc được lưu riêng theo quyền sử dụng của gói đề. [Manifest](manifest/)

## Chạy lại từ gốc repo

Dùng Python từ môi trường đã cài `requirements.txt`. Trong PowerShell trên Windows, có thể thay `python` bằng `& .\.venv\Scripts\python.exe`. Các lệnh dưới đây ghi đầu ra vào thư mục kiểm tra lại.

```powershell
python -m dms_lab normalize --input submission/exports/before --manifest submission/manifest --out work/replay-before
python -m dms_lab check --input work/replay-before --out reports/replay-before

python -m dms_lab normalize --input submission/exports/after --manifest submission/manifest --out work/replay-after
python -m dms_lab check --input work/replay-after --out reports/replay-after

python -m dms_lab normalize --input submission/exports/overlap --manifest submission/manifest --out work/replay-overlap
python -m dms_lab compare --ref work/replay-after --pred work/replay-overlap --intersect --out work/replay-agreement.json

python -m dms_lab qc --input submission/qc/qc_input_after.yaml --before submission/qc/qc_input_before.yaml --out work/replay-qc-summary.json
```

Kết quả để đối chiếu gồm 19 mục ở Before và 1 mục `review` ở After, không có blocker ở cả hai lượt. Bản `c1-r2` chỉ bao phủ `c1` và ba ảnh tổng hợp của clip đó, nên lệnh `normalize` có thể báo các clip và ảnh ngoài phần overlap. [Báo cáo Before](qc/before/report.html) · [Báo cáo After](qc/after/report.html) · [Đồng thuận](qc/agreement.json) · [Quyết định QC](qc/qc_summary.json)

Các đường dẫn `work/before` và `work/after` trong nhật ký review tương ứng với `work/replay-before` và `work/replay-after` khi chạy lại bằng các lệnh trên. [Nhật ký review](qc/review_log.csv)

## Đóng góp

| Thành viên | Đóng góp |
|---|---|
| TV1 | Gán state `c1` và landmark của clip, cung cấp bản xuất được dùng cho Before và After. |
| TV2 | Gán `c2`, sửa state và cách nhóm landmark, xuất lại nhãn sau khi sửa. |
| TV3 | Gán `c3`, sửa ca mắt bị che ở ảnh frame 170, xuất lại landmark và hoàn thiện tài liệu báo cáo. |
| TV4 | Thực hiện bản gán độc lập `c1-r2` và xuất ZIP state, landmark để đo đồng thuận. |
| TV5 | Kiểm tra và làm sạch ZIP, chạy Before/After, đo đồng thuận, đối chiếu bằng chứng và tổng hợp nhật ký, phiếu và quyết định QC. |
