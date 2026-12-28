# Realm takeover outline

## Goals

Hồ sơ và dàn ý cho truyện thứ hai, thể loại tổng tài xuyên không. Tên tạm: **Thâu tóm thiên hạ**. Một tổng tài thời nay tỉnh dậy ở thời cổ đại, thống nhất thiên hạ và cưới được công chúa. Viết để nghe trước, vẽ truyện tranh sau.

### In scope

- 3 tập, tổng khoảng 90 phút audio. Mỗi tập 3 đến 4 chương, 5.000 đến 6.500 tiếng.
- Kịch tính ngay phút đầu, để người nghe ở lại. Luật mở đầu: như [detective-outline.md#narration](detective-outline.md#narration).
- Người kể: tổng tài, ngôi thứ nhất, xưng "tôi". Tiếng phổ thông.
- Giọng truyện: hài hước, căng, có tình cảm. Hài tới từ đầu óc thương trường đặt vào triều đình.
- Bối cảnh: các nước cổ đại hư cấu. Không dùng triều đại, nhân vật lịch sử thật.
- Thống nhất thiên hạ bằng mưu, thương lượng, lương thực, đường sá. Có trận đánh, ít máu.
- Công chúa: đối thủ ngang tài, có mục tiêu riêng. Tự chọn yêu, không phải phần thưởng.
- Hồ sơ nhân vật: ngoại hình đủ rõ để sau này vẽ nhất quán, tính cách, bí mật, giọng nói.
- Bối cảnh: các nước, địa điểm, lịch truyện.
- Dàn ý từng chương của cả 3 tập, có câu mở của từng tập.
- Đoạn mở mẫu của tập 1, khoảng 190 tiếng, tức một phút audio.

### Out of scope

- Lời văn của các tập: mỗi tập một spec, một PR, sau khi dàn ý được duyệt.
- Thu audio.
- Kịch bản và tranh của bản truyện tranh: làm sau khi xong 3 tập.
- Cảnh nóng, tả máu me.
- Phần 2 của truyện.

### Acceptance criteria

- [ ] Khi đọc câu mở của từng tập trong dàn ý, thì có ngay nguy hiểm, xung đột hoặc điều vô lý. Không mở bằng tả cảnh hay hồi tưởng.
- [ ] Khi đọc đoạn mở mẫu của tập 1, thì đã rõ tổng tài đang ở đâu, sắp mất gì, còn bao lâu.
- [ ] Khi xem dàn ý một tập bất kỳ, thì tập đó có 3 đến 4 chương, chương nào cũng kết bằng một bước ngoặt. Tập 1, 2 kết bằng một nút thắt lớn.
- [ ] Khi đọc hết dàn ý, thì thiên hạ đã thống nhất, công chúa tự nói lời đồng ý, và có cảnh cưới.
- [ ] Khi dò từng nước được thu phục, thì có ghi cách làm, cái giá phải trả, và vì sao người thời đó làm được.
- [ ] Khi xem dàn ý một chương bất kỳ, thì có ghi cảnh tổng tài khiến người khác sững sờ, và cảm nghĩ của anh lúc đó.
- [ ] Khi bỏ tổng tài ra khỏi dàn ý, thì công chúa vẫn có mục tiêu và ít nhất một quyết định đổi hướng truyện.
- [ ] Khi đọc hồ sơ một nhân vật chính, thì đủ mặt, tóc, dáng, trang phục và một dấu hiệu riêng để họa sĩ vẽ lại giống nhau.
- [ ] Khi tìm tên nước, tên người trong hồ sơ, thì không trùng triều đại hay nhân vật lịch sử thật. Cách dò: tra từng tên trên Wikipedia tiếng Việt, ghi kết quả vào `setting.md`.

## Solution

Phần này lộ toàn bộ truyện.

### Approach

Thư mục `realm-takeover/`. Luật kể và luật mở đầu: [detective-outline.md#narration](detective-outline.md#narration). Riêng truyện này:

- "Tôi" kể đúng điều mình biết lúc đó. Dấu hiệu về công chúa vẫn kể ra, nhưng "tôi" hiểu sai.
- Hài: "tôi" gọi tên việc triều đình bằng từ thương trường, người xưa hiểu theo nghĩa đen. Không cười trên cái chết của dân.
- Mỗi chương có một hạn chót đang đếm ngược.
- Mỗi chương có ít nhất một cảnh "sao người này giỏi vậy": "tôi" gỡ một thế bí bằng nghề thời nay, người xung quanh sững sờ, nói ra lời hoặc đổi thái độ. Người nghe hiểu cách gỡ trước khi cảnh kết thúc.
- Mỗi chương có một hai câu cảm nghĩ thật của "tôi", chen ngắn giữa hành động: bất ngờ vì mình làm được, sợ mà phải giả bình tĩnh, nhớ thời nay. Mẫu: "Ba trăm người nhìn tôi như nhìn thần tiên. Thật ra tay tôi đang run. Tôi cũng không ngờ là nó hiệu quả."
- Cảm nghĩ đổi theo truyện: tập 1 bất ngờ và đắc ý, tập 2 quen được tung hô nên chủ quan, tập 3 biết sợ sai.
- Mỗi tập có một hai lúc lặng, "tôi" tự hỏi: sao lại là mình, sao lại đổi vào người này. Câu trả lời đổi dần:
  - Tập 1: "Cả tuổi trẻ tôi đã chịu khổ. Chắc giờ ông trời trả công, cho tôi hưởng ở thời này."
  - Tập 2: coi thành quả là thứ mình đáng được hưởng. Chính ý nghĩ đó dẫn tới Đá Trắng.
  - Tập 3: hiểu ra đây không phải phần thưởng, mà là cơ hội làm lại.
- "Tôi" không biết chế súng, thuốc nổ. Chỉ có bốn món: đọc hợp đồng, sổ sách, kho vận, mặc cả.

#### Core idea

Ở thời nay, Nguyên ép Vi bán công ty vận tải của cha cô, để cắt 1.200 người. Điều bảy trong hợp đồng giấu chuyện cắt người đó. Trong phòng họp chỉ có hai người. Cả hai cùng ngất đi khi bút vừa chạm giấy.

Nguyên tỉnh dậy trong thân xác một ông vua sắp mất nước. Vi tới trước anh ba năm, trong thân xác công chúa nước mạnh nhất. Anh không biết cô là ai. Cô nhận ra anh từ ngày đầu, nhờ điều bảy: trước khi ngất, cô thấy anh ngã xuống cùng lúc, nên ngờ anh cũng sẽ tới. Suốt ba năm, hiệp ước nào cô cũng giấu một cái bẫy ở đúng điều bảy, như anh từng làm với cô: bên nhận đất nhận luôn nợ. Vừa để chặn anh trai thâu tóm nước nhỏ, vừa để thử. Vua Nhạn bật cười đúng chỗ đó, rồi nói y hệt lời Nguyên: "Chưa đọc hết thì chưa ký."

Chén rượu độc và vua thật:

- Vua Nhạn thật tự uống thuốc độc đêm trước lễ ký, vì không chịu nổi việc bán nước. Tiểu Phúc thấy chén cạn, sáng ra thấy vua mở mắt, nên biết đã đổi người.
- Chén rượu xanh ở lễ ký là lệnh của Huyền Liệt: vua Nhạn đóng ấn xong thì phải chết. Công chúa mang chén tới, nhưng đã lén đổi thành rượu thuốc vô hại, vì không muốn giết ai.

Chủ đề: thâu tóm được thiên hạ thì dễ, giữ được từng người trong đó mới khó.

#### Characters

| Nhân vật | Vai trò | Điều giấu |
| --- | --- | --- |
| Vũ Gia Nguyên, 33 | Người kể. Tổng tài tập đoàn kho vận, chuyên thâu tóm. Nhà nghèo, mười sáu tuổi bốc vác ở kho hàng, đi lên bằng khổ cực. Ở cổ đại là vua nước Nhạn | Không phải vua thật. Vua thật đã uống thuốc độc đêm trước |
| Công chúa Chiêu Dao, 27 | Công chúa nước Huyền, lo việc hiệp ước. Muốn chặn cuộc chiến của anh trai, giữ mạng dân hai bên | Là Lê Tường Vi, bà chủ công ty Ánh Dương |
| Tiểu Phúc, 17 | Thái giám giữ sổ, tính nhẩm rất nhanh, hiểu mọi câu theo nghĩa đen. Thành cánh tay phải của Nguyên | Biết vua đã đổi người từ ngày đầu, và chọn ở lại |
| Thiết Lan, 38 | Nữ tướng nước Nhạn, nói thẳng, cụt một tai | Quê ở trấn Đá Trắng |
| Đỗ Khiêm, 60 | Thừa tướng nước Nhạn, nhã nhặn | Bán tin cho Huyền Liệt. Tin rằng hàng sớm thì dân đỡ chết |
| Huyền Liệt, 35 | Thái tử nước Huyền, giỏi đánh trận. Đối thủ chính | Kho lương đã cạn, phải đánh để nuôi quân |

Mỗi người phụ kết ở đâu:

- **Tiểu Phúc:** tập 3, trước trận cuối, nói ra mình biết từ ngày đầu và vì sao ở lại: "Vua trước chưa từng hỏi nô tài ăn cơm chưa." Cuối truyện giữ sổ cho cả thiên hạ.
- **Thiết Lan:** cuối tập 2 biết chuyện Đá Trắng, trả kiếm, bỏ đi. Tập 3 đi cùng Nguyên cứu người, không nói tha thứ. Cuối truyện nhận giữ điều bảy mới: vua bỏ dân thì bà là người phế vua.
- **Đỗ Khiêm:** tập 1 lộ là kẻ đốt đoàn xe, bị cách chức và giam, Nguyên không giết. Tập 3 ông giao thư của Huyền Liệt, nhờ đó Nguyên biết quân Huyền sắp hết gạo. Cuối truyện về quê, sống bằng nghề dạy học.
- **Huyền Liệt:** thua ở tập 3, mất quyền cầm quân, bị giữ ở nước Huyền. Không bị giết.

#### Timeline

| Lúc | Việc |
| --- | --- |
| Cuối hè, năm thứ nhất | Tập 1: mười lăm ngày. Sa, Mộc, Thạch hoãn nợ một năm |
| Thu | Tập 2: đính hôn. Bình gặt lúa, đầy kho chung |
| Đông | Tập 2: Nguyên làm con tin ở Sa |
| Đầu xuân, năm thứ hai | Tập 2: dịch ở Mộc, trận Thạch, mất Đá Trắng |
| Cuối xuân, mùa giáp hạt | Tập 3: nối ngay sau tập 2. Cứu Đá Trắng, trận cuối |
| Cuối hè | Tập 3: đăng cơ, đám cưới. Đúng ngày hết hạn hoãn nợ, nợ các nước được xóa trong hợp đồng chung |

#### Seven states

| Nước | Có gì | Về với Nguyên bằng cách nào | Cái giá | Vì sao thời đó làm được |
| --- | --- | --- | --- | --- |
| Nhạn | Ngã ba đường, nợ ngập đầu | Nước của Nguyên | Mất ngai nếu trễ nợ | Nước khởi đầu, không phải thu phục |
| Lam | Muối, cảng sông | Đổi nợ lấy phần thuế đường | Mười năm chia nửa thuế đường | Chủ nợ thà có phần còn hơn mất trắng |
| Bình | Lúa gạo | Cam kết mua lúa mùa sau, xây kho chung | Cầm cố vương miện | Lúa được mùa thối ngoài đồng vì thiếu kho, thiếu xe |
| Sa | Ngựa, đồng cỏ | Đổi lương mùa đông lấy ngựa | Nguyên ở lại làm con tin qua mùa tuyết | Mùa tuyết nào cũng chết đói, xưa nay phải đi cướp |
| Mộc | Gỗ, cây thuốc | Dập dịch: cách ly, đun nước, phát thuốc theo sổ | Nguyên bệnh nặng, để lỡ tin báo từ Đá Trắng | Có sẵn thầy thuốc, chỉ thiếu người chia việc |
| Thạch | Đồng, sắt | Bị vây, xin nhập liên minh để được cứu | Nguyên bỏ trấn Đá Trắng làm mồi | Liên minh giữ đường lương |
| Huyền | Quân mạnh nhất | Quân bỏ gươm vì đói, công chúa đóng cổng với quân, mở cổng cho gạo | Nguyên bỏ quyền làm chủ, ký luật ràng buộc chính mình | Quân Huyền ăn muối Lam, gạo Bình |

#### Clue trail

Người nghe có thể đoán ra công chúa trước Nguyên.

| Dấu hiệu | Hiện | Giải |
| --- | --- | --- |
| Hiệp ước có chữ ký nháy ở từng trang, như hợp đồng thời nay | Tập 1 | Tập 2 |
| Điều bảy: bên nhận đất nhận luôn mọi món nợ. Cô cài câu này vào mọi hiệp ước suốt ba năm, chờ một người biết cười | Tập 1 | Tập 3 |
| Cô gõ bút ba nhịp khi bắt được lỗi của đối phương. Cảnh phòng họp có đúng ba nhịp đó | Tập 1 | Tập 2 |
| Cô hắt chén rượu độc vào chậu cây. Cây lại xanh tốt, vì cô đã đổi rượu | Tập 1 | Tập 3 |
| Cô hỏi "anh đọc kỹ chưa", đúng câu bà chủ Ánh Dương đã hỏi | Tập 1 | Tập 2 |

#### Episodes

**Tập 1: Điều thứ bảy.** Mười lăm ngày. Câu mở: "Đóng ấn đi. Đóng xong thì uống chén này."

- Nguyên có một nén nhang để ký giấy bán nước. Anh thấy điều bảy: ai nhận nước Nhạn thì nhận luôn nợ với năm nước. Anh gọi cả năm sứ giả đòi nợ vào điện. Huyền không dám nhận, công chúa phải lui. Hạn mới: mười lăm ngày trả nợ, không thì năm nước chia nhau nước Nhạn.
- Kho trống, tướng muốn đánh, thừa tướng muốn hàng. Nguyên kéo được Lam rồi Bình, không cần một đồng tiền mặt nào. Đỗ Khiêm đốt đoàn xe lương đầu tiên. Tiểu Phúc dò sổ, lần ra ông. Ông bị giam.
- Ngày thứ mười lăm, không còn món nợ nào tới hạn: Lam đổi nợ lấy phần thuế đường. Bình nhận vương miện làm vật cầm cố, đổi lấy hợp đồng bán lúa mùa sau và kho chung. Sa, Mộc, Thạch chịu hoãn một năm, vì được bảo đảm bằng muối Lam và gạo Bình. Nguyên hứa trước ba nước Nhạn, Lam, Bình: "Đã vào đây thì không ai bị cắt bỏ."
- **Nút thắt:** công chúa tới lúc nửa đêm, một mình, xin liên minh để chặn anh trai. Cô nói nhỏ: "Ngươi không phải vua Nhạn. Ta biết từ ngày đầu."

**Tập 2: Một dòng trong bảng tính.** Từ mùa thu tới mùa xuân. Câu mở: "Ngày đính hôn của tôi, vị hôn thê mang theo ba vạn quân và một bản hợp đồng."

- Đính hôn giả để liên minh. Hai người vừa cãi từng điều khoản vừa kéo được Sa, rồi tới Mộc. Ở Sa, Nguyên phải làm con tin qua mùa tuyết. Đêm tuyết đó, cô kể về cha mình, không nói thật là ở đâu. Anh yêu cô.
- Ở Mộc, Nguyên dập được dịch nhưng đổ bệnh. Tin báo quân địch áp sát Đá Trắng nằm trên bàn ba ngày không ai đọc. Khi đọc thì vẫn còn kịp đưa dân đi.
- Huyền Liệt vây Thạch. Ba vạn quân của công chúa phải giữ đường lương, không đủ người cứu Thạch. Thay vì đưa dân Đá Trắng đi, Nguyên tính ra cách thắng: bỏ Đá Trắng, trấn biên giới của chính nước Nhạn, 1.200 người, làm mồi. Anh phá lời hứa ở tập 1. Anh giấu cô và Thiết Lan. Trận thắng, Thạch gia nhập, sáu nước tung hô.
- Thiết Lan trả kiếm, bỏ đi. Công chúa cầm danh sách Đá Trắng tới, gõ bút ba nhịp.
- **Nút thắt:** cô nhắc lại đúng câu anh nói trong phòng họp: "Một nghìn hai trăm người. Chỉ là một dòng trong bảng tính thôi mà." Trong phòng đó chỉ có hai người. Cô bỏ về nước Huyền, mang theo con dấu liên minh.

**Tập 3: Người ký tên.** Nối ngay sau tập 2, từ cuối xuân tới cuối hè, rồi trở lại thời nay. Câu mở: "Người phụ nữ tôi yêu vừa bỏ tôi lại với sáu nước sắp vỡ, và cô ấy đúng."

- Liên minh vỡ. Nguyên bỏ kinh thành, tới nhận lỗi với Thiết Lan. Hai người đi Đá Trắng. Anh nộp mình làm con tin cho quân Huyền, đổi lấy những người còn sống. Công chúa ép quân Huyền giữ đúng luật con tin, anh được thả. Có người không về được, truyện không xóa tội đó.
- Huyền Liệt kéo toàn quân qua thành biên giới nước Huyền, nơi công chúa giữ, để đánh sáu nước. Quân đã hết gạo. Người sáu nước tự mang lương, mang xe tới, vì Nguyên đã nhận lỗi trước mọi người và lấy thân mình đổi dân Đá Trắng. Công chúa tự quyết định: đóng cổng với quân của anh trai, mở cổng cho đoàn xe gạo, ai bỏ gươm thì được ăn. Nguyên đi cùng đoàn xe, nên tận mắt thấy. Quân bỏ gươm, Huyền Liệt thua.
- Nguyên lên ngôi bằng một bản hợp đồng do cô viết. Điều bảy mới: ai cai trị mà bỏ dân thì mất ngôi. Anh đọc từng chữ rồi mới ký. Anh cầu hôn bằng tờ giấy trắng. Cô đọc kỹ, tự ghi điều kiện, tự nói đồng ý. Đám cưới. Giải nốt chén rượu và điều bảy.
- **Kết:** Nguyên tỉnh dậy ở phòng họp, bút vẫn chạm giấy. Anh xé hợp đồng, giữ lại 1.200 người. Đối diện, Vi gõ bút ba nhịp: "Lần này anh đọc kỹ chưa?"

#### Files

- `characters.md`, `setting.md`, `outline.md`: như [foundation.md#solution](foundation.md#solution). Lịch truyện nằm trong `setting.md`. Đoạn mở mẫu nằm trong `characters.md`, như truyện trước.
- [README.md](../README.md): thêm một dòng vào bảng truyện, nhắc `outline.md` của truyện này lộ cốt truyện.
- Bảng dấu hiệu nằm trong `outline.md`, ghi tới số chương. Không cần file riêng, vì đây không phải truyện đánh đố.

### Decisions

- **Công chúa cũng xuyên không.** Why: hai người ngang tài, chuyện tình có món nợ thật phải trả. Rejected: công chúa thuần cổ đại, vì dễ thành phần thưởng cho người thắng.
- **Vi tới trước ba năm.** Why: đủ thời gian để cô có quyền lực và cài điều bảy. Rejected: tới cùng lúc, vì cô không kịp có vị thế để làm đối thủ.
- **Nguyên phạm lỗi thật ở Đá Trắng.** Why: anh lặp lại đúng tội cũ, nên thay đổi ở tập 3 mới đáng tin. Rejected: chỉ là hiểu lầm, vì cô giận sẽ vô lý.
- **Thắng bằng lương thực và hợp đồng.** Why: hợp nghề của Nguyên, khác các truyện xuyên không chế súng. Rejected: vũ khí hiện đại, vì tổng tài không biết làm.
- **Kết ở thời nay, cả hai còn nhớ.** Why: khép đúng cảnh mở, trả xong món nợ với người thật. Rejected: ở lại cổ đại, vì 1.200 người kia không ai cứu.
- **Sa và Mộc gộp nhanh trong tập 2.** Why: 90 phút không đủ kể kỹ cả bảy nước, tập 2 dành chỗ cho Thạch và Đá Trắng. Giá phải trả: Sa và Mộc chỉ có một cảnh chính mỗi nước. Rejected: bớt còn năm nước, vì An đã chọn bảy.
