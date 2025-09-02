## Tìm kiếm Tài liệu theo Mô tả

Đối với các tài liệu không có metadata, bạn có thể sử dụng mô tả được tạo bởi LLM để hỗ trợ lựa chọn tài liệu. Đây là một cách tiếp cận nhẹ hoạt động tốt nhất với số lượng tài liệu nhỏ.

### Pipeline Ví dụ

#### Tạo Cây PageIndex
Tải lên tất cả tài liệu vào PageIndex để lấy `doc_id` và cấu trúc cây của chúng.

#### Tạo Mô tả

Tạo mô tả cho mỗi tài liệu dựa trên cấu trúc cây PageIndex và tóm tắt node.
```python
prompt = f"""
Bạn được cung cấp cấu trúc mục lục của một tài liệu. 
Nhiệm vụ của bạn là tạo một mô tả một câu cho tài liệu để dễ dàng phân biệt với các tài liệu khác.
    
Cấu trúc cây tài liệu: {PageIndex_Tree}

Trả về trực tiếp mô tả, không bao gồm bất kỳ văn bản nào khác.
"""
```

#### Tìm kiếm với LLM

Sử dụng LLM để chọn tài liệu liên quan bằng cách so sánh truy vấn người dùng với các mô tả đã tạo.

Dưới đây là một prompt mẫu để lựa chọn tài liệu dựa trên mô tả của chúng:

```python
prompt = f""" 
Bạn được cung cấp danh sách tài liệu với ID, tên file và mô tả của chúng. Nhiệm vụ của bạn là chọn các tài liệu có thể chứa thông tin liên quan để trả lời truy vấn người dùng.

Truy vấn: {query}

Tài liệu: [
    {{
        "doc_id": "xxx",
        "doc_name": "xxx",
        "doc_description": "xxx"
    }}
]

Định dạng Trả lời:
{{
    "thinking": "<Lý luận của bạn cho việc lựa chọn tài liệu>",
    "answer": <Danh sách Python của doc_ids liên quan>, ví dụ ['doc_id1', 'doc_id2']. Trả về [] nếu không có tài liệu nào liên quan.
}}

Chỉ trả về cấu trúc JSON, không có đầu ra bổ sung.
"""
```

#### Truy xuất với PageIndex

Sử dụng `doc_id` PageIndex của các tài liệu đã truy xuất để thực hiện truy xuất thêm qua API truy xuất PageIndex.

## 💬 Trợ giúp & Cộng đồng
Liên hệ với chúng tôi nếu bạn cần lời khuyên về việc thực hiện tìm kiếm tài liệu cho trường hợp sử dụng của bạn.

- 🤝 [Tham gia Discord của chúng tôi](https://discord.gg/VuXuf29EUj)  
- 📨 [Để lại tin nhắn cho chúng tôi](https://ii2abc2jejf.typeform.com/to/meB40zV0)
