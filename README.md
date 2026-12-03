# Lab 19 — Day 19 · Track 4 · Data-Centric AI & Data Pipelines

**Nguyễn Văn Minh · 2A202604117**

Bài lab: sửa dữ liệu trước khi đổi mô hình. Drone giám sát giao lộ phát hiện người, xe hai bánh, xe khác trên
VisDrone2019-DET; nhóm trước báo `mAP50` trên `val` đủ để triển khai nhưng ca trực báo ban đêm bỏ sót người.

## Nội dung repo

```text
lab_day19_student.ipynb          notebook đã chạy (Colab T4, 15 epoch, imgsz 640, còn nguyên output)
submission/
├── ket_qua.json                 kết quả A/B, khoảng tin cậy, biên bản, nhật ký, câu trả lời Q1–Q10
├── manifest_D19-v2.json         manifest truy vết D19-v2 (băm nội dung, băm test, giao thức)
└── bonus.md                     (1) mô hình C "đêm giả" và (2) bài tập về nhà 2 — hàng chờ theo độ sáng
```

## Quyết định dữ liệu (ngân sách 60 suất, đã dùng 60/60)

| Lô | Vấn đề | Hành động | Suất |
|---|---|---|---:|
| L03 · 91 khung | 100 % hộp xe hai bánh bị gán thành người (`%xe_2_banh = 0,0 %`) | cách ly (91 > 60 suất) | 0 |
| L05 · 140 khung | 400 hộp tràn mép phải/dưới | `cat_vao_anh`, kiểm lại 0 lỗi hình học | 0 |
| L07 · 33 khung | 3 phiên tối duy nhất của kho, nhãn thô bỏ ~50 % người (1.021 → ~493 hộp) | gán lại cả lô | 33 |
| pool · 269 khung | 24 phiên, 9 phiên ban đêm | chính sách K: 30 % ngẫu nhiên + xếp theo bất định, trần 4 khung/phiên | 27 |

## Kết quả trên test niêm phong (cùng giao thức đã khoá trước khi train)

| | M0 | A · D19-v1 | B · D19-v2 | C · v1 + đêm giả |
|---|---:|---:|---:|---:|
| mAP50 toàn test | 0,306 | 0,297 | **0,304** | 0,293 |
| mAP50 lát tối | 0,303 | 0,296 | 0,313 | 0,300 |
| recall người · lát tối | 0,246 | 0,294 | **0,299** | **0,303** |
| recall người · lát sáng | 0,190 | 0,172 | 0,186 | 0,179 |
| FP người / khung tối | 6,52 | 8,67 | 8,98 | 9,41 |
| CI 95 % recall người tối | — | 0,166–0,409 | 0,168–0,427 | — |

**A/B:** ngưỡng đã khoá `recall_nguoi_toi_tang_it_nhat = 0,02` → **chưa đạt** (+0,005); hai ngưỡng bảo vệ đạt
(mAP50 +0,007, recall người lát sáng +0,014). Khoảng tin cậy theo phiên chồng lấn trên 10 phiên tối / 847 người →
chưa đủ dữ liệu để kết luận B tốt hơn A.

**Phát hiện chính:** `mAP50` gần như không đổi giữa bốn lát (0,303–0,306) nên chỉ số trung bình không xác nhận báo cáo
hiện trường; chỉ recall lớp người mới lộ ra việc bỏ 75 % người ở đêm và 81 % ở ngày — ban đêm **không** tệ hơn ban ngày.

## Tái lập

Mở `lab_day19_student.ipynb` trên Colab (GPU T4, Internet bật) và **Runtime → Run all**. Notebook tự tải
VisDrone2019-DET bản chính thức rồi dựng lại đúng bộ D19 (niêm phong test bằng `TEST_SHA`), nên chạy lại cho cùng
dữ liệu và cùng kết luận; số đo mAP/recall lệch đôi chút giữa các máy.
