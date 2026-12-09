<p align="center"><img src="logo.png" alt="Live Cap" width="128"></p>

# Live Cap

Phụ đề trực tiếp và dịch realtime cho Windows. Ứng dụng nghe âm thanh từ **loa** (cuộc họp, video, người khác nói) và **micro** (giọng của bạn), hiện phụ đề ở một cửa sổ nổi, bản dịch ở cửa sổ bên cạnh, **phân biệt từng người nói qua giọng nói**, và lưu toàn bộ nội dung thành file song ngữ.

Việc nhận dạng giọng nói và phân biệt người nói chạy ngay trên máy bạn — âm thanh không được gửi đi đâu. Chỉ phần chữ cần dịch hoặc tóm tắt mới được gửi tới dịch vụ bạn chọn.

> Ứng dụng từng có tên *Live Captions* (đến bản 0.3.2) và *LiveQaptions* (bản 0.4.0 – 0.5.0); từ bản 0.6.0 là **Live Cap**, với biểu tượng mới. Nếu bạn đang dùng bản cũ, chỉ cần bấm **Cập nhật**: cài đặt, mô hình và lối tắt được chuyển theo.
>
> Đừng nhầm với tính năng *Live captions* có sẵn của Windows 11 — đó là một tính năng khác. Live Cap có biểu tượng chữ **LC** màu xanh neon.

## Cài đặt

1. Tải file `LiveCap-…-win64.zip` mới nhất tại trang [Releases](https://github.com/QuynhND/live-caption/releases/latest).
2. Giải nén vào một thư mục bất kỳ (ví dụ `D:\LiveCap`; đừng đặt trong `Program Files`).
3. Chạy `LiveCap.exe`. Nếu Windows hiện cảnh báo *Windows protected your PC*, bấm **More info → Run anyway** (ứng dụng chưa được ký số).

Lần chạy đầu tiên ứng dụng tự tải mô hình nhận dạng giọng nói (0,6–1,6 GB) và mô hình phân biệt người nói (29 MB), chờ tới khi dòng trạng thái báo **Sẵn sàng**.

**Máy có card NVIDIA:** cửa sổ chính sẽ hiện nút **Tải gói GPU** (1,3 GB, chỉ tải một lần). Nên tải: phụ đề nhanh và chính xác hơn rõ rệt. Máy không có card NVIDIA vẫn chạy được bằng CPU.

Yêu cầu: Windows 10 hoặc 11 (64-bit), có Internet cho lần đầu và khi dịch.

## Sử dụng

1. Bấm **● Bắt đầu**. Phụ đề hiện ngay khi có người nói: chữ nhạt là phần đang nghe, khi hết câu sẽ được thay bằng bản chính xác.
2. Bấm **■ Dừng** khi xong. Nội dung được lưu thành file; bấm **Mở file** để xem, **Thư mục** để mở nơi lưu.

Trên cửa sổ điều khiển:

| | |
|---|---|
| **Loa / Micro** | Chọn nguồn âm thanh cần ghi. Câu từ micro được đánh dấu `Tôi`. Dòng chữ nhỏ bên dưới cho biết đang thu từ thiết bị nào. |
| **Ngôn ngữ** | Ngôn ngữ đang nói (mặc định English UK) → ngôn ngữ dịch (mặc định tiếng Việt). |
| **Dịch bằng** | Nguồn dịch, xem [bên dưới](#nguồn-dịch). |
| **Phụ đề gốc / Bản dịch** | Bật, tắt từng cửa sổ phụ đề. |
| **Tóm tắt** | Tóm tắt cuộc họp, xem [bên dưới](#tóm-tắt-cuộc-họp). |
| **Người nói · Đặt tên…** | Hiện ra khi đã nhận ra ít nhất một giọng nói, xem [bên dưới](#phân-biệt-người-nói). |

Hai cửa sổ phụ đề: kéo để di chuyển, kéo mép để đổi cỡ, `A−` `A+` đổi cỡ chữ, 📌 giữ cửa sổ luôn nổi trên cùng. Phông chữ, màu chữ, màu nền, độ trong suốt: **Cài đặt → Giao diện** hoặc bấm chuột phải vào cửa sổ.

Mở ứng dụng lần thứ hai chỉ đưa cửa sổ đang chạy lên trước. Đóng cửa sổ điều khiển để thoát; nếu đang ghi, ứng dụng lưu xong rồi mới thoát.

## Phân biệt người nói

Live Cap nhận ra từng người qua giọng nói và ghi tên người đó trước mỗi câu: `Người 1`, `Người 2`… theo thứ tự họ lên tiếng, mỗi người một màu. Nhãn này có ở cả hai cửa sổ phụ đề, trong file lưu và trong bản tóm tắt.

- **Ai đang nói** luôn hiện trên thanh tiêu đề của cửa sổ phụ đề (cạnh chữ *Phụ đề gốc* / *Bản dịch*), kể cả khi câu dài đã đẩy tên ở đầu dòng ra khỏi khung nhìn.
- **Đặt tên thật.** Khi đã nhận ra ai đó, cửa sổ điều khiển hiện dòng *Người nói: …* kèm nút **Đặt tên…**. Bấm vào, gõ tên cho từng người (có câu đầu tiên họ nói để bạn nhận ra ai là ai) — tên thay cho `Người 1`… ở mọi nơi, kể cả các câu đã ghi và file đã lưu. Đặt tên được cả trong lúc ghi lẫn sau khi bấm Dừng.
- **Hai người nói nối nhau không nghỉ** (hỏi – đáp liền nhau) được tách thành hai dòng, mỗi dòng một người — kể cả khi một người chen vào vài giây rồi người kia nói tiếp.
- **Ứng dụng tự sửa nhãn.** Một câu có thể được đổi sang người khác sau vài giây, khi ứng dụng đã nghe thêm và chắc chắn hơn.
- **Một người bị tách thành hai nhãn?** Đặt cùng một tên cho cả hai nhãn (viết hoa hay viết thường đều được): từ đó họ là một người trong phụ đề, file lưu và bản tóm tắt.
- **Hai người bạn đã đặt hai tên khác nhau** không bao giờ bị ứng dụng tự gộp lại: các câu đã ghi giữ đúng tên bạn đặt.
- **Dòng “Chưa phân biệt được người nói”** ở cửa sổ điều khiển nghĩa là mô hình giọng nói chưa tải được (thường do mạng). Phụ đề vẫn chạy bình thường, chỉ không có tên người nói; ứng dụng thử tải lại khi bạn bấm Bắt đầu.
- **Micro** mặc định được coi là của bạn (`Tôi`). Nếu nhiều người dùng chung một micro (phòng họp), bật *Phân biệt cả người nói qua micro* trong **Cài đặt → Phụ đề**. Ở đó cũng tắt được toàn bộ tính năng này.

Giới hạn nên biết:

- Câu quá ngắn (“Yes”, “Okay”…, dưới khoảng 1 giây) không đủ để nhận ra giọng; những câu đó không có tên người nói (trong file ghi là `Loa`).
- Một người chỉ được coi là “người mới” sau khi nói liền một câu dài khoảng 2,5 giây trở lên; trước đó các câu ngắn của họ có thể chưa có tên.
- Lời chen ngang rất ngắn (dưới khoảng 2 giây) giữa lúc người khác đang nói, không có khoảng nghỉ, thường vẫn nằm chung dòng với người đang nói — nhất là khi hai giọng giống nhau.
- Hai người có giọng rất giống nhau, đường truyền kém hoặc nhiều người nói chồng lên nhau có thể bị nhận nhầm. Đây là nhận dạng tự động — hãy coi tên người nói là gợi ý, không phải biên bản chính xác tuyệt đối.
- Giọng nói chỉ được ghi nhớ trong một phiên: phiên sau, việc đánh số bắt đầu lại và tên cần đặt lại. Ứng dụng không lưu “dấu giọng nói” của ai ra đĩa.
- Người nói được phân biệt, **không được nhận diện**: ứng dụng không biết `Người 1` là ai cho tới khi bạn đặt tên.

Mô hình dùng để so giọng nói là [WeSpeaker CAM++](https://huggingface.co/Wespeaker/wespeaker-voxceleb-campplus-LM) (giấy phép Apache-2.0), được tải từ Hugging Face ở lần chạy đầu.

## Họp Teams, Zoom, Google Meet

Mở Live Cap, bấm **● Bắt đầu** rồi họp như bình thường — không cần cài gì vào ứng dụng họp.

- **Thiết bị âm thanh.** Windows có hai thiết bị mặc định: *loa mặc định* và *thiết bị liên lạc mặc định* (thường là tai nghe). Teams, Zoom… phát tiếng cuộc họp ra thiết bị liên lạc. Ở chế độ **Tự động**, Live Cap thu cả hai và dùng micro liên lạc, nên dù bạn nghe bằng loa hay tai nghe thì cuộc họp vẫn được ghi. Dòng chữ nhỏ dưới **Loa** và **Micro** cho biết đang thu từ đâu.
- **Cắm / rút tai nghe giữa chừng**, tai nghe Bluetooth chuyển chế độ, máy ngủ rồi mở lại: ứng dụng tự chuyển theo sau vài giây, không cần Dừng rồi Bắt đầu lại.
- **Nếu không thấy phụ đề:** trong ứng dụng họp bạn có thể đã chọn một loa khác hẳn (Teams: *Settings → Devices*). Hãy chọn đúng loa đó trong **Cài đặt → Âm thanh** của Live Cap, hoặc để ứng dụng họp dùng thiết bị mặc định.
- **Chia sẻ màn hình.** Các cửa sổ của Live Cap mặc định **không xuất hiện** trong phần chia sẻ hay quay màn hình — người dự họp không thấy phụ đề và bản dịch của bạn, còn bạn vẫn thấy bình thường (ảnh chụp màn hình cũng không có các cửa sổ này). Muốn mọi người cùng xem phụ đề: tắt *Ẩn các cửa sổ… khi chia sẻ hoặc quay màn hình* trong **Cài đặt → Giao diện**.
- **Micro.** Giọng của bạn được ghi (đánh dấu `Tôi`) kể cả khi bạn đang tắt tiếng trong ứng dụng họp; bỏ chọn **Micro** nếu chỉ cần ghi người khác. Nên dùng tai nghe để micro không thu lại tiếng loa.
- **Mạng chập chờn.** Phụ đề không cần mạng. Câu chưa dịch được sẽ được dịch bù khi mạng trở lại, nên file lưu không bị thiếu bản dịch.

## File lưu

Mỗi phiên tạo hai file, tự lưu vài giây một lần trong lúc ghi:

- **`.txt`** — bản gốc theo mốc thời gian và người nói, bên dưới là bản dịch, cuối cùng là tóm tắt (nếu có).
- **`.html`** — bản gốc và bản dịch đặt cạnh nhau theo từng dòng, có ô tìm kiếm và nút sao chép. Khi có nhiều người nói, đầu trang có một nút cho mỗi người: bấm để chỉ xem (và sao chép) các câu của người đó.

Trong **Cài đặt → Lưu trữ & Tóm tắt** bạn đổi được:

- **Thư mục lưu** — mặc định `Documents\Live Captions`.
- **Tên file** — mặc định `Live_captions_{ddmmyyyy}_{hhmmss}`. Gõ chữ bất kỳ kèm mã ngày giờ: `{ddmmyyyy}` `{yyyymmdd}` `{hhmmss}` `{hhmm}` hoặc từng phần `{dd}` `{mm}` `{yyyy}` `{hh}` `{mi}` `{ss}`. Ví dụ `Họp {yyyy}-{mm}-{dd} {hh}h{mi}` → `Họp 2026-11-12 09h30`. Tên trùng thì tự thêm `(2)`, `(3)`… chứ không ghi đè.

## Nguồn dịch

| Nguồn | Tốc độ | Cần gì |
|---|---|---|
| **Google Translate** (mặc định) | dưới 1 giây mỗi câu | Không cần gì |
| **Claude – gói subscription** | khoảng 5 giây mỗi câu | Máy đã cài và đăng nhập Claude Code |
| **Claude API** / **OpenAI** | tùy model | API key, nhập trong **Cài đặt → Dịch** |
| **Ollama** | tùy máy | Miễn phí; cài [Ollama](https://ollama.com) và tải một mô hình |

Google phù hợp cho họp thông thường. Các nguồn AI dịch theo ngữ cảnh, tự sửa từ nghe nhầm, hợp với nội dung chuyên ngành; khi dùng chúng, bản Google vẫn hiện trước rồi được thay bằng bản tinh chỉnh. API key được lưu trong Windows Credential Manager.

## Tóm tắt cuộc họp

Tóm tắt cần một nguồn AI. **Nếu máy chưa có nguồn nào, nút Tóm tắt bị tắt** — rê chuột lên nút để xem còn thiếu gì. Có ba cách bật:

- **Miễn phí:** cài [Ollama](https://ollama.com), mở Command Prompt và chạy `ollama pull qwen3:14b` (khoảng 9 GB, hợp với card 16 GB; card nhỏ hơn hãy chọn mô hình nhỏ hơn). Nội dung không rời máy.
- **Gói Claude đang có:** cài Claude Code và đăng nhập.
- **API key** của Claude hoặc OpenAI: nhập trong **Cài đặt → Dịch**.

Sau khi cài, vào **Cài đặt → Lưu trữ & Tóm tắt** bấm **Kiểm tra lại**. Ở đó cũng chọn được nguồn tóm tắt, ngôn ngữ tóm tắt và bật *Tự tóm tắt khi bấm Dừng*.

Bản tóm tắt biết ai nói câu nào (xem [Phân biệt người nói](#phân-biệt-người-nói)), nên có thể ghi rõ ai nêu ý kiến, ai nhận việc. Hãy đặt tên cho mọi người **trước khi** bấm Tóm tắt để bản tóm tắt dùng tên thật.

## Cập nhật

Khi có phiên bản mới, cửa sổ chính hiện nút **Cập nhật**: ứng dụng tự tải, thay file rồi mở lại. Cài đặt, API key, mô hình, gói GPU và các phiên đã lưu được giữ nguyên. Kiểm tra thủ công hoặc tắt việc tự kiểm tra trong **Cài đặt → Cập nhật**.

## Mẹo để phụ đề chính xác

- Điền tên riêng, tên sản phẩm, thuật ngữ vào **Cài đặt → Phụ đề → Từ điển thuật ngữ**. Đây là cách hiệu quả nhất.
- Dùng tai nghe khi họp, để micro không thu lại tiếng loa.
- Cần chính xác tối đa: chọn `large-v3` cho *Mô hình lượt chính xác* (tải thêm khoảng 3 GB, cần card NVIDIA).

## Lưu ý

- Tên người nói do máy tự nhận qua giọng nói và có thể nhầm, nhất là với câu ngắn hoặc khi nhiều người nói cùng lúc — xem các giới hạn ở mục [Phân biệt người nói](#phân-biệt-người-nói).
- Chế độ Tự động thu mọi thứ phát ra loa mặc định và thiết bị liên lạc: nhạc hay video bạn mở trong lúc họp cũng được ghi thành phụ đề. Chọn riêng một thiết bị trong **Cài đặt → Âm thanh** nếu chỉ muốn ghi cuộc họp.
- Google Translate là dịch vụ miễn phí không có cam kết; dùng dày đặc trong thời gian dài có thể bị giới hạn tạm thời. Khi đó ứng dụng tạm ngưng dịch phần chữ đang nói, vẫn dịch các câu hoàn chỉnh và dịch bù những câu bị sót.
- Nếu card đồ họa gặp sự cố giữa cuộc họp, ứng dụng tự chuyển sang nhận dạng bằng CPU (chậm hơn một chút) cho tới khi bạn mở lại ứng dụng.
