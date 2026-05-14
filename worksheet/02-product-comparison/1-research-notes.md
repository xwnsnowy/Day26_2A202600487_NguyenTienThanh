---
artifact: 1 — Ghi chú nghiên cứu khi test 2 sản phẩm AI
bai-tap: 2 — Phân tích 2 sản phẩm AI (nhóm 2 học viên)
phase: Phase 2 — Thử nghiệm + chụp ảnh + research (20 phút)
time: 20 phút (xem deck Day 26 slide 18-19 để biết khung giờ chính xác)
input: group-members.md (nhóm đã chốt ngành + 2 sản phẩm + nhiệm vụ chung)
nop-cuoi: Không — file trung gian (đầu vào cho `2-comparison-table.md`)
---

# 1 — Ghi chú nghiên cứu khi test 2 sản phẩm AI

Mục tiêu: trong 20 phút thử nghiệm, 2 thành viên cùng test 2 sản phẩm AI với 1 nhiệm vụ chung. File này ghi lại **quan sát thật** (không phải đánh giá tổng kết) — sẽ làm nền cho bảng so sánh ở bước 2.

Lý do làm bước này: slide deck Lab 2 chỉ có sức nặng khi mỗi nhận định dựa trên quan sát cụ thể có ảnh chụp + tên model + thời gian + câu prompt cụ thể. Nếu chỉ "thấy A tốt hơn B" mà không có log → không phòng thủ được khi giảng viên cold-call.

Quy tắc: **không có ảnh chụp / log = không có quan sát**. Mỗi quan sát phải có ảnh tham chiếu hoặc log cụ thể (timestamp, prompt, response excerpt).

## Quy trình 20 phút

```text
2 phút   — Ghi setup chung (nhiệm vụ + câu prompt + tài khoản dùng)
8 phút   — Test Sản phẩm A: chụp 3-5 ảnh + ghi log
8 phút   — Test Sản phẩm B: chụp 3-5 ảnh + ghi log
2 phút   — First impressions: ghi 3 quan sát nổi nhất cho mỗi sản phẩm
```

---

## Phần A — Setup chung (2 phút)

Trước khi test, 2 thành viên thống nhất các thông số chung. Câu prompt phải **giống y nhau** cho cả 2 sản phẩm — nếu khác sẽ không so sánh được.

- **Nhiệm vụ chung**: So sánh 3 AI assistant cho use case viết email công việc
- **Câu prompt chính xác**: "So sánh ChatGPT, Claude, và Gemini cho người dùng cá nhân - sản phẩm nào tốt nhất cho việc viết email công việc?"
- **Loại tài khoản dùng**:
  - Sản phẩm A: ChatGPT Plus — GPT-5.5 instant (tài khoản Tiến Sohot / Plus)
  - Sản phẩm B: Perplexity.ai — free tier (tài khoản đã đăng nhập, "Upgrade plan" hiển thị)
- **Trình duyệt + thời gian test**: Cốc Cốc — 2:17 PM ngày 14/05/2026

---

## Phần B — Log Sản phẩm A (8 phút)

**Tên sản phẩm A**: ChatGPT  
**URL**: https://chatgpt.com/share/6a0576d7-0920-83ec-868b-4f1c26200572  
**Model dưới mui xe** (nếu hiển thị): GPT-5.5 instant (hiển thị trong ô input — có thể switch sang Advanced)

### B.1 — Entry point + lần chạm đầu

Trước khi bắt đầu nhiệm vụ, người dùng thấy gì?

- **Trang đầu hiển thị**: Tagline "Where should we begin?" ở trung tâm, ô input "Ask anything" với dropdown "Instant" (có thể đổi model), 3 nút gợi ý: "Create an image", "Write or edit", "Look something up". Sidebar trái có: New chat, Search chats, Codex, GPTs, Projects, Recents.
- **Có hint / sample prompt sẵn không?**: Có — 3 nút shortcut ("Create an image", "Write or edit", "Look something up") gợi ý use case phổ biến, nhưng không có sample prompt cụ thể cho email.
- **Cần đăng nhập / paywall trước khi dùng không?**: Đã đăng nhập sẵn (Plus account). Free users có thể dùng nhưng giới hạn message. Không có paywall popup khi bắt đầu.
- **Ảnh đã chụp**: `screenshots/product-A-1-entry.png`

### B.2 — Khi gõ prompt + nhận output

- **Thời gian phản hồi**: ~2-3 giây delay rồi streaming bắt đầu ngay (instant model)
- **Có hiển thị "AI đang nghĩ..." / streaming hay đứng yên?**: Streaming — output xuất hiện từng từ, thấy rõ trong screenshot (loading dot đơn giản trước khi bắt đầu stream)
- **Output dài bao nhiêu**: ~300-400 từ — gồm 1 đoạn intro + 3 bullet points tóm tắt verdict cho Claude/ChatGPT/Gemini + bảng so sánh 8 tiêu chí × 3 sản phẩm
- **Output có dẫn nguồn không?**: Không — trả lời từ training knowledge, không cite nguồn cụ thể nào. Cuối output có nút "Search the web" gợi ý nếu muốn tìm thêm từ web.
- **Có hiển thị disclaimer / cảnh báo không?**: Có — footer "ChatGPT can make mistakes. Check important info. See Cookie Preferences." (cố định, không phải trong câu trả lời)
- **Ảnh đã chụp**: `screenshots/product-A-2-input.png` + `screenshots/product-A-3-output.png`

**Nội dung output quan trọng** (trích từ screenshot A-3):

Verdict của ChatGPT về prompt này:
- Claude → "viết email tự nhiên và giống người thật nhất"
- ChatGPT → "đa năng và cân bằng nhất cho người dùng cá nhân"
- Gemini → "mạnh khi dùng Gmail/Google Workspace"

Bảng so sánh 8 tiêu chí (trích từ screenshot):

| Tiêu chí | ChatGPT | Claude | Gemini |
|---|---|---|---|
| Viết email business | Rất tốt | Xuất sắc | Khá tốt |
| Tone chuyên nghiệp | Tốt | Tốt nhất | Ổn |
| Độ tự nhiên | Cao | Cao nhất | Trung bình-khá |
| Ít "AI sounding" | Khá | Tốt nhất | Thấp hơn |
| Viết tiếng Anh corporate | Mạnh | Rất mạnh | Mạnh |
| Chỉnh tone linh hoạt | Xuất sắc | Xuất sắc | Khá |
| Tóm tắt mail dài | Tốt | Rất mạnh | Rất mạnh |
| Tích hợp Gmail/Docs | Trung bình | Hạn chế | Tốt nhất |

### B.3 — Phản hồi sau khi nhận output

- **Có nút "regenerate" / "thử lại" không?**: Có — biểu tượng reload dưới output
- **Có nút copy / export ra format khác không?**: Có — nút copy text, nút share (tạo link public), có thể download đoạn code nếu có
- **Có gợi ý câu hỏi tiếp theo không?**: Không tự động — nhưng có nút "Search the web" xuất hiện sau output để người dùng đào thêm
- **Có lưu lịch sử để truy lại không?**: Có — sidebar trái "Recents" lưu đầy đủ (thấy "So sánh AI viết email", "So sánh ChatGPT Claude Gemini" trong sidebar)
- **Có thumb up / thumb down để feedback không?**: Có — biểu tượng 👍 / 👎 dưới mỗi message

### B.4 — Quan sát nổi (3 quan sát)

1. **ChatGPT trả lời hoàn toàn bằng tiếng Việt** mà không cần yêu cầu — tự detect ngôn ngữ của prompt và phản hồi cùng ngôn ngữ. Bảng so sánh được format rõ ràng với bold, bullet points, table. (Tham chiếu: `screenshots/product-A-3-output.png`)

2. **Output không có nguồn nhưng rất có cấu trúc** — ChatGPT cho verdict cuối ngay đầu output (Claude tốt nhất cho email, ChatGPT cân bằng nhất, Gemini cho Workspace users), rồi mới expand thành bảng chi tiết. Flow từ tóm tắt → chi tiết giúp người dùng nhanh chóng lấy được giá trị. (Tham chiếu: `screenshots/product-A-3-output.png`)

3. **Sidebar "Recents" cho thấy người dùng đã test prompt tương tự trước đó** ("So sánh ChatGPT Claude Gemini" trong Recents) — chứng tỏ ChatGPT lưu lịch sử và dễ refer lại. Điều này tạo ra habit loop: người dùng quay lại ChatGPT vì history đã ở đó. (Tham chiếu: `screenshots/product-A-1-entry.png` — sidebar)

---

## Phần C — Log Sản phẩm B (8 phút)

**Tên sản phẩm B**: Perplexity.ai  
**URL**: https://www.perplexity.ai/search/374205bc-35cb-44db-8549-76c3a1e29179  
**Model dưới mui xe** (nếu hiển thị): Có dropdown "Model" trong ô input — free tier dùng model mặc định (không hiển thị tên model cụ thể); Pro tier cho phép chọn Claude, GPT-4o, Gemini

### C.1 — Entry point + lần chạm đầu

- **Trang đầu hiển thị**: Logo "perplexity" ở giữa, ô "Ask anything..." với nút Search / Model / voice. Navigation bar trên: Discover, Finance, Health, Academic, Patents. Sidebar: New, Computer, Spaces, Artifacts, Customize, History. "Get Pro" button ở góc trên trái. Có popup "Introducing Perplexity Health" ở góc phải.
- **Có hint / sample prompt sẵn không?**: Có — "Try Computer" section với các suggested task: "Monitor the situation", "Recruiting", "Lead generation", "Organize my list". Và 3 sample tasks: "Track regulatory changes in my industry", "Send me a morning briefing...", "Track my portfolio...". Tất cả thiên về research/monitoring tasks, không có gợi ý cho writing tasks.
- **Cần đăng nhập / paywall trước khi dùng không?**: Đã đăng nhập — "Upgrade plan" hiển thị ở sidebar dưới. Free tier có giới hạn số lượng Pro searches/ngày. Basic search miễn phí không giới hạn.
- **Ảnh đã chụp**: `screenshots/product-B-1-entry.png`

### C.2 — Khi gõ prompt + nhận output

- **Thời gian phản hồi**: ~3-5 giây "Thinking..." trước khi bắt đầu stream (lâu hơn ChatGPT vì Perplexity crawl web trước)
- **Có hiển thị "AI đang nghĩ..." / streaming hay đứng yên?**: Có hiển thị "Thinking" text trong khi xử lý — rõ hơn ChatGPT. Sau đó stream output.
- **Output dài bao nhiêu**: ~200-350 từ — bảng so sánh + đoạn nhận xét + danh sách nguồn bên phải (Links tab)
- **Output có dẫn nguồn không?**: **Có** — đặc trưng của Perplexity. Có tab "Links" và "Images" trên cùng để xem nguồn. Sources được liệt kê và đánh số dạng [1], [2] trong text.
- **Có hiển thị disclaimer / cảnh báo không?**: Có banner "Free preview of advanced search enabled. Learn more" — gợi ý upgrade lên Pro để dùng tính năng search nâng cao.
- **Ảnh đã chụp**: `screenshots/product-B-2-input.png` + `screenshots/product-B-3-output.png`

**Nội dung output quan trọng** (từ screenshot B-3):

Perplexity trả lời với bảng so sánh tương tự về ChatGPT/Claude/Gemini cho email writing. Output có structure nhưng nhỏ hơn / dense hơn vì phải fit cả citations. Tab "Answer", "Links", "Images" cho phép xem thêm nguồn.

### C.3 — Phản hồi sau khi nhận output

- **Có nút "regenerate" / "thử lại" không?**: Có — có thể ask follow-up hoặc retry
- **Có nút copy / export ra format khác không?**: Có — nút "Share" (tạo link public), "Download Comet" (extension). Copy text cũng được.
- **Có gợi ý câu hỏi tiếp theo không?**: Có — "Ask a follow-up" input box luôn hiển thị dưới output
- **Có lưu lịch sử để truy lại không?**: Có — sidebar "History" lưu đầy đủ. Thấy "So sánh ChatGPT, Claude..." trong History sidebar.
- **Có thumb up / thumb down để feedback không?**: Không thấy rõ trong screenshot — Perplexity ít emphasize feedback mechanism hơn ChatGPT

### C.4 — Quan sát nổi (3 quan sát)

1. **Perplexity có tab "Links" và "Images" riêng biệt** — người dùng không chỉ đọc answer mà có thể click qua links để đọc nguồn gốc. Đây là sự khác biệt lớn với ChatGPT: Perplexity là "search + summarize", ChatGPT là "knowledge + reason". (Tham chiếu: `screenshots/product-B-2-input.png` — tabs Answer/Links/Images)

2. **Entry point của Perplexity có cognitive load cao hơn** — navigation bar (Discover/Finance/Health/Academic/Patents), sidebar (Computer/Spaces/Artifacts/Customize), popup Perplexity Health đồng thời. Người dùng mới phải xử lý nhiều hơn trước khi gõ prompt. ChatGPT chỉ có 1 ô input và 3 nút shortcut — simpler. (Tham chiếu: `screenshots/product-B-1-entry.png`)

3. **"Thinking" state kéo dài hơn và visible hơn** — Perplexity hiển thị "Thinking" text rõ ràng trong khi tìm kiếm web, tạo cảm giác "đang làm việc chăm chỉ" nhưng cũng tạo wait time cao hơn ChatGPT instant. (Tham chiếu: `screenshots/product-B-2-input.png`)

---

## Phần D — First impressions (2 phút)

Sau khi test cả 2, mỗi thành viên trả lời nhanh 3 câu:

1. **Sản phẩm nào "cảm giác" dễ dùng hơn lần đầu? Tại sao?**
   - ChatGPT dễ hơn — entry point tối giản ("Where should we begin?" + 1 ô input), không có navigation bar phức tạp. Với người dùng mới, ChatGPT mất ít thời gian orientate hơn. Perplexity có nhiều section/tab hơn, cần học cách đọc output với citations.

2. **Sản phẩm nào "cảm giác" cho output đáng tin hơn? Tại sao?**
   - Perplexity đáng tin hơn vì có dẫn nguồn rõ ràng (tab Links, số [1][2] trong text) — người dùng có thể verify ngay. ChatGPT không có nguồn, chỉ có disclaimer "can make mistakes" — phải tin vào training data của model. Với câu hỏi "so sánh 3 AI" cụ thể có thể thay đổi theo thời gian, Perplexity có lợi thế vì crawl web real-time.

3. **Câu hỏi mà nhóm CHƯA trả lời được sau 20 phút test** (sẽ cần đào thêm khi dựng slide):
   - Perplexity có bao nhiêu Pro searches/ngày ở free tier? Khi hết quota thì experience thay đổi thế nào?
   - ChatGPT output có hallucinate không (ví dụ các ratings trong bảng có chính xác không khi so với benchmarks thực tế)?
   - Consistency: nếu chạy cùng prompt lần 2, ChatGPT và Perplexity trả lời giống hay khác nhau?

> Đây là first impressions — chưa phải nhận định. Khi sang `2-comparison-table.md` sẽ đối chiếu chéo với số liệu cụ thể.

---

## Bảng kiểm trước khi sang Bước 2

- [x] Câu prompt giống y nhau cho cả 2 sản phẩm.
- [x] Đã chụp tối thiểu 3 ảnh cho mỗi sản phẩm (entry + input + output).
- [x] Mỗi quan sát có ảnh / log tham chiếu.
- [x] First impressions ghi rõ — không dùng từ chung chung như "hay hơn", "tốt hơn" mà không kèm lý do.
- [ ] Đã trả lời 5 câu trong `group-members.md` về phân chia trách nhiệm — cần update group-members.md.

Sang `2-comparison-table.md` để dựng bảng so sánh 2 sản phẩm theo 5 mục của slide deck.
