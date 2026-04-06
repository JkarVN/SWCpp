# Bản nháp cấu trúc dự án SWC++

Tài liệu này đề xuất cấu trúc kho lưu trữ ban đầu cho SWC++.

Mục tiêu là giữ tài liệu, logic của verifier, và tooling tương lai được tách bạch rõ ràng.

## Bố cục được gợi ý

```text
/
  README.md
  README_vi.md
  docs/
  src/
    driver/
    lexer/
    parser/
    ast/
    semantic/
    analysis/
    diagnostics/
    cli/
    library_contracts/
  tests/
    syntax/
    semantic/
    verification/
    diagnostics/
    e2e/
```

## Lý do

- `driver/` cho lớp điều phối bên ngoài
- `lexer/` và `parser/` cho front-end cú pháp
- `ast/` cho biểu diễn cú pháp
- `semantic/` cho binding và suy luận kiểu dữ liệu
- `analysis/` cho CFG và các đồ thị xác minh
- `diagnostics/` cho registry mã lỗi và định dạng đầu ra
- `library_contracts/` cho hành vi thư viện chuẩn đã được mô hình hóa
- `tests/` được tách theo từng lớp xác minh

## Chính sách

Cấu trúc kho lưu trữ nên củng cố kiến trúc:

- cú pháp không phải là ngữ nghĩa
- ngữ nghĩa không phải là chính sách quy tắc
- hợp đồng thư viện không phải là quy tắc của parser
- chẩn đoán không phải là phần bổ sung về sau
