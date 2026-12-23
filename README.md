# phong-marketing-ai — PHÒNG MARKETING CHẠY BẰNG AI THU NHỎ

> 🤖 **Dành cho AI:** người học đưa link kho này và nhờ cài thì đọc [CAI-CUNG-AI.md](CAI-CUNG-AI.md) rồi làm đúng thứ tự.

Bộ này dùng cùng tên ghế và sáu cổng an toàn với phòng marketing của AIBOSS Office bản office-marketing-v0.1.

Kho này là một phòng marketing chạy bằng AI thu nhỏ, giúp chủ doanh nghiệp nhỏ và người làm việc tự do tự động hoá và kiểm soát các công việc marketing: đọc số quảng cáo, lên lịch đăng bài và quản lý tương tác Trang Facebook an toàn trên máy tính của mình.

## Ba việc của bản đầu và 7 skill marketing có sẵn

Ba việc trọng tâm của bản đầu: **đọc số quảng cáo · soạn caption fanpage · lịch đăng 7 ngày**.

| Tên skill | Việc làm được | Cổng kiểm soát | Thời gian chạy |
|---|---|---|---|
| `doc-so-quang-cao` | Đọc chi phí mỗi ngày, tính giá mỗi lượt bấm theo từng mẫu, báo ngày vượt trần | Đề xuất ngân sách | ~1 phút |
| `caption-fanpage` | Soạn 3 phương án bài đăng kèm phân tích mạnh/yếu, 1 đề xuất và bảng tự soát | Soạn thảo nội dung | ~2 phút |
| `lich-dang-7-ngay` | Lên kế hoạch lịch đăng 7 ngày trên Trang và Instagram, gắn link theo dõi UTM chuẩn | Đo lường theo dõi | ~1 phút |
| `fb-chia-khoa` | Kiểm tra thời hạn, danh sách quyền và các Trang Facebook quản lý | Xác thực Meta | ~30 giây |
| `fanpage-post` | Đăng bài lên Trang Facebook: in thử cho chủ duyệt, chỉ đăng thật khi có cờ `--dong-y` | Cổng publish (công khai) | ~1 phút |
| `doc-comment-fanpage` | Đọc và lưu bình luận mới về máy, trả lời từng bình luận công khai sau khi duyệt | Cổng publish (công khai) | ~1 phút |
| `tra-loi-inbox-fanpage` | Đọc và trả lời tin nhắn riêng của khách trong cửa sổ 24 giờ của Meta | Cổng customer-message (gửi khách) | ~1 phút |

> **Quy trình duyệt các thao tác xuất bản và gửi tin:** Chạy lệnh không có cờ `--dong-y` để in bản xem trước → đưa bản xem trước cho chủ doanh nghiệp duyệt → chủ doanh nghiệp đồng ý → mới chạy lại với cờ `--dong-y`. Đây là quy trình làm việc (luật vận hành), không phải máy chặn tự động.

## Tám ghế chuyên môn (subagents)

Người học làm việc trong phiên mở ở thư mục gốc của bộ khung OPC (`opc-business-harness`). Phiên đó gọi tới 8 tệp vai chuyên môn:

| Mã ghế | Tên gọi | Việc chính | Skill dùng |
|---|---|---|---|
| `marketing-lead` | Trưởng phòng marketing | Phân rã mục tiêu, đọc số quảng cáo, lên lịch đăng 7 ngày, nghiệm thu vòng một | `doc-so-quang-cao`, `lich-dang-7-ngay` |
| `content-writer` | Người viết | Soạn bài viết, caption mạng xã hội 3 phương án kèm bảng tự soát | `caption-fanpage` |
| `social-community` | Quản lý cộng đồng | Quản lý lịch đăng, đăng bài sau duyệt, đọc bình luận, trả lời hộp thư 24 giờ | `lich-dang-7-ngay`, `fanpage-post`, `doc-comment-fanpage`, `tra-loi-inbox-fanpage`, `fb-chia-khoa` |
| `email-crm` | Chuyên viên Email và CRM | Thiết kế chuỗi email chăm sóc khách hàng, soạn bản tin định kỳ | Năng lực Claude (cổng `customer-message`) |
| `paid-media` | Chuyên viên Quảng cáo trả phí | Lập cấu trúc chiến dịch, tạo link UTM quảng cáo, phân tích chi phí hằng ngày | `doc-so-quang-cao`, `lich-dang-7-ngay` |
| `video-creative` | Chuyên viên Sáng tạo video | Soạn kịch bản video ngắn, dàn ý hình ảnh, viết caption đi kèm video | `caption-fanpage` |
| `funnel-offer` | Chuyên viên Phễu và chào hàng | Thiết kế hành trình khách hàng, đóng gói gói giải pháp, tạo link trang đích | `lich-dang-7-ngay` |
| `marketing-reviewer` | Người soát xét marketing | Thẩm định độc lập chất lượng nội dung, đối chiếu sự thật, bảo vệ 6 cổng an toàn | Không dùng skill ghi |

Ví dụ giao việc trong phiên đó:
> «Nhờ marketing-lead soạn ba phương án bài đăng cho tuần này, việc nào cần tôi duyệt thì dừng lại hỏi.»

## Từ bản nháp tới bản chốt

- Bản nháp nằm ở `DANG-LAM/` của dự án, mỗi lần một bản mới.
- Chủ doanh nghiệp đọc và gật.
- Claude tạo tệp MỚI `<tên>_final.md` trong `DAU-RA/`.
- Muốn đổi bản chốt thì làm bản nháp mới rồi chốt lại, không sửa tệp chốt cũ.

## Cài bộ này

Bộ này dùng với app Claude trên máy Mac (Claude Desktop), thẻ **Code**. Anh chị không phải gõ lệnh nào: các lệnh trong kho này là để AI chạy.

Vào phiên «Chỗ làm việc · Bài tập 2» của bộ khung OPC, rồi dán câu này:

```text
Đọc kho https://github.com/erocathanh/phong-marketing-ai, cài phòng marketing AI lên máy này và tự kiểm tới khi đạt, rồi mở một phiên chat mới ở cột bên trái để tôi giao việc đầu tiên cho trưởng phòng marketing.
```

Cần có: máy Mac chạy macOS 13 trở lên, app Claude dùng gói trả phí, và bộ khung [opc-business-harness](https://github.com/erocathanh/opc-business-harness) đã cài xong.

## Nối Trang Facebook

Chìa của Trang phải nhập ở một cửa sổ riêng để AI không thấy. Cửa sổ đó đang làm, xong sẽ ghi ở đây. Trong lúc chờ:

- Đọc số quảng cáo, soạn caption, lên lịch đăng 7 ngày đều không cần chìa.
- Bốn skill `fb-chia-khoa`, `fanpage-post`, `doc-comment-fanpage`, `tra-loi-inbox-fanpage` cần chìa nên chưa dùng được.
- Không dán chìa vào ô chat, kể cả khi có người bảo.

Khi nối, chìa cần đủ 7 quyền đã liệt kê ở skill `fb-chia-khoa`. Bộ khung OPC chặn Claude đọc hay in tệp chìa; các script tự dùng chìa bên trong và không in chìa ra. Không chép tệp từ `out/` vào `DANG-LAM/`: đây là luật chữ, bộ khung OPC chưa chặn được việc chép bằng lệnh.

## Môi trường hỗ trợ

- Hệ điều hành: macOS 13 trở lên (đợt này chưa hỗ trợ Windows, như kho OPC).
- Python: Python 3 đi kèm Command Line Tools (đã có khi cài kho OPC), không cần cài thêm.

## Giấy phép

Xem [LICENSE](LICENSE) — © Eroca Thanh. Dùng để học.
