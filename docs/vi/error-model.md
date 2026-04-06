# Mô hình chẩn đoán và mã lỗi của SWC++

Tài liệu này định nghĩa mô hình chẩn đoán được kỳ vọng của SWC++.

Mục tiêu của nó là làm cho chẩn đoán trở nên:

- nhất quán
- dễ đọc
- có thể mở rộng
- có ý nghĩa ngữ nghĩa

Trong SWC++, chẩn đoán không chỉ là một dòng thông báo. Nó là một phần của hợp đồng an toàn mà công cụ đưa ra.

## Mục đích

Hệ thống chẩn đoán nên trả lời rõ bốn câu hỏi:

1. Điều gì đã xảy ra?
2. Vì sao nó xảy ra?
3. Mức độ nghiêm trọng của nó là gì?
4. Người dùng nên làm gì tiếp theo?

Để làm được điều đó, mỗi chẩn đoán nên có:

- một mã ổn định
- một nhóm chẩn đoán
- một mức độ nghiêm trọng
- một tiêu đề ngắn
- một vị trí mã nguồn chính
- các vị trí mã nguồn phụ nếu cần
- một phần giải thích
- một thông điệp trợ giúp nếu phù hợp

## Các lớp chẩn đoán

Chẩn đoán của SWC++ nên được nhóm thành ba lớp cấp cao:

- `error`
- `warning`
- `unsupported`

## Error

`error` có nghĩa là một trong các trường hợp sau:

- một quy tắc an toàn đã bị vi phạm
- profile hiện hành cấm cấu trúc đó
- cấu trúc đó không thể được chấp nhận mà không phá vỡ soundness

Lỗi sẽ làm translation unit hoặc đơn vị chương trình hiện tại bị từ chối dưới profile đang hoạt động.

Ví dụ:

```text
SWCpp error[Ev072] BorrowChecking: cannot borrow `vec` as mutable because it is also borrowed as immutable
--> src/main.cpp:8:13
```

## Warning

`warning` có nghĩa là chương trình vẫn được chấp nhận dưới profile hiện hành, nhưng chứa một cấu trúc làm suy yếu:

- độ rõ ràng của kiểu dữ liệu
- tính di động
- sức mạnh của việc chứng minh
- khả năng duy trì lâu dài của mô hình an toàn

Cảnh báo không nên được dùng để che đi những lỗ hổng soundness thật sự.

Ví dụ:

- dùng `int` thay vì kiểu số nguyên có độ rộng cố định
- trả về trực tiếp `0` hoặc `1` từ `main` thay vì dùng tên thể hiện ý định

## Unsupported

Chẩn đoán `unsupported` có nghĩa là SWC++ hiện chưa mô hình hóa cấu trúc đó đủ tốt để biện minh cho việc chấp nhận.

Điều này không đồng nghĩa với việc đã chứng minh được rằng cấu trúc đó là không an toàn.

Ví dụ:

- hành vi macro chưa được hỗ trợ
- mẫu template instantiation chưa được hỗ trợ
- hành vi chưa giải được khi đi qua mã ngoài không đáng tin cậy

Tùy chính sách triển khai, `unsupported` có thể xuất hiện như một lớp chẩn đoán riêng hoặc được phát ra như một lỗi chuyên biệt ở mức error.

## Cấu trúc chẩn đoán

Mỗi chẩn đoán nên đi theo khuôn dạng tương tự:

```text
SWCpp <severity>[<code>] <group>: <message>
--> <file>:<line>:<column>

Help: <suggested improvement>
```

Ví dụ:

```text
SWCpp warning[Wv001] CheckType: data type with unknown size: 'int'
--> src/main.cpp:5:17

Help: Please use int32_t
```

## Khuôn dạng mã

Khuôn dạng mã được đề xuất là:

`<SeverityLetter><DomainLetter><Number>`

Ví dụ:

- `Wv001`
- `Wf001`
- `Ev072`

Ý nghĩa:

- `SeverityLetter`
  - `E` = error
  - `W` = warning
  - `U` = unsupported
- `DomainLetter`
  - biểu thị họ chẩn đoán hoặc miền vấn đề
- `Number`
  - số định danh có đệm `0` trong cùng họ

## Các ký tự miền được gợi ý

Tập ký tự chính xác có thể thay đổi theo thời gian, nhưng một sơ đồ ban đầu có thể là:

- `v` = biến hoặc cách dùng giá trị
- `f` = cách dùng hàm
- `t` = hệ kiểu và độ rõ ràng kiểu dữ liệu
- `b` = quy tắc borrow và ownership
- `l` = quy tắc lifetime
- `i` = quy tắc invalidation
- `c` = quy tắc container và collection
- `m` = macro hoặc metaprogramming
- `p` = profile hoặc policy
- `x` = vấn đề về external boundary hoặc trust

Sơ đồ này không cần hoàn hảo ngay ngày đầu, nhưng một khi đã công bố thì nên giữ ổn định.

## Quy ước mức độ nghiêm trọng

Mức độ nghiêm trọng nên mô tả tác động lên việc chấp nhận, chứ không chỉ mô tả sắc thái của câu chữ.

### `E`

Dùng `E` khi:

- chương trình phải bị từ chối
- vi phạm quy tắc đã được xác lập
- việc chấp nhận sẽ làm tuyên bố an toàn mạnh hơn mức có thể biện minh

### `W`

Dùng `W` khi:

- chương trình vẫn được chấp nhận
- vấn đề chỉ mang tính tư vấn hoặc mềm theo profile
- thông điệp khuyến khích dùng một dạng viết chính xác hoặc an toàn hơn

### `U`

Dùng `U` khi:

- SWC++ thiếu độ phủ ngữ nghĩa cần thiết để chấp nhận cấu trúc đó một cách trung thực

Nếu việc triển khai không muốn hiển thị `unsupported` như một từ mức độ nghiêm trọng riêng, thì họ mã vẫn nên giữ được sự phân biệt này.

## Nhóm chẩn đoán

Mỗi chẩn đoán cũng nên có một nhãn nhóm dạng văn bản để giúp con người nhận biết nhanh loại vấn đề.

Ví dụ:

- `CheckType`
- `MainReturn`
- `BorrowChecking`
- `Lifetime`
- `Invalidation`
- `UnsupportedTemplate`

Các tên nhóm này nên ngắn và nhất quán.

## Chính sách cho help text

Help text nên được dùng khi SWC++ có thể gợi ý một lựa chọn tốt hơn với mức tự tin cao.

Help text tốt:

- cụ thể
- có thể hành động ngay
- tránh giọng điệu lên lớp
- ưu tiên một bước sửa rõ ràng

Help text không tốt:

- mơ hồ
- đưa nhiều hướng sửa không liên quan cùng lúc
- tỏ ra chắc chắn trong khi SWC++ mới chỉ nghi ngờ

## Vị trí chính và vị trí phụ

Nhiều chẩn đoán cần nhiều hơn một vị trí trong mã nguồn.

Ví dụ:

- một borrow conflict có thể cần chỉ ra cả chỗ mutable access và chỗ immutable borrow đang hoạt động
- một lỗi lifetime có thể cần chỉ ra cả reference đang thoát ra ngoài và nguồn có lifetime ngắn

Vì vậy mô hình nên hỗ trợ:

- một vị trí chính
- không hoặc nhiều vị trí phụ

Điều này đặc biệt quan trọng đối với chẩn đoán ngữ nghĩa.

## Chính sách ổn định

Mã chẩn đoán nên được coi là một phần của giao diện công khai của SWC++.

Điều đó có nghĩa là:

- mã đã công bố không nên bị đổi tên tùy tiện
- ý nghĩa của chúng nên giữ ổn định theo thời gian
- tài liệu phải theo kịp định nghĩa mã
- test nên khóa các chẩn đoán mong đợi khi phù hợp

Người dùng nên có thể dựa vào mã chẩn đoán trong CI và trong tài liệu.

## Những mã cảnh báo đầu tiên

Dự án hiện đã có hai ứng viên cảnh báo đầu tiên rất tốt.

## `Wv001` - ưu tiên kiểu số nguyên chính xác

Phân loại:

- warning

Miền:

- biến hoặc cách dùng giá trị

Nhóm:

- `CheckType`

Ý định:

Cảnh báo khi chương trình dùng kiểu số nguyên như `int` trong các ngữ cảnh mà sự mơ hồ về độ rộng làm suy yếu tính di động hoặc độ rõ ràng của việc xác minh.

Ví dụ thông điệp:

```text
SWCpp warning[Wv001] CheckType: data type with unknown size: 'int'
--> src/main.cpp:5:17

Help: Please use int32_t
```


Lập luận:

- `int` là C++ hợp lệ, nhưng độ rộng của nó phụ thuộc triển khai
- kiểu số nguyên có độ rộng cố định thể hiện ý định mạnh hơn
- kiểu số nguyên có độ rộng cố định dễ dùng hơn trong suy luận định hướng an toàn

Hành vi kỳ vọng theo profile:

- cảnh báo trong `safe-core` giai đoạn đầu
- có thể thành lỗi trong các profile nghiêm ngặt hơn về sau

## `Wf001` - ưu tiên giá trị trả về có tên trong `main`

Phân loại:

- warning

Miền:

- cách dùng hàm

Nhóm:

- `MainReturn`

Ý định:

Cảnh báo khi `main` trả về trực tiếp literal như `0` hoặc `1` thay vì dùng `EXIT_SUCCESS` hoặc `EXIT_FAILURE`.

Ví dụ thông điệp:

```text
SWCpp warning[Wf001] MainReturn: prefer EXIT_SUCCESS or EXIT_FAILURE instead of raw integer literals in `main`
--> src/main.cpp:14:12

Help: Please use EXIT_SUCCESS or EXIT_FAILURE
```

Thông điệp tiếng Việt tương ứng:

```text
SWCpp warning[Wf001] MainReturn: nên dùng EXIT_SUCCESS hoặc EXIT_FAILURE thay cho literal số nguyên trực tiếp trong `main`
--> src/main.cpp:14:12

Help: Vui lòng dùng EXIT_SUCCESS hoặc EXIT_FAILURE
```

Lập luận:

- các mã thoát có tên thể hiện ý định rõ hơn
- mã nguồn dễ đọc và dễ audit hơn
- quy tắc này khuyến khích tính tường minh ở hành vi đầu ra của chương trình

Hành vi kỳ vọng theo profile:

- cảnh báo trong các profile giai đoạn đầu

## Các họ mã lỗi đầu tiên

Dự án cũng nên giữ chỗ trước cho các họ mã lỗi ngữ nghĩa cốt lõi.

Ví dụ:

- `Eb***` cho vi phạm quy tắc borrow
- `El***` cho vi phạm quy tắc lifetime
- `Ei***` cho vi phạm quy tắc invalidation
- `Ec***` cho xung đột mutation trên container

Việc đánh số chính xác có thể quyết định sau, nhưng cấu trúc họ mã nên được chốt sớm.

## Ví dụ chẩn đoán ngữ nghĩa

```text
SWCpp error[Eb072] BorrowChecking: cannot borrow `vec` as mutable because it is also borrowed as immutable
--> src/main.cpp:8:13
note: immutable borrow begins here
--> src/main.cpp:6:18
```

Ví dụ này cho thấy vì sao mã chẩn đoán, tên nhóm, và nhiều vị trí cùng lúc đều quan trọng.

## Chính sách phân bổ mã được gợi ý

Để không gian mã được tổ chức rõ ràng:

- dành `001-049` cho các cảnh báo về độ rõ ràng kiểu dữ liệu và style mang ý nghĩa an toàn
- dành `050-099` cho các xung đột ngữ nghĩa cốt lõi
- dành `100-149` cho việc áp chính sách profile
- dành `150-199` cho các cấu trúc ngôn ngữ chưa được hỗ trợ

Sơ đồ này vẫn có thể thay đổi, nhưng việc chia block từ sớm sẽ giảm xáo trộn về sau.

## Chính sách tài liệu hóa

Mỗi mã chẩn đoán đã công bố về sau nên có:

- mã
- tên
- mức độ nghiêm trọng
- hành vi theo profile
- điều kiện kích hoạt
- lý do tồn tại
- ví dụ
- cách sửa gợi ý nếu phù hợp

Nội dung này có thể nằm trong:

- tài liệu mô hình chẩn đoán chính
- một bảng tham chiếu chẩn đoán được sinh ra tự động
- hoặc các tài liệu riêng cho từng họ chẩn đoán sau này

## Những gì hệ chẩn đoán không nhằm làm

Hệ thống chẩn đoán không cố:

- bắt chước nguyên văn câu chữ của compiler
- tối đa hóa số lượng cảnh báo
- trở thành style linter tổng quát
- che giấu sự không chắc chắn bằng ngôn ngữ quá tự tin

Vai trò của nó hẹp hơn, nhưng quan trọng hơn:

Truyền đạt các quyết định an toàn của SWC++ một cách chính xác và nhất quán.

## Bước tiếp theo nên làm ngay

Sau tài liệu này, dự án nhiều khả năng nên tạo tiếp:

- một bảng hoặc tệp registry cho chẩn đoán
- danh sách đầu tiên các họ warning và error đã công bố
- các đầu ra mẫu cho `safe-core`

Như vậy phần triển khai và phần tài liệu sẽ có thể tiến hóa cùng nhau.
