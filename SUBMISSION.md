# Nộp bài Day 19 · Track 4

## Xem thông báo của lớp

Xem ô Day 19 trên LMS hoặc thông báo của Key Coach để biết hình thức cá nhân hay nhóm, tên repo, cách cộng tác, quyền truy cập repo và hạn nộp theo GMT+7. Nếu lớp xác nhận dùng quy ước K5, áp dụng mẫu tương ứng trong [quy ước AI20K](https://docs.google.com/document/d/1B8_fm3z2rF3puF3ehDucY5ZThoDqWEu2QV7tPaaq13g/edit):

- Cá nhân dùng `K5-L3-Track4-DAY19-HoVaTen-MSSV-DataCentricAI`.
- Nhóm dùng `K5-L3-Track4-DAY19-TenNhom-DataCentricAI`. Dùng `TEAM.md` và nộp link theo quy định của lớp.

## Tải và kiểm tệp trước khi nộp

Bản nộp cần chạy trên GPU CUDA với 15 epoch và `imgsz=640`. Ưu tiên T4 nếu có.

- **Colab.** Chạy lại bằng **Runtime → Restart session and run all**. Tải notebook qua **File → Download → Download .ipynb**. Mở bảng **Files**, bấm chuột phải vào `submission.zip` và chọn **Download**.
- **Kaggle.** Chạy lại bằng **Save Version → Save & Run All**. Tải notebook còn kết quả hiển thị và ZIP của cùng phiên bản theo [cách tải bài từ Kaggle](GUIDE_KAGGLE_WINDOWS.md#lưu-và-tải-bài-từ-kaggle).

Đặt tên notebook đã chạy là `lab_day19_student.ipynb`. Giải nén ZIP và kiểm đủ ba tệp để chép vào repo nộp.

```text
lab_day19_student.ipynb
submission/
├── ket_qua.json
└── manifest_D19-v2.json
```

Nếu làm bài viết bonus, đặt nội dung ở `submission/bonus.md`.

## Chuẩn bị repo nộp bài

1. Tạo hoặc mở repo nộp bài trên GitHub theo tên và quyền truy cập lớp yêu cầu. Nếu notebook có ảnh VisDrone và cần chia sẻ công khai, hỏi Key Coach trước khi đăng. Xem [thông tin quyền sử dụng của AISKYEYE](https://aiskyeye.com/data-protection/).
2. Mở thư mục repo nộp trên máy. Nếu chưa có, sao chép URL HTTPS từ nút **Code** của repo đó. Chạy `git clone URL_HTTPS_REPO_NOP` với URL vừa sao chép, rồi mở thư mục mới tạo.
3. Từ thư mục này, chạy `git remote -v`. Dòng `origin` có nhãn `(push)` phải trỏ đúng repo nộp trên GitHub. Nếu URL là của repo đề, chuyển sang thư mục repo nộp rồi kiểm tra lại.
4. Chép notebook đã chạy và thư mục `submission/` đã giải nén vào gốc repo nộp.

## Nộp URL trên LMS

1. Từ gốc repo nộp, đưa ba tệp bắt buộc vào vùng chờ commit và kiểm tra danh sách.

   ```bash
   git add -- lab_day19_student.ipynb submission/ket_qua.json submission/manifest_D19-v2.json
   git diff --cached --name-only
   ```

   Nếu làm bonus, thêm `submission/bonus.md`. Nếu lớp yêu cầu hồ sơ nhóm, thêm `TEAM.md`.

2. Commit và push lên nhánh nộp của lớp hoặc nhánh mặc định của repo nếu lớp không chỉ định. Mở repo trên GitHub để kiểm notebook và hai JSON đã xuất hiện.
3. Dán URL vào ô Day 19 trên LMS và kiểm tra hệ thống đã ghi nhận bài nộp. Nộp qua LMS, không mở PR vào repo đề.

Notebook và JSON cung cấp bằng chứng để Coach chấm theo [rubric](rubric.md). Trạng thái phao được ghi theo từng hàm.
