# AI VC Critique Log

## PHẦN 1: BẢN PITCH GỐC & PROMPT

**[PROMPT]**
> Act as a Partner at Sequoia Capital who has heard 50 AI startup pitches this week... Critique my pitch ruthlessly on the 8-second test, Insight test, OpenAI threat, Numbers test, and Weakest line.

**[BẢN PITCH GỐC TRƯỚC KHI SỬA]**
- *Twitter Pitch (256 ký tự):* Bọn em là AI Skill-Gap Analyzer. Mỗi năm có 100.000 SV IT rải CV nhưng trượt vì lệch pha ngôn ngữ CV và JD. Bọn em dùng Semantic Search đối chiếu CV-JD trong 10s. LTV/CAC = 14.5x, D30 Retention > 20%. Gọi 2 tỷ VND Seed để đạt 2000 users trong 12 tháng.
- *Script đọc to:* Mở đầu bằng "Hàng năm, Việt Nam có hơn 100.000 sinh viên IT rải hồ sơ..."
- *Pitch Memo Insight:* Ứng viên trượt vì lệch pha ngôn ngữ. Dùng LLM Semantic search để bắt bệnh.

---

## PHẦN 2: PHẢN HỒI THỰC TẾ TỪ SEQUOIA PARTNER (RAW FEEDBACK)

**1. THE 8-SECOND TEST**
"Em mất tôi ngay từ giây thứ 3. Mở đầu bằng 'Mỗi năm có 100.000 sinh viên...' là cách mở đầu lười biếng nhất của mọi startup EdTech. Mọi người đều biết thị trường này đông. Nhưng nỗi đau là gì? Em đang lãng phí 8 giây vàng ngọc vào một con số vĩ mô thay vì kéo tôi vào một nỗi đau cá nhân."

**2. THE INSIGHT TEST**
"Insight của em là 'lệch pha ngôn ngữ' và dùng 'Semantic Search'. Xin lỗi, nhưng đó KHÔNG PHẢI là một Insight phản trực giác (Non-obvious). Semantic matching giờ là tính năng phổ cập của mọi tool AI. Nếu insight của em ai cũng nhìn ra, sản phẩm của em không có gì đặc biệt."

**3. THE OPENAI THREAT**
"Nếu tuần sau OpenAI cập nhật tính năng cho phép người dùng thả file PDF CV và file JD vào ChatGPT rồi prompt: 'Tôi thiếu kỹ năng gì để ứng tuyển job này?', startup của em sẽ phá sản. Em chỉ là một cái UI bọc ngoài (Wrapper) API của họ. Tại sao tôi phải đầu tư vào một Wrapper?"

**4. THE NUMBERS TEST**
"LTV/CAC = 14.5x? Tôi đã đầu tư 15 năm và tôi đảm bảo con số này là ảo tưởng đối với thị trường B2C sinh viên. Tệp khách hàng này rất ồn ào và khó chốt sale. CAC thực tế của em sẽ đắt gấp 3 lần dự kiến. Số liệu này trông như em đang tự vẽ ra trên Excel để làm hài lòng VC."

**5. THE WEAKEST LINE**
"Câu yếu nhất: *'D30 Retention > 20%'*. Em đang làm mảng EdTech. Không một sinh viên nào có thể học xong một kỹ năng IT thực chiến (như Kubernetes hay Docker) trong vòng 30 ngày. Họ không có chứng chỉ mới thì lấy lý do gì để quay lại upload CV trên hệ thống của em trong khung D30? Chỉ số giữ chân của em đang sai bản chất."

---

## PHẦN 3: NHẬT KÝ RA QUYẾT ĐỊNH CỦA FOUNDER (DECISION LOG)

**1. THE 8-SECOND TEST -> Quyết định: ACCEPT PARTIAL**
- *Phân tích & Hành động:* VC đúng về việc con số TAM 100k là nhàm chán nếu đặt ở đầu câu[cite: 8]. Tôi giữ lại nó ở phần `Situation` để làm nền, nhưng BỔ SUNG một câu Trust Hook mang tính đánh phủ đầu ở phần Answer: *"Đang mệt mỏi vì rải 50 CV vẫn trượt?"*[cite: 8]. Nó kích hoạt sự chú ý của nhóm The Overloaded ngay lập tức[cite: 8].

**2. THE INSIGHT & OPENAI THREAT -> Quyết định: ACCEPT**
- *Phân tích:* ChatGPT có thể làm Semantic Search, nhưng ChatGPT sẽ liệt kê ra 20 lỗi khiến sinh viên hoảng loạn, và nó thường tự "bịa" (Hallucinate) ra các khóa học ảo[cite: 8]. 
- *Hành động sửa:* Tôi làm lại Insight và Moat[cite: 8]. Phản trực giác ở đây là **"Sự giới hạn" (Constraint as a feature)**. Sản phẩm của tôi ép AI chỉ xuất đúng 03 lỗi cốt lõi, và kết nối thẳng với một **Curated Database (CSDL khóa học tĩnh kiểm duyệt)**. Hào cản của tôi là Workflow đóng và Trust/Data, không phải công nghệ LLM[cite: 8].

**3. THE NUMBERS TEST -> Quyết định: REJECT / DEFEND**
- *Phân tích:* VC nghi ngờ vì họ benchmark với SaaS B2B truyền thống[cite: 8]. Tuy nhiên, tôi dùng mô hình **GPT-4o-mini**, ép COGS xuống chỉ còn 25.000 VNĐ/user. Với ARPU 199.000 VNĐ và CAC 100.000 VNĐ nhờ chiến lược Growth Hacking qua group Bách Khoa/FPT, LTV/CAC 14.5x đã được tính toán cẩn thận[cite: 8].
- *Hành động:* Tôi không đổi số[cite: 8]. Tôi sẽ dùng phần Defend này để bật lại VC trong buổi Pitch thật, chứng minh Unit Economics của AI rẻ hơn SaaS truyền thống.

**4. THE WEAKEST LINE -> Quyết định: ACCEPT**
- *Phân tích:* Lời phê bình tâm lý giáo dục quá chính xác[cite: 8].
- *Hành động sửa:* Tôi đổi ngay thước đo từ D30 thành **D45 Retention**[cite: 8]. 45 ngày là khoảng thời gian (Buffer time) hợp lý để sinh viên hoàn thành một khóa học ngắn hạn và có nhu cầu quay lại đo lường điểm "Work-readiness Score" của CV phiên bản 2.

---

## PHẦN 4: BẢN PITCH FINAL (SAU KHI ĐÃ SỬA VÀ TỐI ƯU)

**Twitter Pitch Final (275 ký tự):**
Đang mệt vì rải 50 CV vẫn trượt? Bọn em là AI Skill-Gap Analyzer. Giúp SV IT đỗ CV bằng AI đối chiếu CV-JD trong 10s. Khác biệt: Ép AI giới hạn 3 kỹ năng hổng cốt lõi + khóa học kiểm duyệt (Không hallucinate). LTV/CAC=14.5x. Gọi 2 tỷ VND Seed đạt 2000 users năm nay.

**Script đọc to Final (Dưới 60s / SCQA Format):**
(Situation) Mỗi năm, Việt Nam có hơn 100.000 sinh viên IT và Fresher chật vật rải hồ sơ xin việc khắp nơi.
(Complication) Nhưng vấn đề là, họ liên tục trượt vòng CV mà không hiểu tại sao. Sự "lệch pha" giữa ngôn ngữ học thuật và ngôn ngữ thực chiến khiến họ hoang mang, ném tiền vào các khóa học sai trọng tâm và chịu cảnh thất nghiệp kéo dài.
(Question) Làm sao để ứng viên biết chính xác CV của mình đang thiếu công nghệ gì so với yêu cầu khắt khe của doanh nghiệp, mà không bị ngợp thông tin?
(Answer) Đang mệt mỏi vì rải 50 CV vẫn trượt? Bọn em là AI Skill-Gap Analyzer. Chỉ mất 10 giây, công cụ đối chiếu ngữ nghĩa CV và JD, vạch ra đúng 3 lỗ hổng kỹ năng lớn nhất và "kê đơn" lộ trình từ danh sách chuyên gia phê duyệt. Tận dụng GPT-4o-mini, COGS của bọn em cực thấp, đẩy LTV/CAC lên 14.5x, D45 Retention > 20%. Bọn em đang gọi 2 tỷ VND Seed round để chiếm lĩnh thị trường ngách này và đạt 2000 paid users.