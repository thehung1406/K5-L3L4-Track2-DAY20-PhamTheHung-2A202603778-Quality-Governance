# Phản tư kỹ thuật

| Nội dung | Ghi nhận |
|---|---|
| Một quyết định kỹ thuật đã đổi sau phép kiểm. Ghi tên phép kiểm và thay đổi. | Trong lượt thực hiện bằng AI, review phát hiện phép so `số match >= threshold * số mẫu` có sai số: 14/100 mẫu ở threshold 0.14 bị gán `internal`. Kiểm tra tái hiện bằng `classify_columns` đã thất bại trước sửa; đổi sang so tỷ lệ quan sát với threshold, sau đó kiểm lại biên 14/100 và bộ test công khai. Phép kiểm bổ sung này chạy trong workspace tạm, không sửa tests frozen. |
| Một giới hạn còn lại và tình huống ảnh hưởng đến kết quả. | Detector dùng mẫu EMAIL/PHONE/NATIONAL_ID của lab; precision và recall bằng 1 trên fixture công khai không bao phủ họ tên, định dạng mới hoặc dữ liệu thực tế. Việc che ghi chú phụ thuộc bước tiền xử lý của harness, không nằm trong bản thân SQL view. Core chưa tự thực thi retention; các mốc giữ song song 14 ngày và quarantine 30 ngày trong báo cáo là đề xuất cần xác nhận, chưa được phê duyệt. GitHub Actions chưa chạy trên dịch vụ GitHub; S1–S14 không thực hiện. |
| Mức dùng AI theo RULES, công cụ và phần đã dùng nếu có, cùng cách tự kiểm. | Sử dụng OpenAI Codex hỗ trợ sinh mã Python/SQL, cấu hình CI. Kết quả được kiểm chứng bằng bộ test công khai và các lệnh kiểm tra của lab; số liệu do chương trình sinh. Đã rà soát mã, đối chiếu kết quả và chỉnh sửa nội dung trước khi nộp. |
