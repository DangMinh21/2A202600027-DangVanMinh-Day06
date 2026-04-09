# Individual Reflection
##### Họ và tên: Đặng Văn Minh
##### MSHV: 2A202600027

## 1. Role

Lab lead — phụ trách phân công công việc cho nhóm, dẫn dắt định hướng sản phẩm, và chịu trách nhiệm toàn bộ phần prototype lẫn demo day.
[Xem repo sản phẩm tại đây](https://github.com/DangMinh21/Nhom09-E403-Day06)

## 2. Đóng góp cụ thể

- **AI Product Canvas + User Stories 4 paths**: Xác định user (hành khách VNA), pain point (tra cứu thông tin rời rạc qua nhiều trang), thiết kế 4 features × 4 paths (happy / low-confidence / failure / correction) — output là `spec-final.md` phần 1 và 2.
- **Prototype end-to-end**: Thiết kế kiến trúc agent (FastAPI + OpenAI function calling), implement 8 tools, viết system prompt qua nhiều vòng iterate, tích hợp Langfuse để observe trace/cost/latency — output là toàn bộ thư mục `Prototype/nemo-backend/`.
- **Demo**: Quay video demo + Poster (`demo.mp4`, `Poster.pdf`), chuẩn bị script trình bày cho buổi demo day.

## 3. SPEC mạnh nhất / yếu nhất

- **Mạnh nhất**: Canvas — vì được build trực tiếp từ quan sát người dùng thật. Pain point "mở 5–6 tab để tra cứu" là trải nghiệm thực tế, nên Value proposition rõ ngay từ đầu. Failure modes cũng mạnh vì được test thực tế qua 18 test cases.
- **Yếu nhất**: ROI — 3 kịch bản conservative / realistic / optimistic thực ra chỉ khác nhau ở số user, assumption nền giống nhau. Lẽ ra phải tách rõ hơn: conservative = chỉ dùng nội bộ tại 1 sân bay, optimistic = tích hợp app mobile VNA toàn quốc, với cost structure và benefit khác hẳn nhau.

## 4. Đóng góp khác

- Iterate system prompt qua 4 phiên bản — v1 bị hallucinate tuyến bay không có, v4 đã ổn định với instruction phạm vi rõ ràng + chống prompt injection.
- Review và debug code của các thành viên: phát hiện bug alias tên thành phố → mã IATA thiếu một số tuyến, sửa trực tiếp trong `tools/flights.py`.
- Setup Langfuse để nhóm có thể quan sát được toàn bộ reasoning chain — giúp debug nhanh khi tool call sai.

## 5. Điều học được

Trước hackathon, tôi nghĩ "xây sản phẩm AI" là chọn model rồi gọi API. Sau hôm nay mới hiểu: giá trị sản phẩm không nằm ở model — nằm ở việc xác định đúng pain point + SPEC rõ ràng và thiết kế tool kit đúng cho nó. Nemo chạy được gpt-4o-mini rẻ tiền nhưng vẫn trả lời tốt vì 8 tools được thiết kế sát với hành vi người dùng thật. Đây là điều không học được từ tutorial — phải build thật mới thấy.

## 6. Nếu làm lại

Sẽ test system prompt từ buổi tối Day 5, trước khi viết một dòng code nào. Quy trình chuẩn nhất: **Pain point → Canvas (30 phút) → Danh sách tool cần thiết → Viết system prompt + test thủ công trên Playground → Build từng tool → Gắn UI → Polish**.

Thực tế hôm nay nhóm build UI trước khi system prompt ổn định — dẫn đến phải sửa lại cả prompt lẫn UI khi phát hiện tool call sai. Nếu làm theo thứ tự đúng, tiết kiệm được ít nhất 2 giờ.

## 7. AI giúp gì / AI sai ở đâu

**AI giúp:**
- Claude Code scaffold toàn bộ cấu trúc FastAPI + React trong ~20 phút, bao gồm cả boilerplate mà nếu viết tay tốn cả tiếng.
- Brainstorm failure modes — AI gợi ý được nhiều option + edge case như "thú cung", "lẩu tự sôi" và "pin lithium trên 160Wh" mà nhóm không nghĩ ra, thêm vào `mock_data/baggage_rules.json` và thành test case thú vị nhất trong demo.
- Iterate system prompt nhanh — đưa log thất bại vào, Claude phân tích và gợi ý sửa instruction cụ thể.

**AI sai / mislead:**
- Claude liên tục gợi ý thêm feature: đặt vé trực tiếp, loyalty points, seat map — nghe hay nhưng tất cả đều ngoài scope hackathon. Mất khoảng 30 phút bàn luận về các feature này trước khi nhóm chặn lại. Bài học: AI không biết deadline và không biết giới hạn scope — người lead phải quyết.
- Claude Code generate code tool trông đúng nhưng có bug ngầm: alias "Sài Gòn" → `SGN` thiếu, dẫn đến tool `search_flights` không tìm được khi user nhập "bay đến Sài Gòn". Bug chỉ phát hiện khi test thủ công — AI không tự test.
- Khi hỏi về kiến trúc, Claude gợi ý dùng LangChain để orchestrate — thêm dependency không cần thiết cho scope này. Dùng OpenAI function calling trực tiếp đơn giản hơn nhiều và đủ dùng.

=> Tóm lại AI rất mạnh: thông minh + nhanh, nhưng vẫn cần có sự can thiệp của con người, đặc biệt ở khâu review + test + logs.
