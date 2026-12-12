# Kiến trúc Trợ lý Python Pathlib

## 1. System overview

Trợ lý dành cho người mới học Python. Người dùng có thể hỏi bằng tiếng Việt về
đường dẫn, tệp và thư mục cục bộ, ví dụ nối đường dẫn, tạo thư mục cha, đọc tệp
UTF-8 và tìm tệp bằng `glob`. FAQ dựa trên tài liệu Python 3.12.

```text
Mic → SmallWebRTC → Deepgram STT → Ghép lượt nói (Silero VAD + Smart Turn)
                                      ↓
Loa ← SmallWebRTC ← Cartesia TTS ← ShopAIKey LLM ↔ search_knowledge → FAQ
```

VAD theo dõi âm thanh để nhận biết lúc người dùng nói. Smart Turn giúp quyết
định khi nào đủ thông tin để gửi câu đã phiên âm sang LLM. Bot ghi phần chữ của
các lượt vào `logs/transcript-*.jsonl`. [FAQ của dự án](knowledge/faq.md)

## 2. Thành phần và cấu hình chốt

| Thành phần | Provider / model | Tham số chính | Lý do chọn |
| --- | --- | --- | --- |
| STT | Deepgram `nova-3` | Tiếng Việt, nhận dạng theo luồng | CP1 có transcript khi thử từ trình duyệt. |
| LLM | ShopAIKey, `gpt-4o-mini` | Nhiệt độ 0,3, tối đa 300 token | Có âm thanh ở cả 5 câu trong lượt tuning, nhiều hơn các cấu hình còn lại. |
| TTS | Cartesia `sonic-3.6` | Giọng tiếng Việt Hai - Booking Desk | Đã tạo được âm thanh và phát qua WebRTC trong CP4. |
| VAD và chia lượt | Silero VAD, Smart Turn | `VAD_STOP_SECS=0.2`, `VAD_CONFIDENCE=0.7`, `ALLOW_INTERRUPTIONS=true` | Hai câu có khoảng dừng 440 ms vẫn được xử lý trọn lượt trong phép đo. |
| Kho kiến thức | 18 mục FAQ từ tài liệu Python 3.12 | `KB_TOP_K=3`, `KB_MIN_SCORE=0.2` | Kết quả tra cứu offline đạt 15/15 với ngưỡng này. |

## 3. Grounding và an toàn

System prompt yêu cầu trả lời ngắn bằng tiếng Việt. Với câu hỏi kiến thức,
LLM phải gọi `search_knowledge` và chỉ dùng nội dung công cụ trả về.
Khi `found=false`, bot nói rằng tài liệu chưa có thông tin và mời hỏi chủ đề
khác. Với câu mơ hồ hoặc nghe không rõ, bot hỏi lại một câu ngắn.

Transcript lưu thời điểm, mã phiên, vai trò và văn bản hội thoại. Cờ
`interrupted` cho biết một lượt trả lời bị ngắt. Khoá API nằm trong `.env`
và file này được Git bỏ qua. Báo cáo chỉ trích các đoạn cần dùng để đánh giá.

## 4. Thí nghiệm tuning

Mốc so sánh là cấu hình đã chạy ở CP1–CP3. Các lượt đo dùng FAQ `pathlib`,
Deepgram `nova-3`, ShopAIKey `gpt-4.1-mini`, Cartesia `sonic-3.6` với giọng Hai,
`LLM_MAX_TOKENS=300`, `VAD_STOP_SECS=0.2`, `VAD_CONFIDENCE=0.7`,
`ALLOW_INTERRUPTIONS=true`, `KB_TOP_K=3` và `KB_MIN_SCORE=0.2` ở cấu hình mốc.
Mỗi biến thể đổi một tham số. Mỗi cấu hình mở một phiên WebRTC mới và chạy cùng
năm clip theo thứ tự sau:

1. Tạo thư mục con nhưng folder cấp trên chưa có thì sao?
2. Cách đọc toàn bộ tệp tiếng Việt dạng văn bản UTF-8?
3. Muốn append vào cuối file, giữ lại chữ cũ thì sao?
4. Resolve để biết đường dẫn đầy đủ được không?
5. Đọc dữ liệu bảng Excel bằng pandas như thế nào? (ngoài phạm vi)

Clip được tạo bằng giọng Linh của macOS, tốc độ 165 từ/phút, mono 16 kHz.
Câu 1 và câu 3 có khoảng ngừng 440 ms giữa hai vế. Một client aiortc phát
âm thanh qua SmallWebRTC và đo từ cuối clip gửi đến khung âm thanh trả về đầu
tiên vượt ngưỡng RMS 75 trên PCM 16 bit. Số liệu đo trên MacBook Pro Intel Core i7,
RAM 16 GB, macOS 15.5, Docker Linux x86_64, Python 3.12.16, Pipecat 1.18.0.
Client và bot chạy trong cùng container, còn ba dịch vụ xử lý được gọi qua mạng.

Một lượt bị cắt lời khi bot chốt lượt nói hoặc phát âm thanh trước khi clip
kết thúc quá 50 ms. Một câu được tính đúng khi bot phát được câu trả lời đúng
theo FAQ, hoặc từ chối đúng câu ngoài phạm vi. Lượt chưa có âm thanh sau 34 giây
tính từ khi bắt đầu phát clip được tính vào mẫu số chất lượng. Latency trung bình
dùng các lượt thực sự nhận được âm thanh trong cửa sổ đo.

| # | Thay đổi so với mốc | Có âm thanh / tổng | Latency TB (s) | Số lần bị cắt lời | Đúng / tổng | Nhận xét |
| --- | --- | ---: | ---: | ---: | ---: | --- |
| 0 | Cấu hình mốc ở trên | 1/5 | 10,15 | 0 | 1/5 | Câu 1 trả lời đúng về `mkdir(parents=True)`. Bốn lượt còn lại không có âm thanh trong cửa sổ đo. |
| 1 | `VAD_STOP_SECS=0.6` | 0/5 | — | 0 | 0/5 | STT có transcript cả năm câu. Log chưa có yêu cầu TTS trong cửa sổ đo. |
| 2 | `VAD_STOP_SECS=0.9` | 0/5 | — | 0 | 0/5 | Log ghi nhận lỗi 429 ở LLM. |
| 3 | `LLM_MAX_TOKENS=150` | 0/5 | — | 0 | 0/5 | Giảm giới hạn token chưa tạo được phản hồi phát tiếng trong lượt đo này. |
| 4 | `LLM_MODEL=gpt-4o-mini` | 5/5 | 8,10 | 0 | 3/5 | Đọc UTF-8, ghi nối tệp và từ chối câu về pandas đúng. Hai câu về tạo thư mục và `resolve()` bị phiên âm sai và bot từ chối. |

Dấu — biểu thị không đo được âm đầu tiên. Mốc chỉ có một lượt đo được
latency, nên hai giá trị trung bình dùng số lượt khác nhau. Mốc và biến thể VAD
0,9 giây gặp lỗi 429 ở LLM. Các cấu hình được chạy tuần tự, vì vậy tải của
gateway có thể thay đổi giữa các lượt đo. Hai clip có khoảng ngừng giữa câu
không làm bot chốt lượt sớm, kể cả ở mốc 0,2 giây.

Cấu hình chốt cho lượt chạy tiếp theo dùng `LLM_MODEL=gpt-4o-mini` vì phát
được âm thanh ở cả 5 câu và có số câu đúng cao nhất trong đợt thử. Cấu hình
dùng `VAD_STOP_SECS=0.2` và `LLM_MAX_TOKENS=300`.
Độ trễ từng câu của cấu hình chốt lần lượt là
6,95 s, 7,14 s, 9,28 s, 7,04 s và 10,07 s. Trong hai lượt trả lời sai,
Deepgram nhận dạng cụm nói về thư mục thành “fail the” và từ `resolve` thành
“Ri rồi”. Đây là các lỗi cần kiểm tra lại bằng giọng người ở CP5.

Số đo từng câu và mã phiên transcript được lưu cục bộ trong
`logs/cp4-tuning.json`.

## 5. Failure policy

| Tình huống | Hành vi mong muốn | Đã kiểm tra? |
| --- | --- | --- |
| Câu hỏi ngoài tài liệu | Từ chối lịch sự, gợi ý chủ đề khác | Có. Bot từ chối câu hỏi về thời tiết Hà Nội trong lượt demo. |
| STT nghe sai hoặc câu mơ hồ | Hỏi lại một câu ngắn | Có. Trong lúc tập demo, bot đề nghị lặp lại câu hỏi về cách đọc tệp vì phiên âm thiếu ý. |
| Người dùng ngắt lời | Dừng phần đang đọc và chuyển sang lượt mới | Có. Khoảng 01:17 trong video, log ghi người dùng bắt đầu nói và bot dừng phát sau đó 6 ms. Bot tiếp tục trả lời câu mới về ghi thêm nội dung vào tệp. |
| Provider trả 401, 429 hoặc hết thời gian chờ | Hiện lỗi trong sự kiện hoặc log để người dùng kiểm tra key, credit và thử lại | Có log 401 và 429. CP4 có lượt hết cửa sổ đo 34 giây. Cửa sổ đo thuộc phép thử. |
| Người dùng im lặng lâu | Chờ lượt nói mới. Pipeline hiện chưa có bước tự nhắc hoặc tự kết thúc khi im lặng. | Hành vi này được xác nhận qua cấu hình pipeline. |

## 6. Reproducibility

Môi trường đã chạy là Python 3.12.16 và Pipecat 1.18.0 trong Docker Linux
x86_64. Máy thử là MacBook Pro Intel Core i7, RAM 16 GB, macOS 15.5.
Trình duyệt kết nối qua localhost. Deepgram, ShopAIKey và Cartesia được gọi
qua mạng nên thời gian phản hồi còn phụ thuộc tải dịch vụ.

Cài theo [README](README.md), rồi cấu hình `.env` theo mục 2. Khi dùng bộ ba
nhà cung cấp trong báo cáo, đặt `STT_PROVIDER=deepgram`,
`LLM_PROVIDER=openai`, `LLM_BASE_URL=https://api.shopaikey.com/v1` và
`TTS_PROVIDER=cartesia`. Điền key của từng dịch vụ và ID giọng Cartesia,
sau đó chạy:

```bash
voice-agent check --online
voice-agent run
voice-agent eval
```

Với image Docker local `day26-voice-agent:local` trên máy đã thử, mở client
ở `http://localhost:7861/client` sau khi chạy:

```bash
docker run --rm -it -p 127.0.0.1:7861:7860 -v "$PWD:/lab" \
  day26-voice-agent:local voice-agent run --host 0.0.0.0
```
