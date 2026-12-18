Câu 1
| Bản | Phông của `h1` / đoạn văn / câu thơ | Số tệp phông | CSS của Google tải trước hay sau `style.css` |
|---|---|---|---|
| `ban-link` | Merriweather 700 / Source Sans 3 400 / Source Sans 3 400 nghiêng giả| 6 | Trước hoặc song song: thẻ <link> nằm trong HTML nên được phát hiện sớm, lại có preconnect |
|`ban-import`|Giống ban-link|6|Sau: trình duyệt chỉ thấy @import khi style.css đã tải và đọc xong|
|`ban-import-sau`|Georgia / Arial / Arial nghiêng|1|@import nằm sau quy tắc body nên bị bỏ qua|
|`ban-moi-kieu`|Merriweather 700 / Source Sans 3 400 / Source Sans 3 400|9|Trước hoặc song song, như `ban-link`|

Câu 2
|Bản|Đo lần 1| Đo lần 2| Mức mạng đã chọn|
|---|---|---|---|
|`ban-import`| 6950ms|7000ms| slow 4G|
|`ban-import-sau`|1200ms|1250ms|slow 4G|
|`ban-link`| 2750ms|2600ms|slow 4G|
|`ban-moi-kieu`|4100ms|3950ms|slow  4G|

Câu 3
Ở bản ban-import, thời gian tải chậm nhất vì quy tắc @import nằm trong CSS khiến trình duyệt phải tải xong tệp style.css rồi mới phát hiện và tải tiếp tệp phông chữ .

Ở bản ban-import-sau số đo thực tế nhanh hơn rất nhiều. Nguyên nhân lệch so với dự đoán thông thường là vì trong bản này dòng @import bị đặt ở cuối tệp CSS nên bị trình duyệt bỏ qua.

Ở bản ban-link, trình duyệt đọc thẻ <link> ngay trong <head> nên tải tệp CSS và tệp phông chữ song song, nhanh hơn rõ rệt so với ban-import và ban-moi-kieu.

Thông báo lỗi:@import are not allowed after any valid statement other than @charset and @import. @import url('https://fonts.googleapis.com/css2?family=Merriweather:wght@700&family=Source+Sans+3:wght@400&display=swap');

Câu 4
chọn `ban-link`
1.Nhanh hơn rõ rệt so với các bản tải phông hợp lệ khác: Trên cùng mức mạng Slow 4G
2.Đảm bảo tải phông chữ hợp lệ và không bị lỗi CSS