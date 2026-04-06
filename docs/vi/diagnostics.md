# Danh mục mã chẩn đoán của SWC++

Tài liệu này là danh mục đầu tiên của các mã chẩn đoán đã được công bố trong SWC++.

Nó bổ sung cho:

- `docs/error-model.md`
- `docs/safe-core.md`
- `docs/safety-model.md`

Mục đích của danh mục này là tạo ra một nơi tra cứu nhanh các mã chẩn đoán.

## Khuôn dạng danh mục

Mỗi mục nên bao gồm:

- mã
- mức độ nghiêm trọng
- nhóm chẩn đoán
- trạng thái
- mô tả ngắn
- help text điển hình

Ý nghĩa trạng thái:

- `published` = đã đủ ổn định để công bố công khai
- `reserved` = đã được giữ chỗ cho kế hoạch sau, nhưng chưa định nghĩa đầy đủ

## Các chẩn đoán đã công bố

## `Wv001`

- Severity: `warning`
- Group: `CheckType`
- Status: `published`
- Summary: Ưu tiên dùng kiểu số nguyên có độ rộng cố định như `int32_t` thay cho các kiểu có độ rộng mơ hồ như `int` trong mã nhạy cảm về an toàn.
- Typical help: `Please use int32_t`

## `Wf001`

- Severity: `warning`
- Group: `MainReturn`
- Status: `published`
- Summary: Ưu tiên dùng `EXIT_SUCCESS` và `EXIT_FAILURE` thay cho literal số nguyên thô trong `main`.
- Typical help: `Please use EXIT_SUCCESS or EXIT_FAILURE`

## Các mã được giữ chỗ

## `Eb001`

- Severity: `error`
- Group: `BorrowChecking`
- Status: `reserved`
- Summary: Mutable access xung đột với một borrow không tương thích đang hoạt động.

## `El001`

- Severity: `error`
- Group: `Lifetime`
- Status: `reserved`
- Summary: Một giá trị kiểu reference-like thoát ra ngoài lifetime của vùng nhớ nguồn.

## `Ei001`

- Severity: `error`
- Group: `Invalidation`
- Status: `reserved`
- Summary: Một handle, iterator, span, hoặc view bị dùng sau một thao tác invalidation đã được mô hình hóa.

## `Ec001`

- Severity: `error`
- Group: `ContainerMutation`
- Status: `reserved`
- Summary: Một container đã được mô hình hóa bị mutation trong lúc đang lặp hoặc trong khi còn một cách dùng phụ thuộc không tương thích.

## `Ux001`

- Severity: `unsupported`
- Group: `ExternalBoundary`
- Status: `reserved`
- Summary: Việc xác minh đi qua một external boundary hoặc trust boundary mà chưa có hợp đồng ngữ nghĩa đủ mạnh.

## `Um001`

- Severity: `unsupported`
- Group: `UnsupportedMacro`
- Status: `reserved`
- Summary: Hành vi macro nằm ngoài mô hình ngữ nghĩa hiện được hỗ trợ.

## `Um101`

- Severity: `unsupported`
- Group: `UnsupportedTemplate`
- Status: `reserved`
- Summary: Hành vi template nằm ngoài tập con hiện đang được xác minh.

## Ghi chú

- Các mã đã công bố nên giữ ổn định một khi implementation bắt đầu phát ra chúng.
- Các mã được giữ chỗ vẫn có thể tiến hóa, nhưng họ mã dự kiến của chúng nên giữ nhất quán.
- Tệp này nên phát triển cùng implementation, không nên trôi tách khỏi implementation.
