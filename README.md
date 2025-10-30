## ⚠️ Lưu ý: Mọi thông tin trong bài báo cáo chỉ mang tính tham khảo, cần được kiểm chứng.

---

## 🔗 Tài nguyên liên quan dự án

* **📽️ Slide thuyết trình (Canva):**
    * [Nhấn vào đây để xem slides](https://www.canva.com/design/DAGfy2WmHjY/VQ-3pVEZm3-7ZPfPIO2Vpw/view) 
    
---

# 🚀 Nghiên cứu Wren AI: Tương lai của Trí tuệ Kinh doanh (GenBI)

Đây là dự án tìm hiểu, phân tích và báo cáo về **Wren AI**, một SQL AI Agent mã nguồn mở.

Mục tiêu chính của dự án là khám phá cách Wren AI sử dụng Generative AI (GenBI) và một Lớp Ngữ nghĩa (Semantic Layer) mạnh mẽ để cho phép người dùng (kể cả những người không rành về kỹ thuật) có thể "trò chuyện" với cơ sở dữ liệu của họ bằng ngôn ngữ tự nhiên.

Thay vì viết các câu lệnh SQL phức tạp, người dùng chỉ cần đặt câu hỏi, và Wren AI sẽ tự động chuyển đổi (Text-to-SQL) thành truy vấn SQL, thực thi và trả về kết quả dưới dạng thông tin chi tiết, biểu đồ, hoặc báo cáo.

![Text to SQL](https://docs.getwren.ai/assets/images/result_answer-6b453b64b4042049c60ee6df2d6adb5c.png)

---

## 🎯 Vấn đề của BI Truyền thống

Nền tảng Business Intelligence (BI) truyền thống gặp nhiều rào cản:

* **Đường cong học tập dốc:** Đòi hỏi kỹ năng kỹ thuật cao như SQL và thiết kế dashboard.  
* **Chậm và tĩnh:** Báo cáo thường cố định, thiếu thông tin cập nhật theo thời gian thực.  
* **Chi phí cao:** Tốn kém cho việc đào tạo, bảo trì và vận hành.  

---

## 💡 Giải pháp: Generative BI (GenBI)

Wren AI giải quyết các vấn đề này bằng mô hình **GenBI (Generative Business Intelligence)**.  
Đây là một kiến trúc BI hiện đại kết hợp AI tạo sinh, cho phép tương tác dữ liệu linh hoạt, thông minh và dễ tiếp cận hơn.

### 🏛️ Bốn lớp (Four Layers) của GenBI

Mô hình GenBI của Wren AI được xây dựng trên 4 lớp nền tảng:

1. **Data Layer (Lớp Dữ liệu):** Tích hợp và thống nhất dữ liệu từ nhiều nguồn (PostgreSQL, MySQL, Google Ads, v.v.).  
2. **Semantic Layer (Lớp Ngữ nghĩa):** "Bộ não" của hệ thống — nơi định nghĩa logic kinh doanh và bối cảnh dữ liệu.  
3. **Agentic Layer (Lớp Tương tác):** Sử dụng các AI Agent (LLM) để hiểu và diễn giải truy vấn ngôn ngữ tự nhiên của người dùng.  
4. **Presentation Layer (Lớp Biểu diễn):** Trực quan hóa kết quả dưới dạng biểu đồ, báo cáo, hoặc phản hồi tự nhiên.

![4 lớp của GENBI (Ảnh cũ)](./img/layersGENBI.png)

---

## ⚙️ Kiến trúc và Cơ chế hoạt động

Kiến trúc tổng thể của Wren AI bao gồm 3 khối chính:

1. **Wren UI:** Giao diện người dùng để đặt câu hỏi, định nghĩa ngữ nghĩa (modeling) và kết nối nguồn dữ liệu.  
2. **Wren AI Service:** Xử lý truy vấn bằng pipeline RAG, gọi LLM để tạo SQL.  
3. **Wren Engine:** Lớp ngữ nghĩa (Semantic Engine) quản lý metadata và biên dịch SQL.  

![Kiến trúc của Wren AI](./img/kientruc_wrenai.png)

### 1. Wren Engine và Ngôn ngữ Định nghĩa Mô hình (MDL)

Đây là thành phần cốt lõi nhất. Các mô hình LLM thông thường không hiểu được *ngữ cảnh kinh doanh* (ví dụ: “doanh thu” được tính như thế nào?).  
Wren Engine giải quyết vấn đề này bằng:

* **Lớp Ngữ nghĩa (Semantic Layer):** Cung cấp một lớp trừu tượng nằm giữa LLM và dữ liệu thô.  
* **MDL (Modeling Definition Language):** Một file (thường là JSON) nơi người dùng định nghĩa các thuật ngữ kinh doanh, mối quan hệ giữa các bảng, và các trường tính toán (calculated fields).  

MDL chính là “kiến thức” mà RAG sử dụng để cung cấp ngữ cảnh cho LLM.

### 2. Wren AI Service và RAG Pipeline

Khi người dùng đặt câu hỏi, Wren AI Service kích hoạt một **RAG (Retrieval-Augmented Generation) Pipeline**:

1. **Index Processing:** Các định nghĩa MDL và schema dữ liệu được “vector hóa” và lưu trữ trong một **Vector Database** (như Qdrant).  
2. **Retrieval:** Hệ thống nhúng câu hỏi của người dùng và truy xuất các ngữ cảnh (schema, cột, mối quan hệ, phép tính) liên quan nhất từ Vector Database.  
3. **Prompt & Generation:** Ngữ cảnh được truy xuất (context) và câu hỏi của người dùng (query) được kết hợp thành một **prompt** hoàn chỉnh và gửi đến LLM (ví dụ: OpenAI GPT-4) để tạo ra câu lệnh SQL.  
4. **Output Processing:** Câu lệnh SQL do LLM tạo ra sẽ được **Validate (Xác thực)**. Nếu có lỗi, hệ thống sẽ gửi phản hồi (feedback error) và yêu cầu LLM **Correction (Sửa lỗi)**, lặp lại cho đến khi SQL hợp lệ.  
5. **Execution:** SQL hợp lệ được gửi đến **Wren Engine**, nơi nó được biên dịch sang phương ngữ SQL của nguồn dữ liệu (BigQuery, PostgreSQL, v.v.) và thực thi.  

![Wren AI Service](https://docs.getwren.ai/assets/images/ai-93161a4a715e32f3ddb2a65feedc0b3e.png)

---

## 📝 Bối cảnh dự án

Đây là sản phẩm nghiên cứu cho Báo cáo Cuối kỳ I (Năm học 2024–2025), thuộc môn học **Xử lí Ngôn ngữ Tự nhiên (Natural Language Processing)** tại Trường Đại học Tôn Đức Thắng.

---

## 🔗 Tài nguyên chính thức

* **Trang chủ Wren AI:** [https://www.getwren.ai/](https://www.getwren.ai/)  
* **GitHub (Mã nguồn mở):** [https://github.com/Canner/WrenAI](https://github.com/Canner/WrenAI)  
* **Tài liệu (OSS):** [https://docs.getwren.ai/oss/overview/introduction](https://docs.getwren.ai/oss/overview/introduction)  
* **Tài liệu (Cloud):** [https://docs.getwren.ai/cp/overview](https://docs.getwren.ai/cp/overview)  

---

## 👨‍💻 Tác giả

* **Họ tên:** Võ Mạnh Cường  
* **Biệt danh:** Chooky  
* **MSSV:** 52200319  
