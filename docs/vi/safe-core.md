# Hồ sơ `safe-core` của SWC++

Tài liệu này định nghĩa profile an toàn đầu tiên được kỳ vọng của Safety Wrapper C++: `safe-core`.

`safe-core` là profile tạo ra bản sắc thực tiễn đầu tiên cho SWC++. Nó không phải là một mô hình hoàn chỉnh của "C++ an toàn", và cũng không phải là lời hứa hỗ trợ toàn bộ ngôn ngữ. Nó là một hợp đồng có chủ đích hẹp, chấp nhận đánh đổi độ phủ để lấy soundness.

## Mục đích

Mục đích của `safe-core` là cung cấp:

- một tập con được hỗ trợ và được xác định rõ
- một nhóm nhỏ các bảo đảm an toàn nhưng đủ mạnh
- cơ chế từ chối tường minh đối với các cấu trúc làm suy yếu việc suy luận định hướng chứng minh
- một điểm khởi đầu thực tế cho việc triển khai

Nếu SWC++ chấp nhận một chương trình dưới `safe-core`, thì việc chấp nhận đó phải mang một ý nghĩa chính xác và có thể bảo vệ được.

## Triết lý thiết kế

`safe-core` đi theo các nguyên tắc sau:

- chấp nhận ít hơn, nhưng chấp nhận là phải có cơ sở
- từ chối tường minh các cấu trúc chưa hỗ trợ
- ưu tiên bảo đảm ngữ nghĩa hơn cảnh báo heuristic
- mô hình hóa các nguy cơ thật về aliasing, lifetime, và invalidation
- chỉ mở rộng khi các bảo đảm vẫn còn dễ hiểu và kiểm tra được

`safe-core` không nhằm trở nên dễ dãi. Nó nhằm trở nên đáng tin cậy.

## Những gì `safe-core` bảo đảm

Trong tập con được hỗ trợ, `safe-core` hướng tới việc bảo đảm:

1. Không có modeled mutable access nào xảy ra trong khi vẫn tồn tại một modeled borrow không tương thích đang hoạt động.
2. Không có giá trị kiểu reference-like nào đã được mô hình hóa sống lâu hơn vùng nhớ nguồn của nó.
3. Không có iterator, span, hoặc view đã được mô hình hóa nào tiếp tục bị sử dụng sau một thao tác invalidation đã được mô hình hóa.
4. Không có mutation lên container đã được mô hình hóa trong lúc vòng lặp đang hoạt động, trừ khi mô hình chứng minh tường minh được là an toàn.
5. Một số cấu trúc mức thấp nhưng mơ hồ, làm suy yếu khả năng xác minh, sẽ bị cảnh báo hoặc từ chối.

Các bảo đảm này chỉ áp dụng bên trong ranh giới ngữ nghĩa mà SWC++ thực sự mô hình hóa được.

## Tập con được hỗ trợ: ý định ban đầu

Phiên bản đầu của `safe-core` nên nhắm tới một tập con chặt chẽ của C++ hiện đại với ngữ nghĩa có thể dự đoán được.

### Các cấu trúc ngôn ngữ nên được hỗ trợ sớm

- translation unit với mã nguồn thông thường
- namespace
- hàm tự do
- biến cục bộ
- các khối lệnh có cấu trúc
- `if`, `else`, và các vòng lặp đơn giản
- `for` theo kiểu range-based
- khai báo `class` và `struct` cơ bản
- khởi tạo đối tượng trong các dạng đơn giản
- reference và `const` trong các trường hợp đã được mô hình hóa
- lời gọi hàm trong tập con resolution được hỗ trợ

### Các vùng thư viện chuẩn nên được mô hình hóa sớm

- `std::vector`
- `std::array`
- `std::span`
- `std::string` trong dạng giới hạn
- smart pointer trong một số dạng giới hạn

### Những cấu trúc nhiều khả năng nên bị từ chối ở `safe-core` giai đoạn đầu

- pointer arithmetic thô
- điều khiển luồng phụ thuộc macro mà chưa được hỗ trợ
- template metaprogramming nâng cao
- compiler-specific extension
- inline assembly
- tương tác không kiểm soát với mã ngoài chưa được phân tích
- các mẫu mutation mà hiệu ứng alias không thể được suy luận

Profile này nên nghiêm ngặt theo mặc định, đặc biệt trong giai đoạn đầu.

## Các họ quy tắc

`safe-core` nên tổ chức các kiểm tra theo từng họ quy tắc, mỗi họ có một nhóm chẩn đoán riêng.

## 1. Tính độc quyền của borrow

Họ quy tắc này ngăn các kiểu truy cập đồng thời không tương thích lên cùng một đối tượng.

Ví dụ vi phạm:

- mutation lên container trong khi vòng lặp range-based vẫn đang borrow nó
- mutation qua một alias trong khi alias khác đang phụ thuộc vào sự ổn định chỉ đọc
- hai mutable borrow chồng lấn trên cùng một đối tượng đã được mô hình hóa

Mức độ nghiêm trọng kỳ vọng:

- lỗi

## 2. Tính hợp lệ của lifetime

Họ quy tắc này bảo đảm rằng các reference và view đã được mô hình hóa không sống lâu hơn nguồn gốc của chúng.

Ví dụ vi phạm:

- trả về reference tới biến cục bộ
- lưu borrowed view vào trạng thái có lifetime dài hơn
- giữ một `span` còn sống sau khi đối tượng nguồn bị hủy hoặc bị thay thế

Mức độ nghiêm trọng kỳ vọng:

- lỗi

## 3. An toàn invalidation

Họ quy tắc này ngăn việc tiếp tục dùng handle sau các thao tác đã biết là có thể làm invalidation.

Ví dụ vi phạm:

- dùng iterator của `std::vector` sau `push_back` trong ngữ cảnh có thể reallocation
- dùng view sau khi đối tượng sở hữu bị gán lại
- giả định reference stability sau một thao tác đã được mô hình hóa là invalidating

Mức độ nghiêm trọng kỳ vọng:

- lỗi

## 4. Mutation nhạy cảm với alias

Họ quy tắc này bao phủ các thao tác mutation trở nên nguy hiểm vì alias chưa được giải quyết hoặc đang xung đột.

Ví dụ vi phạm:

- mutation qua một đường truy cập trong khi đường khác có thể quan sát trạng thái không tương thích
- gọi hàm với quan hệ aliasing vi phạm quy tắc borrow của profile

Mức độ nghiêm trọng kỳ vọng:

- lỗi khi xung đột đã được xác lập
- chưa hỗ trợ khi quan hệ alias không thể được mô hình hóa một cách sound

## 5. Độ rõ ràng của kiểu và sự chắc chắn về độ rộng

Họ quy tắc này giúp tăng tính di động và làm các chứng minh sau này sắc nét hơn.

Ví dụ:

- dùng `int` thuần trong các đường mã nhạy với profile
- giả định số học phụ thuộc triển khai
- chuyển kiểu làm mờ ý định chính xác của kiểu dữ liệu

Mức độ nghiêm trọng kỳ vọng:

- cảnh báo theo mặc định
- có thể nâng thành lỗi trong các profile nghiêm ngặt hơn về sau

## Các lớp chấp nhận

Dưới `safe-core`, mỗi phần tử chương trình nên rơi vào một trong các lớp sau.

## Được chấp nhận

Cấu trúc đó được hỗ trợ, được mô hình hóa, và thỏa các quy tắc của profile.

## Bị từ chối: vi phạm quy tắc

Cấu trúc đó đã được hỗ trợ đủ để SWC++ kết luận rằng nó phá vỡ một quy tắc của `safe-core`.

## Bị từ chối: chưa hỗ trợ

Cấu trúc đó nằm ngoài tập con đã được mô hình hóa hoặc cần tri thức ngữ nghĩa mà `safe-core` chưa có.

`safe-core` nên tự tin từ chối các cấu trúc chưa hỗ trợ. Đó là biểu hiện của kỷ luật về ranh giới, không phải điểm yếu.

## Chính sách chẩn đoán

Profile này nên có một chính sách chẩn đoán nhất quán.

### Lỗi

Được dùng khi:

- một quy tắc bị vi phạm
- một cấu trúc bị cấm theo thiết kế của profile
- một cấu trúc không thể được chấp nhận mà không phá vỡ soundness

### Cảnh báo

Được dùng khi:

- chương trình vẫn được chấp nhận
- cấu trúc làm suy yếu độ rõ ràng, tính di động, hoặc sức mạnh của việc chứng minh
- vấn đề đó chưa làm vô hiệu hợp đồng của profile hiện hành

Cảnh báo không nên được dùng như phương án dự phòng cho những ngữ nghĩa thực sự chưa được hỗ trợ.

### Thông điệp trợ giúp

Được dùng khi:

- SWC++ có thể gợi ý một cách viết dễ xác minh hơn
- tồn tại kiểu thư viện hoặc mẫu mã an toàn hơn
- việc bị từ chối có thể được sửa bằng một refactor rõ ràng

Ví dụ:

```text
SWCpp warning[Wv001] CheckType: data type with unknown size: 'int'
Help: Please use int32_t
```

## Ví dụ về bảo đảm và từ chối

## Ví dụ 1: mutation trong lúc đang lặp

```cpp
std::vector<int> vec { 11, 15, 20 };

for (int x : vec) {
    if (x % 2 != 0) {
        vec.push_back(x);
    }
}
```

Kết quả kỳ vọng dưới `safe-core`:

- bị từ chối với lỗi borrow hoặc invalidation

Lý do:

Vòng lặp tạo ra trạng thái lặp đang hoạt động trên `vec`. `push_back` có thể mutation và làm invalidation trạng thái đó.

## Ví dụ 2: trả về dangling reference

```cpp
const int& bad_ref() {
    int x = 42;
    return x;
}
```

Kết quả kỳ vọng dưới `safe-core`:

- bị từ chối với lỗi lifetime

Lý do:

Reference được trả về sống lâu hơn vùng nhớ nguồn của nó.

## Ví dụ 3: kiểu nguyên thủy có độ rộng mơ hồ

```cpp
int counter = 0;
```

Kết quả kỳ vọng dưới `safe-core` giai đoạn đầu:

- được chấp nhận kèm cảnh báo, hoặc bị từ chối trong cấu hình nghiêm ngặt hơn

Lý do:

Độ rộng và tính di động của `int` yếu hơn các kiểu có độ rộng cố định.

## Kỳ vọng về mô hình hóa thư viện

`safe-core` không thể hoạt động tốt nếu thiếu hợp đồng ngữ nghĩa cho một số kiểu thư viện chuẩn.

Ở mức tối thiểu, mỗi kiểu thư viện được mô hình hóa nên tài liệu hóa:

- thao tác nào sinh ra borrow
- thao tác nào sinh ra mutation
- thao tác nào có thể gây invalidation
- thao tác nào trả về giá trị sở hữu
- thao tác nào trả về reference hoặc view

Ví dụ, `std::vector` về sau nên có hợp đồng mô tả:

- khi nào iterator và reference có thể bị invalidation
- phương thức nào mutation lên capacity hoặc storage
- giá trị trả về nào borrow từ container

## Mã chưa biết và ranh giới tin cậy

Nếu mã đi ra ngoài tập con đã được mô hình hóa, `safe-core` không nên âm thầm giữ nguyên mức bảo đảm.

Ví dụ:

- gọi mã ngoài mà không có trusted contract
- tương tác với wrapper opaque
- truyền modeled reference vào mã mức thấp chưa được phân tích

Các kết quả có thể có:

- từ chối
- yêu cầu trusted annotation tường minh
- hạ mức bảo đảm theo cách có kiểm soát và dễ thấy

Mặc định nên ưu tiên từ chối, trừ khi cơ chế trust được khai báo tường minh.

## Những gì `safe-core` không nhằm làm

`safe-core` không cố:

- hỗ trợ mọi chương trình C++ hợp lệ
- chứng minh không tồn tại mọi dạng undefined behavior
- thay thế tối ưu hóa hoặc sinh mã của compiler
- xác minh tính đúng đắn của nghiệp vụ
- xóa bỏ mọi cơ chế thoát thủ công mãi mãi

Nhiệm vụ của nó hẹp hơn, nhưng quan trọng hơn:

Xác định tập con đầu tiên của C++ mà SWC++ có thể đưa ra các tuyên bố an toàn thật sự.

## Ưu tiên triển khai

Để biến `safe-core` thành hiện thực, việc triển khai nhiều khả năng nên đi theo thứ tự:

1. hạ tầng chẩn đoán lỗi và phân loại mã lỗi
2. AST và semantic binding
3. control-flow graph
4. borrow graph và lifetime graph
5. các hợp đồng thư viện đầu tiên, đặc biệt là `std::vector`
6. bộ máy quy tắc cho `safe-core`
7. chương trình mẫu và bộ regression test

## Điều kiện hoàn thành cho phiên bản đầu tiên có thể dùng được

Phiên bản `safe-core` đầu tiên có thể dùng được nên thỏa các điều kiện như:

- từ chối được ví dụ mutation-trong-lúc-lặp đã khởi đầu dự án
- từ chối được các chương trình dangling reference cơ bản
- giải thích được vì sao một cấu trúc bị xem là chưa hỗ trợ
- tạo ra chẩn đoán dễ đọc với mã quy tắc rõ ràng
- có ngữ nghĩa được tài liệu hóa cho ít nhất một vài kiểu thư viện chuẩn

## Sự tiến hóa trong tương lai

`safe-core` được tạo ra để trở thành profile đáng tin cậy đầu tiên, không phải profile cuối cùng.

Các profile về sau có thể:

- hỗ trợ nhiều cấu trúc ngôn ngữ hơn
- đưa vào các cơ chế thoát `unsafe` tường minh
- siết chặt quy tắc kiểu dữ liệu
- làm mạnh hơn các hợp đồng thư viện
- hình thức hóa chứng minh ở mức sâu hơn

Nhưng mọi profile về sau vẫn nên giữ ý tưởng trung tâm đã được xác lập ở đây:

Việc được chấp nhận phải tương ứng với một hợp đồng an toàn có thật và đã được tài liệu hóa.
