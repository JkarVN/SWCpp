# Lộ trình SWC++

Tài liệu này mô tả một lộ trình thực tế để xây dựng Safety Wrapper C++ như một semantic front-end định hướng an toàn cho C++.

Nguyên tắc chính của lộ trình này rất đơn giản:

Xây dựng tính an toàn có thể kiểm chứng theo từng tầng, và không cố hỗ trợ toàn bộ C++ ngay từ đầu.

## Chiến lược dẫn đường

SWC++ nên phát triển theo thứ tự sau:

1. xác định mô hình an toàn
2. xác định tập con C++ đầu tiên được hỗ trợ
3. xây dựng front-end cần thiết để hiểu tập con đó
4. áp một số lượng nhỏ nhưng chặt chẽ các quy tắc an toàn
5. mở rộng phạm vi ngôn ngữ một cách cẩn thận

Dự án nên ưu tiên:

- soundness hơn độ phủ tương thích rộng
- từ chối rõ ràng hơn là phỏng đoán yếu
- thành công hẹp nhưng chắc hơn là bao phủ mơ hồ

## Giai đoạn 0: Nền tảng và định nghĩa

Mục tiêu: xác định rõ dự án đang cố chứng minh điều gì.

Kết quả cần có:

- tầm nhìn của dự án
- bảng thuật ngữ cơ bản
- phát biểu bài toán đầu tiên
- định nghĩa đầu tiên về "C++ an toàn" trong SWC++
- danh sách mục tiêu không làm ở giai đoạn đầu
- ghi chú kiến trúc cho verifier/front-end

Các câu hỏi cần trả lời:

- Thuộc tính an toàn nào được đưa vào phạm vi trước?
- Điều gì SWC++ sẽ chủ động từ chối theo thiết kế?
- Kiểu chương trình nào được xem là chưa hỗ trợ, thay vì không an toàn?
- Khác nhau thế nào giữa lỗi, cảnh báo, và cấu trúc chưa được hỗ trợ?

Điều kiện hoàn thành:

- nhóm có thể giải thích mục đích SWC++ trong một trang
- các thuộc tính an toàn đầu tiên được viết đủ chính xác
- ranh giới của tập con đầu tiên đã được ghi rõ

## Giai đoạn 1: Front-end ngôn ngữ tối thiểu

Mục tiêu: phân tích cú pháp và hiểu một tập con chặt chẽ của C++ hiện đại.

Kết quả cần có:

- lexer
- parser
- biểu diễn AST
- theo dõi vị trí mã nguồn
- khung chẩn đoán lỗi cơ bản
- bảng ký hiệu
- name resolution cơ bản

Mục tiêu ngôn ngữ ban đầu:

- translation unit
- namespace
- hàm
- biến cục bộ
- khối lệnh có cấu trúc
- biểu thức
- reference và value category ở mức cơ bản
- khai báo `class` và `struct` đơn giản
- vòng lặp `for` theo kiểu range-based

Chưa đưa vào phạm vi ở giai đoạn đầu:

- template nâng cao
- mã phụ thuộc nhiều vào macro
- tương thích đầy đủ với preprocessor
- extension riêng của từng compiler

Điều kiện hoàn thành:

- SWC++ có thể phân tích ổn định các chương trình mẫu đã chọn
- chẩn đoán lỗi cú pháp ổn định và dễ đọc
- AST đủ giàu để phục vụ semantic analysis

## Giai đoạn 2: Mô hình ngữ nghĩa và suy luận kiểu

Mục tiêu: hiểu chương trình có nghĩa gì, không chỉ nó trông như thế nào.

Kết quả cần có:

- pha semantic analysis
- biểu diễn kiểu dữ liệu
- scope và binding resolution
- function call resolution cho một tập con giới hạn
- member lookup cơ bản cho class
- mô hình mutability của giá trị
- mô hình ngữ nghĩa thư viện ban đầu cho một số kiểu chuẩn được chọn

Ưu tiên ở lớp ngữ nghĩa:

- khai báo biến và phép gán
- reference, constness, và mutation
- tham số hàm và giá trị trả về
- định danh đối tượng và aliasing
- thao tác trên container trong một tập được phê duyệt ban đầu

Điều kiện hoàn thành:

- SWC++ có thể tạo mô hình ngữ nghĩa cho các chương trình được hỗ trợ
- kiểu dữ liệu và liên kết ký hiệu sẵn sàng cho các pha phân tích sau
- chẩn đoán lỗi có thể chỉ ra xung đột ngữ nghĩa, không chỉ lỗi cú pháp

## Giai đoạn 3: Control flow và graph analysis

Mục tiêu: xây dựng các quan hệ chương trình cần thiết cho việc xác minh.

Kết quả cần có:

- control-flow graph
- khung data-flow analysis
- đồ thị quan hệ đối tượng
- borrow graph hoặc đồ thị ownership tương đương
- mô hình region hoặc lifetime
- mô hình theo dõi invalidation

Các kiểm tra ưu tiên:

- sử dụng sau khi bị invalidation
- mutation trong khi còn active read borrow
- xung đột giữa truy cập mutable và immutable
- lifetime escape trong các trường hợp đơn giản
- mutation không an toàn trong vòng lặp range-based

Điều kiện hoàn thành:

- SWC++ tái hiện được ví dụ borrow-conflict khởi đầu của dự án
- mô hình đồ thị đủ chính xác cho pha chứng minh an toàn đầu tiên
- các lỗi an toàn cơ bản có tính xác định và giải thích được

## Giai đoạn 4: Hồ sơ an toàn định hướng chứng minh đầu tiên

Mục tiêu: cung cấp hợp đồng an toàn đầu tiên có ý nghĩa.

Kết quả cần có:

- hồ sơ `safe-core`
- quy tắc borrow checking cho các cấu trúc đã hỗ trợ
- quy tắc lifetime cho đối tượng cục bộ và reference
- danh sách thao tác bị cấm hoặc bị hạn chế
- quy tắc an toàn ban đầu cho các container chuẩn
- tài liệu hóa mã lỗi và thông điệp lỗi

Một số quy tắc ban đầu có thể gồm:

- không cho phép mutation container trong lúc đang lặp, trừ khi chứng minh được là an toàn
- không cho phép mutable borrow khi immutable borrow vẫn đang còn hiệu lực
- không cho phép reference thoát ra ngoài vùng nhớ có lifetime ngắn hơn
- hạn chế hoặc cảnh báo mạnh đối với các kiểu số nguyên có độ rộng mơ hồ như `int`

Điều kiện hoàn thành:

- người dùng có thể chạy SWC++ trên một tập con dự án nhỏ
- công cụ từ chối các chương trình không an toàn với lý do rõ ràng
- các chương trình được chấp nhận thỏa các cam kết đã ghi trong `safe-core`

## Giai đoạn 5: Preprocessor, template, và ngữ nghĩa C++ khó

Mục tiêu: mở rộng dần về phía C++ thực tế mà không đánh mất soundness.

Kết quả cần có:

- chiến lược xử lý preprocessing
- mô hình macro expansion hoặc ranh giới tích hợp có kiểm soát
- mô hình khai báo template
- hỗ trợ template instantiation cho một tập con giới hạn
- mở rộng overload resolution
- hỗ trợ ADL trong các trường hợp được kiểm soát
- semantic interpreter cho các cấu trúc compile-time khi cần

Lưu ý quan trọng:

Đây nhiều khả năng là một trong những phần khó nhất của toàn bộ dự án. Cần tiếp cận tăng dần và giữ giới hạn rất chặt.

Điều kiện hoàn thành:

- SWC++ xử lý được một số mẫu generic code đã chọn kỹ
- hành vi template hoặc macro chưa hỗ trợ bị từ chối một cách tường minh
- soundness vẫn được giữ cho các cấu trúc đã chấp nhận

## Giai đoạn 6: Hồ sơ ngữ nghĩa cho thư viện chuẩn

Mục tiêu: mô hình hóa hành vi thực của một số thành phần thư viện quan trọng.

Kết quả cần có:

- hợp đồng ngữ nghĩa cho container
- bảng quy tắc iterator invalidation
- quy tắc reference stability
- hiệu ứng ownership và mutation cho các API phổ biến
- tập con an toàn được phê duyệt cho một số kiểu thư viện chuẩn

Ưu tiên mô hình hóa thư viện:

- `std::vector`
- `std::array`
- `std::span`
- `std::string`
- smart pointer
- các wrapper như optional và variant

Điều kiện hoàn thành:

- các mẫu sử dụng thư viện phổ biến có thể được kiểm tra với độ chính xác có ý nghĩa
- chẩn đoán lỗi tham chiếu tới ngữ nghĩa thư viện đã được tài liệu hóa, thay vì dựa vào quy tắc ẩn

## Giai đoạn 7: Annotation, profile, và cơ chế thoát an toàn

Mục tiêu: cho phép người dùng áp dụng SWC++ dần dần mà không làm sụp mô hình.

Kết quả cần có:

- cấu hình profile
- khối `unsafe` tường minh hoặc cơ chế thoát tương đương
- annotation cho hàm tin cậy hoặc wrapper tin cậy
- chính sách suppression
- quy tắc biên cho mã ngoài hoặc mã chưa biết

Ràng buộc thiết kế:

Cơ chế thoát phải tường minh, dễ thấy, và đủ "đắt" để không xóa mất giá trị của verifier.

Điều kiện hoàn thành:

- các nhóm có thể áp dụng SWC++ theo từng bước
- các ranh giới tin cậy được thể hiện rõ ràng
- các nhánh mã chưa hỗ trợ không âm thầm làm suy yếu bảo đảm an toàn

## Giai đoạn 8: Tooling và quy trình lập trình

Mục tiêu: biến verifier thành công cụ thực tế để sử dụng.

Kết quả cần có:

- giao diện dòng lệnh
- chẩn đoán lỗi ở định dạng máy đọc được
- cơ chế chuyển tiếp sang compiler
- cấu hình dự án cơ sở
- trang tài liệu
- ví dụ và mẫu mã an toàn
- tích hợp CI

Điều kiện hoàn thành:

- SWC++ có thể đi vào workflow cục bộ và CI bình thường
- đầu ra có thể đọc tốt cho cả con người lẫn công cụ

## Giai đoạn 9: Hình thức hóa và trưởng thành về xác minh

Mục tiêu: tiến gần hơn tới các tuyên bố an toàn có nền tảng toán học.

Kết quả cần có:

- ngữ nghĩa hình thức cho tập con được hỗ trợ
- mô tả hình thức cho các thuộc tính an toàn
- proof sketch hoặc thành phần được machine-checked ở nơi khả thi
- ghi chú về soundness và các giới hạn đã biết
- bộ regression test cho các chương trình được chấp nhận và bị từ chối

Lưu ý quan trọng:

SWC++ không cần xác minh hình thức toàn bộ C++ để trở nên có giá trị. Nhưng nếu dự án muốn tuyên bố an toàn định hướng chứng minh, thì tập con được hỗ trợ và các cam kết phải ngày càng chính xác hơn theo thời gian.

Điều kiện hoàn thành:

- các cam kết được viết ở mức đủ chính xác để kiểm tra và phản biện
- các vùng chưa sound được công khai rõ ràng
- dự án có thể giải thích chính xác tuyên bố an toàn của mình có nghĩa gì

## Thứ tự triển khai gợi ý

Nếu nhóm còn nhỏ, thứ tự thực tế nhất là:

1. tầm nhìn và mô hình an toàn
2. hạ tầng chẩn đoán lỗi
3. lexer và parser
4. AST và mô hình ngữ nghĩa
5. control-flow và object graph
6. các kiểm tra borrow/lifetime đầu tiên
7. hồ sơ `safe-core`
8. mô hình hóa thư viện ở mức giới hạn
9. chiến lược cho template và macro
10. hoàn thiện tooling

## Thành công trông như thế nào

Trong ngắn hạn, thành công không có nghĩa là "hỗ trợ toàn bộ C++".

Thành công có nghĩa là:

- SWC++ có mô hình an toàn rõ ràng
- SWC++ chấp nhận được một tập con nhỏ nhưng hữu ích
- SWC++ từ chối được các chương trình không an toàn vì những lý do có nguyên tắc
- người dùng hiểu rõ mã được chấp nhận thực sự nhận được những bảo đảm nào

## Các tài liệu nên viết tiếp ngay

Sau roadmap này, các tài liệu hữu ích tiếp theo là:

- `docs/safety-model.md`
- `docs/architecture.md`
- `docs/safe-core.md`
- `docs/glossary.md`

Các tài liệu này sẽ giúp biến tầm nhìn của dự án thành một kế hoạch kỹ thuật có thể triển khai.
