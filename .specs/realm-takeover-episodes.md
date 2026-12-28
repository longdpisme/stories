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
- [x] Khi mở từng chương ghi ở cột "Hiện" và "Giải" của [bảng dấu hiệu](../realm-takeover/outline.md#dấu-hiệu-về-công-chúa), thì thấy đúng dấu hiệu đó trong lời văn.
- [x] Khi chạy [lệnh dò từ địa phương](#dò-từ-địa-phương), thì không ra dòng nào.
- [x] Khi đọc cả 3 tập, thì không có cảnh nóng. Không tả máu, vết thương hở hay lúc một người chết. Sẹo cũ, tai cụt, mắt băng thì được.

## Solution

### Approach

- Giọng kể: theo [detective-outline.md#narration](detective-outline.md#narration) và [realm-takeover-outline.md#approach](realm-takeover-outline.md#approach).
- Câu ngắn, thoại nhiều, để một giọng đọc vẫn phân biệt được người nói.
- Hài giảm dần từ tập 1 tới cuối tập 2, rồi trở lại từ cảnh đoàn xe gạo.
- Vật nhắc lại qua ba tập: câu "Ngươi ăn cơm chưa?", cái chậu cây, túi gạo nhỏ, vết chai ở gốc ngón cái, tiếng chuông xe lương. Người nghe nhớ bằng vật, không cần nhớ tên nước.
- Đứa bé làm đổ cháo ở hội cuối chương 1.4 là A Đậu, chưa nêu tên. Tới 2.4 em xưng tên, Thừa Uyên nhận ra em.
- [README.md](../README.md): dòng của truyện trỏ tới cả 3 tập, việc tiếp theo là audio.

#### Dò từ địa phương

Chạy ở gốc repo. Danh sách gồm các từ miền Nam, miền Trung hay lọt vào nhất, không phải mọi từ địa phương. Không có "hông", "má", "ảnh", "mô", "tê", vì chúng còn có nghĩa phổ thông:

```sh
LC_ALL=C.UTF-8 grep -nwiE '(hổng|hỏng phải|nè|nghen|tui|tụi|ổng|vầy|zậy|dzậy|mắc cười|xài|bự|heo|mền|chén cơm|muỗng|trễ|mần|răng rứa|rứa|chừ|bển|trển|hồi nãy|bữa nay|kiếm chuyện|dô|quẹo|lẹ)' realm-takeover/episodes/*.md
```

### Decisions

- **Hạn chót 3.1 trong dàn ý đổi từ mười ngày thành nửa tháng.** Why: đi tới Bạch Nham, làm con tin ba ngày, đi tiếp sáu ngày, mười ngày không đủ. Rejected: rút ngắn đường đi, vì đoàn xe gạo không kịp tới.
- **Đứa bé làm đổ cháo ở 1.4 là A Đậu, thêm vào dàn ý.** Why: người nghe đã gặp em trước, nên tin về Bạch Nham ở 2.4 đau hơn. Rejected: để em xuất hiện lần đầu ở 2.4.
- **Hai chỗ sửa dàn ý trên nằm trong PR này.** Why: An đã duyệt, và lời văn cần khớp [outline.md](../realm-takeover/outline.md) ngay. Rejected: tách PR riêng, vì `main` sẽ có lúc dàn ý lệch lời văn.
- **Cả 3 tập một spec, một PR.** Why: An yêu cầu, ba tập nối liền nhau nên sửa một chỗ thấy ngay chỗ khác. Giá phải trả: diff dài, khó review, một tập sai thì cả ba chờ. Rejected: mỗi tập một PR.
- **Thừa Uyên nói rõ với người nghe là anh đã cầm bút định báo cho Bạch Nham.** Why: anh có lựa chọn thật, nên tội thật. Rejected: giấu tới cảnh tiệc, vì "tôi" không giấu người nghe.
- **Con số ở Bạch Nham: 260 người mất, 939 người được đổi về, A Đậu chạy thoát.** Why: có mất mát thật, mà vẫn còn người để cứu. Rejected: cứu được hết, vì lỗi sẽ thành nhẹ.
- **Người Bạch Nham không nói lời tha thứ.** Why: tha hay không là quyền của họ. Rejected: cả trấn tha cho vua, vì quá dễ.
