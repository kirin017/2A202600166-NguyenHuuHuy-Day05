# Lỗi AI có thể sai khi lọc ứng viên qua CV

## 1) Bỏ sót ứng viên giỏi vì từ khóa không khớp

### User Story Path
- Là recruiter, tôi nhập JD yêu cầu “REST API, Microservices, Docker”.
- Hệ thống AI chấm CV theo độ khớp keyword.
- Ứng viên ghi “dịch vụ phân tán”, “container hóa”, “thiết kế API” nhưng không ghi đúng keyword.
- AI cho điểm thấp và loại sớm.

### Vì Sao Sai
- Matching dựa nhiều vào exact keyword.
- Không hiểu từ đồng nghĩa, cách diễn đạt khác ngữ cảnh.
- Không chuẩn hóa thuật ngữ đa ngôn ngữ (Việt/Anh).

### Cách Khắc Phục
- Dùng semantic matching (embedding) thay vì chỉ keyword.
- Xây synonym dictionary theo domain (VD: containerization = Docker/K8s context).
- Chuẩn hóa văn bản trước khi chấm (lowercase, stemming, bilingual normalization).
- Thiết kế vòng “review thủ công” cho nhóm điểm sát ngưỡng.

---

## 2) Ưu tiên ứng viên “viết CV tốt” hơn năng lực thật

### User Story Path
- 2 ứng viên có năng lực tương đương.
- Ứng viên A dùng mẫu CV tối ưu ATS, nhiều bullet và keyword.
- Ứng viên B trình bày đơn giản nhưng có dự án thực tế tốt.
- AI chấm A cao hơn đáng kể.

### Vì Sao Sai
- Model bị bias bởi độ “đẹp” và cấu trúc CV.
- Feature engineering ưu tiên mật độ keyword, bố cục.
- Thiếu tín hiệu xác thực năng lực (impact, kết quả đo được, depth dự án).

### Cách Khắc Phục
- Giảm trọng số yếu tố hình thức.
- Tăng trọng số bằng chứng năng lực: kết quả định lượng, vai trò, độ phức tạp dự án.
- Bổ sung bước đánh giá portfolio/GitHub/case study.
- Kiểm tra calibration theo nhóm CV format khác nhau.

---

## 3) Thiên lệch theo trường, công ty, hoặc khoảng trống CV

### User Story Path
- Công ty muốn shortlist công bằng theo năng lực.
- AI học từ dữ liệu lịch sử: từng tuyển nhiều từ vài trường/công ty nhất định.
- CV có “gap” 1 năm (chăm sóc gia đình, chuyển ngành) bị trừ mạnh.
- Ứng viên tiềm năng bị loại do thiên lệch lịch sử.

### Vì Sao Sai
- Dữ liệu huấn luyện chứa bias lịch sử tuyển dụng.
- Proxy feature (tên trường/công ty) thay cho năng lực.
- Không có fairness constraints hoặc monitoring fairness.

### Cách Khắc Phục
- Ẩn (mask) thông tin nhạy cảm ở vòng sàng lọc đầu.
- Áp fairness metrics (demographic parity, equal opportunity) và audit định kỳ.
- Huấn luyện với reweighting/debiasing trên dữ liệu lịch sử.
- Thiết kế policy xử lý “career gap” dựa ngữ cảnh, không trừ điểm cứng.

---

## 4) Đọc sai nội dung do parse CV lỗi (PDF, ảnh, layout phức tạp)

### User Story Path
- Ứng viên upload CV dạng PDF 2 cột có icon, bảng, timeline.
- OCR/parser trích xuất sai: mất tiêu đề, đảo thứ tự đoạn, sai năm kinh nghiệm.
- AI dùng dữ liệu parse lỗi để chấm.
- Kết quả sai dù logic chấm đúng.

### Vì Sao Sai
- Parser không robust với layout đa dạng.
- OCR kém với font nhỏ, tiếng Việt có dấu, file scan chất lượng thấp.
- Không có bước validation chất lượng trích xuất trước scoring.

### Cách Khắc Phục
- Dùng pipeline parse nhiều tầng: layout-aware parser + OCR fallback.
- Tính confidence score cho extraction, dưới ngưỡng thì gửi review thủ công.
- Cho ứng viên preview dữ liệu trích xuất và chỉnh sửa trước submit.
- Log lỗi parse để retrain parser theo mẫu CV thực tế.

---

## 5) Đánh giá sai seniority do quy đổi năm kinh nghiệm máy móc

### User Story Path
- JD cần Senior Backend (5+ năm).
- Ứng viên có 4 năm nhưng làm hệ thống high-scale và kiến trúc rõ ràng.
- AI chấm thấp vì chưa đủ “5 năm”.
- Ứng viên phù hợp thực tế bị loại.

### Vì Sao Sai
- Rule cứng theo số năm, thiếu đánh giá chất lượng kinh nghiệm.
- Không phân biệt phạm vi trách nhiệm (owner kiến trúc vs task nhỏ).
- Không hiểu mức độ phức tạp domain.

### Cách Khắc Phục
- Kết hợp rule-based + competency-based scoring.
- Chấm theo rubric năng lực (system design, ownership, impact) thay vì chỉ years.
- Tạo ngưỡng mềm (soft threshold) và danh sách exception để recruiter review.

---

## 6) Không cập nhật theo JD mới hoặc thị trường mới

### User Story Path
- Team tuyển thay đổi stack từ monolith sang cloud-native.
- JD cập nhật nhanh, nhưng model vẫn dùng tiêu chí cũ.
- AI ưu tiên profile cũ, bỏ qua kỹ năng mới (K8s, observability, IaC).
- Shortlist lệch mục tiêu tuyển dụng hiện tại.

### Vì Sao Sai
- Model drift / requirement drift.
- Thiếu vòng phản hồi đóng (closed-loop) từ kết quả phỏng vấn/hiring outcome.
- Không version hóa rubric và model theo từng đợt tuyển.

### Cách Khắc Phục
- Thiết lập retraining schedule + drift detection.
- Version JD rubric, lưu trace quyết định theo version.
- Thu thập feedback từ interviewer để cập nhật trọng số tiêu chí.
- A/B test scoring policy trước khi rollout toàn bộ.

---

## 7) Giải thích kết quả không rõ, recruiter khó tin tưởng

### User Story Path
- Recruiter thấy ứng viên bị loại nhưng không biết “vì sao”.
- Không có breakdown tiêu chí hoặc bằng chứng từ CV.
- Recruiter override thủ công hàng loạt hoặc bỏ dùng hệ thống.

### Vì Sao Sai
- Hệ thống chỉ trả điểm tổng, thiếu explainability.
- Không map điểm về từng tiêu chí gắn với JD.
- Thiếu audit trail để truy vết quyết định.

### Cách Khắc Phục
- Trả kết quả dạng rubric: tiêu chí, điểm thành phần, bằng chứng trích từ CV.
- Thêm “top reasons accepted/rejected” có thể kiểm chứng.
- Có chế độ human-in-the-loop: recruiter feedback quay lại model.
- Lưu audit log để phục vụ kiểm tra và cải tiến.

---

## 8) Loại nhầm vì thiếu dữ liệu ngoài CV

### User Story Path
- Vị trí yêu cầu kỹ năng giao tiếp, tư duy sản phẩm, văn hóa đội nhóm.
- CV không thể hiện hết các yếu tố này.
- AI kết luận không phù hợp chỉ dựa CV.
- Bỏ qua ứng viên có tiềm năng cao qua vòng phỏng vấn.

### Vì Sao Sai
- Dùng sai phạm vi của công cụ: CV screening không thể thay toàn bộ đánh giá.
- Overconfidence của model khi dữ liệu đầu vào không đủ.

### Cách Khắc Phục
- Định nghĩa rõ AI chỉ là bước pre-screen, không quyết định cuối.
- Kết hợp thêm bài test ngắn hoặc phone screen chuẩn hóa.
- Thiết kế pipeline nhiều tín hiệu (CV + assessment + interview notes).

---

# Checklist triển khai nhanh cho hệ thống AI lọc CV

- [ ] Chuẩn hóa parser CV + confidence threshold.
- [ ] Dùng semantic matching + domain synonym.
- [ ] Thiết kế rubric năng lực thay vì phụ thuộc keyword/years.
- [ ] Thêm fairness monitoring và bias audit định kỳ.
- [ ] Bổ sung explainability (điểm thành phần + bằng chứng).
- [ ] Human-in-the-loop cho case sát ngưỡng/low confidence.
- [ ] Closed-loop learning từ outcome tuyển dụng thực tế.

# Gợi ý KPI theo dõi chất lượng

- Precision@K của shortlist.
- Tỷ lệ ứng viên tốt bị loại nhầm (false negative rate).
- Tỷ lệ override bởi recruiter.
- Tương quan điểm AI với kết quả phỏng vấn/hiring.
- Chênh lệch điểm giữa các nhóm CV format/ngôn ngữ.
