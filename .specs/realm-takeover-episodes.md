# Realm takeover, episodes 1 to 3

## Goals

Lời văn cả 3 tập của "Thâu tóm thiên hạ". Người nghe ở lại từ phút đầu, và muốn nghe tập sau.

### In scope

- 12 chương theo [outline.md](../realm-takeover/outline.md).
- Cài và giải D1 tới D5 đúng chương ghi trong [outline.md](../realm-takeover/outline.md).
- Đoạn mở tập 1: dùng nguyên đoạn mẫu trong [characters.md](../realm-takeover/characters.md).

### Out of scope

- Thu audio, chia vai đọc.
- Truyện tranh.

### Acceptance criteria

- [x] Khi đếm từng tập bằng `LC_ALL=C.UTF-8 wc -w realm-takeover/episodes/<tập>.md`, thì ra từ 5.000 đến 6.500.
- [x] Khi so câu đầu tiên của từng tập với câu mở trong dàn ý, thì giống nhau.
- [x] Khi đọc một chương bất kỳ, thì có hạn chót, một cảnh người khác sững sờ, một câu cảm nghĩ của "tôi", và một bước ngoặt cuối chương.
- [x] Khi đọc hết từng tập, thì gặp một lúc "tôi" tự hỏi vì sao mình được đổi vào đây, và câu trả lời khác tập trước.
- [x] Khi dò D1 tới D5, thì dấu hiệu nào cũng hiện và giải đúng chương ghi trong bảng.
- [x] Khi đọc cả 3 tập, thì không có từ địa phương, cảnh nóng, hay tả vết thương.

## Solution

### Approach

- Giọng kể: theo [detective-outline.md#narration](detective-outline.md#narration) và [realm-takeover-outline.md#approach](realm-takeover-outline.md#approach).
- Câu ngắn, thoại nhiều, để một giọng đọc vẫn phân biệt được người nói.
- Hài giảm dần từ tập 1 tới cuối tập 2, rồi trở lại từ cảnh đoàn xe gạo.
- Vật nhắc lại qua ba tập: câu "Ngươi ăn cơm chưa?", cái chậu cây, túi gạo nhỏ, vết chai ở gốc ngón cái, tiếng chuông xe lương. Người nghe nhớ bằng vật, không cần nhớ tên nước.
- A Đậu xuất hiện từ hội ăn mừng cuối tập 1, chưa nêu tên, để cuối tập 2 người nghe nhận ra.

### Decisions

- **Cả 3 tập một spec, một PR.** Why: An yêu cầu, ba tập nối liền nhau nên sửa một chỗ thấy ngay chỗ khác. Rejected: mỗi tập một PR.
- **Thừa Uyên nói rõ với người nghe là anh đã cầm bút định báo cho Bạch Nham.** Why: anh có lựa chọn thật, nên tội thật. Rejected: giấu tới cảnh tiệc, vì "tôi" không giấu người nghe.
- **Con số ở Bạch Nham: 260 người mất, 939 người được đổi về, A Đậu chạy thoát.** Why: có mất mát thật, mà vẫn còn người để cứu. Rejected: cứu được hết, vì lỗi sẽ thành nhẹ.
- **Người Bạch Nham không nói lời tha thứ.** Why: tha hay không là quyền của họ. Rejected: cả trấn tha cho vua, vì quá dễ.
