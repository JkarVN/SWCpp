# Kiến trúc SWC++

Tài liệu này mô tả kiến trúc được kỳ vọng của Safety Wrapper C++.

Mục tiêu của kiến trúc này không phải là xây một compiler truyền thống tập trung vào tối ưu hóa và sinh mã. Mục tiêu là xây một semantic verification front-end có thể hiểu đủ C++ để từ chối các chương trình không an toàn, rồi chuyển tiếp các chương trình được chấp nhận sang toolchain compiler hiện có.

Tóm tắt:

`Mã nguồn C++ -> SWC++ front-end/verifier -> compiler/backend hiện có`

## Vị trí kiến trúc của hệ thống

SWC++ nên được hiểu là:

- một wrapper ở mức workflow
- một semantic front-end ở mức kỹ thuật
- một verifier đứng trước giai đoạn sinh mã

Điều đó có nghĩa là kiến trúc phải ưu tiên:

- phân tích cú pháp chính xác
- mô hình ngữ nghĩa mạnh
- suy luận dựa trên đồ thị
- chẩn đoán an toàn tường minh
- tích hợp có kiểm soát với compiler hiện có

Nó không cần ưu tiên:

- sinh machine code
- các pass tối ưu hóa
- tính di động backend cho việc sinh mã

## Pipeline tổng quát

Pipeline xử lý được kỳ vọng là:

1. nạp mã nguồn
2. lexical analysis
3. parsing
4. xây AST
5. semantic analysis
6. xây đồ thị ngữ nghĩa trung gian
7. control-flow và data-flow analysis
8. borrow, lifetime, alias, và invalidation analysis
9. đánh giá quy tắc dưới profile an toàn đang hoạt động
10. phát sinh chẩn đoán
11. chuyển tiếp sang compiler đối với chương trình được chấp nhận

Pipeline này được cố ý thiết kế nặng về front-end.

## Các phân hệ cấp cao

Hệ thống nên được tổ chức quanh một số phân hệ lớn.

## 1. Tầng driver và điều phối

Driver chịu trách nhiệm cho workflow bên ngoài của SWC++.

Trách nhiệm:

- đọc tùy chọn dòng lệnh
- nạp cấu hình dự án
- xác định profile an toàn đang hoạt động
- tìm source file và translation unit
- gọi pipeline phân tích
- định dạng chẩn đoán
- chuyển tiếp translation unit đã được chấp nhận sang compiler đã cấu hình

Driver nên giữ mỏng. Nó điều phối hệ thống, nhưng không nên sở hữu ngữ nghĩa của ngôn ngữ.

## 2. Tầng front-end ngôn ngữ

Tầng này chịu trách nhiệm hiểu văn bản mã nguồn như cú pháp C++.

Trách nhiệm:

- tokenization
- parsing
- theo dõi source span
- chẩn đoán lỗi cú pháp
- tạo AST

Tầng này nên có tính xác định cao và giữ đủ thông tin để phục vụ chẩn đoán chất lượng cao ở các pha sau.

Đầu ra:

- token stream
- syntax tree hoặc AST
- thông tin ánh xạ vị trí mã nguồn

## 3. Tầng ngữ nghĩa

Tầng này chuyển cú pháp thành ý nghĩa.

Trách nhiệm:

- tạo scope
- liên kết ký hiệu
- name lookup
- biểu diễn kiểu dữ liệu
- function và member resolution trong tập con được hỗ trợ
- mô hình value category và mutability
- mô hình định danh đối tượng

Đây là nơi SWC++ bắt đầu trở thành thứ nhiều hơn một parser. Tầng này nên định nghĩa các thực thể ngữ nghĩa mà các pha sau có thể suy luận được.

Đầu ra:

- semantic symbol
- biểu thức đã gắn kiểu
- khai báo đã được resolve
- quan hệ đối tượng và truy cập ban đầu

## 4. Tầng đồ thị xác minh

Tầng này xây các biểu diễn cốt lõi dùng cho việc phân tích an toàn.

Các dạng đồ thị có thể có:

- control-flow graph
- dữ kiện data-flow
- object graph
- borrow graph
- lifetime graph hoặc region graph
- invalidation graph
- call graph ở dạng giới hạn

Tầng này quan trọng vì nhiều quyết định của SWC++ không thể được đưa ra chỉ từ AST.

Ví dụ:

- một mutation có xung đột với active borrow hay không
- một reference có thoát khỏi lifetime nguồn hay không
- một iterator còn hợp lệ trên một đường đi nào đó hay không

## 5. Tầng rule engine và safety profile

Tầng này đánh giá hợp đồng an toàn đang hoạt động.

Trách nhiệm:

- nạp hoặc kích hoạt profile đã chọn, chẳng hạn `safe-core`
- ánh xạ các dữ kiện phân tích sang điều kiện quy tắc
- gán mức độ nghiêm trọng và mã chẩn đoán
- quyết định kết quả được chấp nhận, không an toàn, hay chưa hỗ trợ

Rule engine không nên lặp lại phần công việc ngữ nghĩa cấp thấp. Nó nên tiêu thụ các dữ kiện ngữ nghĩa đã được xây xong và đưa ra quyết định chính sách.

## 6. Hợp đồng ngữ nghĩa thư viện

SWC++ sẽ không thể đáng tin nếu thiếu tri thức ngữ nghĩa về một số kiểu và thao tác trong thư viện chuẩn.

Phân hệ này nên định nghĩa các hợp đồng cho những thành phần thư viện được mô hình hóa.

Mỗi hợp đồng nên mô tả:

- hành vi ownership
- hành vi sinh borrow
- hành vi mutation
- hành vi invalidation
- ngữ nghĩa của giá trị trả về
- hệ quả về aliasing

Một số mục tiêu sớm:

- `std::vector`
- `std::array`
- `std::span`
- `std::string`
- smart pointer

Phân hệ này trên thực tế là một phần của cơ sở tri thức ngữ nghĩa của verifier.

## 7. Tầng tích hợp compiler

Các chương trình được chấp nhận nên tiếp tục đi vào toolchain C++ hiện có.

Trách nhiệm:

- gọi compiler đã chọn, ví dụ Clang hoặc GCC
- chuyển tiếp mã nguồn hoặc lệnh biên dịch
- giữ tương thích với build flow hiện có khi có thể
- tách biệt rõ chẩn đoán của SWC++ với chẩn đoán của compiler

Tầng này nên khiến SWC++ có cảm giác như một cổng an toàn được chèn vào trước bước biên dịch thông thường.

## Các biểu diễn dữ liệu cốt lõi

SWC++ nên dựa vào một số biểu diễn nội bộ bền vững, thay vì trộn mọi thứ vào AST.

## Token

Dùng cho:

- parsing
- khôi phục cú pháp ở mức thấp
- chẩn đoán lỗi chính xác theo vị trí

## AST

Dùng cho:

- biểu diễn cấu trúc cú pháp
- liên kết ngữ nghĩa ở các pha sau
- điều hướng mã nguồn ở mức cao

AST không nên bị xem là mô hình phân tích cuối cùng.

## Semantic IR

SWC++ nhiều khả năng nên định nghĩa một semantic intermediate representation nằm ngoài AST thuần.

Mục đích có thể là:

- chuẩn hóa ý nghĩa của biểu thức và câu lệnh
- tham chiếu ký hiệu đã được resolve
- các nút đối tượng và truy cập được làm tường minh
- giúp việc xây đồ thị dễ hơn

Semantic IR này không cần phải giống LLVM IR hay bất kỳ codegen IR nào. Nhiệm vụ của nó là verification, không phải optimization.

## Các đồ thị phân tích

Các đồ thị này nên hỗ trợ:

- suy luận nhạy theo đường đi khi cần
- theo dõi borrow và lifetime
- lan truyền invalidation
- phát hiện xung đột

Biểu diễn chính xác có thể thay đổi theo thời gian, nhưng kiến trúc nên giả định ngay từ đầu rằng phân tích sẽ dựa nhiều vào graph.

## Ranh giới pha được gợi ý

Kiến trúc sẽ dễ bảo trì hơn nếu mỗi pha có một hợp đồng rõ ràng.

## Pha A: Cú pháp

Đầu vào:

- văn bản mã nguồn

Đầu ra:

- AST có source span

## Pha B: Ngữ nghĩa

Đầu vào:

- AST

Đầu ra:

- ký hiệu đã resolve
- nút đã gắn kiểu
- dữ kiện ngữ nghĩa

## Pha C: Mô hình hóa xác minh

Đầu vào:

- dữ kiện ngữ nghĩa

Đầu ra:

- CFG
- đồ thị borrow, lifetime, alias, invalidation

## Pha D: Đánh giá quy tắc

Đầu vào:

- các đồ thị xác minh
- profile đang hoạt động

Đầu ra:

- chẩn đoán
- kết quả được chấp nhận hoặc bị từ chối

Sự tách biệt này sẽ giúp giảm coupling ngoài ý muốn và làm cho việc kiểm thử dễ hơn.

## Xử lý độ phức tạp chưa được hỗ trợ

C++ chứa nhiều tính năng có thể phá hỏng soundness nếu được chấp nhận quá sớm.

Vì vậy, kiến trúc nên hỗ trợ kết quả "chưa hỗ trợ" như một kết quả hạng nhất.

Ví dụ:

- hành vi macro nằm ngoài mô hình được hỗ trợ
- hành vi template nằm ngoài tập instantiation được hỗ trợ
- mã ngoài không có trusted contract
- tập overload chưa resolve được vì phụ thuộc quy tắc chưa được mô hình hóa

Nguyên tắc kiến trúc:

Nếu một pha về sau không thể biện minh cho việc chấp nhận, nó phải có khả năng báo "chưa hỗ trợ" thay vì giả vờ rằng cấu trúc đó là an toàn.

## Template, macro, và hành vi compile-time

Những phần này của C++ khó đến mức kiến trúc phải thừa nhận chúng một cách tường minh, thay vì giấu chúng bên trong semantic analysis chung chung.

Hệ thống nhiều khả năng sẽ cần một phân hệ chuyên biệt hoặc một sub-pipeline được kiểm soát chặt cho:

- chiến lược preprocessing
- mô hình macro expansion
- khai báo và instantiation của template
- overload resolution
- ADL
- compile-time interpretation cho một số cấu trúc được chọn

Phân hệ này nên được mở rộng tăng dần. Nó không cần đạt tính tổng quát đầy đủ trong phiên bản đầu tiên.

## Mô hình lỗi

Kiến trúc nên hỗ trợ ít nhất ba loại kết quả chẩn đoán:

- vi phạm quy tắc
- cấu trúc chưa hỗ trợ
- cảnh báo tư vấn

Mỗi chẩn đoán nên mang theo:

- mã lỗi
- danh mục
- mức độ nghiêm trọng
- vị trí mã nguồn chính
- các vị trí phụ nếu có
- giải thích
- thông điệp trợ giúp nếu có

Chẩn đoán tốt là một phần của sản phẩm, không phải lớp trang trí bên ngoài.

## Quản lý trust và ranh giới

SWC++ không được âm thầm giả định những tri thức ngữ nghĩa mà nó chưa có.

Vì vậy, kiến trúc nên mô hình hóa các ranh giới tin cậy một cách tường minh.

Ví dụ:

- lời gọi sang mã ngoài chưa được xác minh
- compiler intrinsic
- inline assembly
- trusted wrapper

Điều này gợi ý nhu cầu về:

- annotation hoặc metadata cho trust
- chẩn đoán về boundary
- cơ chế theo dõi việc suy giảm bảo đảm khi trust được chèn vào

## Mô hình cấu hình

Kiến trúc nên hỗ trợ cấu hình ở mức dự án, nhưng không được để cấu hình phá hỏng ý nghĩa của các tuyên bố an toàn.

Các vùng cấu hình có thể gồm:

- profile đang hoạt động
- compiler backend được chọn
- include path và đầu vào của dự án
- khai báo trust boundary
- chính sách cảnh báo
- chính sách mô hình hóa thư viện cho các kiểu được hỗ trợ

Cấu hình nên tinh chỉnh verifier, không biến nó thành một lint engine tùy tiện.

## Chiến lược kiểm thử hàm ý từ kiến trúc

Kiến trúc này gợi ra nhiều tầng kiểm thử.

### Kiểm thử cú pháp

- kiểm thử tokenization
- kiểm thử parser recovery
- kiểm thử hình dạng AST

### Kiểm thử ngữ nghĩa

- kiểm thử symbol resolution
- kiểm thử suy luận kiểu dữ liệu
- kiểm thử binding và lookup

### Kiểm thử xác minh

- kiểm thử xung đột borrow
- kiểm thử lifetime escape
- kiểm thử invalidation
- kiểm thử mutation nhạy với alias

### Kiểm thử hợp đồng

- kiểm thử hợp đồng ngữ nghĩa thư viện chuẩn
- kiểm thử hành vi profile
- kiểm thử tập chương trình được chấp nhận và bị từ chối

### Kiểm thử end-to-end

- hành vi CLI
- định dạng chẩn đoán
- chuyển tiếp sang compiler

## Hướng dẫn triển khai

Để hệ thống vẫn quản lý được, kiến trúc nên tiến hóa theo các quy tắc sau:

- tránh nhúng chính sách an toàn trực tiếp vào parsing
- tránh làm AST node mang quá nhiều trạng thái ngữ nghĩa suy diễn
- tách hợp đồng thư viện ra khỏi logic parser
- giữ rule engine tách biệt khỏi phần sinh dữ kiện thô
- thiết kế kết quả "chưa hỗ trợ" từ sớm, không coi đó là việc bổ sung về sau

## Lát cắt kiến trúc thực tế đầu tiên

Lát cắt kiến trúc đầu tiên đáng để xây nhiều khả năng nên gồm:

1. driver
2. lexer
3. parser
4. AST
5. semantic binding cơ bản
6. CFG tối thiểu
7. hợp đồng ngữ nghĩa đầu tiên cho `std::vector`
8. kiểm tra borrow và invalidation cho vòng lặp range-based
9. bộ máy chẩn đoán

Lát cắt này hẹp, nhưng đủ để trình diễn ý tưởng cốt lõi của dự án.

## Tính cách kiến trúc dài hạn

Nếu SWC++ thành công, nó nên phát triển thành:

- một semantic verifier với các hợp đồng an toàn rõ ràng
- một front-end có mô hình ý nghĩa nội tại riêng của C++
- một cổng an toàn có thể đi vào các build system hiện có

Nó không nên trôi thành:

- một style linter tổng quát
- một bộ gom cảnh báo mơ hồ
- một compiler dở dang đưa ra những lời hứa không được tài liệu hóa

Kiến trúc phải luôn phục vụ sứ mệnh trung tâm:

Hiểu đủ ngữ nghĩa của C++ để việc chấp nhận an toàn thực sự có ý nghĩa.
