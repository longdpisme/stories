# Foundation

## Goals

Nơi An và AI cùng viết truyện qua hỏi đáp. Một repo, nhiều truyện. Bản chữ viết trước, truyện tranh và audio chuyển thể từ bản chữ.

### In scope

- Mỗi truyện là một dự án riêng: hồ sơ truyện, dàn ý, các tập.
- Truyện đầu tiên: tiểu thuyết trinh thám, xem [detective-outline.md](detective-outline.md).
- Mỗi tập hình thành qua hỏi đáp: AI hỏi, An chọn, AI viết, An duyệt.
- Mỗi tập đủ cho 25 đến 35 phút audio.

### Out of scope

- Vẽ truyện tranh, thu audio. Làm sau, từ bản chữ đã duyệt.
- Trang web hay ứng dụng để đọc truyện.

### Constraints

- Repo public: ai cũng đọc được dàn ý, kể cả lời giải. An chấp nhận.
- Không có giấy phép mở: người khác không được tự ý dùng lại truyện.
- Nhân vật và vụ án là hư cấu. Không dùng người thật, vụ án thật có thể nhận ra.

### Acceptance criteria

- [x] Khi thêm truyện mới, thì không phải sửa hay chuyển file của truyện cũ.
- [x] Khi một phiên AI mới chỉ đọc repo, thì nó nói đúng truyện nào đang ở tập mấy và việc tiếp theo là gì.
- [x] Khi cần chuyển thể một tập, thì ngoại hình nhân vật, bối cảnh và diễn biến đều tìm được trong thư mục của truyện đó.

### Open questions

- Độ dài mỗi tập: 5.000 đến 6.500 tiếng. Đo từ một phút giọng AI đọc mở đầu tập 1: khoảng 190 tiếng mỗi phút. Đổi giọng đọc hoặc tốc độ thì đo lại.

## Solution

### Approach

Mọi thứ là Markdown. Mỗi truyện một thư mục ở gốc repo, tên tiếng Anh:

```text
README.md              danh sách truyện, tập đang viết, việc tiếp theo
<story>/
  characters.md        nhân vật: ngoại hình, tính cách, bí mật, giọng nói
  setting.md           địa điểm, thời gian, không khí
  outline.md           dàn ý từng tập, từng chương
  episodes/01.md       lời văn, mỗi tập một file
```

- Truyện cần thêm file riêng thì thêm trong thư mục của nó. Trinh thám có thêm lời giải và bảng manh mối.
- Audio và truyện tranh sau này: thư mục con `audio/`, `comic/` trong cùng truyện, dùng chung hồ sơ.
- Mỗi tập là một feature, có spec riêng: AI hỏi, An chọn, AI viết, An duyệt. Mặc định mỗi tập một PR. An yêu cầu viết liền nhiều tập thì gộp một PR được.
- Đếm độ dài: `wc -w <story>/episodes/01.md`. Tiếng Việt viết rời từng tiếng, nên số từ là số tiếng.

### Decisions

- **Chung một repo.** Why: chung quy trình, tìm một chỗ. Rejected: mỗi truyện một repo, vì phải chép luật và đồng bộ nhiều nơi.
- **Bản chữ là gốc.** Why: sửa chữ rẻ hơn sửa tranh hay audio. Rejected: viết thẳng kịch bản audio, vì khó chuyển sang tranh.
