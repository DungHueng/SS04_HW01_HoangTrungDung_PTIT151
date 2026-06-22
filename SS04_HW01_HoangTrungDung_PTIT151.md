# BÀI 1: Phân tích & Lựa chọn (Thực hành thiết kế prompt tối ưu hóa mã nguồn)
## Đáp án lựa chọn: B
## Phân tích:
#### Phương án B là prompt tối ưu nhất vì nó chứa đầy đủ 5 thành phần quan trọng của một prompt chất lượng cao: Vai trò (Role), Mục tiêu (Task), Ngữ cảnh (Context), Ràng buộc (Constraints), Định dạng đầu ra (Format).

### Phân tích theo 5 thành phần Prompt
#### - Vai trò
  * Phương án B: "Hãy đóng vai trò là một Java Senior Developer"
  * Việc chỉ định AI là một Java Senior Developer giúp AI tiếp cận bài toán theo góc nhìn của người có kinh nghiệm, ưu tiên:
    + Clean Code
    + Refactoring an toàn
    + Duy trì tính đúng đắn của nghiệp vụ
    + Khả năng bảo trì mã nguồn

#### - Mục tiêu
  * Phương án B: "tái cấu trúc (refactor) logic rẽ nhánh lồng nhau phức tạp của class DiscountService trên thành các câu lệnh điều kiện bảo vệ (guard clauses / return sớm)"
  * AI biết chính xác cần làm gì:
    + Refactor code
    + Chuyển từ nested if-else
    + Sang guard clauses (return sớm)

#### - Ngữ cảnh
  * Phương án B: "logic rẽ nhánh lồng nhau phức tạp của class DiscountService"
  * AI hiểu rằng:
    + Đây là bài toán refactor
      Không phải viết lại từ đầu
      Mục tiêu là cải thiện khả năng đọc và bảo trì
      
#### - Ràng buộc
  * Phương án B:
    + Giữ nguyên logic nghiệp vụ tính chiết khấu ban đầu
    + Không thay đổi kiểu dữ liệu đầu vào/đầu ra
    + Sử dụng Java 11
  * Nếu không có sự ràng buộc này thì AI sẽ:
    + Thay đổi logic tính toán
    + Đổi kiểu dữ liệu
    + Viết theo phiên bản Java khác

#### - Định dạng đầu ra
  * Phương án B: "Trình bày kết quả dưới dạng khối mã nguồn Java hoàn chỉnh kèm giải thích ngắn bằng tiếng Việt"
  * AI biết chính xác phải trả về:
    + Code Java hoàn chỉnh
    + Giải thích ngắn
    + Tiếng Việt

### Phương án C chưa tối ưu vì
- Chọn sai công cụ kỹ thuật
- Ưu tiên "ngắn gọn nhất"
- Không yêu cầu giữ nguyên nghiệp vụ
- Không yêu cầu Guard Clauses

### Phương án A chưa tối ưu vì
- Quá chung chung, không đảm bảo đạt đúng yêu cầu bài toán.
