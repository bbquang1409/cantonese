# Cantonese · Quy chuẩn thiết kế trải nghiệm học v3.0

Bản đề xuất bên dưới bổ sung cho v2.0. Phạm vi đầu tiên là tiếng Quảng Đông Hồng Kông. Thí điểm trên một bài trước khi nhân rộng.

## 1. Thiết kế ngược từ việc người học cần làm

Mỗi bài có một tình huống, vai người học, kết quả quan sát được và một cách kiểm tra khi đã rút gợi ý. Tách hoạt động làm quen khỏi kiểm tra. Ghi rõ chỗ nào máy có thể chấm, chỗ nào do người học tự đánh giá. Hiển thị “chưa kiểm tra” khi người học bỏ qua hoặc thiếu âm thanh. Tách tiến độ đọc, nghe, nói và viết.

| Mục tiêu bài 01 | Hỗ trợ ban đầu | Kiểm tra | Khi sai |
|---|---|---|---|
| Hiểu 你好 và 早晨 | Phát từng âm, hiện Jyutping sau lượt nghe | Đóng phụ đề, nghe rồi chọn nghĩa | Nghe lại âm đầu và đối chiếu cụm dễ nhầm |
| Phân biệt thanh 2 và 5 | Đồ thị có cùng thang cao độ | Cùng âm si, hai thanh | Nghe cặp mẫu, so điểm kết thúc |
| Đáp lời buổi sáng | Mở câu mẫu sau khi nói | Nói trước khi nhìn 早晨 | Tự chọn cần gợi ý và luyện lại |
| Nhận 亻 | Tách 你 thành hai phần | Nhận ra trong 佢 | So nét với 好 và 早 |
| Viết 你 | Xem mẫu, viết theo bóng chữ | Tự viết 7 nét | Chỉ nét cần sửa, giữ phần đã đúng |

Mỗi lần thử ghi mức hỗ trợ. Đúng sau gợi ý khác với đúng độc lập. Một câu đúng trong bản thử chỉ hẹn lại lượt nghe. Khi mở rộng, cần thêm biến thể giọng, tình huống và kiểm tra trì hoãn trước khi kết luận thành thạo.

## 2. Hình thức và thao tác

- Hôm nay ưu tiên một việc có thể làm ngay. Giữ minh họa cảng ở màn giới thiệu. Vào bài chỉ hiện tình huống ngắn, nội dung chính và hành động tiếp theo.
- Trên điện thoại đặt điều hướng chính phía dưới, chừa vùng an toàn. Trên màn hình rộng dùng sidebar. Mỗi thao tác chạm có vùng đích tối thiểu 44 × 44 CSS px. Kiểm tra lại khi phóng chữ.
- Nền giấy sáng, chữ xanh mực, xanh ngọc cho âm thanh, đỏ đất cho điểm nhấn. Trạng thái luôn có nhãn chữ. Dùng PingFang HK hoặc phông hỗ trợ chữ Hồng Kông. Gắn lang theo ngôn ngữ. Giữ từng chữ và âm tiết cùng dòng khi xuống hàng.
- Nút nghe từng âm cần phân biệt với lời thoại tự nhiên. Khi thiếu giọng máy, giữ mẫu âm rời và hướng dẫn thử lại. Không tự đổi sang giọng Phổ thông.
- Tắt âm khi rời bài. Không tự phát khi tải trang. Trợ giúp chỉ mở khi cần. Kiểm tra nút quay lại và khả năng học tiếp sau khi tắt trình duyệt.
- Trước khi nhân rộng, thử ở 390, 440, 768, 1440 px, Safari iPhone thật, bàn phím, chữ lớn, giảm chuyển động, mạng yếu và tắt âm. Ghi trạng thái đạt, lỗi hoặc chưa kiểm tra theo từng nhiệm vụ.

## 3. Lộ trình tự học 24 tuần dự kiến

Mỗi tuần chọn một tình huống. Ngày 1 nghe và quan sát. Ngày 2 luyện âm. Ngày 3 thay chi tiết. Ngày 4 nhận mặt chữ. Ngày 5 tập viết. Ngày 6 đóng vai. Ngày 7 tự kiểm tra trong bối cảnh mới. Mỗi buổi 30 phút gồm 5 phút ôn, 10 phút nghe và bắt chước, 10 phút thực hành và 5 phút tự kiểm tra. Nếu một tuần có quá nhiều chữ khó, chuyển bớt sang tuần ôn.

| Tuần | Tình huống | Nhiệm vụ cuối tuần |
|---|---|---|
| 1 | Chào buổi sáng | Đáp lời không nhìn phiên âm |
| 2 | Làm quen | Nói tên mình và hỏi tên bạn |
| 3 | Quê quán | Phân biệt nơi ở và nơi sinh |
| 4 | Chưa nghe kịp | Xin nói chậm rồi xác nhận lại |
| 5 | Ôn gặp gỡ | Nói 4 lượt với người mới |
| 6 | Số người | Xin bàn cho 2 hoặc 3 người |
| 7 | Đồ uống | Đổi món, nhiệt độ và lượng đường |
| 8 | Ăn trưa | Chọn món và từ chối ớt |
| 9 | Hỏi giá | Nghe số tiền rồi đổi số lượng |
| 10 | Thanh toán | Xin tính tiền và hỏi phương thức trả |
| 11 | Ôn quán ăn | Gọi một món chưa dùng trong bài mẫu |
| 12 | Hỏi đường | Nhắc lại hướng rẽ |
| 13 | Xe buýt | Xác nhận tuyến và trạm xuống |
| 14 | Hẹn giờ | Hẹn lại sau khi đổi giờ |
| 15 | Điện thoại | Báo vị trí và thời gian tới |
| 16 | Trời mưa | Nhắc bạn mang dù |
| 17 | Ôn di chuyển | Tìm đường, báo trễ và hẹn lại |
| 18 | Ở nhà | Hỏi đã ăn chưa và rủ ăn chung |
| 19 | Thử áo | Xin đổi kích cỡ |
| 20 | Tìm đồ | Mô tả vị trí một đồ vật |
| 21 | Hỏi thăm | Nói cảm giác và đề nghị nghỉ |
| 22 | Cuối tuần | Rủ bạn và thống nhất điểm gặp |
| 23 | Tạm biệt | Cảm ơn đúng tình huống |
| 24 | Tổng hợp | Tự xử lý cuộc hẹn, di chuyển và ăn uống |

Kho 300 chữ là tài liệu tham khảo. Chọn chữ xuất hiện trong hội thoại, ưu tiên chữ dễ viết, lặp lại trong ngữ cảnh mới. Mỗi tuần học mới dự kiến tối đa 15 chữ, bốn tuần ôn không thêm chữ. Các mục tiêu này cần kiểm chứng với người học.

## 4. Mở rộng sang Chinese

Dùng chung tình huống và mục tiêu. Tách bản thoại, từ vựng khẩu ngữ, dữ liệu âm thanh, luật chấm và tiến độ theo ngôn ngữ. Tách dạng chữ khỏi ngôn ngữ. Lưu nét theo đúng ký tự và chuẩn vùng. Kiểm duyệt từng cụm trước khi xuất bản.

| Trường | Quảng Đông | Phổ thông dự kiến |
|---|---|---|
| Ngôn ngữ và vùng | yue-HK | cmn-CN hoặc cmn-TW |
| Hệ chữ | Hant mặc định | Hans hoặc Hant |
| Phiên âm | Jyutping | Hanyu Pinyin |
| Chào hỏi | 你好 · nei5 hou2 | 你好 · nǐ hǎo |
| Hỏi tên | 你叫咩名呀？ | 你叫什么名字？ / 你叫什麼名字？ |

Một nút chuyển hệ chữ không dịch được câu hỏi tên. Giao diện chọn khóa trước, chỉ hiển thị biến thể đã có dữ liệu. Không tự chuyển tiến độ luyện âm giữa hai khóa.

## 5. Phạm vi bản thử và nguồn

Bản gốc vẫn ở index.html. Bản thử ở pilot.html. Các màn cũ dùng chung dữ liệu tiến độ trình duyệt gongyu. Bài mẫu dùng ct.hk01. Chưa có đồng bộ tài khoản. Khi cần quay lại chỉ mở trang gốc.

- [CanCLID](https://github.com/CanCLID/jyutping.org/tree/1ee2dbabad5888c571150e3a359cf92d782983a4/public/audio) cho từng âm rời.
- [Hanzi Writer](https://hanziwriter.org/docs.html) cho phần thực hành 你. Nét có thể khác mẫu địa phương.
- Chưa có giọng hội thoại thu riêng, chưa nhận diện phát âm tự động. Phần âm thanh và nét cần kết nối mạng.
