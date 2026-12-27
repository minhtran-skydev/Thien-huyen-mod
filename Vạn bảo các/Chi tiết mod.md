# 🏮 VẠN BẢO CÁC 3.6.0

> Từ một tiệm nhỏ nơi thôn dã đến thương hội lưu danh vạn cổ.

| Thông tin | Chi tiết |
| --- | --- |
| Game | Vạn Kiếp Tu Tiên |
| Phiên bản mod | **3.6.0** |
| Ngày phát hành tại repository | 27/12/2026 |
| Phiên bản game đối chiếu | 0.3.5 |
| Mod API | 1 |
| Tác giả | Thiên Huyên |
| Dung lượng ZIP | 7,606,144 byte |
| Phân loại | Kinh thương / quản lý |

> [!NOTE]
> Bản 3.6.0 đã chạy thử trên bản web của game 0.3.5, ở cỡ màn máy tính và điện thoại. Chưa thử trên điện thoại thật.

**[📥 Tải mod 3.6.0](./van_bao_cac.zip)** · **[← Về danh sách mod](../README.md)**

> [!TIP]
> **Cài bằng link (nên dùng):** trong game vào **Cấu hình → Mods → Cài mod**, dán link dưới vào ô "Dán link tới .zip / .js" rồi bấm **Cài**. Mod cài bằng link có nút **"Kiểm bản mới"** (mở mod trong danh sách Mods): có bản mới thì hiện nút **"Lên bản …"**, bấm là cập nhật, giữ nguyên tùy chọn.
>
> ```text
> https://pub-77a053fe84d64584924b3f5407564bb9.r2.dev/van_bao_cac.zip
> ```

---

## I. Giới thiệu

Vạn Bảo Các bổ sung hệ thống kinh thương lâu dài vào hành trình tu tiên. Người chơi có thể xây dựng tiệm chính và chi nhánh, gửi đồ bán, thu mua, điều hành xưởng chế tác, tuyển nhân sự, mở đấu giá, nhận đơn hàng và phát triển uy danh. Hoạt động tự động kết toán theo năm, kể cả khi người chơi không có mặt tại tiệm.

Mod còn có những biến cố kinh thương, tuyến người quen và di sản xuyên kiếp để cơ nghiệp không chỉ là nơi kiếm linh thạch mà còn có lịch sử riêng.

## II. Mở tiệm và mở rộng cơ nghiệp

| Cảnh giới | Tổng số tiệm tối đa | Địa điểm được mở |
| --- | ---: | --- |
| Luyện Khí | 1 | Thôn, trấn |
| Trúc Cơ | 2 | Thôn, trấn, thành, kinh đô |
| Kết Đan | 3 | Như trên |
| Nguyên Anh | 4 | Như trên |
| Hóa Thần | 5 | Như trên |

Tiệm đầu là tiệm chính; các tiệm sau là chi nhánh. Có thể truy cập bằng mục **Vạn Bảo Các** tại nơi chốn hoặc tab **Cửa hàng** trong màn Nhân vật. Bản đồ có chiêu bài 寶 đánh dấu tiệm (giữ nguyên cỡ khi thu phóng, vẫn hiện khi game ẩn bớt địa điểm) và nút xem vị trí.

| Nơi mở | Phí niêm yết mặc định (linh thạch) | Phí tiệm đầu khi bật hỗ trợ 90% |
| --- | ---: | ---: |
| Thôn | 5.000 | 500 |
| Trấn | 30.000 | 3.000 |
| Thành | 150.000 | 15.000 |
| Kinh đô | 500.000 | 50.000 |

Mỗi kiếp có hỗ trợ 90% phí mở tiệm đầu tiên, và phí nấc đầu của từng hạng mục Trận hộ tiệm, Quầy cầm đồ, Xưởng chế tác (mỗi hạng mục một lần). Hỗ trợ có thể tắt trong tùy chọn; tiền thuê tính theo giá niêm yết khi mở, không phải giá đã giảm.

## III. Kinh thương tự động

- **Gửi bán:** gửi hàng ở tiệm bất kỳ, đặt giá và bán dần theo nhu cầu tại chợ địa phương. Giá thông thường trong khoảng 60–100% giá gốc; giá bán ảnh hưởng tốc độ tiêu thụ. Có công cụ đặt giá hàng loạt.
- **Luân chuyển hàng:** chi nhánh thiếu hàng có thể lấy từ kho chính; dư hàng thì chuyển về. Nguồn hàng, nhu cầu, uy tín và địa điểm ảnh hưởng kết quả.
- **Thu mua:** khách tới bán vật phẩm với mức giá thu 40–70%; tiệm xét vốn và khả năng bán có lời. Uy danh cao mở nguồn hàng phẩm cấp cao hơn. Đồ thu mua vào kho có thể xem hoặc lấy.
- **Buôn đặc sản:** tùy chọn mua rẻ ở chợ nơi có tiệm và vận chuyển tới chi nhánh xa để bán. Có rủi ro cướp hàng; có thể thuê hộ vệ và truy đuổi khi tới nơi.
- **Ký gửi mua:** đặt nhu cầu, giá trần và tích lũy hàng dài hạn thay vì bán. Người chơi chọn kho nhận hàng.
- **Treo giá:** tu sĩ có thể mang đến món Tiên/Thần và đồ ngự linh được đặt mua. Đồ ngự linh phẩm thấp có thể được mang tới theo lô, giúp gom các món khó tìm.

Tiền thuê và sửa tiệm bị giới hạn theo doanh thu năm; không bán thì không phát sinh các khoản thuê/sửa theo cơ chế này. Tuy vậy, buôn đặc sản, nhân sự, nâng cấp, cầm đồ, biến cố và các khoản đầu tư khác vẫn có chi phí hoặc rủi ro. Không nên hiểu là mọi hoạt động đều bảo đảm sinh lời.

## IV. Kho hàng, Bảo khố và đơn đặt hàng

**Kho tổng** dùng cho hoạt động của Các, bao gồm bán, chế tác, đơn hàng và các hệ thống tự động.

**Bảo khố** là kho riêng được bảo vệ khỏi các thao tác tự động của chưởng quỹ, xưởng, đơn hàng và biến cố. Có thể đặt hàng ký gửi về Bảo khố (mặc định) hoặc kho tổng. Hàng đang vận chuyển vẫn có thể gặp cướp trước khi nhập kho.

- Tìm vật phẩm ở các kho từ Tổng quan; tích trữ cả nguyên liệu Tiên/Thần theo cơ chế của Các.
- Đơn đặt hàng đến từ quý nhân, tông môn, quan phủ hoặc thương đoàn; có mức Dễ, Vừa, Khó.
- Dùng nút **Gom cho đơn** để chuẩn bị vật phẩm. Khi giao tay, hệ thống có thể lấy thêm phần thiếu từ túi người chơi (không tính món khóa). Đơn nhận cả đồ tự luyện có hạng và pháp khí tự luyện; đồ hạng Thượng chỉ bị lấy khi bấm **Giao cả đồ hạng Thượng**.
- Chưởng quỹ có thể hỗ trợ tự nhận đơn theo cơ chế nhân sự.

## V. Uy danh, uy tín và Đấu giá hội

Uy danh chung tăng thông qua doanh thu và hoạt động của Các; uy tín ảnh hưởng hoạt động kinh doanh. Mỗi năm, lượng uy danh tăng bị giới hạn; các bậc cao còn cần đáp ứng nội tình.

| Bậc | Uy danh | Nội dung mở / hiệu quả |
| --- | ---: | --- |
| Vô danh | 0 | Thu mua tới Huyền phẩm |
| Tiểu hữu danh | 60 | Địa phẩm |
| Hữu danh | 200 | Thiên phẩm; Đấu giá hội nếu tiệm chính tại thành/kinh đô |
| Danh chấn một phương | 700 | Tiên phẩm, tu sĩ tới bán Tiên phẩm |
| Danh chấn thiên hạ | 2.000 | Thần phẩm (bán chậm) |
| Danh chấn tứ hải | 3.500 | Tăng sức bán, khách tới bán/cầm đồ |
| Thiên hạ đệ nhất thương | 6.000 | Tăng hiệu quả kinh thương |
| Thiên cổ kỳ các | 9.500 | Tăng hiệu quả; mở cơ hội chí bảo |
| Vạn cổ lưu danh | 15.000 | Bậc tối cao; cơ hội Tiên Đạo Nguyên Thạch |

Đấu giá hội tổ chức 5 năm một phiên, nhận các món Thiên/Tiên/Thần theo điều kiện. Có thể gửi bán, trả giá khi có mặt và giao cho chưởng quỹ hỗ trợ. Khi tu sĩ rao bán đồ hiếm, lời rao thường giữ 2 năm; nếu giá không quá 110% giá gốc và quỹ đủ, tiệm có thể tự mua rồi đưa đấu giá. Không phải món hiếm nào cũng mua tự động được.

## VI. Nâng cấp tiệm và Quầy cầm đồ

- **Trận hộ tiệm:** hạn chế hậu quả biến cố xấu.
- **Quầy cầm đồ:** tu sĩ mang đồ tới cầm; khoản cho vay khoảng 30–60% giá trị, lãi 8% mỗi năm. Quá hạn không chuộc thì vật phẩm thuộc tiệm theo giao kèo.
- **Xưởng chế tác:** thuê thợ sản xuất vật phẩm.

Cầm đồ có các tình huống điều tra, chuộc đồ, thu hồi hoặc xử lý theo lựa chọn. Những hành động thiếu chính đáng có thể khiến Các mất uy danh, uy tín và mang tai tiếng 5 năm. Việc tịch thu đúng giao kèo thường không khiến khách oán, ngoại trừ một số trường hợp tâm tính hiểm hoặc có thù.

## VII. Xưởng chế tác và nhân sự

Thuê đan sư, phù sư, khí sư, trận sư với cấp nghề từ Đồ tới Thánh, có ưu điểm và tật xấu riêng. Thợ Thánh có khả năng chế tác đến Thần phẩm. Ứng viên thay đổi theo năm; có thể đổi danh sách tối đa 10 lần/năm hoặc treo thưởng tìm người theo yêu cầu.

Thợ có thể sử dụng phương họ đã biết, phương người chơi đã học hoặc quyển phương gửi trong xưởng, miễn đúng nghề và đủ bậc. Giao việc theo số mẻ hoặc liên tục, chuẩn bị nguyên liệu và linh thạch cần thiết.

### Hạng của món thợ làm ra (từ bản 3.6.0)

Mẻ thành cho ra món hạng Hạ, Trung hoặc Thượng. Món càng thấp hơn sức thợ thì càng dễ ra Thượng:

| Món thấp hơn sức thợ | Hạ | Trung | Thượng |
| --- | ---: | ---: | ---: |
| Đúng mức cao nhất thợ làm được | 35% | 60% | 5% |
| 1 phẩm | 22% | 66% | 12% |
| 2 phẩm | 12% | 70% | 18% |
| 3 phẩm | 8% | 66% | 26% |
| 4 phẩm | 5% | 60% | 35% |
| 5 phẩm | 3% | 53% | 44% |
| 6 phẩm | 2% | 46% | 52% |

Thợ có dòng **Thượng thủ** ra Thượng nhiều hơn nữa. Hộp **Giao việc** ghi sẵn tỉ lệ hạng của từng phương. Mức giữ kho tính chung cả ba hạng. Món game không chia hạng thì chỉ có thành hoặc hỏng.

### Tự luyện chế bằng nguyên liệu của Các (từ bản 3.6.0)

- **Màn luyện chế của game**, mở ở đâu cũng tính cả kho tổng và Bảo khố. Đốt lò lấy trong túi trước, thiếu mới lấy kho tổng rồi tới Bảo khố. Phần kho tổng đang giữ cho đơn hàng thì không lấy. Nâng cấp và phân giải vẫn chỉ dùng đồ trong túi.
- **Lò riêng**: đứng ở tiệm có xưởng, bấm **Vào lò riêng luyện chế** ở khung nơi chốn, hoặc vào **Chế tác → Xưởng**. Nơi kín nên không có mùi đan. Xưởng cho mượn lò Huyền phẩm; đeo lò tốt hơn thì dùng lò của bạn. Vẽ phù và khắc trận vẫn cần bút của mình.

### Điểm mới ở bản 3.5.9

Mỗi thợ được chọn **thứ tự chế tác riêng**, không còn dùng một thiết lập chung:

| Chế độ | Cách hoạt động |
| --- | --- |
| Ưu tiên (mặc định) | Xét món #1 trước; khi chưa thể làm hoặc hàng đã đủ mới xét món tiếp theo. |
| Tuần tự | Chế #1 → #2 → #3 rồi quay vòng; bỏ qua món chưa làm được. |

Có thể chọn nhiều phương, dùng nút lên/xuống đổi thứ tự. Số mẻ 0 nghĩa là liên tục, ưu tiên duy trì lượng tồn kho phù hợp thay vì sản xuất vô hạn một món.

### Sửa lỗi ở bản 3.5.11

- Mục **Chức vụ** làm mới ngay sau khi Giao hoặc Cho nghỉ (trước đây vẫn hiện nội dung cũ dù đã giao chức thành công).
- Sửa hộp **gửi đấu giá hàng loạt** cho cả túi và kho tổng; danh sách tự làm mới khi gửi hoặc rút lô.

### Sáu chức vụ quản lý

| Chức vụ | Vai trò chính |
| --- | --- |
| Chưởng quỹ | Quản lý từng tiệm, tăng sức bán; hỗ trợ đấu giá và đơn hàng |
| Giám bảo sư | Thu mua có lợi hơn, hạn chế hàng giả |
| Đấu giá sư | Cải thiện mức giá tranh mua lô đấu giá |
| Tiêu đầu | Giảm nguy cơ đoàn hàng bị cướp |
| Trướng phòng | Giảm thuê và phí sửa tiệm |
| Tổng quản xưởng | Giảm mẻ hỏng, tăng kinh nghiệm thợ |

Khách, thợ và người giữ chức là NPC của game. Có cơ chế huấn luyện người nhà, linh vật, ưu khuyết điểm, tiền lương, nghỉ việc, bị lôi kéo hoặc qua đời. Không nên giao quyền quản lý cho người có hiềm khích hoặc tâm địa hiểm mà không theo dõi.

### Kết hợp Linh Điền Quản Gia

Khi cài thêm Linh Điền Quản Gia, xưởng có thể lấy linh dược từ kho động phủ làm nguyên liệu, có thiết lập giữ lại N món mỗi loại. Đây là cách kết nối trồng linh dược với sản xuất và kinh thương.

## VIII. Biến cố và chuyện người quen

Các biến cố có nhiều hướng xử lý: đối thủ thương hội, hàng giả, kho cháy, lễ hội, thuế, trộm đêm, khách đặt món, thương đoàn, bảo vật lạ, tán tu sa cơ. Từ Nguyên Anh có thương hội liên quốc, tông môn, ma tu, bí cảnh; từ Hóa Thần có lôi kiếp, Thiên Bảo Lâu và di vật tiên nhân.

Biến cố thường nằm trong bể sự kiện của game, không tự tăng số lần rút sự kiện; chỉ xuất hiện ở nơi có tiệm, thường có thời gian chờ 6 năm. Biến cố một lần không lặp lại. Các việc cần giải quyết, chặng tiếp của chuỗi, đối thủ hoặc mốc uy danh được ghim ở **Trước mắt**.

**Người quen chốn cũ:** những tuyến câu chuyện theo NPC thật, như người cầm kiếm khi trọng thương, gói thuốc gửi cho người bị thương, kiện hàng thời chiến và nữ tán tu trở lại qua nhiều năm tu hành. Nội dung hiện ở thẻ người, Trước mắt hoặc Tiệm sử, không thêm vào bể biến cố thường. Có sơ đồ cây sự kiện và hộp chi tiết từng bước đã trải qua.

Tùy chọn giảm độ khó giao chiến bật mặc định tới hết Kết Đan. Từ Nguyên Anh, từng biến cố có quy tắc chọn địch riêng. Tần suất biến cố thường có thể chỉnh 0–10 lần; đặt 0 không tắt chuyện người quen và biến cố lớn.

## IX. Thế giới, truyền tống và di sản

- Tiệm tại nơi chiến tranh hoặc bị vây có thể tạm ngừng; có sự kiện Dẹp loạn. Nơi thành phế tích thì đóng tiệm và hoàn 70% tiền đã bỏ ra theo cơ chế mod.
- Tông môn trong đơn hàng là tông môn thật; bảo vật trấn phái của phái bị diệt có thể xuất hiện ở Đấu giá hội.
- Khí vận tác động đến xác suất chuyện tốt/xấu.
- Dựng truyền tống trận tại tiệm ở nơi chưa có trận công, thuộc phẩm Hoàng, Huyền, Địa. Phí dựng Hoàng mặc định: thôn 100, trấn 200, thành 500, kinh đô 1.000 linh thạch; Huyền ×2, Địa ×3. Đi giữa các trận hợp lệ; hai đầu thuộc người chơi giảm 50% phí. Nơi đến có cổng thu phí thì dừng ở cổng như khi đi bộ.
- Kiếp sau có thể gặp dấu vết của Vạn Bảo Các từ thời không khác và nhận một phần nhỏ bảo khố qua tuyến di sản.

## X. Chí bảo của Vạn Bảo Các

Năm dị bảo Nghịch Thiên: **Chiêu Tài Kim Thiềm, Kim Toán Bàn, Trấn Các Ấn, Thông Thiên Bảo Giám, Tiên Đạo Nguyên Thạch**. Mở cơ hội nhận theo bậc uy danh cao và điều kiện riêng. Bộ tứ bảo và hiệu ứng kết hợp Nguyên Thạch có lợi ích riêng.

> [!WARNING]
> Tiên Đạo Nguyên Thạch có cơ chế cộng điểm vào chỉ số nhân vật dựa trên linh thạch trong túi và quỹ. Trước khi gỡ mod, vào **Chí bảo → Thu hồi điểm** để thu hồi phần điểm mod đã cộng. Sao lưu trước khi thao tác. Không mặc định việc gỡ mod sẽ tự hoàn nguyên mọi hiệu ứng.

## XI. Giao diện và sổ sách

- Tổng quan: việc cần xử lý, tìm vật phẩm, trạng thái cơ nghiệp.
- Hàng hóa: kho, Bảo khố, gửi bán, đặt mua.
- Kinh thương: mua bán, đấu giá và đơn hàng.
- Chế tác: quản lý xưởng, phương, công việc từng thợ.
- Nhân sự: chức vụ, ứng viên, huấn luyện, linh vật.
- Cơ nghiệp: tiệm, nâng cấp, truyền tống, uy danh, nội tình và chí bảo.
- Sổ sách/Tiệm sử: nhật ký lọc theo loại, tiệm, từ khóa (giữ 300 dòng), cây sự kiện; biểu đồ thu 20 năm gần nhất và lý do biến động.

Gói mod có **93 tệp hình ảnh**, gồm tranh biến cố, tranh tiệm và các thành phần đồ họa khác.

## XII. Thiết lập mặc định và lưu ý khi chơi

| Tùy chọn | Mặc định |
| --- | --- |
| Phí mở tiệm | Theo bảng mục II, có thể chỉnh |
| Tiền thuê tối đa/năm | 0,5% giá niêm yết, không quá 10% tiền bán năm đó |
| Hoa hồng tiệm | 15% |
| Độ ế do tiệm bán | 20% so với tự bán |
| Tần suất biến cố thường | ×1 |
| Giảm độ khó giao chiến tới Kết Đan | Bật |
| Hỗ trợ phí lần đầu | Bật |
| Luyện chế dùng nguyên liệu trong kho | Bật |
| Thông báo | Bật; trên giữa; tự ẩn sau 7 giây |
| Dấu tiệm trên bản đồ | Chiêu bài + vòng vàng (có thể chọn chỉ vòng hoặc tắt) |

Có thể tùy chỉnh loại thông báo (kết toán, biến cố, tiệm/thế giới, nhân sự, buôn bán và thao tác), vị trí, thời gian hiển thị. Đổi tần suất biến cố xong thì bấm **Tải lại** ở màn Mods để áp dụng.

Khuyến nghị: bắt đầu bằng tiệm nhỏ, giữ vốn lưu động, kiểm tra kho và sổ sách sau các kỳ bế quan dài, đừng bỏ qua việc có hạn ở Trước mắt. Bảo khố phù hợp để giữ món quý không muốn xưởng hoặc đơn hàng sử dụng. Khi bạn tự luyện chế, nguyên liệu trong Bảo khố vẫn được dùng tới; không muốn thì tắt **Luyện chế dùng nguyên liệu trong kho**.

## XIII. Cập nhật 3.6.0 (27/12/2026)

- **Thợ xưởng ra món có hạng** Hạ / Trung / Thượng. Thợ bậc cao chế món thấp thì dễ ra Thượng (bảng ở mục VII).
- **Luyện chế dùng được đồ trong Các**: màn luyện chế của game tính cả kho tổng và Bảo khố, không cần về tiệm lấy đồ.
- **Lò riêng** ở tiệm có xưởng: nơi kín, có sẵn lò Huyền phẩm cho mượn.
- **Đơn đòi hạng Thượng**: một số đơn hàng đòi đúng hạng Thượng của món xưởng chế được. Số món ít hơn, thưởng tính theo giá hạng Thượng, hạng khác không giao thay được.
- Đứng ở nơi có tiệm thì khung **Vạn Bảo Các** nằm trên cùng màn nơi chốn, trước mục Trước mắt, vào là thấy nút **Vào tiệm**.

### Bản trước: 3.5.13 (25/12/2026)

Đang dùng 3.5.11 thì bản này gồm luôn mọi sửa lỗi của 3.5.12 (xem mục Bản trước bên dưới).

**Gói thuốc giấy xanh dễ gặp hơn**

- Trước đây chỉ khách cũ của tiệm mới gửi nên gần như không ai gặp. Giờ mọi người đã quen đều gửi được khi có người thân hoặc bạn đang trọng thương, ưu tiên đan sư rồi tới khách cũ.
- Gói luôn đi kèm một đơn đặt hàng cần linh dược, và hai gói cách nhau ít nhất 10 năm. Đơn cần linh dược không nhiều nên đây vẫn là chuyện hiếm.

**Nữ tán tu dành dụm mua pháp bảo**

- Nàng chưa đủ tiền mua món đã nhờ giữ thì mỗi năm để dành thêm, lâu nhất 10 năm là đủ, miễn món còn ở quầy. Giá giữ như lúc hẹn; bạn hạ mức giá bán của món đó thì nàng cũng được giảm.
- Đủ tiền thì có thông báo, bạn tới tiệm mở **Trước mắt** để bán. Thẻ người và sổ khách ghi nàng đã để dành được bao nhiêu.

**Sửa lỗi**

- Tiệm bày cả nghìn loại hàng vẫn có thể bị game nhắc `modData … KB` ở bản 3.5.12. Giờ bảng hàng cũng được xếp gọn khi cần: tiệm thử với 1.520 loại hàng giảm từ khoảng 87.000 xuống dưới 22.000 ký tự, không mất món nào.
- Cảnh chọn pháp bảo và tiếng gõ cửa sau hiện đủ hội thoại và đoạn kết, không còn đóng ngay khi bấm.
- Nút lựa chọn dài tự xuống dòng, không còn bị cắt chữ.
- Tiệm sử không ghi lặp dòng về gói thuốc.

> [!IMPORTANT]
> Đã chơi bằng 3.5.13 thì đừng mở lại save bằng bản cũ hơn. Bản 3.5.11 sẽ hiện thiếu nhật ký, sổ khách, bảng giá và cất hàng đang bày về kho tổng. Tiệm có cả nghìn loại hàng thì 3.5.11 tạm không thấy hàng, còn 3.5.12 báo phải cập nhật. Cập nhật lại lên 3.5.13 thì dữ liệu hiện đủ như trước.

### Bản trước: 3.5.12 (25/12/2026)

Sửa các lỗi phát sinh khi game lên 0.3.5 và một số lỗi có từ trước.

**Hai lỗi người chơi báo**

- **Dữ liệu lưu quá lớn** (nhật ký mod báo `modData … KB, nên giữ dưới 64 KB`): khi dữ liệu dài, nhật ký, Tiệm sử, sổ khách và bảng giá được nén lại. Save chơi lâu giảm còn khoảng một phần ba, không mất mục nào. Sau khi cập nhật, dữ liệu tự nhỏ lại ở lần thao tác với tiệm hoặc lần kết toán năm đầu tiên.
- **Game tự tắt mod** (nhật ký mod báo `Lỗi ở hiệu ứng van_bao_cac_… : ctx chỉ đọc`): đã sửa.

**Người quen chốn cũ**

- Người quen ở hoang dã, linh mạch, di tích giờ hiện ở **Trước mắt**. Người ở trong bí cảnh đang đóng thì bấm gặp từ khung Vạn Bảo Các.
- Tuyến nữ tán tu không còn kẹt khi nàng lên Nguyên Anh, hoặc khi nàng giữ món đắt quá túi tiền. Đan chừa cho nàng không bị chở sang tiệm khác bán.
- Cảnh nàng hỏi về chuyến hàng sắp đi và các đoạn sau đó giờ hiện được (trước đây gần như không bao giờ ra). Cảnh này có khi bạn gửi hàng từ kho tổng lúc đang đứng ở tiệm gửi.
- Cảnh **Ghé thăm cùng nhau** trong chuyện gói thuốc hiện được cả khi hai người ở khác nơi.
- Hai người quen ở cùng một nơi không còn bị lẫn tên trong hội thoại.

**Buôn bán và đi lại**

- Đơn đặt hàng nhận đồ tự luyện có hạng và pháp khí tự luyện.
- Truyền tống tới nơi có cổng thu phí thì dừng ở cổng, không vào thẳng trong thành.
- Độ ế của chợ, trận truyền tống của phe thù địch và bậc nghề của thợ tính đúng theo game mới.
- Bảng giá tự dọn những mã không còn dùng. Khối **Vào tiệm** cập nhật số ngay.

### Bản trước: 3.5.11 (15/12/2026)

- **Chiêu bài trên bản đồ**: nơi có tiệm treo biển sơn son chữ **寶** trên cột gỗ, quanh icon thành là vòng vàng đôi đính ngọc. Kéo xa vẫn nổi rõ như động phủ, giữ nguyên cỡ khi thu phóng, vẫn hiện cả khi bật giới hạn "Địa điểm quanh mình".
- Tiệm chính biển to, đỉnh cột treo đồng tiền vàng; chi nhánh biển nhỏ; tiệm tạm ngừng vì loạn biển xám viền đỏ. Chiêu bài nằm phía trên bên trái, không đè cờ động phủ của game.
- Tùy chọn mới **Dấu tiệm trên bản đồ**: chiêu bài + vòng vàng / chỉ vòng vàng / tắt.

---

## 📥 Cài đặt và báo lỗi

1. Sao lưu bản lưu game trước khi cài hoặc cập nhật.
2. Tải [file ZIP](./van_bao_cac.zip), giữ nguyên tệp, không giải nén.
3. Mở [Vạn Kiếp Tu Tiên](https://van-kiep-tu-tien.vuhaiquan2k1.workers.dev/) → Cấu hình → Mods → Cài mod → chọn file ZIP.
4. Đọc các lưu ý riêng ở trên và kiểm tra tính năng trên một bản lưu dự phòng.

Khi báo lỗi, ghi rõ phiên bản game, mod, các mod đang bật, thao tác gây lỗi và ảnh chụp nếu có. Xem [cảnh báo và miễn trừ trách nhiệm chung](../README.md). Game tự cập nhật; tác giả không bảo đảm tương thích với mọi bản game hay tổ hợp mod.

— **Thiên Huyên**
