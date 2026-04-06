# Bản nháp CLI của SWC++

Tài liệu này phác thảo giao diện dòng lệnh ban đầu của SWC++.

CLI nên khiến SWC++ có cảm giác như một cổng xác minh được đặt trước một compiler hiện có.

## Dạng lệnh cốt lõi

Ví dụ:

```text
swc++ src/main.cpp --compiler clang++
```

Dạng mở rộng có thể là:

```text
swc++ src/main.cpp --profile safe-core --compiler clang++
```

## Mục tiêu ban đầu

- chạy đơn giản trên một tệp
- chọn profile một cách tường minh
- chọn compiler một cách tường minh
- chẩn đoán dễ đọc

## Các tùy chọn được gợi ý

- `--profile <name>`
- `--compiler <path-or-name>`
- `--emit-json`
- `--no-forward`
- `--project <path>`

## Hành vi kỳ vọng

- nếu xác minh thất bại, SWC++ phát ra chẩn đoán và không chuyển tiếp sang bước biên dịch
- nếu xác minh thành công, SWC++ có thể chuyển tiếp sang compiler đã cấu hình
- nếu gặp cấu trúc chưa được hỗ trợ, SWC++ phải nói rõ điều đó

## Ví dụ đầu ra

```text
SWCpp warning[Wv001] CheckType: data type with unknown size: 'int'
--> src/main.cpp:5:17

Help: Please use int32_t
```

CLI này có thể mở rộng về sau, nhưng trọng tâm của nó nên luôn là verification trước tiên.
