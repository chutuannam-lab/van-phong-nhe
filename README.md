# Văn Phòng Nhẹ

Bộ công cụ văn phòng gọn nhẹ, miễn phí, chạy ngoại tuyến cho Windows, macOS, Linux và Android: soạn văn bản đúng thể thức Nghị định 30/2020/NĐ-CP và Hướng dẫn 05-HD/VPTW, bảng tính, trình chiếu, xem và chuyển PDF sang Word, Excel.

## Tải về

Bản mới nhất ở mục [Releases](https://github.com/chutuannam-lab/van-phong-nhe/releases/latest) hoặc trang [congcu365.com/van-phong-nhe](https://congcu365.com/van-phong-nhe/). Trên Windows nên cài từ [Microsoft Store](https://apps.microsoft.com/detail/9NWR0W9MF3PN): không có cảnh báo, tự cập nhật.

Phiên bản hiện hành: 1.4.2. Giao diện tiếng Việt và tiếng Anh, đổi bằng nút EN, VI ở góc trên bên phải.

**English:** Văn Phòng Nhẹ is a free, offline office suite (documents, spreadsheets, presentations, PDF) for Windows, macOS, Linux and Android. It opens and saves Word, Excel, PowerPoint and OpenDocument files. On Windows, install it from [Microsoft Store](https://apps.microsoft.com/detail/9NWR0W9MF3PN). The interface starts in English outside Vietnam; click EN or VI at the top right to switch.

| Nền tảng | Yêu cầu | Cách dùng |
|---|---|---|
| Windows | Windows 10, 11 (64-bit) | Cài từ Microsoft Store, hoặc giải nén tệp .zip rồi chạy `VanPhongNhe.exe` |
| macOS | macOS 13 trở lên, chip Apple và Intel (Universal) | Giải nén trên máy Mac, lần đầu mở bằng `Chay_VanPhongNhe.command` |
| Linux | Ubuntu 20.04, Debian 11 trở lên, Linux Mint (64-bit) | Mở Terminal tại thư mục chứa tệp .deb vừa tải, gõ `sudo apt install ./` kèm tên tệp, hoặc giải nén bản `.tar.gz` rồi chạy tệp `van-phong-nhe` |
| Android | Android 8.0 trở lên | Mở tệp APK để cài, cài đè được bản cũ |

Bản nén cho Windows và bản macOS chưa ký số nhà phát hành nên lần đầu mở có thể có cảnh báo; hướng dẫn xử lý có trong Bộ tài liệu đi kèm mỗi bản phát hành. Mã kiểm tra tệp tải về nằm trong `SHA256SUMS.txt`.

## Có gì

- **Văn bản:** kho mẫu theo NĐ 30/2020, HD 05 và mẫu Mặt trận; mở tệp giữ nguyên như Word; một nút Rà soát báo lỗi thể thức, chính tả, số liệu, văn phong rồi sửa từng chỗ hoặc sửa hết (phần đầu, tên loại – trích yếu, Kính gửi, khổ nội dung căn đều, lùi 1 tab, không để dòng cuối 1 chữ, khoảng ký); dựng lại văn bản mất hết định dạng; bộ thể thức riêng của cơ quan; rà soát văn phong theo từng loại văn bản; 6 phông tiếng Việt kèm sẵn, nạp thêm phông từ tệp; viết tắt bằng chuột phải (SKHCN, SKH&CN); chú thích cuối trang cỡ 10 như Word; soát lỗi văn phong; bảng biểu kéo mọi cạnh, chèn hàng, cột bằng dấu ⊕; hình vẽ để minh họa, vẽ hình học; xem trước khi in; phím tắt quen dùng như Word, Excel (Ctrl + / xem bảng phím tắt); Lưu thẳng vào tệp đang mở, Lưu thành mới hỏi nơi lưu; lưu Word (.docx), OpenDocument (.odt).
- **Bảng tính:** hơn 170 hàm, công thức mảng, tổng hợp số liệu từ nhiều tệp, tự nới cột, tự căn khổ giấy; lưu Excel (.xlsx), OpenDocument (.ods).
- **Trình chiếu:** bộ mẫu, trình chiếu toàn màn hình; lưu PowerPoint (.pptx), OpenDocument (.odp).
- **Xem PDF:** chú thích, ký, gộp, tách, đánh số trang, chữ chìm, nén, lưu thành ảnh; chuyển PDF có lớp chữ (kể cả văn bản điện tử ký số) sang Word, Excel không cần OCR; nhận dạng chữ (OCR) tiếng Việt cho bản scan.
- **Công cụ thêm (ẩn sẵn, bật khi cần):** mẫu giáo dục, trộn đề, sổ điểm, mẫu doanh nghiệp, trích dẫn, sổ văn bản, đối chiếu nhiệm vụ.
- **Kết nối AI (tùy chọn, tắt sẵn):** OpenRouter, ChatGPT, Claude, Gemini, DeepSeek, MiniMax, Groq, Mistral, Grok, Qwen hoặc AI chạy trên máy; dùng khóa API của chính người dùng; kết quả có bảng so sánh nội dung cũ, mới (phần bỏ bôi đỏ nhạt, phần thêm bôi xanh nhạt); khung Trò chuyện AI viết thẳng vào văn bản; trên máy tính có thể cho Claude Desktop (MCP) đọc, viết vào tài liệu đang mở, tắt sẵn; văn bản có dấu MẬT bị khóa.

## Quyền riêng tư

Phần mềm chạy hoàn toàn trên máy người dùng, không thu thập hay gửi văn bản, dữ liệu cá nhân. Chỉ hai trường hợp có kết nối mạng, đều do người dùng chủ động: Kết nối AI khi người dùng tự bật, và kiểm tra bản mới khi người dùng đồng ý (chỉ đọc số phiên bản công khai). Chi tiết xem Chính sách quyền riêng tư trong Bộ tài liệu.

Không soạn thảo, lưu trữ văn bản có nội dung bí mật nhà nước trên thiết bị có kết nối Internet.

## Hỗ trợ, góp ý

Nhóm Zalo [Hỗ trợ Văn Phòng Nhẹ](https://zaloapp.com/qr/g/fnkjnmlxogzk5belgbta?src=qr): hỏi cách dùng, báo lỗi, góp ý tính năng, nhận thông báo bản mới.

## Giấy phép

Phần mềm phát hành miễn phí vì mục đích cộng đồng, không được khai thác thương mại. Tác giả: Chu Tuấn Nam. Điều khoản sử dụng và giấy phép thành phần bên thứ ba có trong Bộ tài liệu.
