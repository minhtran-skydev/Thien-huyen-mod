# ☯️ THIÊN CƠ PHÙ 1.2.3

> Khởi quẻ soi căn cơ, thôi diễn thiên cơ trước khi xung kích đại cảnh giới.

| Thông tin | Chi tiết |
| --- | --- |
| Game | Vạn Kiếp Tu Tiên |
| Phiên bản mod | **1.2.3** |
| Ngày phát hành tại repository | 12/12/2026 (dự kiến ghi nhận) |
| Phiên bản game đối chiếu | Chưa xác nhận |
| Mod API | 1 |
| Tác giả | Thiên Huyên |
| Dung lượng ZIP | 14,832 byte |
| Phân loại | Đổi luật đột phá |

> [!NOTE]
> ZIP không ghi rõ số phiên bản game dùng khi phát triển. Cần xác nhận trước khi tuyên bố hỗ trợ một phiên bản game cụ thể. Ngày phát hành là ngày dự kiến công bố tại repository, không phải ngày tạo bản build; sửa lại nếu công bố vào ngày khác.

**[📥 Tải mod 1.2.3](./thien_co.zip)** · **[← Về danh sách mod](../README.md)**

> [!TIP]
> **Cài bằng link (nên dùng):** trong game vào **Cấu hình → Mods → Cài mod**, dán link dưới vào ô "Dán link tới .zip / .js" rồi bấm **Cài**. Mod cài bằng link có nút **"Kiểm bản mới"** (mở mod trong danh sách Mods): có bản mới thì hiện nút **"Lên bản …"**, bấm là cập nhật, giữ nguyên tùy chọn.
>
> ```text
> https://raw.githubusercontent.com/minhtran-skydev/Thien-huyen-mod/master/Thi%C3%AAn%20c%C6%A1/thien_co.zip
> ```

---

## I. Giới thiệu

Thiên Cơ Phù thêm bốn loại phù dùng một lần và bốn phù phương tương ứng. Mod giúp người chơi xem trước phẩm chất căn cơ **nếu đột phá thành công** và tìm thời điểm có thể đạt quẻ Thượng, thay vì chỉ phó mặc phẩm chất cho lần xung kích.

Đây là mod đổi luật có nội dung và hiệu ứng mới; khi bật mod, **Tỉ thí bị khóa** theo khai báo của mod. Không phải công cụ bảo đảm đột phá thành công hoặc tự động vượt tâm ma.

## II. Các loại Thiên Cơ Phù

| Phù | Phẩm | Cửa cao nhất soi được | Giá gốc phù | Giá gốc phù phương |
| --- | --- | --- | ---: | ---: |
| Đạo Cơ | Huyền | Trúc Cơ | 440 | 420 |
| Kim Đan | Địa | Kết Đan | 1.200 | 1.150 |
| Nguyên Anh | Thiên | Nguyên Anh | 4.000 | 3.000 |
| Hóa Thần | Tiên | Hóa Thần | 9.000 | 6.000 |

Giá tính bằng linh thạch theo dữ liệu vật phẩm; giá mua thực tế có thể thay đổi theo cơ chế game. Phù cao soi được mọi cửa thấp hơn kể từ Trúc Cơ. Mỗi phù mở **một lượt** Khởi quẻ hoặc Thôi diễn, không dùng giữa trận.

## III. Cách sử dụng

1. Đến đúng nơi định xung kích đại cảnh giới.
2. Đảm bảo nhân vật đã đủ điều kiện xung kích và phù có phẩm cấp phù hợp.
3. Mở túi, sử dụng Thiên Cơ Phù. Hộp quẻ sẽ mở.
4. Chọn đan đột phá dự định dùng và mức thiêu đốt thọ nguyên khi xung kích (nếu có).
5. Chọn **Khởi quẻ** để soi ngay hoặc **Thôi diễn** để dò thời điểm quẻ Thượng.
6. Khi thực sự đột phá, giữ đúng địa điểm, thời gian và lựa chọn như kết quả quẻ.

Nếu chưa thể xung kích hoặc dùng phù không đủ cấp, mod báo lý do; phù không bị tiêu hao vì lỗi điều kiện đó.

## IV. Khởi quẻ — xem phẩm chất nếu thành

Khởi quẻ dùng một lượt, không làm thời gian trôi. Kết quả chia thành:

| Quẻ | Ý nghĩa |
| --- | --- |
| Hạ | Nhóm căn cơ thấp (Hạ/Trung phẩm) |
| Trung | Thượng phẩm |
| Thượng | Hoàn Mỹ |

Mod mô phỏng hàm đột phá lõi trên bản sao trạng thái, ép thành công trong phép mô phỏng để xác định phẩm. Nó không thực hiện đột phá thật. Giao diện còn có thể hiển thị mức tỷ lệ thành công cần đạt theo lần rút của game.

**Quẻ Thượng không đồng nghĩa chắc chắn thành công.** Xung kích thật vẫn phụ thuộc điều kiện, xác suất và tâm ma của game.

## V. Thôi diễn — tìm thời điểm quẻ Thượng

Thôi diễn dò từng tháng trong tương lai để tìm tháng sớm nhất tại chính nơi đang đứng có thể cho quẻ Thượng. Phạm vi và giá phải trả phụ thuộc cấp phù đã đốt, không chỉ phụ thuộc cảnh giới đang xung kích.

| Cấp phù | Thời gian dò tối đa | Thọ nguyên bị đốt |
| --- | ---: | ---: |
| Đạo Cơ | 2 năm | 5 năm |
| Kim Đan | 5 năm | 20 năm |
| Nguyên Anh | 10 năm | 50 năm |
| Hóa Thần | 25 năm | 100 năm |

> [!WARNING]
> Mỗi lần Thôi diễn có 20% khả năng bị thiên khiển, gây trọng thương. Thọ nguyên và thiên khiển được xử lý trước khi dò; ngay cả khi không tìm được quẻ Thượng, lượt và thọ nguyên đã tiêu hao không được hoàn lại. Mod chặn nếu sau khi đốt còn không quá 1 năm thọ nguyên.

Kết quả chỉ là dự báo. Người chơi tự chờ đến thời điểm tìm được rồi xung kích thật, giữ nguyên điều kiện cần thiết. Thiên khiển dùng trạng thái ngẫu nhiên lưu trong save; tải lại không phải cơ chế để né kết quả.

## VI. Tìm mua và tự chế phù

- Phù và phù phương Đạo Cơ, Kim Đan, Nguyên Anh có kệ riêng tại Phường thị tu sĩ; dữ liệu vật phẩm cũng không gắn tag cấm kệ chung cho ba cấp này.
- Phù và phù phương Hóa Thần là Tiên phẩm, không nằm trong kệ chung: có thể xuất hiện ở Đại hội đấu giá hoặc rơi hiếm từ tu sĩ phù hợp. Cấu hình đấu giá đặt xác suất có hàng 15% mỗi loại, yêu cầu người chơi từ Kết Đan.
- Có thể học phù phương và chế bằng nghề Chế phù, theo yêu cầu phù bút và nguyên liệu.

| Phương | Chu sa | Phù chỉ | Mực yêu huyết | Yêu đan | Phí linh thạch ghi trong phương |
| --- | ---: | ---: | ---: | --- | ---: |
| Đạo Cơ | 2 | 3 | 2 | Nhị giai ×1 | 20 |
| Kim Đan | 3 | 3 | 3 | Tam giai ×1 | 30 |
| Nguyên Anh | 3 | 3 | 3 | Tứ giai ×1 | Không ghi riêng |
| Hóa Thần | 3 | 3 | 3 | Tứ giai ×2 | Không ghi riêng |

Mỗi phương có sản lượng cấu hình `[1, 1, 1, 2]`; Hóa Thần cần phù bút Thiên phẩm trở lên. Gói dùng lại biểu tượng Lưu Tinh Phù của game, không có ảnh riêng.

## VII. Lưu ý quan trọng

- Chỉ soi đại cảnh giới từ Trúc Cơ đến Hóa Thần, không phải mọi tiểu cảnh giới.
- Quẻ chỉ đúng trong điều kiện mô phỏng: cùng nơi, cùng thời điểm, cùng đan và mức thiêu đốt đã chọn; không dùng trận bàn, mượn linh mạch hoặc Cầu phẩm trong lần đối chiếu.
- Không thay đổi trạng thái có ảnh hưởng đến đột phá sau khi xem quẻ rồi kỳ vọng kết quả vẫn giữ nguyên.
- Từ Nguyên Anh, tâm ma vẫn phải tự vượt.
- Cân nhắc thọ nguyên còn lại trước khi Thôi diễn; dùng phù đúng cấp thường tiết kiệm hơn nếu không cần phạm vi dò dài.
- Sau khi game cập nhật hàm lõi hoặc cách tính ngẫu nhiên, cần kiểm tra lại độ chính xác của quẻ.

---

## 📥 Cài đặt và báo lỗi

1. Sao lưu bản lưu game trước khi cài hoặc cập nhật.
2. Tải [file ZIP](./thien_co.zip), giữ nguyên tệp, không giải nén.
3. Mở [Vạn Kiếp Tu Tiên](https://van-kiep-tu-tien.vuhaiquan2k1.workers.dev/) → Cấu hình → Mods → Cài mod → chọn file ZIP.
4. Đọc các lưu ý riêng ở trên và kiểm tra tính năng trên một bản lưu dự phòng.

Khi báo lỗi, ghi rõ phiên bản game, mod, các mod đang bật, thao tác gây lỗi và ảnh chụp nếu có. Xem [cảnh báo và miễn trừ trách nhiệm chung](../README.md). Game tự cập nhật; tác giả không bảo đảm tương thích với mọi bản game hay tổ hợp mod.

— **Thiên Huyên**
