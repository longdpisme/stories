# stories

Truyện viết cùng AI, từng tập một, qua hỏi đáp. Bản chữ viết trước. Audio và truyện tranh chuyển thể từ bản chữ.

**Lưu ý:** thư mục mỗi truyện có lời giải. Đừng mở `truth.md`, `clues.md`, `outline.md` nếu muốn tự đoán. [realm-takeover/outline.md](realm-takeover/outline.md) và [realm-takeover/characters.md](realm-takeover/characters.md) cũng lộ hết cốt truyện.

## Danh sách truyện

| Truyện | Thể loại | Đang ở đâu | Việc tiếp theo |
| --- | --- | --- | --- |
| [Bản tin năm giờ](five-am-bulletin/) | Trinh thám, 3 tập | Đủ 3 tập: [01.md](five-am-bulletin/episodes/01.md), [02.md](five-am-bulletin/episodes/02.md), [03.md](five-am-bulletin/episodes/03.md) | Chuyển thể audio |
| [Thâu tóm thiên hạ](realm-takeover/) | Tổng tài xuyên không, 3 tập | Đủ 3 tập: [01.md](realm-takeover/episodes/01.md), [02.md](realm-takeover/episodes/02.md), [03.md](realm-takeover/episodes/03.md) | Chuyển thể audio |

PR nào viết xong một hay nhiều tập thì sửa dòng của truyện đó trong bảng.

## Trong thư mục một truyện

| File | Nội dung |
| --- | --- |
| [characters.md](five-am-bulletin/characters.md) | Nhân vật, mẫu giọng kể |
| [setting.md](five-am-bulletin/setting.md) | Địa điểm, lịch truyện, không khí |
| [outline.md](five-am-bulletin/outline.md) | Dàn ý từng chương |
| [truth.md](five-am-bulletin/truth.md) | Lời giải, chỉ có ở truyện trinh thám |
| [clues.md](five-am-bulletin/clues.md) | Manh mối, chỉ có ở truyện trinh thám |
| `episodes/01.md` | Lời văn, mỗi tập một file |

## Viết một tập

1. An nói "viết tập N". AI đọc hồ sơ và dàn ý của truyện, hỏi An tối đa 5 câu.
2. AI mở PR nháp. An duyệt từng phần: goals, solution, plan, rồi lời văn.
3. An merge. Bước chi tiết: [AGENTS.md#build-a-feature](AGENTS.md#build-a-feature).

Mỗi tập dài 5.000 đến 6.500 tiếng, cho 25 đến 35 phút audio. Đếm bằng `wc -w <story>/episodes/01.md`.

## Thêm truyện mới

Nói với AI: "Tôi muốn viết truyện mới: ...". Truyện mới nằm ở thư mục riêng, thêm một dòng vào bảng trên. Không đụng tới file của truyện cũ. Nền chung của repo: [foundation.md](.specs/foundation.md).

## Bản quyền

Giữ mọi quyền. Repo mở để đọc, không cho phép dùng lại truyện khi chưa được đồng ý.
