# Lab Ngày 19 — Thang điểm (100 điểm lõi + 10 bonus)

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
| 9 | 5 | Danh sách gửi nằm trong ngân sách, `LY_DO_POOL` nêu đánh đổi (số phiên tối, mẫu nền, trần mỗi phiên). Nếu hết suất ở Phần 3, giải thích vì sao pool rỗng và A/B có cùng dữ liệu. | 4 |
| 10 | 6 | `TIEU_CHI_DAT` có ngưỡng cụ thể và được khoá **trước** khi train (`khoa_luc` trong `ket_qua.json` sớm hơn thời điểm train A) | 4 |
| 11 | 6 | `bootstrap_phien` qua bộ kiểm tra (rút lại phiên, không rút lại khung) | 6 |
| 12 | 6 | A và B train xong trên GPU CUDA (15 epoch, `imgsz=640`). Bảng trên cùng test niêm phong có recall người lát tối, số người và số phiên có người. | 6 |
| 13 | 7 | `bam_noi_dung` qua bộ kiểm tra và dòng `✅ Dựng lại từ đĩa` khớp băm của manifest | 6 |
| 14 | Q1–Q10 | 10 câu × 2 điểm: đúng trọng tâm, **dẫn số liệu từ lần chạy của chính bạn** khi câu hỏi yêu cầu | 20 |
| 15 | Toàn bài | Tái lập được: chạy lại từ đầu trên Colab hoặc Kaggle, không ô nào lỗi, notebook nộp còn nguyên output | 6 |
|   |   | **Tổng điểm lõi** | **100** |

**Mượn phao.** Hàm nào đi tiếp bằng `gate(..., lifeline=True)` thì tiêu chí của riêng hàm đó được 0 điểm; các tiêu chí khác
không bị ảnh hưởng. Trạng thái nằm trong `ket_qua.json` (`"progress"`).

## Chi tiết tiêu chí 6 — quyết định cho từng lô

Mỗi lô tối đa **8/3 điểm** nếu quyết định có bằng chứng và nêu được đánh đổi. Nửa điểm của một lô là **4/3 điểm**. Cộng ba lô rồi làm tròn tổng về số nguyên gần nhất, tối đa 8 điểm.

| Lô | Đủ điểm | Nửa điểm | 0 điểm |
|---|---|---|---|
| L05 · Hộp tràn biên | `cat_vao_anh`, kiểm lại còn 0 lỗi hình học | `cach_ly` cả lô và nêu số khung bị mất | Phương án khác hoặc thiếu bằng chứng |
| L03 · Xe hai bánh bị gán thành người | `cach_ly` hoặc `gan_lai` nếu đủ suất cho cả lô sau bỏ trùng. Dẫn bảng phân bố lớp | — | Phương án khác hoặc thiếu bằng chứng |
| L07 · Nhãn bỏ sót người trong ảnh tối | `gan_lai` hoặc `cach_ly`. Dẫn bảng dự đoán chưa khớp, kết quả kiểm ảnh và số phiên tối giữ lại hoặc mất đi | — | Phương án khác hoặc thiếu bằng chứng |

## Bonus (tuỳ chọn, tối đa 10 điểm)

| Tiêu chí | Điểm |
|---|---:|
| ⭐ Train C (v1 + "đêm giả") và so sánh C với A, B trên lát tối, kèm một đoạn giải thích vì sao đêm giả thay được / không thay được đêm thật | 5 |
| Một bài tập về nhà ở cuối README, có báo cáo ngắn trong `submission/` | 5 |
| **Tổng bonus** | **10** |

Không làm bonus không làm giảm điểm lõi.

## Khi nào tiêu chí bị 0 điểm

- **Tiêu chí 4** nếu test đã bị lọc, sửa ảnh hoặc sửa nhãn.
- **Tiêu chí 10** nếu ngưỡng chưa được khóa trước khi train A hoặc bị đổi sau khi xem kết quả.
- **Tiêu chí 12** nếu A và B dùng hai tập test khác nhau hoặc bảng dùng test đã bị sửa.
- **Q8 trong tiêu chí 14** nếu kết luận B đạt mà thiếu đối chiếu với ngưỡng đã khóa, dùng số ảnh thay cho kết quả đo, hoặc suy rộng kết luận về ban đêm từ ít phiên mà bỏ qua khoảng tin cậy.

## Nộp bài

Xem [tệp phải nộp và cách kiểm tra](SUBMISSION.md). Checklist trong notebook xác nhận hiện vật để đóng gói. Coach đối chiếu kết quả và lập luận theo từng tiêu chí ở trên.
