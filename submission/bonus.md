# Bonus — Lab 19 (D19 · Data-Centric AI)

## 1. Mô hình C — "đêm giả" (nguồn `aug`, 27 khung, 0 suất)

| mô hình | mAP50 toàn test | mAP50 lát tối | recall toàn tập tối | recall người tối | FP người/khung tối |
|---|---:|---:|---:|---:|---:|
| A · D19-v1 | 0.297 | 0.296 | 0.334 | 0.294 | 8.67 |
| B · D19-v2 (27 khung **thật**) | 0.304 | 0.313 | 0.347 | 0.299 | 8.98 |
| C · v1 + đêm giả (27 khung) | 0.293 | 0.300 | 0.343 | **0.303** | 9.40 |

So với A (cùng v1, cùng 27 khung bổ sung), 27 khung **đêm giả** của C mua +0.009
recall người ở lát tối, nhiều hơn +0.005 mà 27 khung **thật** của B mua được.
Nhưng C trả giá: mAP50 toàn test 0.293 — thấp hơn A (0.297) và B (0.304) —
và FP người mỗi khung đêm cao nhất (9.40 so với 8.67 của A và
8.98 của B), tức một phần recall tăng thêm là đoán trong vùng tối chứ không phải nhận đúng người.

Vì sao đêm giả **không thay được đêm thật**: 27 khung của C chỉ hạ mức sáng (gamma 2,2 · ×0,45) của ảnh ngày, nên chúng
không mang thêm thông tin nào về đêm — không đèn đường, không đèn pha, không bóng đổ, không nhoè do phơi lâu, không nhiễu
cảm biến theo phổ. Thứ duy nhất C dạy được là "đừng phụ thuộc vào độ tương phản", và trên 42 khung đêm của test (10 phiên,
847 người) mức +0.009 vẫn nằm gọn trong khoảng tin cậy 95 % của A
(0,166–0,409), tức chưa phân biệt được với nhiễu.

Vì sao đêm giả **vẫn có ích**: nó miễn phí (0 suất, 0 lần bay) và nếu chỉ được chọn giữa "không bổ sung gì" với "27 khung
đêm giả" thì C nhích recall người đêm nhiều hơn B — nên dùng nó như bước đệm rẻ tiền, không dùng nó như dữ liệu đêm:
muốn kết luận về ban đêm vẫn phải có phiên đêm thật, đúng như câu "vé ra cửa" ở Q10.

## 2. Bài tập về nhà 2 — hàng chờ khác (tín hiệu không phụ thuộc hộp dự đoán)

Cùng 27 suất, cùng trần 4 khung/phiên:

| chính sách | khung | phiên | phiên tối phủ | khung tối | khung ngày | max 1 phiên | độ sáng TB |
|---|---:|---:|---:|---:|---:|---:|---:|
| H (chỉ bất định) | 27 | 11 | 3 | 6 | 21 | 4 | 101.0 |
| K (kết hợp, đã gửi) | 27 | 13 | 4 | 8 | 19 | 4 | 93.8 |
| S1 — tối nhất trước | 27 | 8 | 8 | 27 | 0 | 4 | 24.8 |
| S2 — vòng tròn phiên tối | 27 | 9 | 9 | 27 | 0 | 4 | 30.5 |

K phủ 4 phiên tối với 8 khung tối và 19 khung ban ngày; S1 (tối nhất trước) phủ 8 phiên với 27 khung tối; S2 (vòng tròn qua từng phiên tối) phủ 9 phiên — tức toàn bộ phiên tối của pool — vẫn trong 27 suất và trần 4 khung/phiên.

Khác biệt nằm ở chỗ tín hiệu bất định (`bat_dinh`) là hàm của *hộp dự đoán*: nó chỉ cao khi mô hình đã nhìn thấy
một cái gì đó, nên nó thiên về ban ngày và về các phiên đông khung; độ sáng thì không phụ thuộc mô hình, nên nó
trải đều sang các phiên tối — đúng loại phiên mà ca trực báo thiếu.
Cái giá của S2: 27/27 khung là ban đêm, mất sạch mẫu nền ban ngày, nên không dùng S2 để tìm lỗi nhãn ban ngày
hay để đo chất lượng chung; và S2 vẫn phải biết độ sáng của từng phiên, chỉ cần 1 ảnh/phiên là đủ.
Vì vậy kết luận của bài tập này là: ở cùng ngân sách, tín hiệu rẻ hơn (độ sáng) phủ phiên tối tốt hơn hẳn
(9/9 so với 4/9), nhưng nó tối ưu cho *độ phủ* chứ không cho *phát hiện lỗi* — hai mục tiêu cần hai hàng chờ khác nhau.
