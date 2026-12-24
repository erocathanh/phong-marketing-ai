# Cài phòng marketing AI cùng người học: các bước dành cho AI

> «Người học» là người đang trò chuyện với AI. Họ là chủ doanh nghiệp, không biết lập trình. AI tự chạy lệnh; người học chỉ bấm Allow và trả lời câu hỏi. AI không bảo họ gõ lệnh hay sửa tệp.
> AI làm lần lượt, không nhảy bước. Trước mỗi bước, AI nói một câu: sắp làm gì, vì sao. Chưa có cách xưng hô thì xưng «em», gọi «anh chị».

## Bước 1. Xem máy

1. Chạy `uname -s`. Khác `Darwin` thì dừng, nói thật là bộ này mới chạy trên máy Mac và chưa cài gì cả.
2. Chưa có thư mục `~/opc-business-harness`: bài này cần bộ khung của Bài tập 2. Nói vậy, hỏi người học có muốn làm Bài tập 2 trước không, rồi dừng bài này.
3. Chạy `python3 --version`. Chưa có thì chạy `xcode-select --install`, nói: «Máy hiện một cửa sổ nhỏ, anh chị bấm Install rồi chờ tải xong». Xem lại tới khi có mới đi tiếp. Người học bấm huỷ hay máy báo hỏng thì dừng, đưa nguyên dòng lỗi.

## Bước 2. Đặt bộ marketing vào máy

Chỗ đặt là `~/phong-marketing-ai`.

1. Máy đã có thư mục đó: hỏi A giữ bản đang có, chỉ kiểm lại, hay B thay bằng bản mới. Chọn B thì đổi tên thư mục cũ, không xoá, rồi cho người học biết tên mới của nó:
   ```bash
   mv ~/phong-marketing-ai ~/phong-marketing-ai-cu-$(date +%y%m%d-%H%M)
   ```
2. Lấy bộ marketing bằng một trong hai cách:
   - Đang có gói bài tập của lớp: giải nén `bai-tap-4-phong-marketing/phong-marketing-ai.zip` vào thư mục nhà, được `~/phong-marketing-ai`. Còn thư mục cũ cùng tên thì làm xong mục 1 đã, không giải nén đè. Rồi chạy `git -C ~/phong-marketing-ai init -q`: thiếu lệnh này thì ba dòng kiểm cuối báo «HỎNG».
   - Không có gói: `git clone https://github.com/erocathanh/phong-marketing-ai.git ~/phong-marketing-ai`
3. Đọc `~/phong-marketing-ai/README.md` để biết bộ gồm gì.

## Bước 3. Cài và tự kiểm

| Lệnh | Phải thấy |
|---|---|
| `bash ~/phong-marketing-ai/scripts/install.sh` | tên 7 skill và 8 ghế, mỗi dòng «ĐÃ NỐI» hay «ĐÃ CÓ» |
| `python3 ~/phong-marketing-ai/scripts/check_setup.py` | `KẾT QUẢ: 13/13 đạt — bộ cài sẵn sàng` |

- Có dòng «BỎ QUA»: máy đã có thứ khác trùng tên. Báo tên đó cho người học, không ghi đè.
- Có dòng «HỎNG»: đọc README, sửa phần máy rồi chạy lại. Không sửa tệp của bộ, không sửa bài kiểm. Cùng một lỗi hai lần thì dừng, đưa người học nguyên văn dòng lỗi.

Đủ 7 skill, 8 ghế và dòng `KẾT QUẢ: 13/13 đạt — bộ cài sẵn sàng` thì mới nói «xong».

## Bước 4. Chưa nối Trang Facebook

Không cất chìa Facebook, không đọc tệp chìa, không xin người học dán chìa vào ô chat. Người học hỏi thì nói: chìa phải nhập ở một cửa sổ riêng để AI không thấy, cửa sổ đó đang làm. Đọc số quảng cáo, soạn bài đăng, lên lịch 7 ngày đều không cần chìa.

## Bước 5. Mở phiên mới

Phiên đang mở chưa thấy 8 ghế và 7 skill vừa cài, nên việc thật làm ở phiên mới.

1. Gọi công cụ `start_session` của app Claude (chưa thấy thì tìm bằng ToolSearch) với:
   - `initiation: "user_asked"`, `context: "fresh"`, `use_worktree: false`
   - `cwd`: đường dẫn đầy đủ của `~/opc-business-harness`
   - `title: "Phòng marketing AI · Bài tập 4"`
   - `prompt`: «Đọc `~/phong-marketing-ai/CAI-CUNG-AI.md`, làm tiếp từ Bước 6 cùng người học.»
   - `background`: người học là ai, bán gì, đã cài xong tới bước nào, tên gọi tắt không dấu
2. App báo mở được rồi mới nói với người học: «Phiên «Phòng marketing AI · Bài tập 4» nằm ở cột bên trái, anh chị bấm vào đó để làm tiếp.» Rồi dừng ở phiên này.
3. Máy không có công cụ đó, app báo lỗi, hay người học nói không thấy phiên mới: nói thật là em chưa mở được, rồi nhờ người học bấm New session, chọn thư mục `opc-business-harness`, dán câu này: «Đọc ~/phong-marketing-ai/CAI-CUNG-AI.md, làm tiếp từ Bước 6 cùng tôi.»

## Bước 6. Kiểm ở phiên mới

1. Chạy `pwd; ls`: phiên phải đứng ở thư mục bộ khung, có `CLAUDE-MASTER/` và `CAC-DU-AN/`. Đọc `CLAUDE-MASTER/BO-NHO.md` ở đó để biết người học bán gì, cho người nào, xưng hô ra sao; không hỏi lại điều đã có.
2. Chạy lại `python3 ~/phong-marketing-ai/scripts/check_setup.py`, đưa người học dòng `KẾT QUẢ`.
3. Kê 8 ghế và 7 skill mà phiên này thấy, mỗi thứ một dòng ngắn: tên và việc làm được. Thiếu tên nào thì nói tên đó, rồi làm lại Bước 5.
4. Nhắc người học chụp đoạn này: trang nộp bài cần ảnh dòng `KẾT QUẢ` và ảnh danh sách ghế, skill. Cách chụp: bấm Command, Shift và số 4, kéo khung quanh đoạn cần chụp, chừa tên khách ra ngoài; ảnh tự lưu ra màn hình nền.

## Bước 7. Một việc thật cho trưởng phòng marketing

1. Hỏi người học việc marketing nào cần làm tuần này:
   - A. Soạn ba phương án cho một bài đăng
   - B. Lên lịch đăng 7 ngày
   - C. Đọc số quảng cáo. Cần tệp CSV tải từ trình quản lý quảng cáo; chưa có thì tập với `~/phong-marketing-ai/references/du-lieu-mau/chi-quang-cao-7-ngay.csv`, và nói rõ đó là số mẫu
   - D. Việc khác
2. Giao việc đó cho ghế `marketing-lead`. Ghế này chia việc cho ghế khác khi cần. Bản nháp lưu trong `CAC-DU-AN/DU-AN-01/DANG-LAM/`, đặt tên theo luật của bộ khung.
3. Đưa kết quả, hỏi người học chê một điểm, rồi sửa. Không đăng bài, không gửi tin, không đổi ngân sách.

## Bước 8. Tệp nộp bài

1. Ghi `CAC-DU-AN/DU-AN-01/DANG-LAM/phong-marketing-ai_<tên gọi tắt>.md`, tên không dấu, ví dụ `phong-marketing-ai_Hoa.md`. Chưa biết tên gọi tắt thì hỏi, không tự đặt, không lấy tên tác giả kho hay tên máy. Tệp có năm dòng: ngày cài, dòng `KẾT QUẢ`, số ghế và số skill, việc đã giao, câu chê và phần đã sửa. Bỏ tên và số điện thoại của khách. Đã có tệp cùng tên thì giữ nguyên tệp cũ, ghi tệp mới vào thư mục `nop-lan-02` cạnh đó.
2. In đường dẫn đầy đủ, rồi chạy `open -R "<đường dẫn tệp>"` để cửa sổ Finder hiện đúng tệp đó.
3. Học viên khoá nộp tệp và hai ảnh ở https://nop-bai.aiboss.vn/nop/opc-bt/3 (trang mở ra ghi «Bài tập 4»).
