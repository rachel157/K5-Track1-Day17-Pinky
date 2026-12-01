# K5 Track 1 — Lab ngày 17 — Repo nhóm Pinky

## 1. Thông tin cá nhân và nhóm

- **Mã học viên:** 2A202603370
- **Họ tên:** Phạm Việt Hưng
- **Tên nhóm:** Pinky
- **Thành viên:** Xem `TEAM.md`
- **Case đã chọn:** Case 6 — Meeting notes: Biên bản và chia việc tự động

## 2. Problem Hypothesis Brief — kết quả Chặng 1

### Solution

#### Solution directive nguyên văn

Khi nhóm họp online, AI vào cuộc họp để ghi âm và chép lời. Khi cuộc họp kết thúc, AI dùng bản chép lời để:

1. Viết biên bản tóm tắt các ý chính và quyết định.
2. Nhận ra ai nhận việc gì, hạn khi nào.
3. Gửi biên bản và danh sách việc vào nhóm chat.
4. Nhắc từng người trước hạn.

User control: thành viên sửa biên bản và danh sách việc ngay trong nhóm chat.

#### Capability trung tính

Hỗ trợ nhóm chuyển nội dung cuộc họp thành thông tin có thể hành động: các quyết định đã thống nhất, đầu việc, người phụ trách và thời hạn; đồng thời cho phép nhóm kiểm tra, chỉnh sửa và theo dõi các thông tin đó sau cuộc họp.

Câu hỏi tự đặt:
- Câu mô tả interface/feature: “AI vào cuộc họp”, “gửi vào nhóm chat”, “nhắc từng người” — những phần này là hình thức triển khai, không phải capability cốt lõi.
- Capability không dùng tên feature: *nhóm có được một bản thông tin hành động (decisions + tasks + owners + deadlines) sau mỗi cuộc họp và cơ chế kiểm tra/chỉnh sửa chúng.*

### Change

Chuỗi thay đổi được kỳ vọng:

Nội dung cuộc họp chưa được cấu trúc → **nhóm có danh mục decisions/tasks/owners/deadlines rõ ràng** → **mỗi người xác nhận việc mình phụ trách và tự theo dõi deadline** → **giảm bỏ sót việc, giảm hiểu sai, cải tiến hoàn thành sau họp.**

Các thay đổi được kỳ vọng:

1. Quyết định, đầu việc, owner và deadline được tập hợp từ nội dung cuộc họp.
2. Thành viên kiểm tra và xác nhận thông tin sau họp thay vì tự nhớ hoặc lục chat.
3. Người được giao việc biết rõ trách nhiệm và thời hạn, chủ động thực hiện hoặc cập nhật tiến độ.
4. Nhóm có một nguồn thông tin thống nhất để đối chiếu khi có tranh cãi hoặc quên việc.
5. Người chủ trì giảm thời gian ghi biên bản và theo dõi việc thủ công.

Output của solution: bản decisions/tasks list được tạo ra.
Outcome mà solution chỉ ảnh hưởng: thành viên thực sự đọc, xác nhận và hoàn thành việc đúng hạn.

### Actor

| Actor | Họ đang làm gì? | Pain hoặc hậu quả có thể có | Họ hưởng lợi thế nào? |
|---|---|---|---|
| Người chủ trì | Điều phối thảo luận, chốt quyết định, giao việc | Vừa điều hành vừa phải ghi nhớ nội dung; sau họp mất thời gian tổng hợp, nhắc việc | Có bản tổng hợp để kiểm tra và chia sẻ với nhóm |
| Người ghi biên bản | Ghi lại ý chính, quyết định, đầu việc | Ghi thiếu, ghi sai, bỏ sót nội dung khi họp diễn ra nhanh | Giảm ghi chép thủ công, có bản nháp để chỉnh |
| Người được giao việc | Lắng nghe, nhận việc và thực hiện | Không rõ việc, deadline hay tiêu chí cụ thể | Biết rõ trách nhiệm và thời hạn |
| Thành viên tham dự | Theo dõi, đóng góp, xác nhận quyết định | Hiểu khác nhau điều đã thống nhất; khó tìm lại thông tin sau họp | Có nguồn tham chiếu chung |
| Quản lý/đầu mối | Theo dõi tiến độ và kết quả | Không biết việc nào đã giao, ai phụ trách, cái nào đang trễ | Theo dõi được trách nhiệm và tiến độ |

**Actor nhóm chọn để điều tra trước:** Người chủ trì cuộc họp hoặc người chịu trách nhiệm tổng hợp và theo dõi việc sau cuộc họp.

**Vì sao chọn nhánh này:** Actor này trải nghiệm toàn bộ quy trình từ lúc họp kết thúc đến lúc gửi biên bản, giao việc và theo dõi deadline, nên có thể cung cấp evidence về tần suất, thời gian, lỗi đã xảy ra và hậu quả.

### Situation & Job

Chuỗi:

Cuộc họp online kết thúc sau khi thảo luận nhiều vấn đề
→ User muốn xác nhận các quyết định, đầu việc, owner và deadline
→ Hiện tại họ làm bằng ghi chép trong lúc họp, nghe lại recording hoặc lục lại chat
→ Bắt đầu vướng khi nội dung rải rác, nhiều người phát biểu cùng lúc hoặc quyết định thay đổi trong khi họp.

Mô tả Situation & Job:

> Khi một cuộc họp online vừa kết thúc, người chủ trì hoặc người ghi biên bản đang cố tổng hợp các quyết định và đầu việc bằng cách xem lại ghi chú, recording và tin nhắn của cuộc họp.

JTBD Hypothesis:

> Khi cuộc họp kết thúc, tôi muốn xác nhận nhanh nhóm đã thống nhất điều gì, ai phụ trách việc gì và hạn khi nào, để mọi người có thể bắt đầu làm việc mà không hiểu sai hoặc bỏ sót trách nhiệm.

### Pain

**Pain Hypothesis A:**

> Khi cuộc họp online có nhiều quyết định và đầu việc được nói rải rác, người chủ trì hoặc người ghi biên bản gặp khó khăn trong việc tổng hợp chính xác nội dung, người phụ trách và deadline vì phải vừa theo dõi cuộc họp vừa ghi chép thủ công, dẫn đến biên bản thiếu hoặc sai và thành viên không rõ việc cần làm sau cuộc họp.

**Pain Hypothesis B (giải thích cạnh tranh):**

> Khi cuộc họp online kết thúc, nhóm có thể đã có đủ thông tin trong chat hoặc tài liệu, nhưng thành viên không chủ động kiểm tra và xác nhận lại vì không có quy trình thống nhất, dẫn đến việc chậm trễ hoặc bỏ sót — không do việc ghi biên bản mà do thiếu cơ chế xác nhận và theo dõi trách nhiệm.

**Giả thuyết nhóm chọn để điều tra trước: A**

**Lý do chọn:** Hypothesis A giải thích vấn đề ở khâu tổng hợp ngay sau họp và dễ kiểm chứng bằng sự kiện cụ thể (bản biên bản gần nhất, lỗi, thời gian, việc bị sót). Hypothesis B được giữ làm giả thuyết cạnh tranh để tránh mặc định pain nằm ở khâu ghi biên bản.

### Evidence

Không dùng sự tồn tại của solution làm bằng chứng. Evidence phải đến từ sự kiện, hành vi, workaround và hậu quả đã xảy ra.

| Cần kiểm tra | Evidence làm nhóm tin hơn | Evidence làm nhóm nghi ngờ/bác bỏ |
|---|---|---|
| Situation có thật | User kể được một cuộc họp gần đây có nhiều quyết định/đầu việc | User hiếm khi có cuộc họp cần tổng hợp |
| Pain có ý nghĩa | User mất nhiều thời gian tổng hợp, phải hỏi lại nhiều người, từng xảy ra lỗi | User tổng hợp nhanh, ít lỗi, không xem là vấn đề |
| Workaround tồn tại | Nghe lại recording, lục chat, dùng template hoặc nhờ người khác ghi | User không làm gì sau họp vì nội dung không quan trọng |
| Consequence tồn tại | Việc bị quên, giao nhầm, trễ deadline hoặc phải họp lại | Không có hậu quả đáng kể dù biên bản thiếu |
| Pattern có lặp | Xảy ra ở nhiều cuộc họp hoặc nhiều nhóm | Chỉ xảy ra một lần do hoàn cảnh đặc biệt |
| User đã chủ động xử lý | Nhóm từng thử template, phân công người ghi, dùng công cụ khác | Nhóm chưa từng thử vì pain chưa đủ lớn |

### Problem Hypothesis (chốt, mang sang Chặng 2)

> Với người chủ trì hoặc người chịu trách nhiệm tổng hợp sau các cuộc họp online có nhiều quyết định và đầu việc, việc chuyển nội dung cuộc họp thành danh sách hành động rõ ràng là khó và tốn thời gian vì thông tin được nói rải rác và phải ghi chép thủ công; điều này có thể khiến biên bản thiếu hoặc sai, thành viên không rõ trách nhiệm và một số việc bị chậm hoặc bỏ sót.

**Điều gì phải đúng để giả thuyết đứng vững:**
1. Nhóm thực sự có các cuộc họp online phát sinh nhiều quyết định và đầu việc.
2. Người chủ trì hoặc người ghi biên bản đang tổng hợp thủ công sau cuộc họp.
3. Việc tổng hợp tốn thời gian hoặc thường xảy ra sai sót.
4. Có trường hợp thành viên quên việc, hiểu sai hoặc không rõ deadline.
5. Nhóm đã từng dùng workaround nhưng vẫn còn bất tiện.
6. Pain xảy ra lặp lại và đủ quan trọng để người dùng muốn thay đổi.

**Điều gì có thể khiến nhóm sửa hoặc bác bỏ giả thuyết:**
- Nhóm hiếm khi có đầu việc sau cuộc họp.
- Biên bản hiện tại đã đủ chính xác và không tốn thời gian.
- Vấn đề chính là thành viên không chịu đọc hoặc không chịu làm, không phải ghi biên bản.
- Nhóm đã có công cụ tự động hiệu quả, không còn pain.
- Lỗi chỉ xảy ra một lần trong cuộc họp bất thường.
- Người chịu trách nhiệm không xem đây là ưu tiên, không muốn thay đổi quy trình.

### Solution Parking Lot

Parked solution từ directive: *AI tạo biên bản và danh sách việc tự động từ ghi âm cuộc họp.*

| # | Hướng giải quyết | AI / Không AI |
|---|---|---|
| 1 | AI phân tích recording/transcript để sinh biên bản, quyết định, owner, deadline | AI |
| 2 | Template biên bản bắt buộc các trường: quyết định, đầu việc, owner, deadline, trạng thái | Không AI |
| 3 | Checklist xác nhận đầu việc gửi cho từng thành viên sau họp, người tham dự cùng bổ sung | Không AI (tự động hóa quy trình) |
| 4 | Tích hợp đồng bộ đầu việc từ cuộc họp vào công cụ quản lý công việc/lịch hiện có | Không AI |
| 5 | Cơ chế nhắc việc theo deadline và yêu cầu người phụ trách xác nhận | Không AI |
| 6 | Đánh dấu quyết định/đầu việc ngay trong lúc họp (bằng shortcut hoặc tag) | Không AI |

### Chốt Chặng 1

- Solution đã được park: *AI sinh biên bản và danh sách việc tự động.*
- Điều cần kiểm chứng trước: nhóm có thực sự gặp pain ở khâu ghi nhận và theo dõi đầu việc sau cuộc họp, hay vấn đề chính nằm ở việc thành viên không đọc/xác nhận/hoàn thành.
- Gate check: có đủ chuỗi Solution → Change → Actor → Situation & Job → Pain → Evidence; có hai pain hypothesis cạnh tranh (A/B); đã nêu rõ điều kiện khiến giả thuyết có thể bị bác bỏ.

## 3. Conversation Guide (bản đã dùng để phỏng vấn, cập nhật sau phỏng vấn)

### Tiêu chí tuyển người

Chúng tôi cần nói chuyện với người đã **tham gia một cuộc họp online có quyết định hoặc đầu việc được giao** trong vòng **30 ngày** gần đây.

### Recruitment check

> Trong 30 ngày qua, bạn có tham gia cuộc họp online nào có quyết định hoặc đầu việc được giao không?

Câu này chỉ dùng để tuyển đúng người, không tính là evidence chính.

### Lời mở đầu

> Chào bạn, mình đang tìm hiểu cách mọi người xử lý nội dung và công việc sau các cuộc họp online. Mình muốn nghe về một trải nghiệm thực tế gần đây, không có câu trả lời đúng hay sai. Mình chỉ hỏi về những gì bạn đã làm, không giới thiệu hay xin feedback về sản phẩm nào cả.

### Story opener

> Kể mình nghe về lần gần nhất bạn tham gia một cuộc họp online có phát sinh quyết định hoặc đầu việc. Sau đó, nhóm đã làm gì?

### Big 3 — điều cần học

| # | Điều cần học | Evidence cần tìm | Điều khiến nhóm xem lại giả thuyết |
|---|---|---|---|
| 1 | Quy trình hiện tại: ai ghi, dùng công cụ gì, mất bao lâu | Hành vi cụ thể, công cụ, thời gian, người phụ trách | Nhóm hiếm khi có đầu việc sau họp, hoặc quy trình đã đủ nhanh/đúng |
| 2 | Sự cố cụ thể: quên, sai, owner không rõ → workaround → hậu quả | Một sự kiện có trình tự, hành vi xử lý, workaround, hậu quả | Chưa bao giờ có sự cố, hoặc chỉ là bất tiện nhỏ |
| 3 | (Câu hỏi "đáng sợ") Pain nằm ở ghi biên bản hay ở khâu xác nhận/thực hiện? | Hành vi đọc/xác nhận và follow-through của thành viên | Vấn đề chính là thành viên không đọc/không làm, không phải khâu ghi nhận |

### Big 3 Questions (câu hỏi sẽ dùng)

| Điều cần học | Câu hỏi sẽ dùng |
|---|---|
| 1. Quy trình hiện tại | Kể mình nghe lần gần nhất đó. Sau khi cuộc họp kết thúc, nhóm đã ghi lại quyết định và đầu việc như thế nào? |
| 2. Sự cố cụ thể | Lần gần nhất nhóm bị thiếu, sai hoặc không rõ ai phụ trách một việc sau cuộc họp là khi nào? |
| 3. Pain chính (đáng sợ) | Trong các bước sau cuộc họp, bước nào khiến bạn tốn công hoặc dễ xảy ra vấn đề nhất? Vì sao? |

### Probe bank (dùng khi cần đào sâu)

- "Lúc đó chuyện gì xảy ra tiếp theo?"
- "Bạn đã làm gì?"
- "Vì sao bạn chọn cách đó?"
- "Phần nào khó nhất?"
- "Bạn đã thử cách nào khác chưa?"
- "Việc đó kéo theo hậu quả gì?"
- "Lần gần nhất trước đó là khi nào?"

### Ba phản xạ khi data bắt đầu lệch

| User đưa ra | Phản xạ | Cách quay lại evidence |
|---|---|---|
| Lời khen | Deflect | Cảm ơn ngắn rồi quay lại việc họ đang làm hiện tại |
| Câu chung chung / lời hứa tương lai | Anchor | "Lần gần nhất chuyện đó xảy ra là khi nào?" |
| Ý tưởng / feature request | Dig | "Điều đó giúp bạn làm được gì? Hiện tại bạn xử lý ra sao?" |

### Thay đổi sau phỏng vấn (guide đã được cập nhật)

- **Thêm** câu hỏi "Lần gần nhất nhóm phải lục lại chat hoặc hỏi người tham dự để xác nhận người phụ trách và deadline là khi nào?" — vì cả 3 cuộc phỏng vấn đều cho thấy việc xác minh owner là bước tốn công.
- **Thêm** câu hỏi đo thời gian: "Bạn mất bao lâu để tổng hợp và xác minh thông tin sau cuộc họp?" — vì ban đầu guide không có probe đo effort.
- **Thêm** câu hỏi về xác nhận: "Sau khi biên bản được gửi, các thành viên xác nhận việc của mình bằng cách nào?" — vì nhiều interviewee cho biết pain nằm ở bước đọc/thực hiện, không chỉ ghi chép.
- **Thêm** probe theo gợi ý của Hồng: "Khi phát hiện bị miss thông tin, bạn thường hỏi lại đồng đội trước hay tự mở record xem?" và "Bạn mất bao lâu để tìm đoạn thông tin cần trong một bản ghi 1–2 tiếng?"

### Nguyên tắc phỏng vấn

- Hỏi về trải nghiệm đã xảy ra, không hỏi "bạn có muốn dùng AI này không?".
- Không giới thiệu Case 6 hoặc pitch solution trước khi tìm hiểu xong pain.
- Hỏi tiếp dựa trên chi tiết người được phỏng vấn vừa kể.
- Ghi lại hành vi, công cụ, thời điểm, tần suất và hậu quả cụ thể.

## 4. Insight Summary — tổng hợp nhóm

### Bảng gom insight

| Thành viên | Người dùng đã nói hoặc làm gì? (nguyên văn) | Nhóm hiểu điều đó nghĩa là gì | Với giả thuyết nhóm |
|---|---|---|---|
| **Phạm Việt Hưng — 2A202603370** | "Có lần một đầu việc không được ghi rõ người phụ trách nên các thành viên đều nghĩ người khác sẽ làm." Nhóm phải lục lại tin nhắn và hỏi người tham gia để xác nhận. | Ghi thiếu owner khiến nhóm mất thời gian xác minh và công việc bị chậm. | **Ủng hộ một phần** |
| **Võ Thị Phương Nhung — 2A202603918** | "Trước các buổi deadline thì mình thường nhắc bạn đấy từ vài hôm trước nhưng mà có lần mình bị quên ấy thì bạn đấy cũng quên nốt và cả nhóm bị miss deadline." | Theo dõi thủ công phụ thuộc vào trí nhớ; khi người nhắc quá tải, cả nhóm trễ deadline. | **Ủng hộ một phần / mở rộng** |
| **Chu Mai Hồng — 2A202603377** | "Có những cuộc họp dài diễn ra khoảng 1 đến 2 tiếng thì việc xem lại nó rất mất thời gian. Có khi mình không tìm được đúng trọng điểm hoặc là bị tìm bị thiếu." | Recording dài là workaround tốn thời gian và khó truy xuất. Pain nằm ở khâu tìm lại, không chỉ tạo biên bản. | **Ủng hộ một phần / mở rộng** |

### Insight 1 — Thông tin sau họp chưa được chuyển thành trách nhiệm rõ ràng

Một đầu việc không rõ owner khiến "các thành viên đều nghĩ người khác sẽ làm"; khi người nhắc quên, "cả nhóm bị miss deadline". Điều này ủng hộ pain về owner/deadline không rõ và hậu quả thực tế sau họp.

### Insight 2 — Workaround hiện tại là thủ công và dễ thất bại

Người dùng lục lại chat, hỏi người tham gia, tự ghi chú, xem recording hoặc nhắc nhau trước deadline. Các workaround đều phụ thuộc vào trí nhớ và nỗ lực cá nhân, không có cơ chế chung.

### Insight 3 — Pain không chỉ là tạo biên bản

Ba cuộc phỏng vấn mở rộng problem framing: ngoài việc ghi, người dùng còn khó ở **truy xuất thông tin** từ bản ghi dài, **xác nhận người chịu trách nhiệm** và **nhắc/đảm bảo thực hiện deadline**. Do đó cần tiếp tục điều tra cả capture, retrieval và follow-through.

### Đối chiếu với giả thuyết

- **Hypothesis A — được ủng hộ một phần:** Có bằng chứng về thông tin bị ghi thiếu, khó tìm lại, phụ thuộc vào ghi chép/nhắc việc thủ công, gây công việc chậm hoặc miss deadline.
- **Hypothesis B — chưa đủ bằng chứng để bác bỏ:** Có tín hiệu thành viên không xác nhận hoặc quên thực hiện, nhưng chưa đủ dữ liệu để kết luận đây là nguyên nhân chính.
- **Kết luận nhóm:** **Chưa đủ bằng chứng để nói đã validated.** Ba interview ủng hộ việc tiếp tục điều tra pain sau họp, nhưng cần phân biệt capture, retrieval và follow-through.

### Ẩn số còn lại

1. Nhóm có dùng công cụ quản lý task/lịch chung nào chưa, và công cụ đó thất bại ở bước nào?
2. Mất bao lâu để tìm lại recording/chat hoặc xác nhận owner và deadline?
3. Sự cố lặp lại với tần suất nào và hậu quả ra sao?
4. Ai sở hữu trách nhiệm cuối cùng: người ghi biên bản, người chủ trì hay người được giao việc?
5. Thành viên có đọc và xác nhận biên bản sau khi gửi không?

## 5. Practice Reflection

### Phạm Việt Hưng — 2A202603370

1. **Qua cuộc phỏng vấn, mình nhìn ra điều gì mới về người dùng hoặc về giả thuyết?**  
   Mình nhận ra pain không chỉ nằm ở việc ghi biên bản. Khi người phụ trách không được ghi rõ, nhóm phải lục lại tin nhắn và hỏi người tham gia để xác nhận, khiến công việc bị chậm. Ngoài ra, sau khi có biên bản, các thành viên vẫn cần đọc, xác nhận và thực hiện đúng việc được giao. Vì vậy, giả thuyết A được ủng hộ một phần, nhưng chưa đủ bằng chứng để kết luận vì chưa biết sự cố xảy ra thường xuyên đến mức nào.

2. **Câu hỏi nào đã giúp người dùng kể một tình huống cụ thể? Chỗ nào mình đã dẫn dắt hoặc bỏ lỡ tín hiệu?**  
   Câu hỏi "Lần gần nhất nhóm bị quên, ghi sai hoặc không rõ ai phụ trách một việc sau cuộc họp là khi nào?" đã giúp người dùng kể sự cố một đầu việc không ghi rõ người phụ trách. Mình đã bỏ lỡ việc hỏi sâu ngay về thời gian, tần suất và vai trò trực tiếp của người dùng trong việc ghi biên bản hoặc theo dõi deadline. Mình cũng cần tránh xem câu trả lời khái quát là bằng chứng cho đến khi neo lại bằng một sự kiện cụ thể.

3. **Nếu phỏng vấn lại, mình sẽ đổi gì: hỏi ai, hỏi gì?**  
   Mình sẽ tiếp tục hỏi người trực tiếp ghi biên bản hoặc theo dõi đầu việc sau cuộc họp. Mình sẽ hỏi: "Lần gần nhất nhóm phải lục lại chat hoặc hỏi người tham dự để xác nhận người phụ trách và deadline là khi nào?", "Bạn mất bao lâu để tổng hợp và xác minh thông tin?" và "Sau khi biên bản được gửi, các thành viên xác nhận việc của mình bằng cách nào?". Các câu hỏi này giúp đo được hành vi, workaround, effort, hậu quả và phân biệt pain ghi biên bản với pain ở bước xác nhận/thực hiện.

### Võ Thị Phương Nhung — 2A202603918

1. **Qua cuộc phỏng vấn, mình nhìn ra điều gì mới về người dùng hoặc về giả thuyết?**  
   Mình nhận ra vấn đề không chỉ là thiếu biên bản, mà là việc theo dõi deadline phụ thuộc hoàn toàn vào trí nhớ của một người. Khi người đó quá tải (vừa học, vừa làm lab, vừa làm build phase) thì cả nhóm bị trễ. Điều này cho thấy giả thuyết A (ghi chép thủ công) đúng, nhưng cũng mở ra giả thuyết B (thiếu cơ chế xác nhận và nhắc việc chung) — cần kiểm tra thêm.

2. **Câu hỏi nào đã giúp người dùng kể một tình huống cụ thể? Chỗ nào mình đã dẫn dắt hoặc bỏ lỡ tín hiệu?**  
   Câu hỏi "Lần gần nhất nhóm bị trễ deadline là khi nào?" đã giúp user kể cụ thể trường hợp nhóm trưởng nộp muộn MVP và mình bị trừ 100 XP. Mình bỏ lỡ việc hỏi: nhóm đã từng thử dùng công cụ nào để quản lý deadline chưa, và tần suất trễ deadline thực sự là bao nhiêu. Mình cũng cần hỏi rõ ai là người chịu trách nhiệm chính để tránh gộp chung.

3. **Nếu phỏng vấn lại, mình sẽ đổi gì: hỏi ai, hỏi gì?**  
   Mình sẽ hỏi người trực tiếp được giao việc (người chịu deadline) thay vì chỉ hỏi người theo dõi. Mình sẽ hỏi: "Nhóm bạn hiện dùng công cụ nào để quản lý và theo dõi deadline?", "Khi deadline bị bỏ lỡ, quy trình xử lý và phân định trách nhiệm diễn ra thế nào?" và "Lịch trình bận rộn ảnh hưởng ra sao đến việc tự quản lý công việc của bạn?".

### Chu Mai Hồng — 2A202603377

1. **Qua cuộc phỏng vấn, mình nhìn ra điều gì mới về người dùng hoặc về giả thuyết?**  
   Mình nhận ra pain không dừng ở việc ghi biên bản mà còn ở khâu **truy xuất thông tin**: user phải mở lại bản ghi 1–2 tiếng để tìm đoạn quan trọng và thường tìm thiếu. Điều này mở rộng giả thuyết ban đầu — một hướng giải pháp chỉ tạo biên bản có thể chưa đủ, cần giải quyết cả việc tìm lại nội dung.

2. **Câu hỏi nào đã giúp người dùng kể một tình huống cụ thể? Chỗ nào mình đã dẫn dắt hoặc bỏ lỡ tín hiệu?**  
   Câu hỏi "Lần gần nhất bạn phải xem lại record là khi nào?" đã giúp user mô tả chi tiết việc vừa họp vừa note rồi phải tua lại. Mình bỏ lỡ việc hỏi cụ thể: user dùng công cụ gì để note, và mất bao lâu để định vị được đoạn cần tìm trong bản ghi dài. Mình cũng chưa hỏi rõ nhóm có thư ký chung hay không.

3. **Nếu phỏng vấn lại, mình sẽ đổi gì: hỏi ai, hỏi gì?**  
   Mình sẽ hỏi sâu về thời gian và công cụ: "Trung bình bạn mất bao lâu để tìm thấy đoạn thông tin cần trong một bản ghi 1–2 tiếng?" và "Khi bị miss thông tin, bạn thường hỏi lại đồng đội trước hay tự mở record?". Mình cũng sẽ hỏi ai là người phụ trách biên bản chung và nhóm đang dùng nền tảng họp nào, để phân biệt pain cá nhân với pain phối hợp.

## 6. AI Support Log

- **AI đã giúp (toàn nhóm):** Chuyển mô tả Case 6 thành Problem Hypothesis Brief, xây Evidence Map, đề xuất câu hỏi phỏng vấn theo hành vi quá khứ, và tổng hợp Insight Summary có câu trích dẫn nguyên văn từ ba cuộc phỏng vấn.
- **Điểm AI có thể sai/hời hợt:** Các pain ban đầu là giả thuyết, chưa phải bằng chứng; AI có thể suy diễn rằng nhóm gặp vấn đề chỉ vì solution nghe hợp lý, và có thể gộp chung nhiều loại pain (ghi biên bản, truy xuất, theo dõi deadline) thành một vấn đề duy nhất.
- **Nhóm đã tự sửa:** Giữ Evidence ở trạng thái cần kiểm chứng, tách Insight Summary thành ba chiều capture/retrieval/follow-through, không kết luận "validated" sau ba cuộc phỏng vấn, và bổ sung probe đo effort, tần suất, công cụ để tránh dẫn dắt.
- **Phạm Việt Hưng:** dùng AI hỗ trợ dựng brief và guide; tự kiểm tra lại phần "đáng sợ" (pain ở bước xác nhận) để giữ giả thuyết có thể bị bác bỏ.
- **Võ Thị Phương Nhung và Chu Mai Hồng:** dùng AI hỗ trợ chỉnh sửa notes sau khi phỏng vấn; tự đối chiếu lại trích dẫn nguyên văn với bản ghi trước khi tổng hợp.

