# Mô hình an toàn của SWC++

Tài liệu này định nghĩa mô hình an toàn đầu tiên cho Safety Wrapper C++.

Mục đích của nó là trả lời một câu hỏi trung tâm:

Điều gì khiến một chương trình C++ được xem là an toàn theo SWC++?

Đây chưa phải là một đặc tả hình thức hoàn chỉnh. Hiện tại, nó là một tài liệu thiết kế nhằm xác lập những ranh giới, cam kết, và giả định đầu tiên của dự án.

## Lập trường cốt lõi

SWC++ không nhằm quyết định một chương trình có "đẹp" hay "viết hay" theo nghĩa phong cách hay không.

SWC++ nhằm quyết định liệu một chương trình C++ nằm trong tập được hỗ trợ có thỏa một tập thuộc tính an toàn đã được định nghĩa trong mô hình SWC++ hay không.

Điều đó có nghĩa là:

- chương trình được chấp nhận phải thỏa các cam kết an toàn đã được tài liệu hóa của profile hiện hành
- chương trình bị từ chối sẽ rơi vào một trong các trường hợp:
  - đã được xác định là vi phạm một quy tắc an toàn
  - nằm ngoài tập con được hỗ trợ
  - chưa được hiểu đủ để có thể chấp nhận một cách có cơ sở

Sự phân biệt này rất quan trọng. SWC++ không nên đánh đồng "chưa hỗ trợ" với "không an toàn".

## Mục tiêu của mô hình an toàn

Phiên bản đầu tiên của mô hình tập trung vào các thuộc tính an toàn ngữ nghĩa vừa có ý nghĩa thực tế, vừa có khả năng áp đặt trong một tập con giới hạn của C++.

Các miền mục tiêu đầu tiên là:

- an toàn alias
- an toàn mutation
- an toàn lifetime
- tính hợp lệ của iterator và container
- an toàn khi reference thoát phạm vi
- một số quy tắc về độ rõ ràng của kiểu dữ liệu

Mô hình này cố ý hẹp hơn mục tiêu "giải quyết toàn bộ undefined behavior của C++".

## Những gì SWC++ cố gắng bảo đảm

Trong tập được hỗ trợ và dưới profile an toàn đang hoạt động, SWC++ nên hướng tới việc bảo đảm:

1. Một giá trị không bị truy cập theo cách mutable khi vẫn còn một borrow đang hoạt động mà không tương thích với nó.
2. Một reference không sống lâu hơn vùng nhớ mà nó tham chiếu tới.
3. Mutation lên container không được xảy ra trong các ngữ cảnh làm mất hiệu lực của vòng lặp đang hoạt động hoặc các reference phụ thuộc, trừ khi chứng minh được là an toàn.
4. Không có truy cập đối tượng thông qua một handle mà mô hình đã biết là bị invalidation.
5. Một số mơ hồ nguy hiểm được chọn lọc sẽ bị từ chối hoặc cảnh báo nếu chúng làm suy yếu khả năng xác minh.

Trong các phiên bản đầu, các bảo đảm này chỉ áp dụng cho những cấu trúc mà SWC++ mô hình hóa một cách tường minh.

## Những gì SWC++ chưa bảo đảm

Mô hình an toàn ban đầu không nên tuyên bố rằng nó giải quyết toàn bộ an toàn của C++.

Ngoài phạm vi của giai đoạn đầu là:

- an toàn đồng thời đầy đủ
- an toàn ngoại lệ đầy đủ
- mọi dạng pointer arithmetic
- mọi loại undefined behavior
- mọi hành vi của compiler extension
- mọi dạng template metaprogramming
- suy luận đầy đủ về macro
- tính đúng đắn đầy đủ ở mức ABI

Các phần này có thể được xử lý về sau, nhưng không được ngầm hiểu là đã có trong các cam kết ban đầu.

## Các miền an toàn

Mô hình này có thể được hiểu như tập hợp của nhiều miền liên kết với nhau.

## 1. An toàn ownership và borrow

SWC++ nên mô hình hóa quyền truy cập lên giá trị theo cách có thể phát hiện các cách sử dụng đồng thời không tương thích.

Ở mức tối thiểu, mô hình cần phân biệt:

- truy cập chỉ đọc
- truy cập mutable
- trạng thái đã move hoặc đã bị mất hiệu lực khi phù hợp
- active borrow được tạo ra bởi vòng lặp, reference, hoặc thao tác thư viện

Quy tắc cốt lõi:

Một đối tượng không thể bị truy cập mutable trong khi còn tồn tại một immutable borrow hoặc mutable borrow không tương thích đang hoạt động.

Đây là quy tắc nằm sau ví dụ khởi đầu của dự án:

```cpp
std::vector<int> vec { 11, 15, 20 };

for (int x : vec) {
    if (x % 2 != 0) {
        vec.push_back(x);
    }
}
```

Theo mô hình SWC++, việc lặp qua `vec` tạo ra một quan hệ đọc đang hoạt động đối với container hoặc trạng thái lặp của nó. Lệnh `push_back` có thể mutation và làm invalidation trạng thái đó, nên chương trình phải bị từ chối nếu mô hình không chứng minh được là an toàn.

## 2. An toàn lifetime

SWC++ nên theo dõi liệu reference, view, hay giá trị được mượn có thể sống lâu hơn vùng nhớ nguồn mà chúng phụ thuộc vào hay không.

Quy tắc cốt lõi:

Không chương trình nào được chấp nhận nếu một thực thể kiểu reference đã được mô hình hóa có thể thoát ra ngoài lifetime của vùng nhớ nguồn.

Ví dụ các mối quan tâm trong miền này:

- trả về reference tới biến cục bộ
- lưu một borrowed reference vào trạng thái có lifetime dài hơn
- capture reference vào callback hoặc đối tượng có lifetime dài hơn
- sử dụng iterator hoặc span sau khi đối tượng nguồn thay đổi hoặc bị hủy

## 3. An toàn invalidation

Một số thao tác không chỉ mutation dữ liệu. Chúng còn làm mất hiệu lực những view vốn đang hợp lệ.

SWC++ nên mô hình hóa tường minh các hiệu ứng invalidation đối với những kiểu thư viện và cấu trúc ngôn ngữ đã được hỗ trợ.

Ví dụ:

- `std::vector::push_back`
- `std::vector::reserve`
- các thao tác làm tăng kích thước `std::string`
- các thao tác erase trên container
- gán lại đối tượng sở hữu

Quy tắc cốt lõi:

Một handle, iterator, view, hoặc borrow có thể bị invalidation bởi một thao tác đã được mô hình hóa thì không thể tiếp tục được sử dụng như thể nó vẫn còn hợp lệ.

## 4. An toàn alias và mutation

Hai tên khác nhau có thể cùng tham chiếu tới một đối tượng nền tảng. SWC++ phải suy luận tường minh về điều này ở nơi có thể.

Mục tiêu không phải là cấm aliasing hoàn toàn. Mục tiêu là từ chối những trường hợp aliasing khiến việc suy luận an toàn trở nên bất khả thi hoặc bộc lộ xung đột thực sự.

Quy tắc cốt lõi:

Nếu hai đường truy cập có thể cùng tham chiếu tới một đối tượng, và một đường thực hiện mutation trong khi đường còn lại phụ thuộc vào các bảo đảm ổn định không tương thích, thì chương trình phải bị từ chối trừ khi chứng minh được là an toàn.

## 5. Độ rõ ràng của kiểu dữ liệu và khả năng xác minh

Một số cấu trúc C++ là hợp lệ, nhưng làm giảm tính di động, độ chính xác, hoặc khả năng xác minh.

Trong mô hình đầu tiên, nhóm quy tắc này nên được xử lý nhẹ hơn so với lỗi borrow hoặc lifetime, nhưng nó vẫn rất quan trọng.

Ví dụ:

- dùng `int` thuần khi độ rộng chính xác có ý nghĩa đối với hợp đồng an toàn
- các kích thước phụ thuộc triển khai
- implicit conversion làm mờ reasoning về ownership hoặc lifetime

Mô hình có thể xử lý chúng theo nhiều mức:

- lỗi cứng trong profile nghiêm ngặt
- cảnh báo trong profile trung bình
- chấp nhận nhưng ghi rõ rủi ro trong profile dễ dãi hơn

## Profile

SWC++ nên hỗ trợ ý tưởng rằng các bảo đảm an toàn phụ thuộc vào profile đang hoạt động.

Profile đầu tiên được kỳ vọng là:

- `safe-core`

`safe-core` nên định nghĩa:

- tập con được hỗ trợ
- các quy tắc được áp dụng
- các cấu trúc bị cấm
- mức độ nghiêm trọng mặc định của từng nhóm quy tắc

Các profile sau này có thể nghiêm ngặt hơn hoặc dễ dãi hơn, nhưng mọi chương trình được chấp nhận đều phải có một hợp đồng rõ ràng.

## Trạng thái của chương trình dưới SWC++

Với mỗi cấu trúc được phân tích, SWC++ nên phân loại kết quả vào một trong ba trạng thái chính.

## Được chấp nhận

Cấu trúc đó được hỗ trợ, được hiểu đủ, và thỏa các quy tắc an toàn của profile hiện hành.

## Bị từ chối: không an toàn

Cấu trúc đó đã được hiểu đủ để kết luận rằng nó vi phạm một thuộc tính an toàn.

Ví dụ:

- mutation lên container trong khi vòng lặp đang hoạt động
- reference thoát ra ngoài một lifetime ngắn hơn
- sử dụng iterator đã biết là bị invalidation

## Bị từ chối: chưa hỗ trợ hoặc chưa chứng minh được

Cấu trúc đó không được chấp nhận vì SWC++ hiện chưa mô hình hóa nó với đủ mức tin cậy.

Ví dụ:

- tương tác macro chưa được hỗ trợ
- hành vi template nằm ngoài tập đã được xác minh
- aliasing không giải được thông qua mã ngoài chưa được mô hình hóa

Trạng thái này là thiết yếu đối với tính toàn vẹn của dự án. Từ chối vẫn tốt hơn là tuyên bố đã chứng minh trong khi chưa có mô hình đủ mạnh.

## Lỗi, cảnh báo, và cấu trúc chưa hỗ trợ

Mô hình an toàn nên định nghĩa rõ sự khác nhau giữa các loại chẩn đoán này.

## Lỗi

Lỗi có nghĩa là chương trình vi phạm một quy tắc bắt buộc của profile hiện hành, hoặc đi vào một trạng thái mà profile không cho phép.

## Cảnh báo

Cảnh báo có nghĩa là chương trình vẫn được chấp nhận trong profile hiện tại, nhưng chứa một cấu trúc làm giảm độ rõ ràng, tính di động, hoặc sức mạnh của việc chứng minh trong tương lai.

Cảnh báo không nên được dùng để che giấu những chỗ đã biết là chưa sound.

## Chưa hỗ trợ

Chưa hỗ trợ có nghĩa là SWC++ chưa có đủ độ phủ ngữ nghĩa cho cấu trúc đó. Tùy chính sách của profile, trạng thái này có thể được báo như lỗi hoặc như một loại chẩn đoán riêng.

## Ranh giới tin cậy

Chương trình thực tế thường tương tác với mã mà SWC++ chưa thể mô hình hóa đầy đủ.

Vì vậy, mô hình an toàn phải bao gồm khái niệm ranh giới tin cậy.

Ví dụ:

- thư viện ngoài
- inline assembly
- compiler intrinsic
- thân hàm không có sẵn để phân tích
- wrapper chưa được xác minh nhưng được đánh dấu là trusted

Nguyên tắc:

Mọi ranh giới tin cậy phải được thể hiện tường minh. Nếu SWC++ chấp nhận mã đi qua ranh giới như vậy, thì mức bảo đảm tạo ra cũng phải được giới hạn và ghi rõ.

## Mô hình hóa thư viện chuẩn

Thư viện chuẩn không chỉ là phần hỗ trợ cú pháp. Nó là một phần của mô hình ngữ nghĩa.

Ở các phiên bản đầu, SWC++ nên định nghĩa hợp đồng ngữ nghĩa cho một số ít kiểu thư viện chuẩn. Các hợp đồng này nên bao gồm:

- thao tác nào mutation lên đối tượng sở hữu
- thao tác nào có thể làm invalidation iterator hoặc reference
- giá trị trả về là borrow từ dữ liệu gốc hay là giá trị sở hữu độc lập
- liệu aliasing có được tạo ra hay không

Nếu không có các hợp đồng như vậy, nhiều tuyên bố an toàn quan trọng sẽ không thể trở nên sound.

## Các giả định

Mô hình an toàn đầu tiên phụ thuộc vào một số giả định:

- tập được chấp nhận hẹp hơn nhiều so với toàn bộ C++
- chỉ những cấu trúc đã được mô hình hóa mới nhận các bảo đảm mạnh
- hành vi thư viện chỉ được tin cậy ở nơi SWC++ có tri thức ngữ nghĩa tường minh
- hành vi chưa hỗ trợ có thể bị từ chối dù nó hợp lệ với compiler C++ thông thường
- soundness quan trọng hơn sự tiện lợi

## Những căng thẳng đã biết

Mô hình này có một số căng thẳng nội tại cần được thừa nhận sớm.

## Tương thích và soundness

Càng chấp nhận nhiều idiom C++, SWC++ càng khó giữ được soundness.

## Độ chính xác và khả năng sử dụng

Một mô hình quá bảo thủ có thể từ chối rất nhiều chương trình thực tế.

## Sức mạnh của bảo đảm và độ phức tạp triển khai

Những bảo đảm an toàn có ý nghĩa đòi hỏi hiểu biết ngữ nghĩa sâu, đặc biệt quanh template, overload resolution, macro, và hợp đồng thư viện.

Những căng thẳng này là bình thường. Dự án nên quản lý chúng một cách công khai thay vì che đi bằng những thông điệp mơ hồ.

## Những quy tắc cụ thể đầu tiên cho `safe-core`

Phiên bản đầu của `safe-core` nhiều khả năng nên bao gồm các quy tắc như:

1. Không cho phép mutation lên container đã được mô hình hóa trong khi nó đang nằm dưới một vòng lặp đang hoạt động, trừ khi chứng minh tường minh được là an toàn.
2. Không cho phép mutable access qua một đường truy cập khi đang tồn tại một borrow không tương thích qua đường khác.
3. Không cho phép trả về hoặc lưu giữ một thực thể kiểu reference vượt quá lifetime của nguồn sinh ra nó.
4. Không cho phép tiếp tục dùng iterator, span, hoặc view đã được mô hình hóa sau một thao tác invalidation đã được mô hình hóa.
5. Cảnh báo hoặc từ chối các kiểu nguyên thủy có độ rộng mơ hồ trong các ngữ cảnh mà profile yêu cầu cam kết kiểu dữ liệu chính xác.

Các quy tắc này chưa đầy đủ, nhưng đủ mạnh để xác lập bản sắc của dự án.

## Việc được chấp nhận có nghĩa là gì

Một chương trình được SWC++ chấp nhận không nên được hiểu là:

- an toàn tuyệt đối theo mọi nghĩa của C++
- không có lỗi logic
- không có lỗi hiệu năng
- đã được xác minh hoàn toàn đối với mọi loại UB

Nó nên được hiểu là:

Chương trình đó nằm trong tập được hỗ trợ, và thỏa các thuộc tính an toàn đã được tài liệu hóa của profile SWC++ hiện hành dưới mô hình ngữ nghĩa hiện tại của dự án.

## Công việc tiếp theo

Sau tài liệu này, các tài liệu kỹ thuật tiếp theo nên làm mô hình trở nên sắc nét hơn:

- `docs/safe-core.md`
- `docs/architecture.md`
- `docs/glossary.md`
- các hợp đồng ngữ nghĩa thư viện cho những kiểu chuẩn được hỗ trợ

Theo thời gian, tài liệu này nên tiến dần từ ý đồ thiết kế sang một đặc tả chính xác và có thể kiểm tra được.
