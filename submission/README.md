# Submission README — Day 21 DMS

## Reproducibility
Toolkit: `dms_lab` từ repository Day 21 (ghi phiên bản chính xác sau khi kiểm tra repo/commit).
Guideline: `dms-lab-v1.1` theo `STUDENT_LAB.md`.
CVAT: điền phiên bản CVAT thực tế của máy dùng để annotate/review.

Các lệnh nhóm dùng để tái lập:
```powershell
python -m dms_lab normalize --input exports/before --out work/before
python -m dms_lab check --input work/before --out reports/before
python -m dms_lab normalize --input exports/after --out work/after
python -m dms_lab check --input work/after --out reports/after
python -m dms_lab normalize --input exports/overlap --out work/overlap
python -m dms_lab compare --ref work/after --pred work/overlap --intersect --out qc/agreement.json
python -m dms_lab qc --input qc/qc_input_after.yaml --before qc/qc_input_before.yaml --out qc/qc_summary.json
```

## Đóng góp
| Thành viên | Vai trò | Đóng góp |
|---|---|---|
| A | Nguyễn Xuân Lam | Gán C1 |
| B | Nguyễn Bình Anh | Gán C2 |
| C | Lê Quang Vinh | Gán C3 |
| D | Nguyễn Tuấn Minh / QC / report | Gom ZIP, normalize/check, tổng hợp review log, agreement, QC và báo cáo |

## Submission status
- Before: đã có 6 ZIP.
- After: bổ sung đủ 6 ZIP sau khi annotator export lại.
- Overlap: bổ sung 2 ZIP task c1-r2.
- Manifest: chép `clips.csv` và `frame_map.csv` từ package nhóm.
- Normalized/QC reports: sinh lại từ chính bộ ZIP cuối cùng.
