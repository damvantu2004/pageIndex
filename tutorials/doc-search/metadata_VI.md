## Tìm kiếm Tài liệu theo Metadata
<callout>PageIndex với hỗ trợ metadata đang trong giai đoạn beta đóng. Điền form này để yêu cầu truy cập sớm tính năng này.</callout>

Đối với các tài liệu có thể dễ dàng phân biệt bằng metadata, chúng tôi khuyến nghị sử dụng metadata để tìm kiếm tài liệu.
Phương pháp này lý tưởng cho các loại tài liệu sau:
- Báo cáo tài chính được phân loại theo công ty và khoảng thời gian
- Tài liệu pháp lý được phân loại theo loại vụ án
- Hồ sơ y tế được phân loại theo bệnh nhân hoặc tình trạng
- Và nhiều loại khác

Trong những trường hợp như vậy, bạn có thể tìm kiếm tài liệu bằng cách tận dụng metadata của chúng. Một phương pháp phổ biến là sử dụng "Query to SQL" để truy xuất tài liệu.

### Pipeline Ví dụ

#### Tạo Cây PageIndex
Tải lên tất cả tài liệu vào PageIndex để lấy `doc_id` của chúng.

#### Thiết lập bảng SQL

Lưu trữ tài liệu cùng với metadata và `doc_id` PageIndex trong bảng cơ sở dữ liệu.

#### Query to SQL

Sử dụng LLM để biến đổi yêu cầu truy xuất của người dùng thành truy vấn SQL để lấy tài liệu liên quan.

#### Truy xuất với PageIndex

Sử dụng `doc_id` PageIndex của các tài liệu đã truy xuất để thực hiện truy xuất thêm qua API truy xuất PageIndex.

## 💬 Trợ giúp & Cộng đồng
Liên hệ với chúng tôi nếu bạn cần lời khuyên về việc thực hiện tìm kiếm tài liệu cho trường hợp sử dụng của bạn.

- 🤝 [Tham gia Discord của chúng tôi](https://discord.gg/VuXuf29EUj)  
- 📨 [Để lại tin nhắn cho chúng tôi](https://ii2abc2jejf.typeform.com/to/meB40zV0)
