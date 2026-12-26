---
name: "soan-giao-an"
description: "Soạn giáo án buổi dạy kèm và bộ slide thực hành đẹp từ thông tin học viên, phiếu khảo sát hoặc phiếu 7 ô giáo viên điền; dùng khi cần giáo án, kịch bản buổi học hay slide dạy."
---

# Soạn giáo án và slide dạy kèm

Dùng khi giáo viên (người dùng) muốn chuẩn bị một buổi dạy kèm 1–1 hoặc nhóm nhỏ, dạy trực tiếp hay qua Zoom. Đầu ra gồm hai thứ:

1. **Giáo án nội bộ** cho giáo viên (Claude Docs).
2. **Bộ slide thực hành** để dạy và để học viên tự xem lại (Slides).

Viết tiếng Việt bình dân, câu ngắn, xưng hô theo cách người dùng xưng. Đưa ý kiến thẳng, có lý do.

## Bước 0. Lấy đủ thông tin đầu vào

Có ba nguồn, dùng nguồn nào có sẵn:

- **Phiếu khảo sát học viên đã điền** (file, bảng tính, Google Sheets qua connector): đọc đúng dòng của học viên.
- **Giáo viên tự mô tả** bằng lời hoặc tài liệu dán vào.
- **Chưa có gì:** đưa giáo viên **Phiếu 7 ô** bên dưới để điền. Nếu giáo viên muốn hiểu học viên kỹ hơn, đề nghị gửi học viên **Phiếu khảo sát học viên** ở cuối skill.

Không hỏi lại những gì đã có. Ô nào giáo viên bỏ trống: tự chọn phương án hợp lý nhất, làm tiếp, và nêu rõ giả định ở câu trả lời cuối. Thời lượng mặc định 90 phút.

### Phiếu 7 ô (giáo viên điền, mỗi ô vài dòng)

Gửi nguyên văn cho giáo viên, kèm ví dụ để họ hình dung:

| Ô | Câu hỏi | Ví dụ |
| --- | --- | --- |
| 1. Người học | Học viên là ai, làm nghề gì, đã biết tới đâu? | "Chủ tiệm bánh 3 nhân viên, dùng ChatGPT hằng ngày, chưa từng làm tự động hoá." |
| 2. Nỗi đau | Việc gì đang làm họ mệt hoặc tốn thời gian nhất, nói bằng lời của họ? | "Ngày nào cũng trả lời 40 tin hỏi giá giống nhau." |
| 3. Kết quả | Hết buổi, học viên cầm về được thứ gì chạy thật, đo được? | "Một mẫu trả lời tự động cho 5 câu hỏi hay gặp nhất." |
| 4. Hiểu lầm | Học viên đang tin sai điều gì khiến họ làm chưa được? Giáo viên thấy qua câu nói hay việc làm nào? | "Nghĩ chỉ cần viết câu lệnh thật dài là AI sẽ làm đúng." |
| 5. Phương pháp | Giáo viên dạy theo khung hay các bước nào? Liệt kê tên từng bước và ý chính. | "3 bước: Gom câu hỏi → Soạn mẫu → Thử với khách thật." |
| 6. Bài toán thực hành | Trong buổi, học viên sẽ làm trên dữ liệu hay tình huống thật nào? Họ cần mang theo gì? | "Mang 20 tin nhắn khách hỏi gần nhất và bảng giá." |
| 7. Điều kiện | Thời lượng, hình thức (Zoom/trực tiếp), thiết bị, phong cách slide muốn dùng. | "90 phút qua Zoom, học viên dùng laptop Windows." |

Ô 5 là nội dung của giáo viên. Nếu giáo viên dạy theo một công thức riêng mà chưa mô tả nội dung từng bước, phải hỏi. Tuyệt đối không tự bịa nội dung cho công thức của người khác. Nếu giáo viên chưa có phương pháp, đề xuất các bước từ kết quả ở ô 3 và ghi rõ đó là đề xuất.

### Phong cách slide

Trước khi làm slide, hỏi một lần (gộp chung với câu hỏi khác nếu có): giáo viên có phong cách riêng muốn đưa vào không? Gợi ý họ có thể gửi:

- Màu thương hiệu (mã màu hoặc ảnh logo để lấy màu)
- Font chữ đang dùng
- Logo, ảnh chân dung, ảnh lớp học hoặc ảnh sản phẩm thật
- Một bộ slide cũ họ thích, hoặc một Design System có sẵn trong tài khoản
- Giọng điệu: nghiêm túc, gần gũi, vui tươi

Không có gì hoặc không trả lời: dùng phong cách mặc định ở Bước 3.

## Bước 1. Chẩn đoán học viên

Từ phiếu, rút ra:

- **Mức sẵn sàng:** mới làm quen / dùng quen nhưng chưa hệ thống / sẵn sàng chuyên sâu.
- **Một vấn đề duy nhất cho buổi này:** ưu tiên việc lặp lại, quy tắc rõ, làm xong thấy kết quả ngay. Nếu điều học viên nói muốn khác điều thật sự làm họ mệt, nói ra và đề xuất cái mang lại kết quả rõ hơn trước.
- **2–3 hiểu lầm**, mỗi cái có dẫn chứng (câu nào trong phiếu, lời nói nào). Dấu hiệu hay gặp: để trống câu "kể các bước"; liệt kê quá nhiều việc cùng lúc; tự nhận biết nhiều thuật ngữ nhưng giải thích sai; vừa muốn tự động hoàn toàn vừa sợ mất kiểm soát.

Mỗi hiểu lầm phải được sửa bằng **một việc học viên tự tay làm trong buổi**, không giảng lý thuyết.

## Bước 2. Giáo án nội bộ (Claude Docs)

Tạo một doc mới. Ngắn gọn, dùng bảng nhiều hơn đoạn văn:

1. Tiêu đề + byline + **một câu mục tiêu buổi** (học viên rời buổi với cái gì chạy được thật).
2. **Chân dung học viên:** nghề, vấn đề được chọn và vì sao, điểm mạnh, điểm cần lưu ý.
3. **Hiểu lầm cần sửa:** bảng "Học viên đang tin" (kèm dẫn chứng) | "Sự thật" | "Sửa bằng việc gì trong buổi". Thêm một hình ảnh mở đầu dạng câu hỏi đời thường để học viên tự nhận ra.
4. **Kịch bản theo phút:** bảng Phút | Giáo viên làm gì | Học viên làm gì | Sửa hiểu lầm nào. Mỗi bước của phương pháp là một dòng. Khi đã có slide, thêm cột link `#slide-N`.
5. **Học liệu theo từng bước phương pháp:** bảng Bước | Câu hỏi dẫn học viên | Nội dung cụ thể cho bài toán của học viên. Luôn có 2–3 tình huống thử khó để học viên tự bắt lỗi.
6. **Bài về nhà** (checklist, tối đa 30 phút) + **dấu hiệu học viên đã đổi cách nghĩ** (bảng Hiểu lầm cũ | Dấu hiệu đã đổi).

Luật của buổi luôn ghi: học viên tự thao tác, giáo viên hỏi và gợi ý; ý tưởng ngoài lề ghi vào "danh sách buổi sau".

## Bước 3. Slide thực hành (Slides type)

Tạo deck mới. Người xem là học viên, vừa để dạy vừa để tự xem lại, nên mỗi slide phải tự giải thích được.

**Khung cho một buổi (khoảng 10–16 slide, tuỳ số bước phương pháp):**
1. Bìa: tiêu đề nói kết quả học viên nhận được, dòng phụ nêu đúng nỗi đau của họ, hàng tag các bước.
2. Mục tiêu hôm nay: 3 thẻ (một việc duy nhất · dữ liệu thật · học viên tự làm).
3. Câu chuyện hình dung: slide nền tối, chữ lớn, kết bằng một câu hỏi.
4. Các hiểu lầm: mỗi dòng "Hay nghĩ" | "Thật ra".
5. Toàn cảnh phương pháp: mỗi bước một thẻ lớn.
6… Mỗi bước một slide: ký hiệu hoặc số thứ tự lớn mờ ở góc phải, eyebrow tên bước, tiêu đề là câu hỏi dẫn, nội dung cụ thể cho bài toán của học viên (luồng các bước, bảng ví dụ đầu ra, ô trống để học viên điền).
- Một slide mẫu thao tác (câu lệnh, biểu mẫu, kịch bản…) ghép các bước lại, nếu phù hợp.
- Thử thách: 2–3 tình huống khó + so sánh cách làm chưa tốt / cách làm tốt.
- Cuối: bài về nhà + 3 câu tự kiểm tra.

Khoá nhiều buổi: thêm slide chia buổi (số buổi rất lớn), slide cài đặt có ảnh chụp thực tế trang chính thức kèm nguồn và ngày chụp, bảng tra nhanh cuối deck.

**Phong cách mặc định** (khi giáo viên không đưa phong cách riêng):
- Font: Be Vietnam Pro (đủ dấu tiếng Việt), `family=Be+Vietnam+Pro:wght@400;500;600;700;800`.
- Một màu tối, một màu giấy ấm, một màu nhấn, chọn theo ngành của học viên. Ví dụ: xanh rừng `#1F3A2E` + giấy `#F6F4EE` + đất nung `#D9772E` (cảnh quan, nông nghiệp); mận `#3B2340` + giấy `#FBF6F1` + hồng `#F6DCE6` + san hô `#E06A3B` (làm đẹp, dịch vụ, bán lẻ).
- Chữ màu nhấn trên nền sáng dùng tông đậm hơn (ví dụ `#A8432A`) để đủ tương phản; tông nhạt chỉ dùng trên nền tối.
- Thang chữ: tiêu đề 64, h3 36–42, thân 30–34, ghi chú tối thiểu 24. Thẻ bo góc lớn, xen kẽ slide sáng và slide tối.
- Slide thưa thì phóng to chữ và padding thẻ, lấp khoảng 70% chiều cao.

**Khi giáo viên đưa phong cách riêng:** màu, font, logo, ảnh của họ thay cho mặc định; có Design System thì dùng theo hướng dẫn của Slides type. Vẫn giữ khung nội dung và các quy tắc tương phản, cỡ chữ.

**Lỗi hiển thị hay gặp, phải tránh:**
- Mũi tên dùng `<x-shape kind="arrow-right">`, không dùng `<x-icon name="ArrowRight">` (hiện thành chữ).
- Khung mẫu câu lệnh/văn bản: xuống dòng bằng `<br>`, thụt lề bằng `&nbsp;` (`white-space:pre-wrap` không được giữ).
- Tag trong hàng ngang cần `white-space:nowrap; flex:none` để không vỡ chữ.
- Rule chung kiểu `section.x p` đè cỡ chữ của eyebrow, chữ số lớn, footer: đặt riêng cỡ cho các class đó hoặc dùng `:not(...)`.
- Dấu tick dùng `<x-icon name="Check">`, không gõ ký tự ✓.
- Sau khi lưu, xem lại toàn bộ slide; sửa chữ vỡ dòng, chồng lấn, tràn khung, khoảng trống lớn.

## Ảnh

- Ưu tiên ảnh thật giáo viên gửi (ảnh lớp, sản phẩm, nơi làm việc của học viên).
- Cần ảnh minh hoạ mà có công cụ tạo ảnh (ví dụ Canva): tạo cảnh đúng ngành, không chữ, không logo, và ghi chú "Ảnh minh hoạ do AI tạo".
- Ảnh chụp trang hướng dẫn chính thức: ghi nguồn và ngày chụp.

## Quyền riêng tư

- Ghi chú người dạy dưới slide hiện ra cho ai mở link: viết trung tính, không nhắc câu trả lời khảo sát hay điểm yếu của học viên.
- Không đưa số điện thoại, email, Zalo của học viên vào giáo án hay slide.
- Giáo án là tài liệu nội bộ; nhắc giáo viên chỉ chia sẻ slide cho học viên.
- Phương pháp hay công thức riêng của giáo viên chỉ dùng cho giáo viên đó, không mang sang giáo án của người khác.

## Kết thúc

Trả lời ngắn: link giáo án và slide, những giả định đã tự chọn, các ô trống giáo viên cần điền trước giờ dạy, và đề nghị thay ảnh minh hoạ bằng ảnh thật nếu có.

---

## Phụ lục: Phiếu khảo sát học viên (giáo viên gửi trước buổi)

Khi giáo viên muốn, soạn phiếu này cho họ (Google Form, doc, hoặc tin nhắn). Dùng từ ngữ bình dân, mỗi câu tự luận có ví dụ gợi ý. Đổi nội dung câu tình huống cho hợp chủ đề giáo viên dạy.

1. **Về bạn:** tên, nghề; việc lặp lại làm bạn mệt nhất; thiết bị hay dùng; thời gian học mỗi tuần; mức quen máy tính (4 mức từ "chỉ dùng mạng xã hội" tới "từng tự cài công cụ").
2. **Bạn đang ở đâu với chủ đề này:** đã dùng công cụ gì, thường xuyên cỡ nào, hay dùng để làm gì, đã làm được những việc nào (danh sách từ dễ tới khó để tick), lần gần nhất bực mình vì chuyện gì.
3. **Thử xử lý tình huống** (không phải bài thi): 2 câu chọn đáp án về cách xử lý khi kết quả chưa tốt và khi gặp thông tin chưa kiểm chứng; 1 câu "theo bạn vì sao…" để lộ cách hiểu; 1 câu phân biệt hai khái niệm dễ nhầm của chủ đề; **1 câu kể lại một việc hằng ngày theo từng bước** (câu quan trọng nhất, nên cho chọn sẵn một việc quen để học viên không bỏ trống); 1 câu về điều họ lo nhất; 2 câu chọn đáp án kiểm tra hiểu biết thật (thay cho việc tự tick "đã biết", vì người học hay tự đánh giá cao hơn thực tế).
4. **Điều bạn muốn:** 3 việc muốn giải quyết đầu tiên; thông tin hiện nằm ở đâu; muốn tự làm hay được làm sẵn; tiết kiệm được bao nhiêu thời gian mỗi tuần; việc gì nhất định không muốn giao đi.
5. **Về khoá học:** học xong muốn cầm trên tay gì; kiểu học vào nhất; điều sợ nhất; ngân sách cho công cụ; lời nhắn riêng.

Phiếu mở đầu bằng lời nhắn: mục đích phiếu, không có đúng sai, chưa biết thì ghi "chưa biết", thời gian điền 15–20 phút.