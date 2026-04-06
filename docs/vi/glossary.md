# Thuật ngữ SWC++

Tài liệu này định nghĩa các thuật ngữ cốt lõi được dùng xuyên suốt dự án SWC++.

Mục đích của nó hiện chưa phải là đưa ra các định nghĩa hình thức hoàn toàn. Mục đích trước mắt là giữ cho dự án dùng thuật ngữ nhất quán, đặc biệt khi chuyển từ tài liệu tầm nhìn sang tài liệu thiết kế và triển khai.

## Chương trình được chấp nhận

Là chương trình, cấu trúc, hoặc thao tác nằm trong tập con được hỗ trợ và thỏa profile an toàn đang hoạt động.

Việc được chấp nhận trong SWC++ không có nghĩa là an toàn tuyệt đối theo mọi nghĩa của C++. Nó có nghĩa là cấu trúc đó thỏa các cam kết đã được tài liệu hóa của profile SWC++ hiện hành dưới mô hình ngữ nghĩa hiện tại.

## Profile đang hoạt động

Là hợp đồng an toàn đang được chọn tại thời điểm phân tích, quyết định quy tắc nào được áp dụng, cấu trúc nào được hỗ trợ, và chẩn đoán được phân loại như thế nào.

Ví dụ:

- `safe-core`

## Alias

Là một đường truy cập, tên, hoặc handle thứ hai có thể cùng tham chiếu tới cùng một đối tượng nền tảng như một đường truy cập khác.

Aliasing không tự động bị cấm. Nó trở nên quan trọng khi ảnh hưởng đến mutation, lifetime, hoặc độ chính xác của việc suy luận.

## Mutation nhạy cảm với alias

Là thao tác mutation mà tính an toàn của nó phụ thuộc vào việc hai hay nhiều đường truy cập có thể cùng trỏ tới cùng một đối tượng nền tảng hay không.

## Đồ thị phân tích

Là biểu diễn dạng đồ thị được dùng để hỗ trợ semantic verification.

Ví dụ:

- control-flow graph
- borrow graph
- lifetime graph
- invalidation graph
- object graph

## AST

Abstract Syntax Tree.

Là biểu diễn cấu trúc của mã nguồn đã được parse. Trong SWC++, AST là một biểu diễn quan trọng ở giai đoạn đầu, nhưng không phải mô hình xác minh cuối cùng.

## Borrow

Là quyền truy cập tạm thời đã được mô hình hóa lên một giá trị, đối tượng, hoặc vùng nhớ mà không giành toàn quyền ownership của nó.

SWC++ dùng khái niệm này để suy luận về truy cập chỉ đọc, truy cập mutable, trạng thái lặp, và các quan hệ reference-like khác.

## Xung đột borrow

Là tình huống trong đó một borrow hoặc chế độ truy cập không tương thích với một borrow hoặc chế độ truy cập khác đang còn hoạt động trên cùng một đối tượng đã được mô hình hóa.

## Borrow graph

Là đồ thị hoặc biểu diễn tương đương ghi lại các quan hệ sinh borrow, phạm vi hiệu lực của borrow, và các xung đột giữa các chế độ truy cập.

## Boundary diagnostic

Là chẩn đoán được phát ra khi phân tích đi qua một trust boundary, một vùng chưa được hỗ trợ, hoặc một miền ngữ nghĩa bên ngoài làm suy yếu hoặc chặn việc xác minh.

## Call graph

Là đồ thị mô tả quan hệ gọi hàm giữa các hàm hoặc thực thể callable, thường ở dạng giới hạn hoặc xấp xỉ trong các phiên bản đầu của SWC++.

## Compiler forwarding

Là bước SWC++ chuyển mã đã được chấp nhận sang một compiler hiện có như Clang hoặc GCC sau khi việc xác minh thành công.

## Tầng tích hợp compiler

Là phân hệ kiến trúc chịu trách nhiệm kết nối SWC++ với một toolchain compiler hiện có.

## Xung đột

Là sự không tương thích đã được mô hình hóa giữa các truy cập, borrow, lifetime, hoặc trạng thái invalidation, dẫn đến việc bị từ chối dưới profile đang hoạt động.

## Constness

Là thuộc tính bất biến đã được mô hình hóa gắn với một giá trị, reference, hoặc đường truy cập.

Trong SWC++, constness quan trọng vì nó ảnh hưởng tới việc những borrow và mutation nào là tương thích.

## Control-flow graph

CFG.

Là đồ thị mô tả các đường luồng thực thi có thể xảy ra trong một hàm hoặc một đoạn chương trình.

## Data-flow analysis

Là kỹ thuật phân tích theo dõi cách các dữ kiện di chuyển qua chương trình khi việc thực thi chảy từ điểm này sang điểm khác.

Trong SWC++, data-flow hỗ trợ việc suy luận về borrow, lifetime, invalidation, và các quy tắc an toàn.

## Chẩn đoán

Là thông điệp có cấu trúc do SWC++ phát ra để giải thích lỗi, cảnh báo, hoặc cấu trúc chưa được hỗ trợ.

Một chẩn đoán thông thường nên bao gồm mã lỗi, mức độ nghiêm trọng, vị trí mã nguồn, phần giải thích, và có thể cả thông điệp trợ giúp.

## Driver

Là tầng điều phối chạy SWC++ như một công cụ.

Nó xử lý cấu hình, đầu vào, chọn profile, chạy pipeline, và định dạng đầu ra.

## Lỗi

Là kết quả chẩn đoán cho biết:

- một quy tắc đã bị vi phạm dưới profile hiện hành, hoặc
- một cấu trúc không thể được chấp nhận mà không phá vỡ soundness

## Mã ngoài

Là mã nằm ngoài ranh giới ngữ nghĩa đã được xác minh hiện tại.

Ví dụ:

- thư viện ngoài
- nhị phân opaque
- compiler intrinsic
- thân hàm không có sẵn để phân tích

## Hình thức hóa

Là quá trình đưa các định nghĩa và cam kết của dự án tiến dần tới một đặc tả chính xác hơn, có thể kiểm tra được, và về lâu dài có thể mang tính toán học hơn.

## Front-end

Là phần của hệ thống chịu trách nhiệm đọc, parse, và hiểu ngữ nghĩa mã nguồn trước bất kỳ bước backend compilation nào.

Trong SWC++, front-end là trái tim của verifier.

## Graph analysis

Là quá trình suy luận được thực hiện trên các biểu diễn dạng đồ thị như CFG, object graph, borrow graph, và lifetime graph.

## Invalidation

Là sự thay đổi trạng thái đã được mô hình hóa khiến một iterator, reference, view, handle, hoặc thực thể phụ thuộc borrow vốn đang hợp lệ có thể không còn an toàn để sử dụng.

## Invalidation graph

Là biểu diễn theo dõi nơi các thao tác invalidating xảy ra và những thực thể phụ thuộc nào có thể bị ảnh hưởng.

## Hợp đồng ngữ nghĩa thư viện

Là mô hình ngữ nghĩa đã được tài liệu hóa cho một kiểu hoặc một thao tác thư viện.

Nó nên mô tả các hành vi liên quan tới an toàn như mutation, borrowing, ownership, invalidation, và aliasing.

## Lifetime

Là khoảng thời gian đã được mô hình hóa mà trong đó vùng nhớ, đối tượng, hoặc quan hệ reference-like còn hợp lệ.

## Lifetime escape

Là tình huống trong đó một thực thể reference-like có thể sống lâu hơn vùng nhớ hoặc đối tượng mà nó phụ thuộc vào.

## Lifetime graph

Là biểu diễn được dùng để suy luận về thời gian sống của vùng nhớ, quan hệ phụ thuộc của reference, và các đường escape.

## Macro modeling

Là chiến lược mà SWC++ dùng để hiểu, giới hạn, hoặc từ chối hành vi của macro nhằm giữ soundness cho việc xác minh.

## Cấu trúc đã được mô hình hóa

Là cấu trúc mà SWC++ hiểu ngữ nghĩa của nó đủ tốt để dùng trong logic xác minh.

Chỉ những cấu trúc đã được mô hình hóa mới có thể nhận các bảo đảm chấp nhận mạnh.

## Mutability

Là khả năng đã được mô hình hóa cho phép một giá trị hoặc đối tượng bị thay đổi thông qua một đường truy cập cụ thể.

## Object graph

Là biểu diễn về định danh đối tượng và quan hệ giữa các đối tượng, reference, view, và đường truy cập.

## Ownership

Là khái niệm đã được mô hình hóa cho biết một giá trị, một vị trí bộ nhớ, hoặc một đối tượng được kiểm soát bởi một thực thể có thẩm quyền đối với lifetime và mutation của nó.

SWC++ có thể không mô hình hóa ownership giống hệt một ngôn ngữ khác. Thuật ngữ này luôn cần được hiểu trong mô hình an toàn riêng của SWC++.

## Parser

Là phân hệ chuyển token thành cấu trúc cú pháp.

## Profile

Là tập hợp có tên của các quy tắc an toàn, ranh giới hỗ trợ, và chính sách chẩn đoán.

Profile quyết định SWC++ bảo đảm điều gì cho mã được chấp nhận.

## An toàn định hướng chứng minh

Là mục tiêu thiết kế trong đó việc chấp nhận được dựa trên suy luận ngữ nghĩa tường minh và các cam kết đã được tài liệu hóa, thay vì chỉ dựa vào nghi ngờ heuristic.

## Range-based iteration

Là dạng lặp C++ kiểu `for (x : container)`.

Trong SWC++, dạng này đặc biệt quan trọng vì nó thường tạo ra các ràng buộc borrow và invalidation liên quan tới trạng thái lặp đang hoạt động.

## Thực thể reference-like

Là bất kỳ cấu trúc nào đã được mô hình hóa mà hành xử giống reference, view, iterator, span, borrow, hoặc một dạng truy cập phụ thuộc tương tự vào vùng nhớ của đối tượng khác.

## Region

Là phạm vi hoặc vùng lifetime đã được mô hình hóa, được dùng để suy luận nơi mà vùng nhớ hoặc borrow còn hợp lệ.

## Bị từ chối: không an toàn

Là kết quả trong đó SWC++ hiểu đủ để kết luận rằng một quy tắc an toàn đã bị vi phạm.

## Bị từ chối: chưa hỗ trợ

Là kết quả trong đó SWC++ chưa mô hình hóa cấu trúc đủ để biện minh cho việc chấp nhận.

Điều này không đồng nghĩa với việc đã chứng minh được cấu trúc đó là không an toàn.

## Resolution

Là quá trình xác định ý nghĩa của một tên, lời gọi hàm, truy cập thành viên, tập overload, hoặc cách dùng template.

## Rule engine

Là phân hệ ánh xạ các dữ kiện phân tích ngữ nghĩa sang quy tắc của profile và kết quả chẩn đoán.

## Tập con an toàn

Là tập con các cấu trúc C++ mà một profile SWC++ hỗ trợ đủ mạnh để có thể xác minh.

## `safe-core`

Là profile an toàn đầu tiên được kỳ vọng của SWC++.

Nó định nghĩa tập con được hỗ trợ ban đầu, các họ quy tắc, và ranh giới bảo đảm đầu tiên của dự án.

## Hợp đồng an toàn

Là ý nghĩa đã được tài liệu hóa của việc được chấp nhận dưới một profile nhất định.

Nó nêu rõ SWC++ bảo đảm điều gì, không bảo đảm điều gì, và các trust boundary nằm ở đâu.

## Mô hình an toàn

Là khung khái niệm định nghĩa các thuộc tính an toàn mà SWC++ cố gắng áp đặt, cũng như cách việc được chấp nhận cần được diễn giải.

## Semantic analysis

Là pha chuyển cú pháp thành ý nghĩa bằng cách resolve tên, kiểu dữ liệu, binding, chế độ truy cập, và các dữ kiện chương trình khác.

## Semantic front-end

Là front-end không dừng lại ở parsing. Nó xây một mô hình ý nghĩa của chương trình đủ để hỗ trợ việc xác minh.

## Semantic IR

Là biểu diễn nội bộ mô tả ý nghĩa đã được resolve của chương trình một cách tường minh hơn AST thuần.

Trong SWC++, mục đích của nó là verification, không phải sinh machine code.

## Soundness

Là tính chất cho biết mã được chấp nhận không nên nhận những cam kết mạnh hơn mức mà verifier có thể biện minh từ mô hình của nó.

Trong ngữ cảnh thực tế của SWC++, soundness có nghĩa là từ chối vẫn tốt hơn là chấp nhận khi chưa có đủ cơ sở ngữ nghĩa.

## Source span

Là ánh xạ chính xác từ một biểu diễn nội bộ về một vị trí trong tệp mã nguồn.

Nó được dùng cho chẩn đoán và giải thích.

## Mô hình hóa thư viện chuẩn

Là quá trình định nghĩa các hợp đồng ngữ nghĩa cho những thành phần thư viện chuẩn được chọn, để SWC++ có thể suy luận về chúng.

## Tập được hỗ trợ

Là phần của C++ và hành vi thư viện mà SWC++ hiện mô hình hóa đủ tốt để phân tích với mức tin cậy cao.

## Tầng cú pháp

Là phần kiến trúc của SWC++ chịu trách nhiệm tokenization, parsing, sinh AST, và chẩn đoán cú pháp.

## Template instantiation

Là quá trình compile-time trong đó một template được biến thành dạng cụ thể cho một bộ tham số xác định.

Đây là một trong những miền ngữ nghĩa khó nhất mà SWC++ cuối cùng sẽ phải xử lý.

## Trust boundary

Là điểm mà SWC++ phải dựa vào giả định, annotation, hoặc bảo đảm bên ngoài thay vì mô hình ngữ nghĩa đầy đủ của chính nó.

Ví dụ:

- lời gọi sang thư viện ngoài
- trusted wrapper
- compiler intrinsic

## Trusted annotation

Là dấu hiệu tường minh cho biết một cấu trúc, hàm, hoặc boundary đang được chấp nhận dưới niềm tin đã khai báo, thay vì được xác minh đầy đủ tại chỗ.

## Độ rõ ràng của kiểu dữ liệu

Là mức độ mà một lựa chọn kiểu dữ liệu hỗ trợ tính di động, độ chính xác, và khả năng xác minh.

Ví dụ:

- các kiểu số nguyên có độ rộng cố định thường cho độ rõ ràng mạnh hơn `int` thuần

## Cấu trúc chưa hỗ trợ

Là cấu trúc nằm ngoài tập được hỗ trợ hiện tại hoặc đòi hỏi suy luận ngữ nghĩa mà SWC++ chưa cung cấp.

## Verification

Là hành động quyết định, bằng suy luận ngữ nghĩa tường minh, liệu một cấu trúc có thỏa hợp đồng an toàn đang hoạt động hay không.

## Tầng đồ thị xác minh

Là phân hệ kiến trúc xây CFG và các cấu trúc đồ thị khác được dùng bởi các phân tích an toàn.

## Verifier

Là phần của SWC++ quyết định liệu mã có thỏa profile an toàn đang hoạt động hay không.

## Cảnh báo

Là kết quả chẩn đoán cho biết mã vẫn được chấp nhận nhưng có chứa cấu trúc làm suy yếu độ rõ ràng, tính di động, hoặc sức mạnh của việc chứng minh trong tương lai, dù chưa làm vô hiệu hợp đồng chấp nhận hiện tại.
