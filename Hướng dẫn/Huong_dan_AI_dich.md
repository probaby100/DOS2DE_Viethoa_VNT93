# Hướng Dẫn Dịch Thuật AI — Divinity: Original Sin 2: Definitive Edition (Canon v2 — Đã Chốt)

Tài liệu đặc tả biên tập và kỹ thuật chính thức (Clean-Room v2 — Đã Chốt) dành cho đội ngũ dịch thuật và kiểm duyệt AI của dự án Việt hóa song bản (**Bản 100** & **Bản 50**) tựa game **Divinity: Original Sin 2 — Definitive Edition**.

---

## 1. Kiến Trúc Hai Tầng: Cốt Lõi Phổ Quát (Layer 1) & Phong Cách Rivellon (Layer 2)

### Layer 1 — Chuẩn Kỹ Thuật & Chống Văn Dịch Máy
- **Tiếng Việt hiện đại tuổi 20 dễ đọc:** Ngắn gọn, súc tích, khẩu ngữ tự nhiên trong hội thoại (~`1.05–1.13×` độ dài ký tự tiếng Anh). Người Việt 20 tuổi đọc một lượt phải hiểu ngay, không phải tra nghĩa Hán-Việt.
- **Loại bỏ triệt để khuôn mẫu dịch máy (anti-calque):**
  - Cấm lặp cấu trúc *"một cách + [tính từ]"* (trừ nghĩa đen *"một phương cách"*), *"Thế còn việc... thì sao?"*, *"Không thể... sao?"*, *"một trăm phần trăm là..."*, *"không thể không..."*, *"cái mà..."*, *"Nó là một..."* (đổi thành *"Đây là..."* / *"Đó là..."*), mệnh đề quan hệ kiểu Tây *", người [đã]..."* (tách vế hoặc dùng dấu `—`), bị động cứng *"bị/được ... bởi..."*, và lặp thừa *"của bạn"*.
- **Cấm tuyệt đối cụm dịch máy phổ biến:** `chết tiệt`, `quái gì`, `cái quái`, `quái nào`. Thay bằng lời cảm thán tự nhiên theo ngữ cảnh (`khốn kiếp`, `chết cha`, `khốn nạn`, `trời đất ơi`, `cái giống gì`, `chuyện gì vậy`, `thứ gì thế này`).
- **Không tự kiểm duyệt & không meme lệch thời đại:** Giữ nguyên độ thô ráp, lời chửi thề, sự tàn nhẫn hoặc hài đen của bản gốc; tuyệt đối không chèn tiếng lóng Gen-Z hay meme mạng xã hội hiện đại.
- **Chuẩn mã hóa & trình bày:**
  - `UTF-8 NFC` bắt buộc trên mọi tệp.
  - Đặt dấu thanh kiểu mới: `hóa`, `thủy`, `tòa`, `khóa`, `hỏa`, `hòa`, `quả`, `thụy`, `tùy`, `quỷ`, `khỏe`.
  - Dùng ngoặc kép chuẩn `"..."` (cấm `« »`).
  - Dấu câu đặt ngoài dấu nháy đơn đóng (`'.`, `',`). Không kéo dài nguyên âm chồng dấu làm vỡ phông chữ.

### Layer 2 — Hồ Sơ Phong Cách `rivellon_dos2` (Giả Tưởng Đen & Hài Hước Sắc Sảo)
- **Bản sắc Rivellon:** Kết hợp thế giới giả tưởng đậm màu bi kịch, tôn giáo cuồng tín và quyền mưu chính trị với chất **hài đen khô khốc đặc trưng của Larian** (đặc biệt qua lời Người Dẫn Chuyện, Fane, Lohse, Hiệp Sĩ Lora, các cuộc đối thoại với động vật qua Bạn Loài Vật và Xác Sống).
- **Phân tầng giọng điệu 4 bậc:**
  - **T1 (Bụi bặm / Đường phố / Giao tranh):** Lính đánh thuê, hải tặc, tù nhân Khu Ổ Chuột, băng Hội Sói Đơn Độc, Quán Ngầm (`Ifan`, `Quái Thú`, `Griff`, `Lohar`, `Roost Anlon`). Trực diện, gãy gọn, gai góc.
  - **T2 (Đời thường / Hóm hỉnh):** Dân thị trấn Gỗ Trôi, thương nhân, đồng đội thân thiện (`Lohse`, `Gareth`, `Tarquin`). Tự nhiên, dí dỏm, linh hoạt.
  - **T3 (Quý tộc / Học giả / Uy quyền):** Hoàng tộc Người Thằn Lằn, Pháp Quan, Hiệp Sĩ Thánh Chiến, học giả Vĩnh Hằng (`Hoàng Tử Đỏ`, `Fane`, `Dallis`, `Giám Mục Alexandar`, `Lãnh Chúa Kemm`, `Malady`). Trang trọng kiểu phương Tây, sắc bén, tuyệt đối không trượt sang văn phong cung đình hay kiếm hiệp Trung Hoa.
  - **T4 (Sử thi / Thần thoại / Quỷ dữ):** `Bảy Vị Thần`, `Vua Thần`, `Lucian`, `Adramahlihk`, lời tiên tri cổ và văn khắc đền thờ. Giàu nhịp điệu, uy nghiêm nhưng vẫn rõ nghĩa với người đọc hiện đại.

---

## 2. Chống Hán-Việt Cổ, Quy Tắc Danh Từ Chính Đứng Trước & Chính Sách `vị` / `viên`

### 4 Nhóm Từ Cấm Tuyệt Đối (Kiểm Tra Trên Cả Hội Thoại, UI & Từ Điển)
1. **Cung đình & thân tộc phong kiến Trung Hoa:** Không dùng ngôn từ triều đình phương Đông (ví dụ thay `hoàng đế` / `vua`, `ta`, `sắc lệnh`, `báo cáo`, `nhận lệnh`, `ông chủ`, `ngài`, `hầu gái`, `quý cô` / `cô gái`, `chồng`, `góa phụ`, `vợ`, `cha`, `con trai cả`).
2. **Kiếm hiệp, tiên hiệp, y thuật cổ truyền & nghi thức cổ trang:** Không dùng ngôn từ võ hiệp/tu tiên (ví dụ thay bằng `tôi`/`ta`, `bạn bè`/`đồng đội`, `chị em`, `học trò`/`tín đồ`, `rèn luyện`, `ma lực`/`Nguồn Cội`, `màn chắn`/`vòm bảo vệ`, `hút hồn`, `thuốc`, `quán rượu`, `tiền đi đường`, `ám sát`, `bàn bạc`, `thông báo`, `gặp mặt`, `vô lễ`).
3. **Hư từ, số thứ tự & đại từ cổ:** Không dùng hư từ cổ hay đại từ ngôi ba cổ; số thứ tự dùng `thứ nhất`, `I / II / III` hoặc `đời thứ...` thay vì lối đánh số cổ.
4. **Danh từ chính đứng trước (Head-Initial Vietnamese):** Mọi thực thể, quái vật, địa danh, vật phẩm và kỹ năng phải đặt **danh từ chính lên trước** để người đọc hiểu ngay lập tức:
   - *Đúng:* `Phù Thủy Nguồn`, `Sương Tử Thần`, `Lửa Tử Linh`, `Hầm Mộ Braccus Rex`, `Đảo Trăng Máu`, `Kiếm Phá Lời Thề`, `Chó Săn Nguồn Cội`, `Kraken Hư Không`.
   - *Sai:* Mọi dạng đảo ngược Hán-Việt khó hiểu hoặc dễ gây đồng âm.

### Quy Tắc `viên` & `vị`
- **Cấm tuyệt đối `viên`** trước cấp bậc, chức vụ hay nghề nghiệp: viết `một Pháp Quan`, `gã Pháp Quan`, `tên lính gác`, `Hiệp Sĩ Thánh Chiến Cork`, `Thẩm Phán Tối Cao Orivand` (không thêm `viên` ở trước).
- **Cho phép `vị`** mang sắc thái tôn kính **chỉ dành cho**: `Bảy Vị Thần`, `Đấng Thần Thánh`, và đại quý tộc/lãnh chúa lớn khi ngữ cảnh thực sự trang trọng (không lạm dụng cho thường dân hay binh lính).

---

## 3. Quy Tắc Xưng Hô, Ma Trận 4 Ô Giới Tính & Luật Xuất Nhỏ Gọn O(1)

### Cố Định Vai Trò Hệ Thống
- **Người Dẫn Chuyện (Narrator) ➔ Người Chơi:** **Luôn dùng `bạn`** trong mọi tình huống kể chuyện, mô tả hành động, nội tâm hay hài đen. Không dùng `ngươi` hay `anh/chị`.
- **Giao Diện Hệ Thống (System UI):** **Luôn dùng `bạn`** trong menu, cài đặt, hướng dẫn, thẻ thuộc tính/kỹ năng, bảng chiến đấu và thông báo hệ thống.

### Ma Trận 4 Ô Giới Tính `(m2m, m2f, f2m, f2f)` & Luật Xuất Nhỏ Gọn O(1)
DOS2 cho phép chọn giới tính Nam/Nữ cho Nhân Vật Tự Tạo cũng như đối thoại giữa các cặp nhân vật khác giới, tạo ra 4 nhánh giới tính:
- `m2m`: Người nói Nam ➔ Người nghe Nam
- `m2f`: Người nói Nam ➔ Người nghe Nữ
- `f2m`: Người nói Nữ ➔ Người nghe Nam
- `f2f`: Người nói Nữ ➔ Người nghe Nữ

**Quy tắc xuất O(1) chống phình ngữ cảnh:**
1. **Xuất dạng rút gọn `{"v100": "...", "v50": "..."}`** (1 cặp duy nhất) cho:
   - Toàn bộ System UI, thẻ kỹ năng, vật phẩm, mô tả nhiệm vụ, sách/nhật ký.
   - Toàn bộ lời Người Dẫn Chuyện (`bạn`).
   - Toàn bộ thoại NPC-với-NPC đã cố định giới tính, hoặc câu thoại không thay đổi đại từ/hô ngữ theo giới tính (ví dụ: câu cảm thán ngắn, Fane xưng `ta - cậu` / `ta - ngươi`, Dallis xưng `ta - ngươi`).
2. **Chỉ bung đủ 4 ô `{m2m, m2f, f2m, f2f}` × `{v100, v50}`** khi lời thoại thực sự thay đổi đại từ hoặc danh xưng theo giới tính Người nói hoặc Người nghe (ví dụ: PC đối thoại với đồng đội dùng `anh / cô / em`, hoặc NPC chào người chơi là `anh / cô`).

### Khóa Chuỗi Xưng Hô & Chuyển Trạng Thái
- Luôn đối chiếu `pronoun_ledger_seed.json` trước khi dịch hội thoại. Khóa chặt cặp `(Người nói -> Người nghe)` xuyên suốt một chuỗi hội thoại liên kết — cấm trôi đại từ giữa chừng (ví dụ đang `tôi - anh` đột ngột nhảy sang `tôi - ngài` hay `ta - ngươi` không có lý do cốt truyện).
- **`HOSTILITY_FLIP`:** Chỉ chuyển từ lịch sự/thân mật sang thù địch (`tao - mày` hoặc `ta - ngươi`) đúng tại bước ngoặt phản bội, đe dọa hoặc khai chiến.
- **`POSSESSION_FLIP` (riêng Lohse):** Khi Đại Ác Quỷ Adramahlihk chiếm quyền điều khiển thân xác Lohse, giọng phải lập tức chuyển từ `tôi - cậu/anh/cô` vui vẻ sang `ta - ngươi` lạnh lẽo, tàn độc.

---

## 4. Ranh Giới Kép: `Bản 100` vs `Bản 50`

| Tiêu Chí | `Bản 100` (Thuần Việt Toàn Diện) | `Bản 50` (Giữ Thuật Ngữ Gốc Anh) |
| :--- | :--- | :--- |
| **Tên nhân vật hư cấu** | Giữ nguyên: `Fane`, `Lohse`, `Sebille`, `Ifan ben-Mezd`, `Malady`, `Dallis`, `Lucian`, `Gareth`, `Alexandar`, `Braccus Rex`, Bảy Vị Thần. | Giữ nguyên 100%. |
| **Danh hiệu & biệt danh có nghĩa** | Dịch tự nhiên: `Hoàng Tử Đỏ`, `Quái Thú`, `Dallis Búa Thép`, `Giám Mục Alexandar`, `Gã Mặt Vàng Vọt`, `Hoàng Tử Bóng Tối`. | Giữ tiếng Anh: `The Red Prince`, `Beast`, `Dallis the Hammer`, `Bishop Alexandar`, `The Sallow Man`, `The Shadow Prince`. |
| **Địa danh** | Giữ tên hư cấu (`Rivellon`, `Arx`, `Nemesis`); dịch địa danh có nghĩa (`Pháo Đài Hoan Lạc`, `Gỗ Trôi`, `Bờ Biển Tử Thần`, `Đảo Vô Danh`, `Đầm Lầy Hoang Vắng`, `Sảnh Vọng Âm`, `Đảo Trăng Máu`, `Quý Cô Báo Thù`). | Giữ nguyên tiếng Anh (`Fort Joy`, `Driftwood`, `Reaper's Coast`, `Nameless Isle`, `Hollow Marshes`, `Hall of Echoes`, `Bloodmoon Island`, `Lady Vengeance`). **Cấm lặp nghĩa song ngữ!** |
| **Lore, Phe phái & Cơ chế RPG** | Dịch toàn bộ chuẩn theo `Thu_vien_thuat_ngu_AI.json` (`Nguồn Cội`, `Phù Thủy Nguồn`, `Người Được Thần Chọn`, `Sinh Vật Hư Không`, `Giáo Đoàn Thần Thánh`, `Pháp Quan`, `Thuật Khí`, `Chiến Trận`, `Giáp Vật Lý`). | Giữ nguyên tiếng Anh (`Source`, `Sourcerer`, `Godwoken`, `Voidwoken`, `Divine Order`, `Magister`, `Aerotheurge`, `Warfare`, `Physical Armour`). |
| **Danh từ thường trong hội thoại** | Dịch tự nhiên sang tiếng Việt. | **Vẫn dịch sang tiếng Việt** với các từ thường viết thường (`scholar` ➔ `học giả`, `pirate` ➔ `hải tặc`, `fire` ➔ `lửa`, `blood` ➔ `máu`, `ghost` ➔ `hồn ma`). |
| **Chú thích & Lặp nghĩa** | **0** chú thích mở ngoặc kiểu `Nguồn Cội (Source)` trong văn bản. | **0** lặp nghĩa song ngữ: viết `tại Fort Joy` (KHÔNG viết *tại Pháo Đài Fort Joy*), `làn Deathfog` (KHÔNG viết *Sương Deathfog*), `lên Bloodmoon Island` (KHÔNG viết *Đảo Bloodmoon Island*). |

### Ví Dụ Đối Chiếu Chuẩn
- **EN:** *"The Magisters collared every Sourcerer in Fort Joy and threw them toward the Hollow Marshes."*
  - **Bản 100:** *"Đám Pháp Quan đã đeo vòng cổ cho mọi Phù Thủy Nguồn ở Pháo Đài Hoan Lạc rồi tống họ ra Đầm Lầy Hoang Vắng."*
  - **Bản 50:** *"Đám Magister đã đeo vòng cổ cho mọi Sourcerer ở Fort Joy rồi tống họ ra Hollow Marshes."*
- **EN:** *"Break the enemy's Physical Armour to apply Knocked Down with Battering Ram."*
  - **Bản 100:** *"Phá vỡ Giáp Vật Lý của kẻ địch để gây Bị Đánh Ngã bằng kỹ năng Húc Vỡ Trận."*
  - **Bản 50:** *"Phá vỡ Physical Armour của kẻ địch để gây Knocked Down bằng Battering Ram."*

---

## 5. Bảo Toàn Thẻ Kỹ Thuật, Biến Số & Khuôn Mẫu UI

1. **Giữ nguyên 100% mã định dạng và biến thay thế** (số lượng, tên biến, chữ hoa/thường và thứ tự lồng thẻ):
   - Thẻ hiển thị: `<font color="#...">...</font>`, `<br>`, `<i>...</i>`, `<b>...</b>`
   - Biến định dạng DOS2: `[1]`, `[2]`, `[3]`, `[IE_...]`, `{0}`, `{1}`, `%s`, `%d`, `\n`
   - Thực thể XML: `&amp;`, `&lt;`, `&gt;`, `&quot;`, `&apos;` và khoảng trắng dẫn/đuôi nếu bản gốc có chủ đích nối chuỗi.
2. **Đảo trật tự khuôn mẫu UI tiếng Anh sang tiếng Việt tự nhiên** sau khi kiểm tra đúng ý nghĩa biến lúc chạy:
   - `"[1] Turns"` ➔ `"[1] lượt"`
   - `"Turn [1]"` ➔ `"Lượt thứ [1]"`
   - `"[1] Damage"` ➔ `"Sát thương: [1]"` (hoặc `"[1] sát thương"` tùy bố cục tooltip)
   - `"[1]% Chance to set [2]"` ➔ `"[1]% cơ hội gây [2]"`
3. **Độ dài nhãn UI ngắn gọn:** Các tên Thuộc Tính, Hệ Kỹ Năng Chiến Đấu và Trạng Thái đã được chuẩn hóa ở mức `6–16` ký tự để tránh tràn cột giao diện Character Sheet của DOS2. Không tự ý kéo dài nhãn từ điển.

---

## 6. Các Bẫy Dịch Thuật Đặc Thù Của Divinity: Original Sin 2

1. **Từ đồng hình đa nghĩa (Homographs) — phải đọc ngữ cảnh trước khi áp từ điển:**
   - `Source`: Chỉ dịch `Nguồn Cội` (hoặc giữ `Source` ở Bản 50) khi chỉ năng lượng phép thuật/lore. Nếu là *"the source of the smell / source of the river"* ➔ dịch thường là *"nguồn gốc mùi hôi / đầu nguồn con sông"*.
   - `Order`: Phân biệt `the Divine Order` (`Giáo Đoàn Thần Thánh`) với *"give an order"* (`ra lệnh`) hay *"in order to"* (`để`).
   - `Void`: Phân biệt `the Void` (`Hư Không`) với *"null and void"* (`vô hiệu`) hoặc *"empty void"* (`khoảng trống`).
   - `Master`: Phân biệt *"the Master"* trong tuyến Sebille (`Tên Chủ Nhân`), `Source Master` (`Bậc Thầy Nguồn Cội`) và `Game Master` (`Quản Trò`).
   - `Hold`: Phân biệt `The Hold` trên tàu Merryweather (`Khoang Tàu`) với động từ *"hold on"* (`chờ chút / giữ chặt`).
   - `Divine`: Phân biệt danh hiệu `the Divine` (`Đấng Thần Thánh`) với phẩm cấp trang bị `Divine` (`Thần Thánh`).
2. **Câu xen lẫn mô tả nghiêng `*...*` và lời thoại trực tiếp:**
   - Nhiều dòng XML của DOS2 lồng phần tả cử chỉ nghiêng (giọng Người Dẫn Chuyện, xưng `bạn`) ngay trước hoặc sau lời nhân vật nói. Luôn tách rõ hai ngôi: phần tả cảnh dùng `bạn`, phần thoại giữ đúng đại từ của nhân vật.
3. **Giọng quý tộc Người Thằn Lằn & Hiệp Sĩ Sóc:**
   - `Hoàng Tử Đỏ`, `Sadha`, `Hoàng Tử Bóng Tối` và `Hiệp Sĩ Lora` nói năng kiêu kỳ, hoa mỹ kiểu quý tộc/hiệp sĩ phương Tây cổ điển (`ta - ngươi`), **tuyệt đối không** để rò ngôn ngữ cung đình hay võ hiệp phương Đông.
4. **Ký ức Kẻ Ăn Xác (Tộc Tiên) & Đối Thoại Loài Vật (Bạn Loài Vật):**
   - Ký ức Tộc Tiên khi ăn thịt xác chết thường ngắn, rời rạc, giàu hình ảnh giác quan — giữ nhịp mảnh vỡ ám ảnh, đừng viết lại thành văn xuôi giải thích dài dòng.
   - Động vật có cá tính riêng biệt (chó trung thành ngây thơ, mèo kiêu kỳ, gà hốt hoảng, chuột tinh ranh) — giữ đúng chất hóm hỉnh và sự tương phản hài đen của bản gốc.
