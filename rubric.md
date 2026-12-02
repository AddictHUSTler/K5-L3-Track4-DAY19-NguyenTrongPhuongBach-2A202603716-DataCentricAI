# Lab Ngày 19 — Thang điểm (100 điểm lõi + 15 bonus)

Bám sát bài giảng *Data-Centric AI & Data Pipelines*. Mỗi tiêu chí được chấm bằng **output trong notebook đã chạy** và
`submission/ket_qua.json`, `submission/manifest_D19-v2.json` do ô cuối notebook tạo ra.

| # | Phần | Tiêu chí | Điểm |
|---|---|---|---:|
| 1 | 1 | `do_sang` qua bộ kiểm tra (kênh V của HSV trên ảnh 160×90) | 4 |
| 2 | 2 | `dhash` qua bộ kiểm tra (64 bit, bền với nén lại / tăng sáng nhẹ) | 6 |
| 3 | 2 | `phien_chong` và `chia_theo_phien` qua bộ kiểm tra (phân tầng sáng/tối, tất định theo seed) | 8 |
| 4 | 2 | Bảng "Sau khi sửa": 0 phiên chồng tập, các bản trùng ra khỏi bản dẫn xuất, test không đổi (`TEST_SHA` giữ nguyên tới Phần 6) | 4 |
| 5 | 3 | `kiem_hinh_hoc` và `cat_vao_anh` qua bộ kiểm tra | 8 |
| 6 | 3 | `QUYET_DINH` phủ **đủ ba lô có lỗi** (L03 đổi lớp, L05 tràn biên, L07 bỏ sót), mỗi hành động hợp lệ và `LY_DO` dẫn **bằng chứng từ bảng** (xem chi tiết dưới) | 8 |
| 7 | 4 | `lat_ngang_yolo` qua bộ kiểm tra | 4 |
| 8 | 5 | `chon_ket_hop` qua bộ kiểm tra | 6 |
| 9 | 5 | Danh sách gửi nằm trong ngân sách, `LY_DO_POOL` nêu đánh đổi (số phiên tối, mẫu nền, trần mỗi phiên) | 4 |
| 10 | 6 | `TIEU_CHI_DAT` có ngưỡng cụ thể và được khoá **trước** khi train (`khoa_luc` trong `ket_qua.json` sớm hơn thời điểm train A) | 4 |
| 11 | 6 | `bootstrap_phien` qua bộ kiểm tra (rút lại phiên, không rút lại khung) | 6 |
| 12 | 6 | A và B train xong trên GPU (15 epoch, imgsz 640) và có bảng kết quả trên test niêm phong | 6 |
| 13 | 7 | `bam_noi_dung` qua bộ kiểm tra và dòng `✅ Dựng lại từ đĩa` khớp băm của manifest | 6 |
| 14 | Q1–Q10 | 10 câu × 2 điểm: đúng trọng tâm, **dẫn số liệu từ lần chạy của chính bạn** khi câu hỏi yêu cầu | 20 |
| 15 | Toàn bài | Tái lập được: `Restart session and run all` không ô nào lỗi, notebook nộp còn nguyên output | 6 |
|   |   | **Tổng điểm lõi** | **100** |

**Mượn phao.** Hàm nào đi tiếp bằng `gate(..., lifeline=True)` thì tiêu chí của riêng hàm đó được 0 điểm; các tiêu chí khác
không bị ảnh hưởng. Trạng thái nằm trong `ket_qua.json` (`"progress"`).

## Chi tiết tiêu chí 6 — quyết định cho từng lô

Mỗi lô 8/3 điểm (làm tròn trong tổng 8). Chấp nhận nhiều phương án nếu bằng chứng và cái giá được nêu rõ.

| Lô | Lỗi | Hành động được chấp nhận | Không chấp nhận |
|---|---|---|---|
| L05 | Hộp chạm mép phải/dưới bị xuất tràn ra ngoài ảnh (`tran_bien`) | `cat_vao_anh` — sửa hình học tự động, có phép kiểm sau = 0 lỗi | `cach_ly` cả lô (bỏ dữ liệu tốt vì lỗi sửa được bằng máy) chỉ được nửa điểm |
| L03 | Mọi xe hai bánh bị gán `nguoi` (0 % `xe_2_banh`) | `cach_ly` (rẻ, mất dữ liệu ban ngày) hoặc `gan_lai` (tốn suất). Lý do phải dẫn bảng phân bố lớp theo lô | `cat_vao_anh` / `giu`; đổi lớp tự động `nguoi → xe_2_banh` (không có cách tách người đi bộ thật) |
| L07 | Ca đêm: khoảng một nửa số người không có hộp | `gan_lai` (tốn suất, giữ phiên tối) hoặc `cach_ly` (mất phiên tối của train). Lý do phải dẫn bảng bất đồng mô hình–nhãn **và** việc đã mở ảnh xem | `giu` (dạy mô hình rằng người trong bóng tối là nền); `cat_vao_anh` |

## Bonus (tuỳ chọn, 15 điểm)

| Tiêu chí | Điểm |
|---|---:|
| ⭐ Train C (v1 + "đêm giả") và so sánh C với A, B trên lát tối, kèm một đoạn giải thích vì sao đêm giả thay được / không thay được đêm thật | 10 |
| Một bài tập về nhà ở cuối README, có báo cáo ngắn trong `submission/` | 5 |
| **Tổng bonus** | **15** |

Không làm bonus không làm giảm điểm lõi.

## Không cho điểm

- Báo "B tốt hơn A" mà không đối chiếu đúng `TIEU_CHI_DAT` đã khoá, hoặc sửa tiêu chí sau khi thấy kết quả.
- Lọc, sửa, hay "làm sạch" test; so mô hình trên hai test khác nhau.
- Kết luận về hiện trường ban đêm từ một lát cắt có rất ít phiên mà không nêu khoảng tin cậy.
- Dùng số đếm khung thay cho bằng chứng hiệu năng ("thêm 60 ảnh nên tốt hơn").

## Nộp bài

**Không mở PR. Nộp một URL GitHub public vào ô LMS Ngày 19.**

1. Đẩy bài lên `<username-của-bạn>/Track04-Day19-data-centric-ai` (**public**).
2. Repo phải có:
   - `lab_day19_student.ipynb` đã chạy hết, **còn nguyên output**;
   - `submission/ket_qua.json`;
   - `submission/manifest_D19-v2.json`;
   - (tuỳ chọn) báo cáo bonus trong `submission/`.
3. Dán URL repo vào ô LMS. **Giữ repo public cho đến khi có điểm.**
