Prompt thiết kế
Bạn là một Senior System Analyst.

## Mục tiêu
Phân tích đoạn mã CartService đã được index trong Antigravity để phát hiện lỗ hổng logic và cập nhật tài liệu SRS.

## Yêu cầu
1. Phân tích luồng xử lý của phương thức addToCart().
2. Chỉ ra các lỗ hổng logic trong code hiện tại.
3. Đặc biệt kiểm tra các trường hợp:
    - quantity <= 0.
    - quantity vượt quá số lượng tồn kho (Inventory).
4. Xuất danh sách Business Rules theo chuẩn SRS để đội phát triển sử dụng làm căn cứ sửa lỗi.
5. Không suy đoán ngoài phạm vi mã nguồn và nghiệp vụ đã phân tích.

## Định dạng
- Logic Issues
- Business Rules
  Business Rules
# Business Rules

BR-01: Chỉ cho phép thêm sản phẩm tồn tại trong hệ thống.

BR-02: Quantity phải lớn hơn 0; nếu quantity <= 0 thì từ chối yêu cầu.

BR-03: Tổng số lượng sản phẩm trong giỏ hàng không được vượt quá số lượng tồn kho.

BR-04: Nếu sản phẩm đã có trong giỏ hàng thì cập nhật số lượng bằng số lượng hiện tại + số lượng thêm mới.

BR-05: Nếu sản phẩm chưa có trong giỏ hàng thì tạo mới CartItem.

BR-06: Nếu không đủ tồn kho, hệ thống phải từ chối thêm sản phẩm và trả về thông báo phù hợp.

BR-07: Chỉ lưu dữ liệu khi tất cả điều kiện kiểm tra đều hợp lệ.