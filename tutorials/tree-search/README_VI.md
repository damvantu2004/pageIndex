## Ví dụ Tìm kiếm Cây
Hướng dẫn này cung cấp một ví dụ cơ bản về cách thực hiện tìm kiếm sử dụng cây PageIndex.

### Ví dụ Tìm kiếm Cây LLM Cơ bản
Một chiến lược đơn giản là sử dụng một agent LLM để thực hiện tìm kiếm cây. Đây là một prompt tìm kiếm cây cơ bản.

```python
prompt = f"""
Bạn được cung cấp một truy vấn và cấu trúc cây của tài liệu.
Bạn cần tìm tất cả các node có khả năng chứa câu trả lời.

Truy vấn: {query}

Cấu trúc cây tài liệu: {PageIndex_Tree}

Trả lời theo định dạng JSON sau:
{{
  "thinking": <lý luận của bạn về node nào liên quan>,
  "node_list": [node_id1, node_id2, ...]
}}
"""
```
<callout>
Trong dashboard và API tìm kiếm của chúng tôi, chúng tôi sử dụng kết hợp tìm kiếm cây LLM và Monte Carlo Tree Search dựa trên hàm giá trị ([MCTS](https://en.wikipedia.org/wiki/Monte_Carlo_tree_search)). Chi tiết thêm sẽ được phát hành sớm.
</callout>

### Tích hợp Sở thích Người dùng hoặc Kiến thức Chuyên gia
Không giống như RAG dựa trên vector nơi tích hợp kiến thức chuyên gia hoặc sở thích người dùng đòi hỏi fine-tuning mô hình embedding, trong PageIndex, bạn có thể kết hợp sở thích người dùng hoặc kiến thức chuyên gia bằng cách đơn giản thêm kiến thức vào prompt tìm kiếm cây LLM. Đây là một pipeline ví dụ.

#### 1. Tìm kiếm Sở thích

Khi nhận được một truy vấn, hệ thống chọn các đoạn sở thích người dùng hoặc kiến thức chuyên gia liên quan nhất từ cơ sở dữ liệu hoặc một tập hợp quy tắc cụ thể lĩnh vực. Điều này có thể được thực hiện bằng cách sử dụng khớp từ khóa, tương đồng ngữ nghĩa, hoặc tìm kiếm liên quan dựa trên LLM.

#### 2. Tìm kiếm Cây với Sở thích
Tích hợp sở thích vào prompt tìm kiếm cây.

**Ví dụ Tìm kiếm Cây Nâng cao với Sở thích Chuyên gia**

```python
prompt = f"""
Bạn được cung cấp một câu hỏi và cấu trúc cây của tài liệu.
Bạn cần tìm tất cả các node có khả năng chứa câu trả lời.

Truy vấn: {query}

Cấu trúc cây tài liệu:  {PageIndex_Tree}

Kiến thức Chuyên gia về các phần liên quan: {Preference}

Trả lời theo định dạng JSON sau:
{{
  "thinking": <lý luận về node nào liên quan>,
  "node_list": [node_id1, node_id2, ...]
}}
"""
```

**Ví dụ Sở thích Chuyên gia**
> Nếu truy vấn đề cập đến điều chỉnh EBITDA, ưu tiên Mục 7 (MD&A) và ghi chú trong Mục 8 (Báo cáo Tài chính) trong báo cáo 10-K.

Bằng cách tích hợp sở thích người dùng hoặc chuyên gia, tìm kiếm node trở nên có mục tiêu và hiệu quả hơn, tận dụng cả cấu trúc tài liệu và hiểu biết cụ thể lĩnh vực.

## 💬 Trợ giúp & Cộng đồng
Liên hệ với chúng tôi nếu bạn cần lời khuyên về việc thực hiện tìm kiếm tài liệu cho trường hợp sử dụng của bạn.

- 🤝 [Tham gia Discord của chúng tôi](https://discord.gg/VuXuf29EUj)  
- 📨 [Để lại tin nhắn cho chúng tôi](https://ii2abc2jejf.typeform.com/to/tK3AXl8T)
