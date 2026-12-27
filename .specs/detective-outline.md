# Detective outline

## Goals

Hồ sơ và dàn ý cho tiểu thuyết trinh thám đầu tiên. Chốt lời giải trước khi viết, để manh mối trong 10 tập không mâu thuẫn. Lời văn từng tập nằm ở các PR sau, mỗi tập một PR.

### In scope

- Bối cảnh: một thị trấn hư cấu ở Việt Nam, thời nay.
- Người phá án: không phải công an, bị kéo vào vụ án vì lý do riêng.
- Kiểu truyện: đánh đố công bằng, người đọc có đủ manh mối để tự đoán. Không khí u ám, ít máu me.
- Một vụ án lớn, 10 tập. Mỗi tập 2 đến 3 chương, 4.000 đến 5.500 tiếng, kết bằng một nút thắt.
- Lời giải: hung thủ, động cơ, cách gây án, dòng thời gian thật.
- Hồ sơ nhân vật: ngoại hình, tính cách, bí mật, giọng nói.
- Bảng manh mối: thật hay đánh lạc hướng, xuất hiện ở tập nào, giải ở tập nào.
- Dàn ý từng chương của cả 10 tập.

### Out of scope

- Lời văn của các tập.
- Kịch bản audio, kịch bản truyện tranh.
- Phần 2 của truyện.

### Acceptance criteria

- [x] Khi đọc dàn ý tới hết tập 9, thì mọi manh mối cần để suy ra hung thủ đã xuất hiện.
- [x] Khi dò từng dòng trong bảng manh mối, thì manh mối nào cũng có tập xuất hiện và tập giải.
- [x] Khi so dòng thời gian thật với lời khai của từng nhân vật, thì chỗ lệch nào cũng có lý do ghi sẵn.
- [x] Khi xem dàn ý một tập bất kỳ, thì tập đó có 2 đến 3 chương, và tập 1 đến 9 kết bằng một nút thắt.
- [x] Khi đọc câu mở và chương đầu của một tập bất kỳ, thì có ngay nguy hiểm, xung đột hoặc câu hỏi. Không mở bằng tả cảnh hay hồi tưởng.
- [x] Khi đọc phần người phá án, thì lý do riêng và cách người đó có được thông tin mà không cần quyền công an đều rõ.

## Solution

Phần này lộ toàn bộ lời giải.

### Approach

Tên tạm: **Bản tin năm giờ**. Thư mục `five-am-bulletin/`. Truyện kéo dài 12 ngày, kết đúng ngày kỷ niệm 20 năm phố cũ chìm.

#### Narration

Hạ tự kể, xưng "tôi", như truyện audio trên TikTok:

- Kịch tính ngay từ đầu, để người nghe không lướt qua:
  - Câu đầu tiên: nguy hiểm, cáo buộc hoặc điều vô lý.
  - 30 giây đầu, khoảng 80 tiếng: rõ ai gặp nguy, mất gì, và một câu hỏi chưa có lời đáp.
  - 3 phút đầu: đang ở giữa một cuộc đối đầu. Lai lịch, phong cảnh, ký ức kể sau, xen vào hành động.
- Mỗi chương kết bằng một bước ngoặt nhỏ. Tập kết bằng nút thắt lớn.
- Câu mở không lộ điều Hạ chưa biết ở tập trước.
- Câu ngắn, giọng nói chuyện, nghe một lần là hiểu.
- Tiếng phổ thông, cả lời kể lẫn lời thoại. Không dùng từ địa phương.
- Lời thoại nhiều. Nghe là biết ai đang nói, không cần nhìn chữ.
- "Tôi" chỉ kể điều mình thấy, nghe, nghĩ lúc đó. Việc xảy ra khi Hạ vắng mặt: qua lời người khác hoặc suy luận.
- "Tôi" không giấu người nghe manh mối nào. Ngoại lệ duy nhất: cuối tập 9 Hạ biết hung thủ, tên để sang tập 10.

#### Characters

| Nhân vật | Vai trò | Điều giấu |
| --- | --- | --- |
| Hạ, 34 | Phục chế băng ghi âm. Bỏ quê từ trẻ, giận mẹ bỏ nhà đi | Cũng từng nghi cha mình, và giấu Quân điều đó |
| Ông Lâm, 66 | Cha Hạ, thợ điện, giữ chìa khóa phòng phát thanh, lắp bộ hẹn giờ. Nghi phạm số một | Đêm án mạng chèo thuyền ra chỗ nhà cũ. Không khai, vì phải nhận là mình nghi vợ chưa từng rời phố cũ |
| Bà Miên, mất năm 38 | Mẹ Hạ, y tá. Cả thị trấn tin bà bỏ chồng con | Người kẹt lại trong phố cũ |
| Ông Thuần, 68 | Nạn nhân, đọc loa phát thanh. Mới lắp răng giả năm ngoái, từ đó đọc chữ "s" có tiếng gió | 20 năm biết mà không nói |
| Bác sĩ Khải, 62 | Hung thủ. Trưởng trạm y tế, ai cũng quý, giúp Hạ từ đầu | Ký giấy "đã sơ tán hết" khi biết bà Miên còn quay lại |
| Trung úy Quân, 35 | Công an, bạn học của Hạ | Không giấu, nhưng nói rõ điều gì mình không được kể |
| Ông Vinh, 50 | Chủ dự án du lịch, muốn lấy đất phòng phát thanh | Tối đó gặp ông Thuần để ép bán |
| Nghĩa, 28 | Cháu ông Thuần, đang nợ | Lén bán băng cũ của chú, trong đó có băng tới tay Khải |

#### Truth

20 năm trước, bà Miên quay lại phố cũ tìm một đứa bé, nhờ Khải chờ mình rồi hãy ký. Đứa bé đã ra từ trước. Khải sợ trễ hạn đóng đập nên vẫn ký. Ông Thuần đọc lên loa là đã sơ tán hết, chiều đó mới biết sự thật. Khải viết thư giả nét chữ bà Miên, nói bà bỏ đi.

| Lúc | Việc thật |
| --- | --- |
| Một tuần trước án mạng | Ông Thuần báo Khải: ngày kỷ niệm sẽ nói hết trên loa. Khải ghép bản tin giả từ băng cũ |
| 21:00 | Vinh gặp ông Thuần, cãi nhau, ra về |
| 23:00 | Khải mời ông Thuần uống trà có thuốc ngủ ở bến thuyền, rồi đẩy xuống hồ |
| 23:40 | Khải dùng chìa khóa của ông Thuần, đặt băng giả vào máy có sẵn bộ hẹn giờ, khóa cửa |
| 22:30 đến 01:00 | Ông Lâm chèo thuyền ngoài hồ, một mình |
| 02:00 | Mưa lớn. Khải không lường trước |
| 04:30 đến 06:45 | Khải khám bệnh ở trạm, nhiều người thấy |
| 05:00 | Loa phát bản tin giả |
| 06:40 | Người đánh cá thấy xác |
| 07:15 | Khải theo cán bộ vào phòng phát thanh, lấy cớ tìm thuốc của ông Thuần, đổi lại băng |

Pháp y chỉ nói được là chết từ 22 giờ tới 6 giờ sáng. Chính bản tin 5 giờ làm mọi người tin ông còn sống sau 5 giờ.

#### Clues

| Manh mối | Chỉ ra | Hiện | Giải |
| --- | --- | --- | --- |
| Mưa lớn mà ông Thuần đọc "rõ từng chữ", không có tiếng mưa trên mái tôn | Bản tin không đọc trực tiếp | 1 | 3 |
| Răng giả làm chữ "s" có tiếng gió, bản tin thì không | Giọng thu từ hơn một năm trước | 1 | 5 |
| Bản tin gọi tên khu phố đã đổi từ năm ngoái | Băng cũ cắt ghép | 2 | 4 |
| Chìa khóa của ông Thuần không có trên xác | Có người vào phòng phát thanh ban đêm | 2 | 6 |
| Khải vào phòng phát thanh lúc 07:15 | Người đổi băng | 2 | 9 |
| Khải thu mục sức khỏe cho loa, biết cắt ghép tiếng | Có kỹ năng | 3 | 9 |
| Nghĩa bán băng cũ cho người giấu tên | Hung thủ có giọng ông Thuần | 5 | 9 |
| Thư bà Miên để lại, ông Lâm còn giữ | So với chữ trên giấy sơ tán: cùng một người viết | 4 | 9 |
| Băng thú nhận của ông Thuần, nhắc "người đã ký tên", không nêu tên | Động cơ | 8 | 9 |
| Đánh lạc hướng: bộ hẹn giờ do ông Lâm lắp | Tưởng là ông Lâm | 1 | 6 |
| Đánh lạc hướng: ông Vinh cãi nhau với nạn nhân | Tưởng là vì đất | 3 | 7 |

"Hiện" và "Giải" là số tập. Tập 9 người đọc đủ dữ kiện. Lời giải nói ra ở tập 10. Hạ có tin nhờ nghề nghe băng, đồ của cha, băng cũ, và người trong thị trấn. Bản ghi tiếng loa sáng đó: tin nhắn thoại của bà bán xôi. Quân nhận chứng cứ, không tiết lộ hồ sơ.

#### Episodes

| Tập | Nội dung | Nút thắt cuối tập |
| --- | --- | --- |
| 1 | Hạ về Bến Sương. Cha bị nghi. Ai cũng nghe ông Thuần đọc lúc 5 giờ | Cha nói dối về đêm đó |
| 2 | Hạ vào phòng phát thanh. Khải giúp đỡ | Bản tin gọi tên một khu phố không còn |
| 3 | Hạ có tin nhắn thoại của bà bán xôi, nghe kỹ tiếng loa | Không có tiếng mưa: lúc 5 giờ không ai đọc cả |
| 4 | Tìm chỗ cắt ghép. Cha đưa lá thư của mẹ | Ông Thuần từng muốn nói với Hạ về mẹ cô |
| 5 | Nghĩa thú nhận bán băng. Giọng trong bản tin là giọng trước khi lắp răng | Có người lục nhà Hạ, lấy bản ghi |
| 6 | Tính lại giờ chết là ban đêm. Cha càng bị nghi, vì đêm đó không ai thấy ông | Cha nhận đã ở trên hồ đêm đó |
| 7 | Ông Vinh được loại trừ. Cha kể về nhà cũ | Mẹ có thể chưa từng rời phố cũ |
| 8 | Tìm thấy băng thú nhận ông Thuần giấu trong kho băng | "Người đã ký tên vẫn sống giữa chúng ta" |
| 9 | Đối chiếu giấy sơ tán, lá thư, ai cần chứng cứ lúc 5 giờ | Hạ biết là ai, và người đó đang gõ cửa |
| 10 | Hạ giải toàn bộ vụ án với Khải, Quân có mặt. 5 giờ sáng ngày kỷ niệm, Khải tự đọc sự thật lên loa | Kết: loa im, Hạ nghe tiếng mưa trên mái tôn |

#### Files

- `characters.md`, `setting.md`, `outline.md`: như [foundation.md#solution](foundation.md#solution).
- `truth.md`: lời giải, dòng thời gian thật, lời khai của từng người và lý do lệch.
- `clues.md`: bảng manh mối đầy đủ, ghi tới số chương.

### Decisions

- **Ngôi thứ nhất, Hạ kể.** Why: An chọn, gần gũi như truyện audio trên TikTok, một giọng đọc là đủ. Rejected: ngôi thứ ba, vì xa người nghe hơn.
- **Hung thủ dùng giọng thu sẵn làm chứng cứ ngoại phạm.** Why: manh mối nằm trong âm thanh, hợp audio và nghề của Hạ. Rejected: mật thất, vì cần sơ đồ, khó theo khi nghe.
- **Người kẹt lại là mẹ Hạ.** Why: vụ án và chuyện nhà thành một, Hạ có lý do đi tới cùng. Rejected: một người lạ, vì hồi kết nhẹ đi.
- **Băng thú nhận không nêu tên hung thủ.** Why: Hạ và người đọc phải tự suy ra. Rejected: nêu tên, vì phá luật đánh đố công bằng.
- **Khải tự đọc sự thật lên loa.** Why: khép lại bằng chính chiếc loa đã nói dối hai lần. Rejected: rượt đuổi hoặc lừa ghi âm, vì quen thuộc.
