# 🌾 LINH ĐIỀN QUẢN GIA 1.2.5

> Thuê linh nông chăm linh điền, tự thu hoạch và gieo trồng ngay cả khi bế quan.

| Thông tin | Chi tiết |
| --- | --- |
| Game | Vạn Kiếp Tu Tiên |
| Phiên bản mod | **1.2.5** |
| Ngày phát hành tại repository | 13/12/2026 |
| Phiên bản game đối chiếu | 0.3.3 |
| Mod API | 1 |
| Tác giả | Thiên Huyên |
| Dung lượng ZIP | 13,171 byte |
| Phân loại | Quản lý động phủ |

> [!NOTE]
> Bản 1.2.5 đối chiếu màn Trận nhãn với game 0.3.3 (13/12/2026). Game có thể tự cập nhật; khả năng tương thích với các bản game sau cần kiểm tra lại.

**[📥 Tải mod 1.2.5](./linh_dien_quan_gia.zip)** · **[← Về danh sách mod](../README.md)**

> [!TIP]
> **Cài bằng link (nên dùng):** trong game vào **Cấu hình → Mods → Cài mod**, dán link dưới vào ô "Dán link tới .zip / .js" rồi bấm **Cài**. Mod cài bằng link có nút **"Kiểm bản mới"** (mở mod trong danh sách Mods): có bản mới thì hiện nút **"Lên bản …"**, bấm là cập nhật, giữ nguyên tùy chọn.
>
> `https://raw.githubusercontent.com/minhtran-skydev/Thien-huyen-mod/master/Linh%20%C4%91i%E1%BB%81n%20qu%E1%BA%A3n%20gia/linh_dien_quan_gia.zip`

---

## I. Giới thiệu

Linh Điền Quản Gia tự động hóa việc chăm sóc linh điền trong động phủ. Mỗi động phủ thuê được một linh nông, có thể thu linh dược chín vào kho, tự trồng lại theo danh sách, rút ngắn thời gian sinh trưởng và làm việc trong lúc người chơi đi xa hoặc bế quan.

Linh nông cần lương và giống có sẵn; đây không phải hệ thống tự tạo linh dược miễn phí.

## II. Thuê và lựa chọn linh nông

Đứng tại động phủ của mình → mở màn **Động phủ → Linh nông / Quản lý** → Thuê linh nông. Mỗi danh sách có 5 ứng viên, cảnh giới từ Luyện Khí đến tối đa cảnh giới của người chơi (không vượt Hóa Thần).

Lần xem danh sách đầu miễn phí. Có thể đổi danh sách với phí mặc định 20 linh thạch/lần, chỉnh trong tùy chọn mod từ 0 đến 100.000. Cảnh giới và mức rút ngắn của linh nông được xác định khi thuê, không tự tăng theo cảnh giới người chơi.

## III. Cảnh giới, phẩm cấp và chi phí

| Linh nông | Trồng tới phẩm | Rút ngắn thời gian chín | Lương/năm | Trả trước | Phí thuê ban đầu | Chờ gia hạn |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| Luyện Khí | Huyền | 0–20% | 5 | 2 năm | 10 | 5 năm |
| Trúc Cơ | Địa | 5–30% | 20 | 5 năm | 100 | 10 năm |
| Kết Đan | Thiên | 10–35% | 40 | 10 năm | 400 | 30 năm |
| Nguyên Anh | Tiên | 15–40% | 70 | 20 năm | 1.400 | 50 năm |
| Hóa Thần | Thần | 20–50% | 100 | 50 năm | 5.000 | 100 năm |

Mọi chi phí tính bằng linh thạch. Linh nông nào cũng trồng được Phàm và Hoàng phẩm; các phẩm cao hơn cần cảnh giới phù hợp.

## IV. Thu hoạch và gieo trồng tự động

- Linh nông tự thu luống chín vào **kho động phủ**; sản lượng theo cơ chế thu hoạch của game.
- Sau khi thu, luống trống được gieo lại theo danh sách linh dược đã thiết lập, theo thứ tự luân phiên.
- Giống được lấy từ linh dược có sẵn trong kho, mỗi luống tiêu hao một món khi gieo.
- Nếu kho hết giống, luống còn trống; nếu kho đầy, thu hoạch có thể bị ngừng với những loại không còn chỗ chứa. Dọn kho hoặc bổ sung giống để tiếp tục.
- Khi thời gian trôi dài, mod xử lý nhiều lứa theo thứ tự thời gian, thay vì chỉ thu một lứa lúc trở về.

Danh sách trồng mặc định dựa trên cây đang có ở linh điền lúc thuê, lọc theo phẩm cấp linh nông. Nên mở phần Quản lý, kiểm tra danh sách và chọn thêm linh dược muốn trồng; chỉ chọn loại phù hợp và có đủ giống.

## V. Tăng tốc sinh trưởng

Mức rút ngắn của linh nông cộng với hiệu quả **Dục linh trận** và dị bảo tăng tốc linh điền, tổng tối đa **80%**.

Thời gian chín = thời gian gốc × (1 − tổng tỷ lệ rút ngắn).

Ví dụ cây có thời gian chín gốc 10 năm; tổng mức rút ngắn đạt 60% thì còn 4 năm. Nếu tổng hiệu quả vượt 80%, thời gian vẫn không giảm dưới 20% thời gian gốc.

Dục linh trận phụ thuộc tương quan phẩm trận với phẩm cây, chỉ lấy trận hiệu quả nhất; dị bảo lấy món tốt nhất phù hợp trong túi.

### Chăm lại cây cũ

Linh nông sẽ chăm lại các luống cũ chưa chín một lần sau thời gian làm việc tương ứng: Luyện Khí 1 năm, Trúc Cơ 2 năm, Kết Đan 3 năm, Nguyên Anh 4 năm, Hóa Thần 5 năm. Mức giảm áp dụng lên thời gian còn lại, không phải tính lại toàn bộ thời gian đã trôi qua.

## VI. Lương, quỹ trận nhãn và gia hạn

Khi thuê, tiền lương trả trước được trừ từ linh thạch trong túi. Sau thời gian trả trước, mỗi năm lương được trừ từ **quỹ trận nhãn** của động phủ, cùng với chi phí trận pháp của game.

- Nếu quỹ không đủ lương, linh nông ngừng làm việc và bắt đầu chờ gia hạn.
- Nạp quỹ rồi gia hạn tại động phủ trước hạn. Hệ thống yêu cầu trả đủ số năm lương còn nợ tính từ lúc ngừng việc đến năm gia hạn.
- Quá hạn, linh nông rời đi. Nếu động phủ không còn, linh nông cũng rời đi.
- Cho nghỉ việc không hoàn lại tiền lương đã trả.

Giao diện hiển thị quỹ hiện tại, chi phí hằng năm (lương + trận pháp), năm đã trả lương đến và thời hạn chờ. Có chức năng nạp quỹ theo số năm chi dự kiến, tối đa 200 năm mỗi lần theo khả năng linh thạch.

> [!IMPORTANT]
> Trước khi bế quan dài hoặc để thời gian trôi nhiều năm, hãy kiểm tra quỹ trận nhãn, số giống và dung lượng kho. Hết lương có thể làm linh nông nghỉ rồi rời đi; không phải lỗi mod.

## VII. Quản lý nhiều động phủ

Mỗi động phủ có thể có một linh nông riêng. Màn quản lý hiển thị tình trạng linh nông ở động phủ khác, nhưng việc thuê, đổi ứng viên, sửa danh sách, gia hạn hoặc cho nghỉ phải thực hiện khi đứng tại đúng động phủ.

Có thể phân chia từng động phủ theo phẩm cấp linh dược, chọn linh nông phù hợp thay vì luôn thuê cấp cao nhất.

## VIII. Kết hợp Vạn Bảo Các

Vạn Bảo Các có cơ chế lấy linh dược từ kho động phủ để làm nguyên liệu cho xưởng khi Linh Điền Quản Gia được cài. Có thể đặt số lượng giữ lại mỗi loại ở phía xưởng để không tiêu hết nguồn linh dược cần dùng.

Chu trình gợi ý: linh nông trồng và thu hoạch → kho động phủ → xưởng chế tác Vạn Bảo Các → gửi bán hoặc giữ sản phẩm trong kho. Cần chừa giống để linh nông tiếp tục gieo và dự trữ nguyên liệu cá nhân.

## IX. Lưu ý khi cài đặt và sử dụng

Gói mod gồm mã `main.js` và cấu hình `mod.yaml`; không có tài nguyên ảnh riêng.

- Không có thiết lập tự nâng cảnh giới linh nông theo người chơi.
- Thời gian trôi dài vẫn cần đủ quỹ, giống và kho trống.
- Khi định gỡ mod, nên thu hoạch và quản lý kho trước, sao lưu tiến độ; không mặc định linh nông và hiệu ứng đang hoạt động sẽ được hoàn nguyên.

## X. Cập nhật 1.2.5 (13/12/2026)

- Sửa lỗi thuê linh nông xong không nạp được quỹ ở màn **Trận nhãn**: game đổi nút "Nạp" thành "Nạp quỹ" nên mod không thay được nút; nút của game bị khóa khi chưa đặt trận nào. Nay mod nhận cả nút mới, nạp được kể cả khi chưa có trận.
- Màn **Trận nhãn** hiện số năm quỹ còn đủ **tính cả lương linh nông** ("Trận + lương linh nông (X/năm): quỹ đủ ~N năm"), thay cho dòng của game chỉ tính phí trận. Phần lương đã trả trước chưa trừ quỹ; linh nông đang ngừng việc không ăn lương.
- Còn lại: cảnh báo của game khi bế quan ("Quỹ trận nhãn ở … cạn sau …", cho động phủ khác) vẫn chưa tính lương linh nông; hãy xem số năm ở màn Trận nhãn trước khi bế quan dài.

---

## 📥 Cài đặt và báo lỗi

1. Sao lưu bản lưu game trước khi cài hoặc cập nhật.
2. Tải [file ZIP](./linh_dien_quan_gia.zip), giữ nguyên tệp, không giải nén.
3. Mở [Vạn Kiếp Tu Tiên](https://van-kiep-tu-tien.vuhaiquan2k1.workers.dev/) → Cấu hình → Mods → Cài mod → chọn file ZIP.
4. Đọc các lưu ý riêng ở trên và kiểm tra tính năng trên một bản lưu dự phòng.

Khi báo lỗi, ghi rõ phiên bản game, mod, các mod đang bật, thao tác gây lỗi và ảnh chụp nếu có. Xem [cảnh báo và miễn trừ trách nhiệm chung](../README.md). Game tự cập nhật; tác giả không bảo đảm tương thích với mọi bản game hay tổ hợp mod.

— **Thiên Huyên**
