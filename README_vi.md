# Safety Wrapper C++ (SWC / SWC++)

Safety Wrapper C++ là một semantic front-end định hướng an toàn cho C++.

Mục tiêu của dự án không phải là thay thế C++, và cũng không phải trở thành một static analyzer truyền thống chỉ đưa ra cảnh báo theo kiểu "đoán khả năng có lỗi". Mục tiêu là đặt một lớp xác minh mạnh ở phía trước trình biên dịch C++ hiện có, để các chương trình không an toàn bị chặn lại trước khi sinh mã.

Tóm tắt ý tưởng:

`Mã nguồn C++ -> SWC++ verifier/front-end -> compiler/backend C++ hiện có`

## Vì sao SWC++ tồn tại

C++ rất mạnh, nhưng đi kèm với đó là nhiều nhóm lỗi nguy hiểm:

- iterator hoặc reference không còn hợp lệ
- xung đột giữa aliasing và mutation
- vi phạm lifetime
- thay đổi container trong lúc đang lặp
- undefined behavior ẩn sau cú pháp hợp lệ

Các static analyzer truyền thống có ích, nhưng phần lớn chỉ hoạt động như công cụ hỗ trợ. Chúng báo rằng một mẫu nào đó "đáng nghi", chứ không định nghĩa một mô hình an toàn hoàn chỉnh cho chương trình.

SWC++ hướng tới một mức mạnh hơn: hiểu ngữ nghĩa chương trình đủ sâu để chứng minh hoặc bác bỏ các thuộc tính an toàn cụ thể.

## Không chỉ là một static analyzer khác

SWC++ được gọi là wrapper vì nó bao quanh quy trình C++ hiện có, thay vì tạo ra một ngôn ngữ sản xuất hoàn toàn tách biệt.

Tuy nhiên, ở mức kỹ thuật, lớp wrapper này phải sâu hơn rất nhiều so với linter hay static analyzer thông thường:

- phải tự phân tích cú pháp C++
- phải xây mô hình ngữ nghĩa riêng
- phải phân tích luồng điều khiển và quan hệ giữa các giá trị
- phải áp các quy tắc an toàn bổ sung trước khi compiler thông thường chạy

Nói cách khác, xét về sản phẩm thì SWC++ là wrapper, nhưng xét về kỹ thuật thì nó gần với một semantic front-end chuyên dụng.

## Ví dụ

Mã nguồn:

```cpp
#include <iostream>
#include <vector>

int main() {
    std::vector<int> vec { 11, 15, 20 };

    for (int x : vec) {
        if (x % 2 != 0) {
            vec.push_back(x);
        }

        std::cout << x << std::endl;
    }

    return 0;
}
```

Đầu ra SWC++ có thể là:

```text
swc++ src/main.cpp compiler=clang++

SWCpp error[Ev072] BorrowChecking: cannot borrow `vec` as mutable because it is also borrowed as immutable
--> src/main.cpp:8:13

SWCpp warning[Wv001] CheckType: data type with unknown size: 'int'
--> src/main.cpp:5:17

Help: Please use int32_t
```

Đây là tinh thần của dự án: không chỉ nói "mẫu này có vẻ nguy hiểm", mà nói rõ "chương trình này vi phạm một quy tắc trong mô hình an toàn".

## Ý tưởng cốt lõi

SWC++ phải xác minh tính an toàn dựa trên logic chương trình, chứ không chỉ dựa trên heuristic bề mặt.

Muốn làm được điều đó, dự án nhiều khả năng sẽ cần:

- lexer và parser riêng
- semantic analysis và name resolution
- suy luận kiểu dữ liệu
- phân tích chương trình dựa trên graph
- mô hình control flow
- quy tắc borrow và ownership
- lifetime và alias analysis
- quy tắc invalidation cho iterator và container
- một semantic interpreter nhỏ cho các phần khó của ngôn ngữ như:
  - template metaprogramming
  - mô hình hóa macro expansion
  - overload resolution
  - ADL

Dự án không nhất thiết phải sinh machine code, nhưng bắt buộc phải hiểu đủ ngôn ngữ để đưa ra các quyết định an toàn mạnh.

## Các nguyên tắc thiết kế

- Ưu tiên soundness hơn sự tiện lợi
- Ưu tiên verification hơn heuristic
- Không chứng minh được thì có thể từ chối
- Giữ tương thích với hệ sinh thái C++ khi có thể
- Tránh thay đổi ngôn ngữ nếu không thật sự cần thiết
- Xác định một tập con an toàn và có thể chứng minh được trước khi mở rộng ra toàn bộ C++

## "Wrapper" ở đây nghĩa là gì

SWC++ là wrapper ở mức workflow, không phải một lớp bọc mỏng ở mức triển khai.

Nó nên:

- nhận mã nguồn C++
- áp các quy tắc ngữ nghĩa và an toàn mạnh hơn
- chuyển những chương trình được chấp nhận cho compiler sẵn có như Clang hoặc GCC

Cách tiếp cận này giúp SWC++ bám vào hệ sinh thái hiện có, nhưng vẫn xây được một ranh giới tin cậy chặt chẽ hơn nhiều.

## Phạm vi ban đầu

Ở giai đoạn đầu, SWC++ không nên cố hỗ trợ toàn bộ C++.

Con đường thực tế hơn là:

1. xác định một tập con an toàn của C++ hiện đại
2. hình thức hóa các thuộc tính an toàn đầu tiên
3. triển khai semantic front-end cho tập con đó
4. từ chối rõ ràng các cấu trúc chưa hỗ trợ hoặc chưa chứng minh được
5. mở rộng phạm vi dần dần

## Những gì chưa phải mục tiêu giai đoạn đầu

- tương thích hoàn toàn với mọi compiler extension
- hỗ trợ đầy đủ mọi kiểu macro và template trick
- hỗ trợ hoàn hảo mọi idiom C++ cũ
- trở thành công cụ kiểm tra style hoặc formatter

## Hướng đi của dự án

Kho lưu trữ này bắt đầu như một dự án định hướng thiết kế trước.

Ưu tiên đầu tiên là viết ra rõ ràng:

- tầm nhìn của dự án
- mô hình an toàn
- các giả định nền tảng
- ranh giới của tập con C++ đầu tiên sẽ hỗ trợ

Phần triển khai nên đến sau khi mô hình đã đủ rõ.

## Trạng thái

Dự án hiện đang ở giai đoạn khái niệm và tài liệu hóa.

Hiện chưa có compiler front-end nào được triển khai.

## Tên gọi

- Tên đầy đủ: `Safety Wrapper C++`
- Tên ngắn: `SWC`, `SWC++`

## Sứ mệnh

Làm cho C++ an toàn hơn bằng xác minh ngữ nghĩa và các quy tắc an toàn có nền tảng toán học, mà không phải rời bỏ hệ sinh thái C++ hiện có.
