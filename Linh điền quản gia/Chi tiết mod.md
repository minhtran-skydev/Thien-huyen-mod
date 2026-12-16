# 🌾 LINH ĐIỀN QUẢN GIA 1.3.2

> Thuê linh nông chăm linh điền, tự thu hoạch và gieo trồng ngay cả khi bế quan.

| Thông tin | Chi tiết |
| --- | --- |
| Game | Vạn Kiếp Tu Tiên |
| Phiên bản mod | **1.3.2** |
| Ngày phát hành tại repository | 16/12/2026 |
| Phiên bản game đối chiếu | 0.3.3 |
| Mod API | 1 |
| Tác giả | Thiên Huyên |
| Dung lượng ZIP | 27,672 byte |
| Phân loại | Quản lý động phủ |

> [!NOTE]
> Bản 1.3.2 đối chiếu màn Trận nhãn với game 0.3.3. Game có thể tự cập nhật; khả năng tương thích với các bản game sau cần kiểm tra lại.

**[📥 Tải mod 1.3.2](./linh_dien_quan_gia.zip)** · **[← Về danh sách mod](../README.md)**

> [!TIP]
> **Cài bằng link (nên dùng):** trong game vào **Cấu hình → Mods → Cài mod**, dán link dưới vào ô "Dán link tới .zip / .js" rồi bấm **Cài**. Mod cài bằng link có nút **"Kiểm bản mới"** (mở mod trong danh sách Mods): có bản mới thì hiện nút **"Lên bản …"**, bấm là cập nhật, giữ nguyên tùy chọn.
>
> ```text
> https://pub-77a053fe84d64584924b3f5407564bb9.r2.dev/linh_dien_quan_gia.zip
> ```

---

## I. Giới thiệu

Linh Điền Quản Gia tự động hóa việc chăm sóc linh điền trong động phủ. Mỗi động phủ thuê được một linh nông, có thể thu linh dược chín vào kho, tự trồng lại theo danh sách, rút ngắn thời gian sinh trưởng và làm việc trong lúc người chơi đi xa hoặc bế quan.

Linh nông cần lương và giống có sẵn; đây không phải hệ thống tự tạo linh dược miễn phí.

## II. Mở màn quản lý

Có ba chỗ mở màn **Linh Điền Quản Gia**:

- Màn **Động phủ** → lựa chọn **Linh nông**.
- Màn **Trận nhãn** → nút **Quản lý** ở dòng linh nông.
- Nút nổi **Mod** → ô **Linh nông** (hiện số linh nông, có dấu "!" khi có người ngừng việc hoặc kho đầy).

Màn quản lý gồm:

- **Hàng chọn động phủ** ở trên cùng (khi có từ 2 động phủ): mỗi ô ghi tên động phủ, dấu ⌂ là nơi đang đứng, chấm màu cho biết tình trạng linh nông (xanh: đang làm, vàng: quỹ sắp cạn, đỏ: ngừng việc hoặc kho đầy).
- Thẻ **Tổng quan**: linh nông (tên, cảnh giới, lương, nút Gia hạn / Cho nghỉ hoặc Thuê), quỹ trận nhãn (số quỹ, chi mỗi năm, thanh số năm còn đủ, nút Nạp quỹ) và linh điền (từng luống, thời gian còn lại, luống trống kèm lý do).
- Thẻ **Trồng gì**: danh sách trồng và cách trồng.
- Thẻ **Động phủ chính**: chọn động phủ nhận cây thu hoạch (khi có từ 2 động phủ).

Giao diện dùng được trên điện thoại (dọc và ngang).

## III. Thuê và lựa chọn linh nông

Đứng tại động phủ của mình → mở màn quản lý → **Thuê linh nông**. Mỗi danh sách có 5 ứng viên, cảnh giới từ Luyện Khí đến tối đa cảnh giới của người chơi (không vượt Hóa Thần).

Lần xem danh sách đầu miễn phí. Có thể đổi danh sách với phí mặc định 20 linh thạch/lần, chỉnh trong tùy chọn mod từ 0 đến 100.000. Cảnh giới và mức rút ngắn của linh nông được xác định khi thuê, không tự tăng theo cảnh giới người chơi.

## IV. Cảnh giới, phẩm cấp và chi phí

| Linh nông | Trồng tới phẩm | Rút ngắn thời gian chín | Lương/năm | Trả trước | Phí thuê ban đầu | Chờ gia hạn |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| Luyện Khí | Huyền | 0–20% | 5 | 2 năm | 10 | 5 năm |
| Trúc Cơ | Địa | 5–30% | 20 | 5 năm | 100 | 10 năm |
| Kết Đan | Thiên | 10–35% | 40 | 10 năm | 400 | 30 năm |
| Nguyên Anh | Tiên | 15–40% | 70 | 20 năm | 1.400 | 50 năm |
| Hóa Thần | Thần | 20–50% | 100 | 50 năm | 5.000 | 100 năm |

Mọi chi phí tính bằng linh thạch. Linh nông nào cũng trồng được Phàm và Hoàng phẩm; các phẩm cao hơn cần cảnh giới phù hợp.

## V. Thu hoạch và gieo trồng tự động

- Linh nông tự thu luống chín vào **kho động phủ** (hoặc kho động phủ chính, xem mục VIII); sản lượng theo cơ chế thu hoạch của game.
- Sau khi thu, luống trống được gieo lại **luân phiên** các loại trong danh sách trồng, theo thứ tự ưu tiên (trên xuống).
- Giống lấy từ linh dược có sẵn trong kho, mỗi luống tiêu hao một món khi gieo.
- Nếu hết giống, luống còn trống; nếu kho đầy, linh nông ngừng thu những loại không còn chỗ chứa. Dọn kho hoặc bổ sung giống để tiếp tục. Màn quản lý ghi lý do từng luống trống.
- Khi thời gian trôi dài, mod xử lý nhiều lứa theo thứ tự thời gian, thay vì chỉ thu một lứa lúc trở về.

Danh sách trồng mặc định dựa trên cây đang có ở linh điền lúc thuê, lọc theo phẩm cấp linh nông. Nên mở thẻ **Trồng gì**, kiểm tra danh sách và chọn thêm linh dược muốn trồng.

## VI. Danh sách trồng và cách trồng

Thẻ **Trồng gì** chia hai nhóm: **Đang trồng** (thứ tự = ưu tiên; giữ tay kéo ⠿ rồi kéo lên / xuống để đổi chỗ, hoặc dùng nút ↑ ↓ / Lên đầu) và **Không trồng** (tick để thêm). Sửa xong bấm **Lưu** ở thanh dưới đáy; chưa bấm Lưu thì linh nông vẫn làm theo cài đặt cũ. Danh sách sửa được **từ xa**, không cần đứng tại động phủ đó.

Khung **Cách trồng** (bấm để mở / gập):

- **Tích lũy trước**: loại nào chưa đủ mục tiêu thì được trồng trước (mặc định 100 cây mỗi loại; ô "mục tiêu" ở từng cây để đặt riêng). Số đã có tính cả kho động phủ, kho động phủ chính và cây đang lớn. Tùy chọn **Đủ mục tiêu thì ngừng trồng loại đó**: tắt thì đủ hết vẫn trồng tiếp như thường; bật thì loại đủ nhường luống cho loại khác, đủ hết thì luống bỏ trống.
- **Luôn giữ lại N cây mỗi loại**: phần này không đem gieo (để dành luyện đan…). Có động phủ chính thì tính trên tổng kho tại chỗ + kho động phủ chính.
- **Áp cài đặt này cho mọi động phủ**: chép danh sách và cài đặt sang linh nông các động phủ khác (loại vượt phẩm của người đó thì bỏ).

## VII. Tăng tốc sinh trưởng

Mức rút ngắn của linh nông cộng với hiệu quả **Dục linh trận** và dị bảo tăng tốc linh điền, tổng tối đa **80%**.

Thời gian chín = thời gian gốc × (1 − tổng tỷ lệ rút ngắn).

Ví dụ cây có thời gian chín gốc 10 năm; tổng mức rút ngắn đạt 60% thì còn 4 năm. Nếu tổng hiệu quả vượt 80%, thời gian vẫn không giảm dưới 20% thời gian gốc. Rê chuột (hoặc nhấn giữ) vào dòng cây trong thẻ Trồng gì để xem từng phần rút ngắn.

Dục linh trận phụ thuộc tương quan phẩm trận với phẩm cây, chỉ lấy trận hiệu quả nhất; dị bảo lấy món tốt nhất phù hợp trong túi.

### Chăm lại cây cũ

Linh nông sẽ chăm lại các luống cũ chưa chín một lần sau thời gian làm việc tương ứng: Luyện Khí 1 năm, Trúc Cơ 2 năm, Kết Đan 3 năm, Nguyên Anh 4 năm, Hóa Thần 5 năm. Mức giảm áp dụng lên thời gian còn lại, không phải tính lại toàn bộ thời gian đã trôi qua.

## VIII. Nhiều động phủ và động phủ chính

Mỗi động phủ có thể có một linh nông riêng. Việc thuê, đổi ứng viên, gia hạn, cho nghỉ và nạp quỹ phải đứng tại đúng động phủ; danh sách trồng thì sửa từ xa được.

Khi có từ 2 động phủ, có thể chọn một **động phủ chính** ở thẻ cùng tên:

- Linh nông ở các động phủ khác đưa **toàn bộ** cây thu hoạch thẳng về kho động phủ chính.
- Khi gieo lại, giống lấy ở kho tại chỗ trước; tại chỗ hết thì lấy ở kho động phủ chính. Nhờ vậy không còn cảnh một động phủ "hết giống" trong khi kho chính còn nhiều.
- Kho động phủ chính hết chỗ cho loại mới thì cây để lại tại chỗ (có báo một lần).
- Không chọn động phủ chính thì cây ở lại động phủ trồng ra.

## IX. Lương, quỹ trận nhãn và gia hạn

Khi thuê, tiền lương trả trước được trừ từ linh thạch trong túi. Sau thời gian trả trước, mỗi năm lương được trừ từ **quỹ trận nhãn** của động phủ, cùng với chi phí trận pháp của game.

- Nếu quỹ không đủ lương, linh nông ngừng làm việc và bắt đầu chờ gia hạn.
- Nạp quỹ rồi gia hạn tại động phủ trước hạn. Hệ thống yêu cầu trả đủ số năm lương còn nợ tính từ lúc ngừng việc đến năm gia hạn.
- Quá hạn, linh nông rời đi. Nếu động phủ không còn, linh nông cũng rời đi.
- Cho nghỉ việc không hoàn lại tiền lương đã trả.
- Mod báo trước khi quỹ chỉ còn đủ dưới N năm (lương + trận; mặc định 5 năm, chỉnh trong tùy chọn mod, 0 = không báo).

Nút **Nạp quỹ** (ở thẻ Tổng quan và ở màn Trận nhãn) nạp theo số năm chi dự kiến (lương + trận), tối đa 200 năm mỗi lần theo khả năng linh thạch. Màn Trận nhãn hiện số năm quỹ còn đủ **tính cả lương linh nông**.

> [!IMPORTANT]
> Trước khi bế quan dài hoặc để thời gian trôi nhiều năm, hãy kiểm tra quỹ trận nhãn, số giống và dung lượng kho. Cảnh báo bế quan của game ("Quỹ trận nhãn ở … cạn sau …") chưa tính lương linh nông; hãy xem số năm ở màn quản lý hoặc màn Trận nhãn. Hết lương có thể làm linh nông nghỉ rồi rời đi; không phải lỗi mod.

## X. Kết hợp Vạn Bảo Các

Vạn Bảo Các có cơ chế lấy linh dược từ kho động phủ để làm nguyên liệu cho xưởng khi Linh Điền Quản Gia được cài. Có thể đặt số lượng giữ lại mỗi loại ở phía xưởng để không tiêu hết nguồn linh dược cần dùng.

Chu trình gợi ý: linh nông trồng và thu hoạch → kho động phủ chính → xưởng chế tác Vạn Bảo Các → gửi bán hoặc giữ sản phẩm trong kho. Dùng "Luôn giữ lại" để chừa giống cho linh nông và dự trữ nguyên liệu cá nhân.

## XI. Lưu ý khi cài đặt và sử dụng

Gói mod gồm mã `main.js` và cấu hình `mod.yaml`; không có tài nguyên ảnh riêng.

- Không có thiết lập tự nâng cảnh giới linh nông theo người chơi.
- Thời gian trôi dài vẫn cần đủ quỹ, giống và kho trống.
- Khi định gỡ mod, nên thu hoạch và quản lý kho trước, sao lưu tiến độ; không mặc định linh nông và hiệu ứng đang hoạt động sẽ được hoàn nguyên.

## XII. Cập nhật 1.3.2 (16/12/2026)

- Sửa tiếp lỗi hộp **Thuê linh nông** tràn khung: cập nhật mod mà chưa tải lại trang thì giao diện vẫn dùng kiểu cũ; nay tự áp kiểu mới.
- Nút "Tìm người khác" chuyển lên đầu hộp Thuê, không cần cuộn xuống cuối.

### 1.3.1 (16/12/2026)

- Sửa lỗi hộp **Thuê linh nông** tràn ra ngoài khung, che mất nút "Tìm người khác" và nút Đóng khi có nhiều ứng viên; hộp giờ cuộn được.

### 1.3.0 (15/12/2026)

- **Giao diện mới**: hàng chọn động phủ có chấm tình trạng, ba thẻ Tổng quan / Trồng gì / Động phủ chính, khung cách trồng gập được, hộp thuê dạng thẻ ứng viên, kéo thả ⠿ để đổi thứ tự cây trồng; tối ưu cho điện thoại dọc và ngang (chọn động phủ vuốt ngang, nút to dễ bấm, thanh Lưu dính đáy).
- **Tích lũy trước**, mục tiêu riêng từng loại, **đủ thì ngừng**, **luôn giữ lại N cây**, **áp cài đặt cho mọi động phủ**, sửa danh sách từ xa, đổi thứ tự ưu tiên, báo trước khi quỹ sắp cạn, ghi lý do luống trống.
- **Động phủ chính** thay cho cách "gom cây dư" cũ: cây thu hoạch về thẳng động phủ chính, thiếu giống thì lấy từ đó. Sửa lỗi một động phủ báo "thiếu giống" (một loại không bao giờ được trồng lại) dù nơi gom còn nhiều.
- Giữ các sửa của 1.2.5 (nút Nạp quỹ ở màn Trận nhãn, số năm quỹ tính cả lương).

### 1.2.5 (13/12/2026)

- Sửa lỗi thuê linh nông xong không nạp được quỹ ở màn **Trận nhãn** (game đổi nút "Nạp" thành "Nạp quỹ"); nạp được kể cả khi chưa có trận.
- Màn **Trận nhãn** hiện số năm quỹ còn đủ tính cả lương linh nông.

---

## 📥 Cài đặt và báo lỗi

1. Sao lưu bản lưu game trước khi cài hoặc cập nhật.
2. Tải [file ZIP](./linh_dien_quan_gia.zip), giữ nguyên tệp, không giải nén.
3. Mở [Vạn Kiếp Tu Tiên](https://van-kiep-tu-tien.vuhaiquan2k1.workers.dev/) → Cấu hình → Mods → Cài mod → chọn file ZIP.
4. Đọc các lưu ý riêng ở trên và kiểm tra tính năng trên một bản lưu dự phòng.

Khi báo lỗi, ghi rõ phiên bản game, mod, các mod đang bật, thao tác gây lỗi và ảnh chụp nếu có. Xem [cảnh báo và miễn trừ trách nhiệm chung](../README.md). Game tự cập nhật; tác giả không bảo đảm tương thích với mọi bản game hay tổ hợp mod.

— **Thiên Huyên**
