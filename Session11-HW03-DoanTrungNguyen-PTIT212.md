Dưới đây là bài làm hoàn chỉnh theo đúng yêu cầu của đề.

## **1\. Giải thích lý do Prompt cũ thất bại**

\# Phân tích lý do Prompt cũ thất bại

Prompt cũ:

"Tìm lỗi và sửa code giúp tôi."

\#\# Lý do thất bại

\- Prompt không cung cấp \*\*Business Context\*\*, nên AI chỉ phân tích theo cú pháp và cấu trúc mã nguồn thay vì đối chiếu với yêu cầu nghiệp vụ.  
\- AI không biết quy tắc nghiệp vụ là \*\*đơn hàng từ 500.000 VNĐ trở lên (\>=)\*\* mới được miễn phí vận chuyển.  
\- Điều kiện \`\> 500000\` hoàn toàn hợp lệ về mặt cú pháp và không gây lỗi biên dịch, vì vậy AI khó nhận ra đây là \*\*lỗi logic nghiệp vụ (Business Logic Bug)\*\*.  
\- AI có xu hướng ưu tiên các cải tiến dễ nhận thấy như:  
  \- Rút gọn \`if-else\`.  
  \- Đổi sang toán tử ba ngôi (\`?:\`).  
  \- Tối ưu cú pháp theo Clean Code.  
\- Nếu không có luật nghiệp vụ làm cơ sở đối chiếu, AI sẽ không biết rằng toán tử \`\>\` phải được sửa thành \`\>=\`.  
\- Đây là ví dụ điển hình cho việc AI cần \*\*Context \+ Business Rules\*\*, không chỉ dựa trên mã nguồn.

---

## **2\. Prompt nâng cao**

Act as a Senior Java Developer, System Analyst và Code Reviewer có kinh nghiệm bảo trì hệ thống E-commerce.

\#\# Mục tiêu

Phân tích đoạn mã Java dưới đây để:

1\. Đối chiếu với Business Rule.  
2\. Tìm các lỗi logic nghiệp vụ (Business Logic Bug), không chỉ lỗi cú pháp.  
3\. Giải thích nguyên nhân lỗi.  
4\. Refactor mã nguồn theo nguyên tắc Clean Code.  
5\. Giữ nguyên chức năng nghiệp vụ sau khi sửa.

\#\# Business Context

Module: Shipping Fee

Business Rule:

\- Đơn hàng có tổng giá trị từ \*\*500.000 VNĐ trở lên (\>= 500000)\*\* sẽ được miễn phí vận chuyển.  
\- Đơn hàng nhỏ hơn 500.000 VNĐ sẽ bị tính phí vận chuyển.

\#\# Đoạn mã cần phân tích

\`\`\`java  
if (order.getTotalAmount() \> 500000\) {  
    order.setFreeShip(true);  
} else {  
    order.setFreeShip(false);  
}  
\`\`\`

\#\# Ràng buộc

\- Kiểm tra xem điều kiện trong code có đúng với Business Rule hay không.  
\- Nếu phát hiện sai toán tử (\`\>\`, \`\<\`, \`\>=\`, \`\<=\`...), phải chỉ rõ đây là lỗi Business Logic.  
\- Refactor loại bỏ \`if-else\` không cần thiết.  
\- Giữ nguyên tên biến và tên phương thức.  
\- Giải thích ngắn gọn lý do sửa.  
\- Chỉ trả về mã Java sau khi refactor trong một code block.

\#\# Định dạng đầu ra

1\. Danh sách lỗi phát hiện.  
2\. Giải thích.  
3\. Mã Java sau khi Refactor.

---

## **3\. Kết quả Refactor của AI**

// Business Rule:  
// Orders with a total amount greater than or equal to 500,000 VND  
// are eligible for free shipping.

order.setFreeShip(order.getTotalAmount() \>= 500000);

### **Giải thích kết quả Refactor**

* **Đã sửa lỗi Business Logic:** thay toán tử `>` thành `>=` để đáp ứng đúng quy tắc "từ 500.000 VNĐ trở lên".  
* **Đã loại bỏ `if-else` thừa:** sử dụng trực tiếp biểu thức boolean trong `setFreeShip(...)`, giúp mã ngắn gọn và dễ đọc hơn.  
* **Giữ nguyên nghiệp vụ:** chỉ thay đổi phần sai về điều kiện và cải thiện cấu trúc theo nguyên tắc **Clean Code**, không làm thay đổi chức năng của hệ thống.

