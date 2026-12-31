# IELTS Vocabulary: bộ thẻ Anki 5.000 từ

Bộ thẻ có 5.000 từ và cụm từ cho người Việt luyện thi IELTS, chia 25 chủ đề, mỗi chủ đề 200 mục. Mỗi lần gặp một từ, bạn **tự viết nghĩa hoặc đặt câu** trước khi xem đáp án. Câu của bạn được lưu ngay trên thẻ.

## 1. Cài đặt

Bạn cần máy tính Windows, macOS hoặc Linux. Chỉ làm một lần, theo đúng thứ tự.

1. Cài Anki từ [apps.ankiweb.net](https://apps.ankiweb.net).
2. Trong Anki chọn **Tools → Add-ons → Get Add-ons**, nhập mã `1020366288` (Edit Field During Review), rồi mở lại Anki. Thiếu add-on này thì thẻ vẫn xem được nhưng không lưu được câu.
3. Tải repo: bấm **Code → Download ZIP** rồi giải nén.
4. Trong Anki chọn **File → Import**, mở `anki-note-type/note-type.apkg`. File này tạo giao diện thẻ và deck *IELTS Vocabulary* với 1 thẻ mẫu.
5. Chọn **File → Import** lần nữa, mở `all-flashcards.csv`. Kiểm tra màn hình import:
   - Notetype: `IELTS Vocabulary (Practice Log)`
   - Deck: `IELTS Vocabulary`
   - Existing notes: `Update`
   - Allow HTML in fields: bật
6. Bấm **Import**. Deck phải có đủ 5.000 thẻ.

Khi có bản CSV mới, bạn chỉ cần làm lại bước 5. Câu đã viết và lịch ôn được giữ nguyên.

**Phát âm (không bắt buộc):** bộ thẻ có phiên âm nhưng không có âm thanh. Bạn có thể cài add-on HyperTTS (mã `111623432`) để tạo âm thanh vào field `Audio`. Nếu dùng chế độ Việt → Anh, hãy tắt tự phát âm thanh trong **Options** của deck để không lộ đáp án.

Trên điện thoại, việc lưu câu và ghi giờ ôn chưa được thử. Bạn nên học trên máy tính.

## 2. Học một thẻ

1. **Mặt trước:** đọc từ, nhớ lại nghĩa. Gõ nghĩa tiếng Việt, một câu tiếng Anh, hoặc cả hai.
2. Nhấn **Enter** để lật thẻ. Câu của bạn được lưu vào Practice Log.
3. **Mặt sau:** so với nghĩa, Pattern (cách dùng), Lỗi hay gặp, Sắc thái và Ví dụ.
4. Muốn sửa câu vừa viết: bấm **Undo**, sửa, rồi nhấn **Enter**.
5. Chấm mức nhớ:

| Phím | Khi nào bấm |
|---|---|
| `1` Again | Không nhớ, hoặc nhớ sai |
| `2` Hard | Nhớ đúng nhưng rất khó khăn |
| `3` Good | Nhớ đúng, bình thường |
| `4` Easy | Nhớ ngay lập tức |

Quên thì luôn bấm `1`, không bấm `2`. Anki dựa vào đây để tính ngày ôn tiếp theo.

**Phím khác:** `Shift+Enter` xuống dòng khi viết câu; `@` ngừng học một từ đã thành thạo.

### Chế độ Việt → Anh

Bật nút **Việt → Anh (chỉ với từ cũ)** ở góc trên mặt trước. Từ gặp lần đầu vẫn hiện tiếng Anh, kèm nhãn "Từ mới". Từ lần gặp thứ hai, thẻ chỉ hiện nghĩa tiếng Việt:

1. Gõ từ tiếng Anh, nhấn **Enter**. Nếu bí, bấm **💡 Gợi ý** để xem chữ cái đầu và số chữ.
2. Đặt một câu với từ đó, nhấn **Enter** để lật thẻ.
3. Mặt sau báo `✓` hoặc `✗` cho từ bạn gõ. Câu được lưu vào Practice Log, còn từ gõ thì không.

Hai chế độ dùng chung một lịch ôn.

## 3. Đọc thông tin trên thẻ

| Trên thẻ | Ý nghĩa |
|---|---|
| Nhãn màu A1 đến C2 | Độ khó của từ. A1 dễ nhất, C2 khó nhất |
| `~B2` hoặc "CEFR: estimated" | Độ khó ước lượng, có thể lệch một cấp |
| Last review | Lần ôn trước và đã bao lâu |
| Auto-add Practice Log | Nút bật/tắt tự lưu câu khi lật thẻ |
| Practice Log | Các câu bạn đã viết, mới nhất ở trên. Bấm để xem thêm |
| Additional information | Các nghĩa tiếng Anh. Bấm để xem thêm ví dụ |
| Chữ nhỏ cạnh nghĩa, ví dụ | Nguồn của nội dung. Bấm vào tên từ điển để mở trang gốc |
| Tìm trên Cambridge Dictionary | Mở trang tìm kiếm. Một số cụm từ có thể không có ở đó |

Nội dung mang nhãn "AI" chưa được người có chuyên môn kiểm tra. Khi nghi ngờ, hãy tra lại từ điển.

## 4. Lịch học gợi ý

- **Mỗi ngày:** ôn hết thẻ đến hạn trước, rồi mới học thẻ mới. Với 20 thẻ mới mỗi ngày, bạn học hết 5.000 từ sau khoảng 250 ngày.
- **Bị dồn thẻ:** giảm số thẻ mới, không bỏ ôn. Bấm bánh răng cạnh deck → **Options → New cards/day**.
- **Học riêng một chủ đề:** chọn **Tools → Create Filtered Deck**, ô tìm kiếm ghi `deck:"IELTS Vocabulary" "Topic:Crime*" is:new`, thay `Crime` bằng từ đầu của chủ đề bạn cần.
- **Luyện cho IELTS:** với từ B2 trở lên, hãy đặt câu dùng được trong Writing Task 2 hoặc Speaking Part 3, thay vì chỉ ghi nghĩa.
- **Cuối buổi:** đọc lại các câu vừa viết trong **Browse**, sửa câu sai ngay trong field `Practice Log`.

## 5. Khi gặp trục trặc

| Hiện tượng | Cách xử lý |
|---|---|
| Báo "cần add-on Edit Field During Review" | Cài hoặc bật add-on ở mục 1, rồi mở lại Anki |
| Không thấy câu trong Practice Log | Bật nút Auto-add, hoặc bấm **Add to Practice Log** ở mặt sau |
| Import CSV nhưng thẻ hiện sai giao diện | Import `note-type.apkg` trước, rồi import lại CSV với đúng Notetype |
| Muốn quay về bản cũ | Trong Anki: **File → Switch Profile → Open Backup** |

Nên tự sao lưu mỗi tuần bằng **File → Create Backup**.

## 6. Nội dung repo

| File | Vai trò |
|---|---|
| `all-flashcards.csv` | Toàn bộ 5.000 mục, 25 chủ đề |
| `anki-note-type/note-type.apkg` | Giao diện thẻ, import trước CSV |
| `anki-note-type/front.html`, `back.html`, `styling.css` | Mã nguồn của giao diện, để bạn chỉnh sửa trong **Browse → Cards** |

## 7. Nguồn và giấy phép

Phần Additional information dùng nội dung từ:

- [Simple English Wiktionary](https://simple.wiktionary.org), giấy phép [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). Phần lấy từ đây phải giữ nguyên giấy phép này khi chia sẻ lại.
- [Open English WordNet 2024](https://en-word.net), giấy phép [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
- CEFR-Annotated WordNet (cấp độ CEFR của từng nghĩa), giấy phép CC BY 4.0.

Các nghĩa trùng ý đã được gộp lại, và một số nghĩa hiếm đã được bỏ. Cấp độ CEFR của từ tham khảo Oxford 3000/5000, Oxford Phrase List, CEFR-J Vocabulary Profile 1.5 và Octanove Vocabulary Profile C1/C2; mục không có trong các danh sách này được ghi `estimated`.
