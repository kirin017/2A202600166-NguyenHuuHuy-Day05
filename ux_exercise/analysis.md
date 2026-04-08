#  PHÂN TÍCH VÀ CẢI TIẾN HỆ THỐNG CHATBOT NEO

## 1. Đánh giá hiện trạng (As-is)
Hệ thống chatbot NEO hiện tại đang gặp một số hạn chế về trải nghiệm người dùng (UX) và khả năng xử lý nghiệp vụ thực tế:

* **UX & Kỹ thuật:** Phản hồi chưa thực sự thông minh, thiếu tính năng **streaming** (hiển thị văn bản tức thời).
* **FAQ:** Câu trả lời còn cứng nhắc, máy móc.
* **Tra cứu chuyến bay:** Quy trình còn rườm rà, yêu cầu người dùng chuyển hướng sang website/app thay vì hỗ trợ trực tiếp.
* **Chính sách hành lý:** Chỉ cung cấp thông tin chung về hành lý ký gửi, chưa tra cứu được hành lý xách tay.
* **Xử lý khiếu nại (Delay):** Chưa có quy trình xử lý tự động, khách hàng thường bỏ cuộc và phải liên hệ Hotline.

---

## 2. Phân tích các tình huống cụ thể (Case Studies)

### Tình huống 1: Tra cứu chuyến bay bằng số hiệu
| Đặc điểm | Quy trình hiện tại (As-is) | Quy trình đề xuất (To-be) |
| :--- | :--- | :--- |
| **Phản hồi của NEO** | Yêu cầu khách tự truy cập website/app hoặc hỏi lại ngày khởi hành rồi báo "không tìm thấy". | Tự động truy vấn hệ thống dựa trên số hiệu chuyến bay người dùng cung cấp. |
| **Trải nghiệm** | Gây hụt hẫng, ảnh hưởng không tốt đến trải nghiệm người dùng. | Trả lời đầy đủ thông tin: Điểm đi/đến, giờ khởi hành/hạ cánh thực tế. |
| **Hành động tiếp theo** | Kết thúc phiên mà không giải quyết được vấn đề. | Chủ động hỏi khách có cần hỗ trợ thêm thông tin liên quan không. |

### Tình huống 2: Yêu cầu bồi thường do chuyến bay bị chậm (Delay)
* **Vấn đề (As-is):** NEO trả lời FAQ chung chung về chính sách delay, không có lời xin lỗi, dẫn đến khách hàng phải gọi hotline.
* **Giải pháp (To-be):**
    1.  **Xin lỗi:** NEO gửi lời xin lỗi về sự cố chậm chuyến.
    2.  **Thu thập:** Hỏi số hiệu chuyến bay/Mã đặt chỗ.
    3.  **Xác thực:** Kiểm tra tình trạng delay trên hệ thống.
    4.  **Kiểm tra:** Đối chiếu điều kiện bồi thường của hãng.
    5.  **Xử lý:** Tạo Ticket hỗ trợ, báo cáo nhân viên CSKH và giải thích rõ cho khách hàng.

---

## 3. Vòng lặp cải tiến hệ thống (Feedback Loop)

Hệ thống được đề xuất phát triển theo mô hình khép kín để tối ưu hóa dữ liệu:

1.  **Người dùng sử dụng:** Đưa ra câu hỏi và phản hồi (Feedback).
2.  **Phân tích & Gán nhãn:** Chuyên viên phân tích Intent (ý định), dự đồ và các lỗi phổ biến.
3.  **Huấn luyện Model:** Xử lý dữ liệu thực tế để tái huấn luyện mô hình.
4.  **Cải tiến NEO:** Chatbot phản hồi chính xác hơn.
5.  **Gia tăng giá trị:** Khách hàng tin tưởng hơn -> Tăng số lượng sử dụng -> Dữ liệu phong phú hơn.

---
