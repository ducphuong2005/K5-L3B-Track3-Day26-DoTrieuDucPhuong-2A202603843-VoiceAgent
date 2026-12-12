# FAQ — Đường dẫn, tệp và thư mục với Python pathlib

Dành cho người mới học Python. Phạm vi gồm thao tác cơ bản với đường dẫn và hệ thống
tệp cục bộ theo Python 3.12. Ví dụ giả định đã chạy `from pathlib import Path`.

Nguồn chính thức: [Python 3.12 — pathlib](https://docs.python.org/3.12/library/pathlib.html),
[thao tác trên đường dẫn](https://docs.python.org/3.12/library/pathlib.html#pure-paths),
[đọc và ghi tệp](https://docs.python.org/3.12/library/pathlib.html#reading-and-writing-files),
[duyệt thư mục](https://docs.python.org/3.12/library/pathlib.html#reading-directories).

## Import Path từ thư viện pathlib thế nào?
Pathlib là mô-đun có sẵn trong thư viện chuẩn Python để biểu diễn và thao tác với đường dẫn. Viết `from pathlib import Path`, rồi dùng `Path("data")` để tạo đối tượng đường dẫn. Tạo đối tượng Path chưa tạo tệp hay thư mục trên ổ đĩa.

## Nối các đoạn đường dẫn bằng dấu gạch chéo hoặc joinpath thế nào?
Dùng `Path("data") / "raw" / "sales.csv"` hoặc `Path("data").joinpath("raw", "sales.csv")`. Hai cách tạo cùng đường dẫn. Nếu một thành phần phía sau là đường dẫn tuyệt đối thì nó có thể thay thế các thành phần trước.

## Lấy thư mục làm việc hiện tại với cwd thế nào?
Gọi `Path.cwd()` để lấy thư mục làm việc của tiến trình Python. Chẳng hạn nếu chạy chương trình từ thư mục dự án, đường dẫn tương đối `Path("data")` sẽ được tra từ thư mục dự án đó. Thư mục làm việc có thể khác vị trí đặt tệp mã nguồn.

## Lấy thư mục nhà của người dùng với home thế nào?
Gọi `Path.home()` để lấy thư mục nhà của tài khoản đang chạy Python. Ví dụ, `Path.home() / "Downloads"` biểu diễn thư mục Downloads dưới thư mục nhà. Cách nối này chưa kiểm tra thư mục Downloads có tồn tại.

## Lấy tên tệp và thư mục cha bằng name và parent thế nào?
Với `p = Path("data/sales.csv")`, thuộc tính `p.name` cho chuỗi `"sales.csv"`, còn `p.parent` cho đường dẫn `Path("data")`. Cả hai là thuộc tính nên dùng trực tiếp, không cần dấu ngoặc.

## Lấy đuôi mở rộng và tên gốc của tệp bằng suffix và stem thế nào?
Với `p = Path("backup.tar.gz")`, `p.suffix` là `".gz"`, `p.suffixes` là `[".tar", ".gz"]` và `p.stem` là `"backup.tar"`. Stem bỏ phần mở rộng cuối cùng.

## Đổi phần mở rộng của đường dẫn bằng with_suffix thế nào?
`Path("report.csv").with_suffix(".json")` tạo đối tượng đường dẫn mới `Path("report.json")`. Phương thức này chỉ đổi phần mở rộng trong đường dẫn. Nếu muốn đổi tên tệp đang tồn tại trên ổ đĩa, dùng `rename()` với đường dẫn đích.

## Chuyển đường dẫn tương đối thành tuyệt đối với resolve thế nào?
Gọi `p.resolve()` để lấy đường dẫn tuyệt đối, xử lý liên kết tượng trưng và loại bỏ thành phần `..`. Với `strict=True`, Python báo `FileNotFoundError` nếu đường dẫn không tồn tại. Mặc định `strict=False` vẫn có thể cho kết quả khi phần cuối chưa tồn tại.

## Kiểm tra tệp hay thư mục có tồn tại bằng exists thế nào?
Gọi `p.exists()` để kiểm tra đường dẫn đang trỏ đến một mục tồn tại. Cách này dùng được cho cả tệp và thư mục. Nếu cần phân biệt hai loại, dùng `p.is_file()` hoặc `p.is_dir()`.

## Phân biệt tệp thường và thư mục bằng is_file và is_dir thế nào?
`p.is_file()` trả về đúng khi đường dẫn trỏ tới tệp thường. `p.is_dir()` trả về đúng khi nó trỏ tới thư mục. Nếu đường dẫn không tồn tại thì cả hai phép kiểm tra đều cho sai.

## Dùng mkdir để tạo thư mục cha, kể cả folder cấp trên còn thiếu, thế nào?
Dùng `Path("exports/daily").mkdir(parents=True, exist_ok=True)`. `parents=True` tạo các thư mục cha còn thiếu, còn `exist_ok=True` cho phép chạy lại nếu thư mục đích đã có. Nếu đích đã tồn tại dưới dạng tệp thì Python vẫn báo lỗi.

## Đọc toàn bộ tệp văn bản UTF-8 bằng read_text thế nào?
`Path("notes.txt").read_text(encoding="utf-8")` đọc nội dung vào một chuỗi và tự đóng tệp. Chỉ rõ UTF-8 nếu tệp chứa tiếng Việt và đã được lưu theo mã hóa này. Nếu đường dẫn thiếu, thao tác đọc báo `FileNotFoundError`.

## Ghi đè tệp văn bản bằng write_text thế nào?
`Path("notes.txt").write_text("Xin chào", encoding="utf-8")` ghi chuỗi và tự đóng tệp. Nếu tệp cùng tên đã có thì nội dung cũ bị ghi đè. Thư mục chứa tệp cần tồn tại trước khi ghi.

## Nối thêm văn bản vào cuối tệp bằng open chế độ append thế nào?
Mở bằng `with Path("notes.txt").open("a", encoding="utf-8") as f:`, rồi dùng `f.write(...)` bên trong khối. Chế độ `a` giữ nội dung cũ và ghi thêm ở cuối. Thêm ký tự xuống dòng vào chuỗi nếu muốn mỗi lần ghi nằm trên dòng riêng.

## Liệt kê các mục ngay trong một thư mục bằng iterdir thế nào?
Duyệt `for entry in Path("data").iterdir():` để lấy đường dẫn của từng mục ngay dưới thư mục `data`. Kết quả có cả tệp lẫn thư mục con và không bảo đảm thứ tự. Dùng `sorted(...)` nếu cần thứ tự ổn định.

## Tìm tệp theo mẫu đuôi CSV trong một thư mục bằng glob thế nào?
Dùng `Path("data").glob("*.csv")` để lấy các đường dẫn ngay dưới `data` khớp mẫu. Nếu chỉ cần tệp thường thì giữ lại các kết quả có `p.is_file()` đúng.

## Dùng rglob quét tệp CSV đệ quy qua các thư mục con thế nào?
Dùng `Path("data").rglob("*.csv")` để tìm các đường dẫn khớp mẫu trong `data` và các cấp thư mục bên dưới. Cách viết tương đương là `Path("data").glob("**/*.csv")`.

## Xóa tệp hoặc liên kết tượng trưng bằng unlink thế nào?
Gọi `p.unlink()` để xóa tệp hoặc chính liên kết tượng trưng mà đường dẫn chỉ tới. Dùng `missing_ok=True` để bỏ qua trường hợp mục đã không còn. Phương thức dành cho thư mục rỗng là `rmdir()`.
