# Chạy Lab Day 19 trên Kaggle và xử lý lỗi Windows

Dùng cùng tệp [lab_day19_student.ipynb](lab_day19_student.ipynb) trên Kaggle hoặc Google Colab. Notebook tự tải dữ liệu VisDrone và trọng số YOLO26n, rồi chạy Phần 0–7 theo thứ tự. Bài nộp vẫn gồm notebook đã chạy và hai JSON trong `submission/`.

## Bắt đầu trên Kaggle

1. Tải `lab_day19_student.ipynb` từ repo học viên. Nếu đã sửa bài trên Colab, tải bản đang làm để giữ các ô TODO và câu trả lời. Sang Kaggle, chạy lại từ Phần 0 để dựng dữ liệu và tạo trọng số trong phiên mới.
2. Trên [Kaggle Code](https://www.kaggle.com/code), chọn **New Notebook**, rồi **File → Import Notebook** để tải tệp `.ipynb` lên.
3. Trong **Settings** của notebook, chọn GPU trong **Accelerator** và bật **Internet**. Ưu tiên **GPU T4 x2** nếu có. Internet cần cho ô `%pip`, hai ZIP VisDrone từ GitHub và trọng số `yolo26n.pt`. Nếu Kaggle yêu cầu xác minh tài khoản để bật tùy chọn, làm theo thông báo trên màn hình.
4. Chạy hai ô đầu của Phần 0. Trước khi tải dữ liệu, kiểm tra thông báo `device = cuda | epochs = 15`. Nếu thấy `device = cpu`, bật GPU rồi chạy lại từ đầu. Notebook dùng một GPU (`DEVICE = 0`), kể cả khi Kaggle cấp hai T4.
5. Chạy trong `/kaggle/working` để notebook ghi được dữ liệu, trọng số và bài nộp. Nếu cần kiểm tra thư mục, chạy `from pathlib import Path; print(Path.cwd())` trong một ô code. Nếu thư mục hiện tại khác `/kaggle/working`, chạy `%cd /kaggle/working` trước ô 0.3 và giữ ô này trong notebook khi chạy lại.
6. Chạy tiếp phần dựng dữ liệu và train M0. Sau đó làm từng phần và ô `gate(...)` như trên Colab. Khi đo A/B, giữ `15 epoch`, `imgsz=640` và cùng cấu hình cho cả hai lượt train.

Xem [hướng dẫn Kaggle Notebooks](https://www.kaggle.com/docs/notebooks) và [thông tin về GPU T4 x2](https://www.kaggle.com/product-announcements/735239).

## Lưu và tải bài từ Kaggle

1. Khi làm xong, dùng **Save Version → Save & Run All** để chạy từ đầu trong phiên mới. Kiểm GPU và Internet trong cài đặt của lượt chạy. Đợi phiên bản chạy xong rồi mở tab **Output** để tải `submission.zip`.
2. Mở phiên bản đã chạy và dùng **Download code** để tải tệp `.ipynb`. Mở tệp vừa tải và kiểm xem còn bảng A/B cùng output của ô cuối. Nếu tệp chỉ chứa code, dùng cách xuất bên dưới.
3. Đặt tên notebook đã chạy là `lab_day19_student.ipynb`. Giải nén ZIP và kiểm có `submission/ket_qua.json` và `submission/manifest_D19-v2.json`. Nộp qua GitHub và LMS theo README của lớp. Giữ Kaggle notebook ở chế độ riêng tư nếu chưa được phép chia sẻ output có ảnh VisDrone.

<details>
<summary>Xuất lại notebook có kết quả hiển thị nếu Download code chỉ lưu code</summary>

Tải tệp `.ipynb` đã điền TODO và câu trả lời. Tạo **một notebook Kaggle mới chỉ để xuất bài** và bật GPU cùng Internet. Trong notebook mới, đính kèm tệp đã tải qua **Add Input** dưới dạng dữ liệu riêng tư. Thêm hai ô bên dưới và thay đường dẫn bằng đường dẫn Kaggle hiển thị. Hai ô này chạy lại bài và lưu notebook có kết quả cùng ZIP vào `/kaggle/working`.

```python
from pathlib import Path
from shutil import copyfile

source = Path("/kaggle/input/ten-input-cua-ban/lab_day19_student.ipynb")
copyfile(source, "/kaggle/working/day19_nguon.ipynb")
```

```python
%cd /kaggle/working
!python -m nbconvert --to notebook --execute --ExecutePreprocessor.timeout=-1 --output lab_day19_student.ipynb day19_nguon.ipynb
```

Nếu môi trường thiếu `nbconvert`, thêm ô `%pip install nbconvert ipykernel` trước hai ô xuất. Chọn **Save Version → Save & Run All** trong notebook mới. Phiên này chạy lại toàn bộ bài, gồm ba lượt train M0, A và B. Khi xong, tải `lab_day19_student.ipynb` và `submission.zip` từ **Output** của cùng phiên bản.

</details>

## Khi Kaggle không chạy được

| Dấu hiệu | Việc cần kiểm tra |
|---|---|
| GPU không chọn được hoặc ô kiểm tra báo `device = cpu` | Xem tùy chọn xác minh tài khoản và hạn mức GPU trong Kaggle. Nếu chưa có GPU, dùng GPU trên Colab hoặc thử lại khi có GPU. Bản chạy CPU 3 epoch dùng để kiểm tra. |
| Ô cài đặt báo không tải được gói, hoặc ô 0.3 không tải được ZIP | Kiểm **Settings → Internet**. Bật Internet rồi chạy lại ô lỗi. Nếu tài khoản vẫn không mở được kết nối, chuyển sang Colab và chạy lại từ Phần 0. |
| `Read-only file system` hoặc `Permission denied` khi tạo `d19/` | Chạy `%cd /kaggle/working` trước khi chạy ô 0.3. `/kaggle/input` là nơi đọc dữ liệu đính kèm. |
| Phiên mới không thấy `submission.zip` | Kiểm đúng phiên bản **Save & Run All** đã chạy thành công và ô cuối có thông báo đóng gói. Tab **Output** hiển thị tệp của phiên bản đó. |

## Chạy local trên Windows

Khi mở Colab hoặc Kaggle bằng trình duyệt trên Windows, code chạy trên máy chủ. Các lỗi bên dưới áp dụng khi chạy notebook trong Jupyter hoặc VS Code trên máy Windows.

Để kiểm tra local bằng PowerShell, mở repo ở đường dẫn ngắn, không dấu, chẳng hạn `C:\lab19`. Tạo môi trường ảo rồi mở notebook trong JupyterLab:

```powershell
py -3.11 -m venv .venv
.\.venv\Scripts\python.exe -m pip install jupyterlab
.\.venv\Scripts\python.exe -m jupyterlab lab_day19_student.ipynb
```

Chạy ô `%pip` trong notebook để cài Ultralytics. Nếu dùng VS Code, chọn interpreter `.venv\Scripts\python.exe` ở mục **Select Kernel**. Có thể kiểm interpreter trong ô Python bằng `import sys; print(sys.executable)`.

| Dấu hiệu | Việc cần làm |
|---|---|
| `SyntaxError` ở `%pip` | Chạy `.ipynb` trong Jupyter. `%pip` là lệnh của notebook và không chạy trong file `.py` hoặc PowerShell. |
| PowerShell báo `Activate.ps1 cannot be loaded` | Dùng trực tiếp `.\.venv\Scripts\python.exe` như các lệnh trên. |
| Ô 0.3 hoặc các ô đọc ảnh lỗi, OpenCV báo không đọc được ảnh hoặc `NoneType` | Mở repo từ thư mục không dấu như `C:\lab19`. Chạy lại từ Phần 0 trong thư mục mới để dựng ảnh. Nếu gặp lỗi mã hóa khi ghi tệp văn bản, đặt `$env:PYTHONUTF8 = '1'` trước khi mở Jupyter. |
| `nvidia-smi` thấy NVIDIA nhưng notebook báo `device = cpu` | Trong cùng kernel, kiểm `import torch; print(torch.__version__, torch.version.cuda, torch.cuda.is_available())`. Nếu `torch.version.cuda` là `None`, PyTorch của kernel là bản CPU. Dùng Kaggle hoặc Colab để train bài nộp, hoặc xem [cách cài PyTorch có CUDA trên Windows](https://pytorch.org/get-started/locally/) nếu cần dùng GPU local. |
| Train local dừng với `BrokenPipeError` hoặc `DataLoader worker exited unexpectedly` | Thử đặt `workers=0` ở lời gọi `model.train(...)` trong ô tiện ích, rồi chạy lại từ đầu. Xem [PyTorch Windows FAQ](https://docs.pytorch.org/docs/stable/notes/windows.html). |

Nếu vẫn lỗi, gửi Coach tên môi trường đang chạy, số ô lỗi, phiên bản Python/PyTorch, kết quả kiểm CUDA và dòng lỗi nguyên văn.
