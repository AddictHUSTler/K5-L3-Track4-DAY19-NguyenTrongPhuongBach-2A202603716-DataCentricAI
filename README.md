# Lab 19 — Sửa dữ liệu trước khi đổi mô hình (Track 4 · Data-Centric AI & Data Pipelines)

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/VinUni-AI20k/Track04-Day19-data-centric-ai/blob/main/lab_day19_student.ipynb)

> 🚁 Drone giám sát giao lộ phát hiện **người**, **xe hai bánh** và **xe khác**. Nhóm trước báo mAP50 trên val
> "đủ để triển khai", nhưng đội vận hành báo **ban đêm drone bỏ sót người**. Trưởng nhóm muốn đổi sang mô hình lớn hơn.
> Bạn có 120 phút và **60 suất gán nhãn**: sửa dữ liệu nào trước, và đo thế nào để biết đã sửa đúng?

Bài giảng sáng nay dùng lưới ký tự 16 × 10 để nhìn rõ từng quy tắc. Lab chiều đưa **đúng các quy tắc đó** sang ảnh thật và một
detector thật:

```
D19-thô ─▶ chẩn đoán theo lát cắt (Phần 1) ─▶ bản trùng + phiên chồng tập (2) ─▶ kiểm nhãn theo lô (3)
        ─▶ lật / làm tối đúng cách, cổng nguồn (4) ─▶ chọn khung pool trong ngân sách (5)
        ─▶ khoá giao thức, train A/B, khoảng tin cậy theo phiên (6) ─▶ manifest dựng lại được (7)
```

Toàn bộ lab nằm trong **một notebook**: [`lab_day19_student.ipynb`](lab_day19_student.ipynb). Không cần API key. Notebook tự
tải **VisDrone2019-DET** bản chính thức (train + val, khoảng 1,6 GB, từ GitHub release của Ultralytics) rồi dựng lại đúng bộ
**D19-thô** — gồm cả các lỗi mà "nhóm trước" để lại. Ai chạy cũng ra cùng một bộ dữ liệu.

---

## Bắt đầu nhanh

1. Bấm **Open in Colab**, rồi `File → Save a copy in Drive`.
2. `Runtime → Change runtime type → T4 GPU`.
3. Chạy 5 ô của **Phần 0**. Ô 0.3 tải và dựng dữ liệu (3–5 phút), ô 0.4 train mô hình của nhóm trước (khoảng 4 phút).
   Trong lúc chờ, đọc trước Phần 1.
4. Làm từ Phần 1 đến Phần 7 theo thứ tự. Phần sau dùng kết quả của phần trước.

Notebook cố định `ultralytics==8.4.171` và `yolo26n.pt` (giống Lab 18). Không có GPU thì notebook chạy thử với 3 epoch. Dùng T4 và 15 epoch cho bản nộp.

---

## Lộ trình 120 phút

| Phần | Nội dung | Bạn tự code / quyết định | Ứng với bài giảng | Phút |
|---|---|---|---|---:|
| 0 · Setup | Tải VisDrone, dựng D19-thô, **niêm phong test**, train M0 của nhóm trước | — | — | 10 |
| 1 · Chẩn đoán | Bốn con số của cùng một mô hình: val thô, test, test sáng, test tối · đếm khung **và** phiên | `do_sang` | *Một điểm thấp, ba lời giải thích* · *Đếm cả khung hình lẫn lần quay* | 15 |
| 2 · Rò rỉ | SHA-256 và dHash bắt bản trùng · phiên chồng tập · chia lại theo phiên, phân tầng sáng/tối | `dhash`, `phien_chong`, `chia_theo_phien` | *Xoá khung trùng có chặn hết rò rỉ không?* · *0,91 và 0,60* | 20 |
| 3 · Nhãn | Kiểm hình học · phân bố lớp theo lô · bất đồng mô hình–nhãn · quyết định cho cả lô | `kiem_hinh_hoc`, `cat_vao_anh`, `QUYET_DINH` | *Một hộp đúng vị trí chưa chắc đúng lớp* · *Đừng để phép kiểm hình học bỏ qua vật bị thiếu* | 20 |
| 4 · Tăng cường | Lật cả ảnh lẫn hộp · "đêm giả" · cổng nguồn chặn aug/sim khỏi test | `lat_ngang_yolo` | *Lật ảnh thì hộp cũng phải lật* · *Ảnh lật và cảnh dựng khác nhau ở đâu?* | 10 |
| 5 · Chọn khung | Hai hàng chờ cùng ngân sách: chỉ bất định so với kết hợp (mẫu nền + trần mỗi phiên) | `chon_ket_hop`, danh sách gửi gán | *Không có hộp dự đoán, điểm tin cậy nằm ở đâu?* · *Có ba suất gán nhãn…* | 20 |
| 6 · A/B | Khoá luật "đạt" trước khi train · A = v1, B = v1 + pool · recall, FP/khung, bootstrap theo phiên | `TIEU_CHI_DAT`, `bootstrap_phien` | *Làm sao biết ta đã sửa đúng lỗi?* | 20 |
| 7 · Phiên bản | Manifest + băm nội dung, dựng lại từ đĩa phải khớp | `bam_noi_dung` | *Người khác có dựng lại đúng tập của bạn được không?* | 5 |

---

## Cách làm việc với notebook

| Ký hiệu | Ý nghĩa |
|---|---|
| 🔮 **Dự đoán** | Ghi dự đoán *trước khi* chạy ô. Không chấm điểm. |
| 🧩 **TODO** | Điền code vào chỗ có `...` (mỗi chỗ một dòng). Chạy ô là có phản hồi ✅ / ❌. |
| 💡 **Gợi ý** | Bấm để mở. Kẹt quá 3 phút thì mở. |
| 🚦 **Chốt** | Ô `gate("2")` cuối mỗi phần. Còn hàm chưa đạt thì notebook dừng ở đó. |
| 🛟 **Phao** | Hết giờ: `gate("2", lifeline=True)` mượn bản thư viện để đi tiếp. Hàm mượn phao được 0 điểm; làm xong sau thì chạy lại ô TODO. |
| 📝 **Biên bản** | Mỗi quyết định sửa dữ liệu thành một dòng trong `BIEN_BAN` (đối tượng · trước · bằng chứng · hành động · kiểm sau). |
| ❓ **Câu hỏi** | Q1–Q10, trả lời 2–5 câu, **dẫn số liệu của chính bạn**. |
| ⭐ | Nâng cao, có điểm bonus. |

**Ba luật của lab:** test niêm phong (mọi phép đo kiểm lại `TEST_SHA`) · ngân sách 60 suất dùng chung cho gán lại và gán mới ·
A và B chỉ khác dữ liệu train.

---

## Hướng dẫn từng phần

Dữ liệu được dựng tất định: **số khung, số phiên, số bản trùng và số lỗi giống nhau ở mọi máy**. Số đo mAP/recall lệch đôi chút giữa các máy.

### Phần 0 — Setup (10')
Bạn đã sẵn sàng khi thấy `device = cuda`, bảng **D19-thô** (kho 827 khung có nhãn · pool 269 khung chưa gán · test niêm phong 234 khung / 24 phiên), dòng `🔒 TEST_SHA = …` và `✓ M0_nhom_truoc: train xong`.

### Phần 1 — Chẩn đoán (15')
| Việc | Bạn đã làm đúng khi |
|---|---|
| Điền `do_sang` (2 chỗ) | `✅ do_sang đạt`, `✅ Phần 1 xong`. |
| Đọc bảng khung/phiên theo ánh sáng | Train thô có rất ít khung tối và chỉ vài phiên tối; pool và test có nhiều phiên tối hơn hẳn. Đọc cả cột `so_phien`, không chỉ `so_khung`. |
| Đo M0 bốn cách. Trả lời **Q1**. | Ghi bốn giá trị mAP50 từ lần chạy của bạn. Tách recall chung và recall người theo lát sáng/tối, kèm số khung, số người và số phiên có người. |

### Phần 2 — Rò rỉ (20')
| Việc | Bạn đã làm đúng khi |
|---|---|
| Điền `dhash` (2 chỗ), `phien_chong` (2 chỗ), `chia_theo_phien` (2 chỗ) | Ba dòng ✅ và `✅ Phần 2 xong`. |
| Chạy ô tìm bản trùng | Ít nhất 6 nhóm trùng SHA-256 (cùng phiên, cùng `t`, một bản ở train một bản ở val) và 2 cặp gần trùng dHash nằm dưới tên phiên `PX001`, `PX002`. |
| Chạy ô sửa chia tập. Trả lời **Q2**, **Q3**. | Ba dòng `phiên chồng tập`: thô > 0, chỉ bỏ bản trùng vẫn > 0, chia lại theo phiên = 0; bảng "Sau khi sửa" có phiên tối ở cả train lẫn val. |

### Phần 3 — Nhãn (20')
| Việc | Bạn đã làm đúng khi |
|---|---|
| Điền `kiem_hinh_hoc` (2 chỗ), `cat_vao_anh` (2 chỗ) | Hai dòng ✅ và `✅ Phần 3 xong`. |
| Đọc ba bảng theo lô | Một lô có rất nhiều hộp `tran_bien`; một lô có 0 % `xe_2_banh`; một lô ca đêm có số "vật máy thấy mà nhãn không có" cao vượt trội. |
| Điền `QUYET_DINH` + `LY_DO` cho mọi lô có lỗi. Trả lời **Q4**, **Q5**. | Xem số khung sau khi bỏ trùng và số suất cần để gán lại cả lô. Ghi mỗi quyết định vào biên bản, sau đó kiểm số lỗi hình học còn lại. |

### Phần 4 — Tăng cường (10')
| Việc | Bạn đã làm đúng khi |
|---|---|
| Điền `lat_ngang_yolo` (1 chỗ) | `✅ lat_ngang_yolo đạt`; hình giữa có hộp bám đúng vật sau khi lật; hình phải tối hẳn (độ sáng dưới 70). |
| Chạy ô cổng nguồn. Trả lời **Q6**. | Dòng `⛔ Cổng nguồn chặn: [('A0001', 'test', 'aug')]` và `train nhận aug có cha: True`. |

### Phần 5 — Chọn khung (20')
| Việc | Bạn đã làm đúng khi |
|---|---|
| Điền `chon_ket_hop` (2 chỗ) | `✅ chon_ket_hop đạt`. |
| So hai hàng chờ, gửi danh sách. Trả lời **Q7**. | So số phiên, số khung M0 không đề xuất và số khung tối đa mỗi phiên. Nếu còn 0 suất, ghi nhận pool rỗng và giải thích ảnh hưởng đến A/B. |

### Phần 6 — A/B (20')
| Việc | Bạn đã làm đúng khi |
|---|---|
| Điền `TIEU_CHI_DAT` **trước** khi train | Ghi ngưỡng số cho recall người trên lát tối và một chỉ số bảo vệ như mAP50 toàn tập. Kiểm dòng `🔒 Giao thức đã khóa`. |
| Train A và B (mỗi lần khoảng 4 phút); điền `bootstrap_phien` (2 chỗ) trong lúc chờ | `✅ bootstrap_phien đạt`. |
| Đánh giá. Trả lời **Q8**, **Q9**. | Bảng M0/A/B dùng cùng test. Đối chiếu recall người trên lát tối, số người, số phiên có người và khoảng tin cậy 95 % với ngưỡng đã khóa. |

### Phần 7 — Phiên bản (5')
| Việc | Bạn đã làm đúng khi |
|---|---|
| Điền `bam_noi_dung` (1 chỗ), chạy ô manifest. Trả lời **Q10**. | `✅ Dựng lại từ đĩa: … | manifest: …` với hai dấu băm giống nhau. |

Ô `final_report()` tự kiểm hiện vật trước khi đóng gói. Phao được ghi riêng trong JSON. Coach chấm nội dung bằng notebook, hai JSON và rubric.

---

## Chấm điểm và nộp bài

Xem [rubric](rubric.md) (100 điểm lõi + tối đa 10 điểm bonus) và [quy cách nộp](SUBMISSION.md).
LMS hoặc Key Coach công bố Level/lớp, hình thức cá nhân hay nhóm, tên repo, quyền truy cập và hạn nộp theo giờ Việt Nam (GMT+7).

1. Chạy `Runtime → Restart session and run all` trên GPU và xem thông báo cuối.
2. Tải notebook đã chạy và `submission.zip`. Giải nén, kiểm hai JSON rồi đưa chúng lên repo cùng notebook.
3. Mở URL repo để kiểm các tệp đã có trên GitHub. Nộp URL vào ô LMS Ngày 19.

---

## Lỗi thường gặp

| Hiện tượng | Cách xử lý |
|---|---|
| `⚠️ Không thấy GPU` | `Runtime → Change runtime type → T4 GPU`, chạy lại từ đầu. |
| Ô 0.3 đứt mạng giữa chừng | Chạy lại ô đó; file đã tải xong không tải lại. |
| `⛔ Phần 2 chưa xong: …` | Ô chốt, không phải lỗi hệ thống. Đọc dòng ❌ phía trên, mở 💡. Hết giờ thì dùng phao. |
| `⛔ Vượt ngân sách` | Bạn đã tiêu suất ở Phần 3. Giảm danh sách gửi ở Phần 5 (chạy lại ô "Cùng ngân sách, hai hàng chờ" để xem `CON`). |
| Muốn gửi lại danh sách khác ở Phần 5 | Không có lượt gửi lại trong cùng phiên chạy: `Restart session and run all` là làm lại từ đầu, kể cả ngân sách. |
| `⛔ Test đã bị thay đổi` | Dùng runtime sạch, chạy lại từ Phần 0 để dựng và niêm phong test trước khi đo. |
| `⛔ GIAO_THUC đã bị sửa sau khi khoá` | Đừng sửa `GIAO_THUC` sau ô 6A. Muốn đổi luật "đạt" thì phải làm lại từ ô 6A **và** train lại. |
| Colab ngắt kết nối khi đang train | Kết nối lại và chạy lại notebook. Nếu runtime còn dữ liệu, notebook dùng lại checkpoint hoàn tất khi dữ liệu và cấu hình khớp. |

---

## Dữ liệu và giấy phép

VisDrone2019-DET do nhóm AISKYEYE (Đại học Thiên Tân) công bố cho nghiên cứu học thuật. Xem [nguồn bộ dữ liệu](https://github.com/VisDrone/VisDrone-Dataset) và [điều khoản sử dụng](https://aiskyeye.com/data-protection/).
Lab gộp 10 lớp VisDrone thành 3 lớp (`nguoi` = pedestrian + people · `xe_2_banh` = bicycle + motor · `xe_khac` = car, van,
truck, tricycle, awning-tricycle, bus), bỏ vùng "ignored" và lớp "others", thu nhỏ ảnh về cạnh dài 960 px.
Các lỗi của D19-thô (chia theo khung, bản trùng, ba lô nhãn lỗi) là **kịch bản dựng có chủ đích** trên nền nhãn gốc của VisDrone.

---

## Bài tập về nhà (chọn 1, có điểm bonus)

1. **Tách rò rỉ khỏi khác miền (Q3).** Train thêm một mô hình trên bản chia theo khung *nhưng* nhãn đã sửa, đo cả hai mô hình trên
   cùng test niêm phong và cùng val theo phiên. Viết một đoạn: bao nhiêu phần khoảng cách val–test là do rò rỉ?
2. **Hàng chờ khác.** Thay `bat_dinh` bằng một tín hiệu không phụ thuộc vào hộp dự đoán (độ sáng, giờ, trigger sự kiện) và so độ phủ
   phiên tối với chính sách K ở cùng ngân sách.
3. **Công cụ thật.** Chạy FiftyOne Brain *leaky splits* trên `d19/ban/tho` và so danh sách nó tìm được với kết quả Phần 2.

## Góp ý bài lab (30 giây)

Mở [form góp ý K5](https://docs.google.com/forms/d/e/1FAIpQLSd8Mh7YkGEn-hnaePgbli4KqJ8-rkzCrFOIjr3YyCcrDs1UHA/viewform), chọn **Track 4** và **L3 · Day19**.
