<div align="center">
  
  <a href="https://vectify.ai/pageindex" target="_blank">
    <img src="https://github.com/user-attachments/assets/46201e72-675b-43bc-bfbd-081cc6b65a1d" alt="PageIndex Banner" />
  </a>
  
  <br/>
  <br/>

  <p align="center"><i>RAG dựa trên lý luận&nbsp; ✧ &nbsp;Không cần Vector DB&nbsp; ✧ &nbsp;Không cần Chunking&nbsp; ✧ &nbsp;Tìm kiếm giống con người</i></p>

<p align="center">
  <a href="https://vectify.ai">🏠 Trang chủ</a>&nbsp; • &nbsp;
  <a href="https://dash.pageindex.ai">🖥️ Dashboard</a>&nbsp; • &nbsp;
  <a href="https://docs.pageindex.ai/quickstart">📚 Tài liệu API</a>&nbsp; • &nbsp;
  <a href="https://discord.com/invite/VuXuf29EUj">💬 Discord</a>&nbsp; • &nbsp;
  <a href="https://ii2abc2jejf.typeform.com/to/tK3AXl8T">✉️ Liên hệ</a>&nbsp;
</p>
  
</div>

---

#  📄 Giới thiệu về PageIndex

Bạn có thất vọng với độ chính xác tìm kiếm của cơ sở dữ liệu vector cho các tài liệu chuyên nghiệp dài? RAG truyền thống dựa trên vector dựa vào *tương đồng ngữ nghĩa* thay vì *liên quan thực sự*. Nhưng **tương đồng ≠ liên quan** — điều chúng ta thực sự cần trong tìm kiếm là **liên quan**, và điều đó đòi hỏi **lý luận**. Khi làm việc với các tài liệu chuyên nghiệp đòi hỏi chuyên môn lĩnh vực và lý luận nhiều bước, tìm kiếm tương đồng thường không đạt yêu cầu.

Lấy cảm hứng từ AlphaGo, chúng tôi đề xuất [PageIndex](https://vectify.ai/pageindex), một hệ thống **RAG dựa trên lý luận** mô phỏng cách **chuyên gia con người** điều hướng và trích xuất kiến thức từ các tài liệu dài thông qua **tìm kiếm cây**, cho phép LLM *suy nghĩ* và *lý luận* để đến các phần tài liệu liên quan nhất. Nó thực hiện tìm kiếm trong hai bước:

1. Tạo **chỉ mục cấu trúc cây** "Mục lục" của tài liệu
2. Thực hiện tìm kiếm dựa trên lý luận thông qua **tìm kiếm cây**

<div align="center">
    <img src="https://docs.pageindex.ai/images/cookbook/vectorless-rag.png" width="90%">
</div>

### 💡 Tính năng

So với RAG dựa trên vector truyền thống, PageIndex có các tính năng:
- **Không cần Vector**: Sử dụng cấu trúc tài liệu và lý luận LLM để tìm kiếm.
- **Không cần Chunking**: Tài liệu được tổ chức thành các phần tự nhiên, không phải các chunk nhân tạo.
- **Tìm kiếm giống con người**: Mô phỏng cách chuyên gia con người điều hướng và trích xuất kiến thức từ các tài liệu phức tạp.
- **Quy trình tìm kiếm minh bạch**: Tìm kiếm dựa trên lý luận — tạm biệt tìm kiếm vector gần đúng ("tìm kiếm cảm giác").

PageIndex cung cấp sức mạnh cho hệ thống RAG dựa trên lý luận đạt được [độ chính xác 98.7%](https://github.com/VectifyAI/Mafin2.5-FinanceBench) trên FinanceBench, thể hiện hiệu suất hàng đầu trong phân tích tài liệu chuyên nghiệp (xem [bài viết blog](https://vectify.ai/blog/Mafin2.5) của chúng tôi để biết chi tiết).

### 🚀 Tùy chọn Triển khai
- 🛠️ Tự host — chạy cục bộ với repo mã nguồn mở này
- ☁️ **[Dịch vụ Cloud](https://dash.pageindex.ai/)** — thử ngay với 🖥️ [Dashboard](https://dash.pageindex.ai/) hoặc 🔌 [API](https://docs.pageindex.ai/quickstart) của chúng tôi, không cần cài đặt

### ⚡ Thực hành nhanh

Xem [*Notebook RAG không Vector*](https://github.com/VectifyAI/PageIndex/blob/main/cookbook/pageindex_RAG_simple.ipynb) đơn giản này — một pipeline RAG dựa trên lý luận tối thiểu, thực hành sử dụng **PageIndex**.
<p align="center">
<a href="https://colab.research.google.com/github/VectifyAI/PageIndex/blob/main/cookbook/pageindex_RAG_simple.ipynb">
    <img src="https://img.shields.io/badge/Open_In_Colab-Vectorless_RAG_With_PageIndex-orange?style=for-the-badge&logo=googlecolab" alt="Open in Colab"/>
  </a>
</p>

---

# 📦 Cấu trúc Cây PageIndex
PageIndex có thể biến đổi các tài liệu PDF dài thành **cấu trúc cây ngữ nghĩa**, tương tự như _"mục lục"_ nhưng được tối ưu hóa để sử dụng với Large Language Models (LLMs). Nó lý tưởng cho: báo cáo tài chính, hồ sơ quy định, sách giáo khoa học thuật, sổ tay pháp lý hoặc kỹ thuật, và bất kỳ tài liệu nào vượt quá giới hạn ngữ cảnh LLM.

Đây là một ví dụ đầu ra. Xem thêm [tài liệu ví dụ](https://github.com/VectifyAI/PageIndex/tree/main/tests/pdfs) và [cây được tạo](https://github.com/VectifyAI/PageIndex/tree/main/tests/results).

```
...
{
  "title": "Ổn định Tài chính",
  "node_id": "0006",
  "start_index": 21,
  "end_index": 22,
  "summary": "Cục Dự trữ Liên bang ...",
  "nodes": [
    {
      "title": "Giám sát Lỗ hổng Tài chính",
      "node_id": "0007",
      "start_index": 22,
      "end_index": 28,
      "summary": "Việc giám sát của Cục Dự trữ Liên bang ..."
    },
    {
      "title": "Hợp tác và Phối hợp Trong nước và Quốc tế",
      "node_id": "0008",
      "start_index": 28,
      "end_index": 31,
      "summary": "Năm 2023, Cục Dự trữ Liên bang hợp tác ..."
    }
  ]
}
...
```

Bạn có thể tạo cấu trúc cây PageIndex với repo mã nguồn mở này hoặc thử ☁️ **[Dịch vụ Cloud](https://dash.pageindex.ai/)** của chúng tôi — truy cập ngay lập tức qua 🖥️ [Dashboard](https://dash.pageindex.ai/) hoặc 🔌 [API](https://docs.pageindex.ai/quickstart), không cần cài đặt.

---

# 🚀 Cách sử dụng Package

Bạn có thể làm theo các bước sau để tạo cây PageIndex từ tài liệu PDF.

### 1. Cài đặt dependencies

```bash
pip3 install --upgrade -r requirements.txt
```

### 2. Thiết lập OpenAI API key

Tạo file `.env` trong thư mục gốc và thêm API key của bạn:

```bash
CHATGPT_API_KEY=your_openai_key_here
```

### 3. Chạy PageIndex trên PDF của bạn

```bash
python3 run_pageindex.py --pdf_path /path/to/your/document.pdf
```

<details>
<summary>Tham số tùy chọn</summary>
<br>

Bạn có thể tùy chỉnh xử lý với các tham số tùy chọn bổ sung:

```
--model                 Model OpenAI để sử dụng (mặc định: gpt-4o-2024-11-20)
--toc-check-pages       Số trang để kiểm tra mục lục (mặc định: 20)
--max-pages-per-node    Số trang tối đa mỗi node (mặc định: 10)
--max-tokens-per-node   Số token tối đa mỗi node (mặc định: 20000)
--if-add-node-id        Thêm node ID (yes/no, mặc định: yes)
--if-add-node-summary   Thêm tóm tắt node (yes/no, mặc định: no)
--if-add-doc-description Thêm mô tả tài liệu (yes/no, mặc định: yes)
```
</details>

---

# ☁️ Cải thiện Tạo Cây với PageIndex OCR

Repo này được thiết kế để tạo cấu trúc cây PageIndex cho các PDF đơn giản, nhưng nhiều trường hợp sử dụng thực tế liên quan đến các PDF phức tạp khó phân tích bằng các công cụ python cổ điển. Tuy nhiên, trích xuất văn bản chất lượng cao từ tài liệu PDF vẫn là một thách thức không đơn giản. Hầu hết các công cụ OCR chỉ trích xuất nội dung cấp trang, mất đi ngữ cảnh tài liệu rộng hơn và cấu trúc phân cấp.

Để giải quyết vấn đề này, chúng tôi giới thiệu PageIndex OCR — mô hình OCR ngữ cảnh dài đầu tiên được thiết kế để bảo toàn cấu trúc toàn cục của tài liệu. PageIndex OCR vượt trội hơn đáng kể so với các công cụ OCR hàng đầu khác, như từ Mistral và Contextual AI, trong việc nhận diện cấu trúc phân cấp thực sự và mối quan hệ ngữ nghĩa trên các trang tài liệu.

- Trải nghiệm chất lượng OCR cấp độ tiếp theo với PageIndex OCR tại [Dashboard](https://dash.pageindex.ai/) của chúng tôi.
- Tích hợp liền mạch PageIndex OCR vào stack của bạn qua [API](https://docs.pageindex.ai/quickstart) của chúng tôi.

<p align="center">
  <img src="https://github.com/user-attachments/assets/eb35d8ae-865c-4e60-a33b-ebbd00c41732" width="90%">
</p>

---

# 📈 Nghiên cứu Tình huống: Mafin 2.5 trên FinanceBench

[Mafin 2.5](https://vectify.ai/mafin) là mô hình RAG dựa trên lý luận hàng đầu được thiết kế đặc biệt cho phân tích tài liệu tài chính. Được cung cấp sức mạnh bởi **PageIndex**, nó đạt được [**độ chính xác 98.7%**](https://vectify.ai/blog/Mafin2.5) hàng đầu thị trường trên benchmark [FinanceBench](https://arxiv.org/abs/2311.11944) — vượt trội hơn đáng kể so với các hệ thống RAG dựa trên vector truyền thống.

Chỉ mục phân cấp của PageIndex cho phép điều hướng chính xác và trích xuất nội dung liên quan từ các báo cáo tài chính phức tạp, như hồ sơ SEC và công bố thu nhập.

👉 Xem [kết quả benchmark đầy đủ](https://github.com/VectifyAI/Mafin2.5-FinanceBench) và [bài viết blog](https://vectify.ai/blog/Mafin2.5) của chúng tôi để biết so sánh chi tiết và số liệu hiệu suất.

<div align="center">
  <a href="https://github.com/VectifyAI/Mafin2.5-FinanceBench">
    <img src="https://github.com/user-attachments/assets/571aa074-d803-43c7-80c4-a04254b782a3" width="90%">
  </a>
</div>

---

# 🔎 Tìm hiểu thêm về PageIndex

Xem [Hướng dẫn](https://docs.pageindex.ai/doc-search) để có hướng dẫn từng bước, bao gồm Tìm kiếm Tài liệu và Tìm kiếm Cây.

Xem [Cookbook](https://docs.pageindex.ai/cookbook/vectorless-rag-pageindex) để có các công thức thực tế và trường hợp sử dụng nâng cao.

Tham khảo [Tài liệu API](https://docs.pageindex.ai/quickstart) để biết chi tiết tích hợp và tùy chọn.

# ⭐ Hỗ trợ chúng tôi

Để lại ngôi sao nếu bạn thích dự án của chúng tôi — cảm ơn bạn!  

<p align="center">
  <img src="https://github.com/user-attachments/assets/eae4ff38-48ae-4a7c-b19f-eab81201d794" width="75%">
</p>

© 2025 [Vectify AI](https://vectify.ai)
