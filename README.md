# HB-FORMAT 2026

**Tiện ích Microsoft Word dành cho giáo viên Việt Nam.** Chuẩn hóa đề thi theo cấu trúc GDPT 2018, kiểm tra và trộn mã đề, chuyển đổi công thức Toán–Lý–Hóa ngay trong Word.

**[Tải bộ cài HB-FORMAT 2026 cho Windows](https://github.com/habacedu/HB-Format-2026/releases/latest/download/HB-Format-2026-Setup.exe)** · [Cài đặt](#cài-đặt) · [Hỗ trợ qua Zalo](https://zalo.me/0937606146)

![HB-FORMAT 2026 với bảng Trộn đề thi trong Microsoft Word](images/hb-format-github-cover.png)

## Tính năng chính

| Công cụ | Công việc có thể thực hiện |
| --- | --- |
| **Chuẩn hóa đề thi** | Nhận diện tiền tố câu hỏi, đánh lại số câu, căn phương án và dàn trang theo bố cục đề. |
| **Kiểm tra và trộn đề** | Tìm câu thiếu đáp án. Trộn đề ngay trên máy theo ba dạng câu hỏi của GDPT 2018 gồm trắc nghiệm nhiều lựa chọn, đúng/sai và trả lời ngắn. Xuất các mã đề cùng bảng đáp án tổng hợp. |
| **Soạn và đổi chuẩn công thức** | Soạn công thức Toán–Lý–Hóa và chuyển đổi giữa MathType (OLE), Word Equation (OMML) và LaTeX. |
| **Bảng đáp án và trình bày** | Tạo bảng đáp án, chèn tiêu đề đề thi, dùng mẫu đầu trang và chân trang, chuyển bố cục một hoặc hai cột. |
| **Tiện ích Word** | Xuất PDF nhanh, ghép tệp Word, chuyển bảng mã tiếng Việt và tạo mã QR. |

## Giao diện

| Kiểm tra đề trước khi trộn | Chọn định dạng công thức |
| --- | --- |
| ![Bảng Trộn đề thi liệt kê các câu thiếu đáp án](images/shuffle-panel-check.png) | ![Hộp thoại đổi chuẩn sang MathType, Word Equation hoặc LaTeX](images/formula-converter.png) |

## Cài đặt

1. Chuẩn bị máy Windows 10 hoặc Windows 11 (64-bit) có Microsoft Word bản desktop. Tài liệu sản phẩm liệt kê Word 2013, 2016, 2019, 2021 và Microsoft 365, cả bản Office 32-bit và 64-bit.
2. Tải [HB-Format-2026-Setup.exe](https://github.com/habacedu/HB-Format-2026/releases/latest/download/HB-Format-2026-Setup.exe) và đóng Microsoft Word trước khi chạy bộ cài.
3. Chạy bộ cài và làm theo hướng dẫn trên màn hình. Mở lại Word, tìm hai thẻ **HB-FORMAT** và **HB-Công thức** trên thanh Ribbon.
4. Để bắt đầu, mở một bản sao đề thi rồi chọn **Chuẩn hóa Đề thi** hoặc **Trộn đề (Local)** trong thẻ **HB-FORMAT**.

## Có gì mới trong v2026.2.2

- Nhận diện và cho phép tùy chỉnh tiền tố như `Câu 3.1`, `Bài 1.1` hoặc `Ví dụ`.
- Tự gỡ dấu đầu dòng trước tiền tố và nhắc chọn vùng khi chuẩn hóa đề.
- Cải thiện chuẩn hóa LaTeX khi biến đứng liền sau ký hiệu Hy Lạp và khi phân số có khoảng trắng thừa.

## Kiểm tra tệp tải xuống

Mở PowerShell tại thư mục chứa bộ cài và chạy lệnh dưới đây.

~~~powershell
Get-FileHash -Algorithm SHA256 -LiteralPath '.\HB-Format-2026-Setup.exe'
~~~

Giá trị SHA-256 của tệp được liên kết ở trên:

~~~text
1b8f4cc074faee362b9142f8b89d6166ad3a8b5c2cf32699cb2bfc2e8aa72d34
~~~

## Xử lý tài liệu

Tính năng **Trộn đề (Local)** xử lý trên máy. Nếu sử dụng **Kiểm tra Đề thi AI**, ứng dụng gửi đề dưới dạng PDF đến dịch vụ AI để phân tích. Dùng bản đã loại bỏ thông tin riêng tư nếu tài liệu có dữ liệu học sinh hoặc nội dung nội bộ.

## Hỗ trợ và bản quyền

**Tác giả** Nguyễn Hà Bắc · **Zalo** [0937 606 146](https://zalo.me/0937606146)

Khi báo lỗi, gửi phiên bản Windows và Word, tên chức năng, các thao tác dẫn đến lỗi và ảnh chụp đã che dữ liệu cá nhân. Có thể gửi qua Zalo hoặc [GitHub Issues](https://github.com/habacedu/HB-Format-2026/issues).

HB-FORMAT 2026 là phần mềm mã nguồn đóng. Repo công khai cung cấp tài liệu giới thiệu, ảnh giao diện và bộ cài.
