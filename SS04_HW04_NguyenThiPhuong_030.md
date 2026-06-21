### **Đáp án lựa chọn: Phương án B**

## **Giải thích lý do lựa chọn**

Phương án B là tối ưu nhất vì:

* **Cụ thể về thông số thuật toán**: Nêu rõ độ phức tạp hiện tại là `O(2^N)` và yêu cầu giảm xuống `O(N)`. Điều này giúp AI hiểu rõ vấn đề hiệu năng và mục tiêu cần đạt.  
* **Ràng buộc kỹ thuật**: Chỉ định rõ phải dùng **Dynamic Programming (Tabulation hoặc Memoization)**, giữ nguyên kiểu trả về `long`, và đề cập đến không gian `O(1)` hoặc `O(N)`. Đây là hướng dẫn chính xác, tránh AI chọn giải pháp không phù hợp.  
* **Ngữ cảnh rõ ràng**: Đưa ra nguyên nhân gây treo hệ thống khi `n = 50`, giúp AI tập trung vào lỗi thực tế.  
* **Định dạng đầu ra**: Yêu cầu viết lại hàm `fib` hoàn chỉnh, đảm bảo có thể chạy ngay.

Đây là prompt lặp (Iterative Prompting) chuẩn mực: phản hồi dựa trên kết quả trước đó, chỉ rõ vấn đề, và yêu cầu cải thiện bằng kỹ thuật cụ thể.

## **Nhược điểm của các phương án khác**

* **Phương án A: "Code chạy chậm quá, viết lại bằng thuật toán khác tối ưu hơn giúp tôi."**  
  * Quá mơ hồ, không chỉ định thuật toán nào.  
  * AI có thể chọn sai giải pháp (ví dụ: song song hóa, tối ưu nhỏ lẻ) thay vì Dynamic Programming.  
  * Không có ràng buộc về độ phức tạp, dễ dẫn đến kết quả chưa tối ưu.  
* **Phương án C: "Hãy viết lại code tính Fibonacci bằng cách sử dụng Java Stream API để code chạy song song (parallel) cho nhanh hơn."**  
  * Stream API không phù hợp cho bài toán Fibonacci, vì bản chất vẫn phải tính tuần tự.  
  * Song song hóa không giải quyết được vấn đề độ phức tạp `O(2^N)`.  
  * Nguy cơ làm code phức tạp hơn, khó đọc, và vẫn treo khi `n` lớn.