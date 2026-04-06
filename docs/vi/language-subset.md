# Tập con ngôn ngữ ban đầu của SWC++

Tài liệu này mô tả tập con ngôn ngữ đầu tiên được kỳ vọng của SWC++.

Mục đích của tập con này không phải là phản chiếu toàn bộ C++. Mục đích của nó là xác định miền đầu tiên mà việc suy luận an toàn mạnh là thực tế.

## Nguyên tắc

Tập con ban đầu nên:

- nhỏ
- dễ hiểu
- có thể mô hình hóa về mặt ngữ nghĩa
- đủ hữu ích để chứng minh các quy tắc an toàn đầu tiên

## Được đưa vào sớm

- translation unit
- namespace
- hàm tự do
- biến cục bộ
- block scope
- `if` và `else`
- vòng lặp `for` và `while` đơn giản
- `for` theo kiểu range-based
- biểu thức cơ bản
- reference trong các trường hợp đã được mô hình hóa
- `const` trong các trường hợp đã được mô hình hóa
- `struct` và `class` đơn giản
- lời gọi hàm trực tiếp, rõ ràng

## Được đưa vào sau

- function overloading vượt ra ngoài tập con đơn giản ban đầu
- ngữ nghĩa class phong phú hơn
- template dạng giới hạn
- một phần hành vi `constexpr` được chọn
- các view và wrapper thư viện phong phú hơn

## Bị loại trừ ở giai đoạn đầu

- raw pointer arithmetic
- mã phụ thuộc nặng vào macro mà không có mô hình giới hạn
- template metaprogramming nâng cao
- inline assembly
- compiler-specific extension
- các mẫu alias động quá phức tạp không thể mô hình hóa sound

## Vì sao tập con này quan trọng

Nếu không có ranh giới tập con chặt chẽ, SWC++ rất dễ trôi thành một bộ phân tích mơ hồ, cố nhận xét mọi thứ nhưng không chứng minh đủ điều gì một cách nghiêm túc.

Tập con không phải là điểm yếu. Nó là nền móng của soundness.
