# Hợp đồng thư viện của SWC++

Tài liệu này mô tả vai trò của các hợp đồng ngữ nghĩa thư viện trong SWC++.

Việc hỗ trợ thư viện chuẩn trong SWC++ không chỉ là biết API. Nó là tri thức ngữ nghĩa bắt buộc để việc xác minh trở nên có cơ sở.

## Mục đích

Các hợp đồng thư viện nên cho verifier biết:

- thao tác nào sinh borrow
- thao tác nào sinh mutation
- thao tác nào gây invalidation
- thao tác nào trả về giá trị sở hữu
- thao tác nào trả về thực thể reference-like

## Các kiểu ưu tiên sớm

- `std::vector`
- `std::array`
- `std::span`
- `std::string`
- smart pointer

## Ví dụ: `std::vector`

Đối với `std::vector`, về sau SWC++ cần mô hình hóa:

- việc lặp như một trạng thái phụ thuộc đang hoạt động
- `push_back` như một thao tác mutation
- `reserve` như một thao tác có thể gây invalidation
- quy tắc ổn định của iterator và reference
- các reference trả về như những thực thể reference-like

Nếu không có hợp đồng này, ví dụ mutation-trong-lúc-lặp khởi đầu của dự án sẽ không thể được xác minh một cách sound.

## Các trường của hợp đồng

Mỗi hợp đồng thư viện về sau nên định nghĩa:

- các thao tác được hỗ trợ
- hiệu ứng borrow
- hiệu ứng mutation
- hiệu ứng invalidation
- hiệu ứng ownership
- các giả định về trust

## Chính sách

Nếu một hành vi thư viện chưa được mô hình hóa, SWC++ không nên âm thầm tuyên bố mức bảo đảm an toàn mạnh tương đương cho nó.
