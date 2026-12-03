# Bonus Day 19

## 1. Đêm giả (train C) có thay được đêm thật không?

C là A (D19-v1) cộng 27 ảnh ban ngày làm tối bằng `lam_toi` (nguồn `aug`, có khung cha), cùng số khung với phần pool đã gán nhãn của B. Không tốn suất gán nhãn. Cùng test niêm phong, cùng giao thức đã khóa.

| mô hình | mAP50 tất cả | mAP50 tối | recall tối | recall người tối |
|---|---|---|---|---|
| A (v1) | 0,297 | 0,290 | 0,332 | 0,282 |
| B (v1 + 27 khung pool thật) | 0,303 | 0,312 | 0,354 | 0,301 |
| C (v1 + 27 đêm giả) | 0,301 | 0,297 | 0,339 | 0,290 |

C hơn A 0,008 ở recall người tối, còn B hơn A 0,019. Đêm giả lấy lại khoảng 40% mức tăng của đêm thật, nhưng chênh lệch nhỏ so với khoảng tin cậy theo phiên (A 0,15 đến 0,40, B 0,16 đến 0,42, lát tối chỉ có 10 phiên), nên chưa kết luận chắc.

Đêm giả chưa thay được đêm thật. Ảnh `lam_toi` chỉ làm tối đều và ám xanh, không có đèn đường, đèn pha, bóng đổ hay vùng đen lớn như ảnh đêm thật. Các khung pool thật thêm phiên mới (5 phiên tối) và nhãn người trong ảnh tối, còn đêm giả chỉ lặp lại 27 cảnh ban ngày đã có trong train. Ở mAP50 tối, B (0,312) hơn C (0,297) và C chỉ hơn A 0,007.

## 2. Bài tập về nhà, hàng chờ khác (chọn 2)

Thay `bat_dinh` bằng độ sáng khung (255 trừ `do_sang`, khung tối hơn thì điểm cao hơn), giữ chính sách K (30% ngẫu nhiên, trần 4 khung mỗi phiên), cùng ngân sách 27 khung. Chỉ so danh sách chọn, không gửi thêm gán nhãn.

| tín hiệu | khung | phiên | phiên tối | khung thuộc phiên tối | khung M0 không đề xuất người |
|---|---|---|---|---|---|
| bất định của M0 (K, đã gửi) | 27 | 14 | 5 | 12 | 1 |
| độ sáng | 27 | 12 | 7 | 21 | 10 |

Pool có 96 khung tối trong 9 phiên tối. Độ sáng phủ 7 trên 9 phiên tối và 21 khung tối, nhiều hơn K (5 phiên, 12 khung), vì không phụ thuộc vào việc M0 có đề xuất người hay không. Nó cũng chọn 10 khung mà M0 không đề xuất người, loại khung mà K gần như bỏ qua (1 khung). Hai danh sách chỉ trùng 10 khung. Hạn chế: độ sáng chỉ cho biết khung tối, không cho biết khung có người, và danh sách này chưa được gán nhãn nên chưa đo được hiệu quả khi train.
