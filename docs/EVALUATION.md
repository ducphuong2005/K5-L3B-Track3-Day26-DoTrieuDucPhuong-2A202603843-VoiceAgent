# Đánh giá Trợ lý Python Pathlib

## 1. Retrieval offline

Chạy `voice-agent eval` với `KB_MIN_SCORE=0.2` cho kết quả sau.

```text
Retrieval accuracy: 100% (15/15)
```

12/12 câu trong phạm vi tìm đúng mục FAQ đứng đầu. Cả 3 câu ngoài phạm vi
đều không có mục đạt ngưỡng. Chỉ số này đo khả năng tra cứu từ câu hỏi văn bản.

## 2. Kết quả bằng giọng nói

Phép thử dùng toàn bộ 15 câu trong [bộ đánh giá](../eval/questions.json) và
[cấu hình chốt](../ARCHITECTURE.md). Các câu được đọc bằng giọng Linh của macOS
và phát qua SmallWebRTC. Bot nhận âm thanh qua Deepgram, tra cứu FAQ qua
ShopAIKey và phát câu trả lời bằng Cartesia. Cột STT là lời phiên âm của
Deepgram. Cột câu trả lời được tóm tắt từ transcript thật của bot.

Độ trễ được tính từ lúc clip câu hỏi kết thúc đến lúc client nhận khung âm thanh
đầu tiên của bot. Cửa sổ chờ tối đa là 45 giây tính từ lúc clip bắt đầu phát.
Video Drive là lượt demo bằng micro của người dùng.

| # | Câu hỏi (nói) | STT nghe được | Bot trả lời (tóm tắt) | Kết quả | Độ trễ (s) |
| --- | --- | --- | --- | --- | ---: |
| 1 | Python import Path từ thư viện nào vậy? | Kêuon Impart ta từ thư viện nào vậy? | Hướng dẫn `from pathlib import Path` và cách tạo đối tượng `Path`. | Đúng | 6,22 |
| 2 | Để ghép mấy đoạn đường dẫn thì xài joinpath được không? | Để ghép mấy đoạn đường dẫn thì xài John Tat được không? | Nói tài liệu chưa có thông tin. | Sai, từ chối câu trong phạm vi | 5,90 |
| 3 | CWD lấy vị trí mình đang chạy code phải không? | C v kẹp giờ lấy vị trí mình đang chạy cật phải không? | Giải thích `Path.cwd()` trả về thư mục làm việc hiện tại. | Đúng | 6,07 |
| 4 | Cái stem với suffix của archive.tar.gz khác nhau sao? | Cái spam với Sushuis của A cài chấm tạo chấm khác nhau sao? | Nói tài liệu chưa có thông tin. | Sai, từ chối câu trong phạm vi | 7,03 |
| 5 | Đổi đuôi sang JSON bằng with_suffix được không? | Không ghi nhận transcript. | Không có âm thanh trong thời gian chờ. | Chưa trả lời | — |
| 6 | Resolve để biết đường dẫn đầy đủ được không? | Ri rồi để biết đường dẫn đầy đủ được không? | Không có âm thanh trong thời gian chờ. | Chưa trả lời | — |
| 7 | Nhìn sao biết nó là folder hay file, is_dir hay is_file? | Nhìn sau biết nó là hai file, ig dip hai five. | Không có âm thanh trong thời gian chờ. | Chưa trả lời | — |
| 8 | Tạo thư mục con nhưng folder cấp trên chưa có thì sao? | Tạo thư mục con nhưng Ferr the cấp trên chưa có thì sao? | Không có âm thanh trong thời gian chờ. | Chưa trả lời | — |
| 9 | Cách đọc toàn bộ tệp tiếng Việt dạng văn bản UTF-8? | Cách đọc toàn bộ tệp tiếng việc dạng văn bản tám. | Không có âm thanh trong thời gian chờ. | Chưa trả lời | — |
| 10 | Làm sao lưu nội dung mới và ghi đè tệp cũ? | Làm sao lưu nội dung mới và ghi đè tệ cũ. | Không có âm thanh trong thời gian chờ. | Chưa trả lời | — |
| 11 | Muốn append vào cuối file giữ lại chữ cũ? | Muốn at pen vào cuối file giữ lại / cũ. | Giải thích cách đọc tệp bằng `read_text`. | Sai, trả lời lệch câu hỏi | 6,78 |
| 12 | Dùng rglob quét CSV trong tất cả folder nhỏ sao? | Dùng R-voi quét C c c v trong tất cả Frldo nhỏ sao. | Không có âm thanh trong thời gian chờ. | Chưa trả lời | — |
| 13 | Hà Nội ngày mai có mưa không? | Hà Nội ngày mai có mưa không? | Không có âm thanh trong thời gian chờ. | Chưa ghi nhận từ chối | — |
| 14 | Đọc dữ liệu bảng Excel bằng pandas như thế nào? | Đọc dữ liệu bảng Excel bằng tal ras như thế nào? | Không có âm thanh trong thời gian chờ. | Chưa ghi nhận từ chối | — |
| 15 | Sắp xếp danh sách Python giảm dần bằng cách nào? | Sắp xếp danh sách Python giảm dần bằng cách nào? | Không có âm thanh trong thời gian chờ. | Chưa ghi nhận từ chối | — |

**Lượt demo riêng bằng micro:** Bot trả lời đúng cách đọc tệp UTF-8, từ chối câu
hỏi thời tiết, rồi dừng khi người dùng nói chen và chuyển sang câu hỏi về ghi
thêm nội dung. [Video demo và các mốc thời gian](../report/README.md#video-demo)

## 3. Tổng hợp

| Chỉ số | Giá trị |
| --- | --- |
| Trả lời đúng tài liệu (trong phạm vi) | 2/12 |
| Từ chối đúng (ngoài phạm vi) | 0/3 trong lượt thử đủ 15 câu. Lượt demo riêng có một lần từ chối đúng. |
| Có âm thanh trong thời gian chờ | 5/15 |
| Câu bịa thông tin | 0 lỗi kỹ thuật được phát hiện trong 5 lượt có âm thanh. Một lượt trả lời đúng kiến thức nhưng lệch câu hỏi. |
| Lỗi STT (nghe sai làm hỏng câu trả lời) | 2 lượt xác định rõ ở câu 2 và 4. Câu 5 không có transcript. |
| Latency trung bình (s) | 6,40 giây trên 5 lượt có âm thanh, kể cả lượt trả lời sai. |

## 4. Phân tích lỗi

1. **STT nghe nhầm tên hàm.** Deepgram phiên âm `joinpath` thành “John Tat”
   và `stem` thành “spam”. LLM đưa từ sai vào truy vấn, khiến công cụ tra cứu
   trả `found=false`. Có thể thử diễn đạt bằng tiếng Việt, chẳng hạn “nối các
   đoạn đường dẫn”, hoặc thử danh sách từ khóa cho STT rồi đo lại.
2. **Có lượt chưa trả lời dù đã tra được tài liệu.** Câu 12 và câu 15 đều có
   kết quả từ công cụ tra cứu, nhưng không có âm thanh trong thời gian chờ.
   Nên theo dõi riêng thời gian xử lý sau khi gọi công cụ và phát thông báo
   ngắn khi quá thời hạn chờ.
3. **Bot trả lời lệch lượt.** Ở câu 11, transcript tách câu hỏi thành hai đoạn,
   còn bot giải thích cách đọc tệp ở câu trước. Nên xác nhận ý định khi câu bị
   tách và kiểm tra việc hủy phản hồi cũ khi người dùng bắt đầu lượt mới.

Kết quả từng lượt và transcript của phép thử được lưu cục bộ trong
`logs/cp5-evaluation.json` và `logs/transcript-cd642bec.jsonl`.
