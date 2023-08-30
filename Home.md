Lỗi Out of bounds Write là một lỗ hổng bảo mật phần mềm xảy ra khi dữ liệu được ghi vượt quá bộ nhớ cho phép (tức là vượt qua phần cuối, trước phần đầu) của bộ đệm dự định. Điểm yếu này cũng được liệt vào 
CWE TOP 25 (2021). Lỗ hổng này đã được cấp ID CWE là CWE-787

- Lỗ hổng này có thể dẫn đến tràn bộ đệm, hỏng bộ nhớ, hỏng phần mềm hoặc thậm chí là thực thi mã. Theo cwe.mitre.org, Phần mềm có thể sửa đổi chỉ mục hoặc thực hiện số học con trỏ tham chiếu đến một vị trí bộ 
  nhớ nằm ngoài ranh giới của bộ đệm. Thao tác ghi tiếp theo sẽ tạo ra kết quả không xác định hoặc không mong muốn.

- Một thuật ngữ thay thế cho điểm yếu này là Memory Corruption. Trang web CWE định nghĩa hỏng bộ nhớ là, Thuật ngữ chung "hỏng bộ nhớ" thường được sử dụng để mô tả hậu quả của việc ghi vào bộ nhớ bên ngoài giới
  hạn của bộ đệm hoặc vào bộ nhớ không hợp lệ, khi nguyên nhân gốc rễ không phải là bản sao tuần tự dữ liệu quá mức từ một vị trí bắt đầu cố định. Điều này có thể bao gồm các vấn đề như số học con trỏ không chính 
  xác, truy cập các con trỏ không hợp lệ do khởi tạo không đầy đủ hoặc giải phóng bộ nhớ, v.v.

- Điểm yếu này thường xuất hiện trong giai đoạn triển khai phần mềm. Kiểu tấn công này chủ yếu được quan sát thấy trong các phần mềm dựa trên ngôn ngữ lập trình C và C++.

![image](https://github.com/ducnorth2712/CWE-787/assets/112828799/3e7ac626-a52c-42c5-926d-ffb3b64be3df)

Đoạn code ở trên cho phép chúng lưu trữ 3 giá trị đã được xác định là vị trí thứ 0 -> 1 -> 2, như vậy là vị trí id_sequence[3] được coi là out of bounds.

Trong đoạn code C/C++ sau đây, một hàm tiện ích được sử dụng để cắt bớt khoảng trắng ở cuối chuỗi ký tự. Hàm sao chép chuỗi đầu vào thành chuỗi ký tự cục bộ và sử dụng câu lệnh while để xóa khoảng trắng ở cuối bằng cách di chuyển lùi qua chuỗi và ghi đè khoảng trắng bằng ký tự NUL.

![image](https://github.com/ducnorth2712/CWE-787/assets/112828799/0f356c94-2aac-4565-9a9a-3c42bb26dc0f)

Tuy nhiên, hàm này có thể gây ra tình trạng ghi đè vào bộ đệm nếu chuỗi ký tự đầu vào chứa tất cả khoảng trắng. Trên một số hệ thống, câu lệnh while sẽ di chuyển lùi qua phần đầu của chuỗi ký tự và sẽ gọi hàm isspace() trên một địa chỉ nằm ngoài giới hạn của bộ đệm cục bộ.

Lỗ hổng này liên quan đến việc ghi các giá trị do người dùng kiểm soát ra khỏi bộ đệm. Bộ đệm thuộc loại MOBIBuffer được phân bổ bằng malloc. Cuối cùng, kẻ tấn công có thể thực hiện RCE bằng cách sử dụng 
lỗ hổng ghi ngoài giới hạn này để ghi đè các giá trị bộ nhớ quan trọng của luồng điều khiển. Lỗ hổng này xuất hiện do việc kiểm tra không đầy đủ ranh giới bộ đệm trong mobi_buffer_move (src/buffer.c). Trong
hàm đó, khi offset < 0, điều kiện buf->offset + len <= buf->maxlen không được kiểm tra. Hiện tại, hàm đó chỉ kiểm tra xem buf->offset >= abs(offset) khi offset < 0.

![image](https://github.com/ducnorth2712/CWE-787/assets/112828799/87f469ba-889d-4449-8b01-9531a865254f)

Việc bộ nhớ bị crash sẽ trả lại kết quả như dưới đây

![image](https://github.com/ducnorth2712/CWE-787/assets/112828799/4cf9c6e1-c561-4eb0-a652-615721ca28b9)

