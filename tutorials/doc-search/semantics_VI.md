## Tìm kiếm Tài liệu theo Ngữ nghĩa

Đối với các tài liệu bao gồm nhiều chủ đề đa dạng, người ta cũng có thể sử dụng tìm kiếm ngữ nghĩa dựa trên vector để tìm kiếm tài liệu. Quy trình hơi khác so với phương pháp cổ điển dựa trên tìm kiếm vector.

### Pipeline Ví dụ

#### Chunking và Embedding
Chia tài liệu thành các chunk, chọn một mô hình embedding để chuyển đổi các chunk thành vector và lưu trữ mỗi vector với `doc_id` tương ứng trong cơ sở dữ liệu vector.

#### Tìm kiếm Vector

Đối với mỗi truy vấn, thực hiện tìm kiếm dựa trên vector để lấy top-K chunk với tài liệu tương ứng.

#### Tính điểm Tài liệu

Đối với mỗi tài liệu, tính điểm liên quan. Gọi N là số lượng content chunk liên quan đến mỗi tài liệu, và gọi **ChunkScore**(n) là điểm liên quan của chunk n. Điểm tài liệu được tính như sau:

$$
\text{DocScore}=\frac{1}{\sqrt{N+1}}\sum_{n=1}^N \text{ChunkScore}(n)
$$

- Tổng hợp liên quan từ tất cả các chunk liên quan.
- +1 bên trong căn bậc hai đảm bảo công thức xử lý các node có zero chunk.
- Sử dụng căn bậc hai ở mẫu số cho phép điểm tăng với số lượng chunk liên quan, nhưng với lợi ích giảm dần. Điều này thưởng cho các tài liệu có nhiều chunk liên quan hơn, đồng thời ngăn các node lớn thống trị chỉ do số lượng.
- Điểm này ưu tiên các tài liệu có ít chunk nhưng có độ liên quan cao hơn so với những tài liệu có nhiều chunk có độ liên quan yếu.

#### Truy xuất với PageIndex

Chọn các tài liệu có DocScore cao nhất, sau đó sử dụng `doc_id` của chúng để thực hiện truy xuất thêm qua API truy xuất PageIndex.

## 💬 Trợ giúp & Cộng đồng
Liên hệ với chúng tôi nếu bạn cần lời khuyên về việc thực hiện tìm kiếm tài liệu cho trường hợp sử dụng của bạn.

- 🤝 [Tham gia Discord của chúng tôi](https://discord.gg/VuXuf29EUj)  
- 📨 [Để lại tin nhắn cho chúng tôi](https://ii2abc2jejf.typeform.com/to/meB40zV0)
