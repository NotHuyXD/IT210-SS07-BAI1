Cơ chế DataBinder của Spring đang bị "chặn đứng" bởi hai rào cản chính:

Tại sao Tên cửa hàng bị null?
Trong Spring MVC, để dữ liệu từ HTML map được vào Java POJO, thuộc tính name của thẻ <input> phải trùng khớp 100% với tên biến trong class.
Ở class RestaurantProfile, biến được đặt tên là name. Nhưng dưới file HTML, thẻ input lại khai báo là name="restaurantName". Do sai lệch tên, Spring không tìm thấy chỗ để "đổ" dữ liệu vào, dẫn đến thuộc tính name bị bỏ qua và mang giá trị mặc định là null.

Tại sao ô checkbox kiểu boolean bị lỗi?
Biến active trong Java có kiểu dữ liệu là boolean (chỉ nhận true hoặc false). Tuy nhiên, bạn Fresher lại gán cứng value="MỞ_CỬA" ở thẻ HTML. Khi người dùng tích chọn và bấm submit, trình duyệt sẽ gửi đi chuỗi "active=MỞ_CỬA". Spring cố gắng ép kiểu chuỗi "MỞ_CỬA" sang boolean nhưng thất bại, gây ra lỗi TypeMismatchException (hoặc bị bỏ qua dẫn tới dữ liệu sai lệch).