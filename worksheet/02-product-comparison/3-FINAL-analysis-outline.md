---
artifact: 3 — Outline 5 mục cho slide deck Analysis Report
bai-tap: 2 — Phân tích 2 sản phẩm AI (nhóm 2 học viên)
phase: Phase 3 — Dựng slide deck (15 phút)
time: 10 phút outline + 5 phút build slide
input: 1-research-notes.md + 2-comparison-table.md + screenshots/ + prompts/08-analysis-report.md
nop-cuoi: Có gián tiếp — outline này dùng làm cốt cho `analysis-report.pdf` (deliverable bắt buộc)
---

# 3 — Outline 5 mục cho slide deck (S1 → S5 với S5 mở rộng 8 sub-mục)

Mục tiêu: dựng outline đầy đủ cho slide deck Analysis Report ngay trong file markdown — viết hết nội dung 5 mục ở đây trước, sau đó copy sang slide (pptx / Keynote / Google Slides). Không build slide trước khi outline xong.

Lý do làm bước này: dựng thẳng slide từ log dễ bị thiếu mục hoặc bị "đẹp ngoài rỗng trong". Outline markdown ép nhóm trả lời từng câu hỏi trước khi nghĩ về thiết kế slide. Khi giảng viên / nhóm khác hỏi "vì sao bạn xếp Sản phẩm A là Promising?" — câu trả lời đã có sẵn trong outline.

Quy tắc: mỗi nhận định trong outline phải nối được về bằng chứng cụ thể (ảnh / log / số liệu công khai). Nếu một sub-mục để trống → quay lại `1-research-notes.md` đào thêm trước khi sang slide.

## Quy trình 15 phút

```text
2 phút  — Đọc lại 2-comparison-table.md để có context
8 phút  — Điền outline 5 mục (S1 → S5)
4 phút  — Riêng cho S5: mở rộng 8 sub-mục (S5.1 → S5.8)
1 phút  — Đối chiếu bảng kiểm trước khi build slide
```

> Sau 15 phút outline + đối chiếu, mới mở pptx / Google Slides / Keynote và copy nội dung sang. Slide deck export thành `analysis-report.pdf` ở cùng folder này.

---

## Thông tin chung của báo cáo

- **Mã 2 thành viên + tên**: 2A202600003 (Bùi Đức Tiến) + 2A202600487 (Nguyễn Tiến Thành)
- **Ngành chọn**: A — Tìm kiếm
- **Nhiệm vụ chung đã test**: So sánh ChatGPT, Claude, Gemini cho use case viết email công việc — sản phẩm nào tốt nhất?
- **Sản phẩm A** (tên + URL): ChatGPT Plus (GPT-5.5 instant) + https://chatgpt.com/share/456204b9-5e0f-488d-b94c-227764f3a1ac
- **Sản phẩm B** (tên + URL): Perplexity.ai (free) + https://www.perplexity.ai/search/374205bc-35cb-44db-8549-76c3a1e29179
- **Câu prompt chính xác đã dùng**: "So sánh ChatGPT, Claude, và Gemini cho người dùng cá nhân - sản phẩm nào tốt nhất cho việc viết email công việc?"

---

## S1 — Product Moment (slide 1-2)

Mục đích: định danh rõ 2 sản phẩm, nhiệm vụ chung, điểm gặp đầu (entry point).

### S1.1 — Bảng so sánh nhanh

| Yếu tố                                            | Sản phẩm A — ChatGPT                                                                                         | Sản phẩm B — Perplexity                                                                                                  |
| ------------------------------------------------- | ------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------ |
| Tên + URL                                         | ChatGPT (chatgpt.com)                                                                                        | Perplexity.ai (perplexity.ai)                                                                                            |
| Entry point (trang đầu nhìn thấy gì)              | "Where should we begin?" — 1 ô input + 3 shortcut buttons (Create image / Write or edit / Look something up) | "Ask anything..." — ô search + nav bar (Discover/Finance/Health/Academic/Patents) + suggested Computer tasks             |
| Ý định người dùng (vào để làm gì)                 | Hỏi / trao đổi / tạo nội dung — mental model: "trợ lý AI"                                                    | Tìm kiếm + tổng hợp thông tin có nguồn — mental model: "search engine thông minh"                                        |
| Surface chính (chat / form / canvas / IDE / khác) | **Chat** — conversation-based, lưu history theo thread                                                       | **Search** — mỗi query là 1 search result page riêng (Answer/Links/Images tabs)                                          |
| Có cần đăng nhập / paywall ngay không             | Cần đăng nhập để dùng; free tier có giới hạn message/ngày; Plus $20/tháng để không giới hạn                  | Có thể search cơ bản không đăng nhập; free tier đăng nhập có nhiều hơn; Pro $20/tháng cho advanced search không giới hạn |

### S1.2 — Bằng chứng (ảnh tham chiếu)

- `screenshots/product-A-1-entry.png` — Giao diện đầu ChatGPT: tagline "Where should we begin?", ô input với dropdown "Instant", sidebar có New chat / GPTs / Projects / Recents, 3 shortcut buttons bên dưới ô input
- `screenshots/product-B-1-entry.png` — Giao diện đầu Perplexity: logo giữa trang, ô "Ask anything...", nav bar Discover/Finance/Health/Academic/Patents, sidebar Computer/Spaces/Artifacts, "Get Pro" button, popup "Introducing Perplexity Health" góc phải

### S1.3 — Nhận định so sánh entry point (2-3 câu)

ChatGPT tạo first impression tốt hơn cho người dùng mới vì interface tối giản — chỉ có 1 ô input và 3 shortcut, không có navigation phức tạp; mental model "chat với trợ lý" là quen thuộc và không cần giải thích thêm. Perplexity có first impression phù hợp hơn với power users quen dùng Google — nav bar phân loại theo domain (Finance, Health, Academic) gợi ý sản phẩm có thể phục vụ use case chuyên sâu hơn, nhưng với người mới đây là cognitive overhead. Hai sản phẩm phục vụ 2 ý định khác nhau ngay từ trang đầu: ChatGPT = "nói chuyện", Perplexity = "tìm kiếm".

---

## S2 — Workflow Evidence (slide 3-4)

Mục đích: hiển thị luồng người dùng + 3 friction areas (Lens 3).

### S2.1 — Luồng người dùng (trước / trong / sau khi dùng AI)

```text
TRƯỚC khi gặp AI:
- Người dùng có câu hỏi: "Tôi muốn so sánh 3 AI tools cho việc viết email công việc"
- Đang dùng Cốc Cốc browser, mở tab mới

TRONG khi dùng Sản phẩm A — ChatGPT:
1. Mở chatgpt.com → thấy "Where should we begin?" ngay, không cần orientation
2. Gõ prompt vào ô "Ask anything" → nhấn Enter
3. Chờ ~2-3s (streaming dot) → output bắt đầu stream từng từ
4. Đọc output: intro verdict → bảng 8 tiêu chí (format tự động)
5. [Tùy chọn] Click "Search the web" nếu muốn verify thêm → mở search overlay

TRONG khi dùng Sản phẩm B — Perplexity:
1. Mở perplexity.ai → thấy nhiều UI elements, đóng popup Perplexity Health
2. Gõ cùng prompt vào ô "Ask anything..." → nhấn Enter
3. Chờ ~4-5s "Thinking..." state → Perplexity crawl web trước khi trả lời
4. Đọc output ở tab "Answer" → click tab "Links" để xem nguồn
5. [Tùy chọn] Click từng link để verify nguồn → mở tab mới

SAU khi dùng AI:
- Người dùng copy answer, paste vào note/doc riêng
- ChatGPT: history tự lưu trong sidebar, tìm lại sau dễ
- Perplexity: history trong sidebar "History", cũng dễ tìm lại
```

### S2.2 — 3 Friction Areas (Lens 3)

| Friction                                                                 | Sản phẩm A — ChatGPT                                                                                                              | Sản phẩm B — Perplexity                                                                                                                                       |
| ------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Physical load** (số click, tab, copy-paste)                            | **Thấp** — mở → gõ → copy, 3 bước, 0 tab phụ cần mở                                                                               | **Cao hơn** — phải navigate giữa Answer/Links/Images tabs; click vào links để verify source mở tab mới                                                        |
| **Cognitive burden** (cần học prompt eng. / nhớ ngữ cảnh giữa lượt chat) | **Thấp** — 3 shortcut buttons gợi ý use case; không cần biết prompt engineering; nhớ ngữ cảnh trong cùng thread                   | **Trung bình** — phải hiểu sự khác biệt giữa "Search" mode và "Computer" mode; nav bar phân loại theo domain có thể confuse; citations cần được đọc để filter |
| **User workarounds** (nhóm phải tự làm gì để bù yếu điểm)                | Phải tự mở tab Google để verify thông tin — ChatGPT không có nguồn, disclamer "can make mistakes" đặt trách nhiệm verify lên user | Phải tự judge xem nguồn nào đáng tin — nhiều links không có nghĩa là answer chính xác; nếu nguồn mâu thuẫn, phải tự quyết định tin ai                         |

### S2.3 — Bằng chứng

- `screenshots/product-A-2-input.png` — ChatGPT đang stream output (loading dot trước khi response), prompt đã gõ rõ ràng
- `screenshots/product-A-3-output.png` — ChatGPT output đầy đủ: intro + bảng 8 tiêu chí trong tiếng Việt, "Search the web" button cuối output
- `screenshots/product-B-2-input.png` — Perplexity "Thinking..." state + tab Answer/Links/Images + "Free preview of advanced search" banner
- `screenshots/product-B-3-output.png` — Perplexity output: bảng so sánh có citations

### S2.4 — Nhận định: sản phẩm nào giảm friction tốt hơn? Tại sao? (3-4 câu)

ChatGPT giảm friction tốt hơn cho use case này vì physical load và cognitive burden đều thấp hơn — người dùng gõ prompt và nhận answer trong cùng 1 surface mà không cần navigate thêm. Perplexity có friction cao hơn ở bước "đọc và verify nguồn" — đây là trade-off có chủ ý: Perplexity đánh cược rằng người dùng muốn có nguồn để trust, ngay cả khi điều đó thêm bước. Cho use case "so sánh AI tools để viết email" (một câu hỏi comparative không cần real-time data), ChatGPT phù hợp hơn vì thông tin không thay đổi theo ngày và không cần citation để trust. Nếu use case là "tìm thông tin thị trường mới nhất" hay "research tài liệu học thuật" — Perplexity sẽ thắng về friction vì citations là value chứ không phải overhead.

---

## S3 — Output & Trust (slide 5-6)

Mục đích: đánh giá chất lượng output + 6 tín hiệu đáng tin.

### S3.1 — Chất lượng output

Cho mỗi sản phẩm, trả lời 3 câu:

- **Sản phẩm A — ChatGPT**:
  - Output có **trả lời đúng câu hỏi** chính không? Có — cho verdict rõ ràng (Claude tốt nhất cho email tự nhiên, ChatGPT cân bằng nhất, Gemini tốt nhất cho Google Workspace users) và bảng 8 tiêu chí cụ thể
  - Output có **bịa thông tin** không (hallucination)? Khó kiểm chứng không có nguồn — các ratings trong bảng ("Claude: Xuất sắc cho Tone chuyên nghiệp") có thể chủ quan hoặc phản ánh training data cũ; không có citation để verify
  - Output có **đầy đủ** hay nửa vời? Đầy đủ — structure tốt (intro verdict → bảng chi tiết 8 tiêu chí), tiếng Việt tự nhiên, actionable (có thể quyết định dựa trên output này)

- **Sản phẩm B — Perplexity**:
  - Output có **trả lời đúng câu hỏi** chính không? Có — cũng cho so sánh 3 AI tools với các tiêu chí, có citations từ web sources để support
  - Output có **bịa thông tin** không? Rủi ro thấp hơn — citations cho phép verify; nhưng nếu sources được cite là outdated hoặc biased, output vẫn có thể sai dù có nguồn
  - Output có **đầy đủ** hay nửa vời? Đầy đủ nhưng dense — cần đọc cả Answer tab lẫn click links để hiểu đầy đủ; answer ngắn hơn ChatGPT nhưng được hỗ trợ bởi external sources

### S3.2 — 6 Tín hiệu đáng tin (đối chiếu)

| Tín hiệu                                        | Sản phẩm A — ChatGPT                                                                                               | Sản phẩm B — Perplexity                                                                                  |
| ----------------------------------------------- | ------------------------------------------------------------------------------------------------------------------ | -------------------------------------------------------------------------------------------------------- |
| 1. Dẫn nguồn (citation mở được, đúng nội dung)  | Không — 0 citation trong output; có "Search the web" button gợi ý tự tìm thêm                                      | Có — tab Links với URLs thực, số [1][2] trong text; chất lượng link phụ thuộc vào search quality         |
| 2. Disclaimer khi không chắc                    | Có (footer "ChatGPT can make mistakes") — nhưng generic, không specific cho câu trả lời này                        | Một phần — banner "Free preview" ngầm suggest giới hạn; không có "tôi không chắc về X" trong câu trả lời |
| 3. Fallback / dừng lại khi out-of-scope         | Một phần — ChatGPT hiếm khi từ chối trả lời so sánh này; thường trả lời kể cả khi knowledge cutoff có thể outdated | Có hơn — nếu search web không tìm được kết quả liên quan, Perplexity sẽ nói rõ                           |
| 4. Consistency (chạy 2 lần cùng prompt)         | Một phần — structure giống, wording khác (LLM non-deterministic, temperature > 0)                                  | Một phần — phụ thuộc vào web results tại thời điểm chạy; có thể thay đổi theo ngày                       |
| 5. User control (sửa, dừng, regenerate, undo)   | Có đầy đủ — stop button khi streaming, regenerate, edit prompt, copy, share link                                   | Có — follow-up input, Share, Download Comet; ít explicit control hơn ChatGPT                             |
| 6. Explanation (giải thích "vì sao AI nói thế") | Có một phần — trong output ChatGPT thường giải thích lý do ("Claude tốt nhất vì...") nhưng không cite nguồn        | Có một phần — citations là "bằng chứng" nhưng AI không explain reasoning chain                           |

### S3.3 — Nhận định: sản phẩm nào tạo trust mạnh hơn? Vì sao? (3-4 câu)

Perplexity tạo trust cao hơn theo chuẩn "verifiable trust" — người dùng có thể click vào sources để kiểm chứng, điều ChatGPT không làm được. Tuy nhiên ChatGPT tạo trust theo chuẩn "cognitive ease trust" — output rõ ràng, có cấu trúc, verdict được giải thích bằng lý do, không có information overload từ nhiều links. Với use case "so sánh AI tools" (thông tin ổn định, không cần real-time update), trust của ChatGPT đủ dùng và UX dễ consume hơn. Với use case cần independent verification (research, fact-checking, thông tin thị trường) — Perplexity trust mạnh hơn về mặt epistemology.

---

## S4 — Business Signal (slide 7)

Mục đích: định vị 2 sản phẩm trên Cost-Capability-Speed + pricing pattern.

### S4.1 — Định vị tam giác (cho mỗi sản phẩm)

- **Sản phẩm A — ChatGPT**: **Mạnh-đắt** — model dưới mui xe: GPT-5.5 instant (Plus), GPT-4o/o3/o4 (tùy plan) — lý do định vị: OpenAI định giá theo capability tier, không phải theo volume; Plus $20/tháng access model tốt nhất cho personal use.
- **Sản phẩm B — Perplexity**: **Rẻ-nhanh** — model dưới mui xe: mặc định của Perplexity (không public tên), Pro cho phép chọn Claude/GPT-4o/Gemini — lý do định vị: free tier đủ dùng cho basic search không giới hạn; speed lợi thế từ real-time web indexing.

### S4.2 — Pricing pattern

| Yếu tố                            | Sản phẩm A — ChatGPT                                                                                               | Sản phẩm B — Perplexity                                                                                          |
| --------------------------------- | ------------------------------------------------------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------- |
| Mô hình giá                       | Freemium → Seat-based (Plus/Team/Enterprise)                                                                       | Freemium → Seat-based (Pro/Enterprise)                                                                           |
| Giá entry (free tier giới hạn gì) | Free: giới hạn số message/ngày với GPT-4 class; GPT-3.5 cũ hơn không giới hạn; không có image generation           | Free: basic search không giới hạn; Pro searches (advanced AI) giới hạn ~5/ngày; không có model selection         |
| Giá trả phí (gói chính + giá)     | Plus: $20/tháng (unlimited GPT-4 class, image gen, voice); Team: $30/user/tháng (collab); Enterprise: custom       | Pro: $20/tháng (unlimited Pro searches, model selection — Claude/GPT-4o/Gemini, file upload); Enterprise: custom |
| Paywall xuất hiện ở đâu           | Khi hết daily limit → popup "Upgrade to ChatGPT Plus"; hoặc khi dùng tính năng advanced (image gen, voice, GPT-4o) | Khi hết ~5 Pro searches/ngày → banner "Free preview of advanced search enabled" + prompt upgrade                 |

### S4.3 — Nhận định: chiến lược kinh doanh của 2 sản phẩm khác nhau thế nào? (2-3 câu)

ChatGPT theo chiến lược "capability-gated freemium" — free tier đủ để hook người dùng nhưng cố tình giới hạn model quality để đẩy lên Plus; đây là classic SaaS paywall đặt tại điểm người dùng muốn nhiều hơn. Perplexity theo chiến lược "frequency-gated freemium" — free tier cho full capability nhưng giới hạn số lần dùng advanced features/ngày; người dùng heavy use (daily research) là target để convert lên Pro. Cả hai đều $20/tháng ở tier Pro — nhưng ChatGPT defend bằng model quality còn Perplexity defend bằng search quantity + model choice.

---

## S5 — Product Judgment (slide 8-12 — phần đậm nhất)

Mục đích: ra verdict + vận dụng 4 Lens + Spark/Loop/System + Niche/Feature Map + liên hệ Lab 1.

S5 mở rộng thành 8 sub-mục — bắt buộc xong **S5.1, S5.6, S5.7, S5.8**. Nhóm khá phải hoàn thành cả 8 sub-mục. Nhóm Đạt có thể ghi "không có nguồn công khai" cho 1-2 số liệu ở S5.2-S5.5 nhưng phải ghi rõ.

### S5.1 — Verdict (BẮT BUỘC)

Cho mỗi sản phẩm, chọn 1 trong 4: **Strong** / **Promising** / **Weak** / **At Risk**, kèm lý do 1 câu.

- **Sản phẩm A — ChatGPT**: **Strong** — Lý do: Category leader với 400M+ weekly active users (Feb 2025, OpenAI official), revenue $3.4B ARR (2024) và đang scale nhanh, brand = "AI" trong đầu hàng trăm triệu người dùng, nhưng đang trong cuộc chiến arms race với Anthropic (Claude 3.7 Sonnet) và Google (Gemini 2.0) nên moat không guaranteed.
- **Sản phẩm B — Perplexity**: **Promising** — Lý do: Niche rõ ràng (AI search với verifiable citations), tăng trưởng nhanh (~$20-50M ARR 2024 ước tính, $9B valuation 2025), nhưng đang bị Google AI Overviews (tích hợp trực tiếp vào Google Search) tấn công vào đúng use case cốt lõi — Distribution moat rất yếu vì không control browser/OS.

### S5.2 — User base + tăng trưởng

Số liệu công khai (MAU, DAU, paid users, growth rate) cho cả 2 sản phẩm + nguồn (URL + ngày).

- **Sản phẩm A — ChatGPT**:
  - 400 triệu weekly active users (WAU) — tháng 2/2025
  - Nguồn: Sam Altman tweet + The Verge, 14/02/2025
  - ~100 triệu paid subscribers (estimate, not official)
  - Tăng trưởng: từ 100M users (Jan 2023) → 400M WAU (Feb 2025) — 4x trong 2 năm

- **Sản phẩm B — Perplexity**:
  - ~15-20 triệu MAU (2024-2025 ước tính từ báo chí — công ty tư nhân, không public chính thức)
  - Nguồn: Bloomberg, Reuters — tháng 12/2024 (ước tính, không có số chính thức)
  - Tăng trưởng: ~10M MAU (mid-2024) → 15-20M (end-2024) — tăng nhanh nhưng từ base nhỏ
  - Lưu ý: Perplexity là công ty tư nhân — số liệu MAU không có nguồn chính thức

### S5.3 — Doanh thu / pricing power

ARR / MRR công khai + pricing strategy (freemium / premium / enterprise).

- **Sản phẩm A — ChatGPT**:
  - ARR: $3.4 tỷ USD (cuối 2024, theo The Information)
  - Target 2025: $11.6 tỷ USD (Bloomberg, Jan 2025)
  - Chiến lược pricing: capability-gated freemium → upsell Plus $20/month → Team $30/user → Enterprise custom; đang thêm o3/o4 models vào Plus để increase ARPU
  - Nguồn: The Information (12/2024), Bloomberg (01/2025)

- **Sản phẩm B — Perplexity**:
  - ARR: ~$20-50M USD (2024 ước tính — không có nguồn chính thức; công ty tư nhân)
  - Valuation: $9 tỷ USD (vòng gọi vốn tháng 1/2025)
  - Chiến lược pricing: frequency-gated freemium → upsell Pro $20/month → Enterprise custom; đang thêm vertical products (Perplexity Finance, Health) để mở rộng ARPU
  - Nguồn: TechCrunch (01/2025 — valuation), ARR là ước tính từ báo chí

### S5.4 — Moat phân tích (5 loại)

Đánh giá 5 loại moat (data / network / switching cost / brand / distribution) cho từng sản phẩm. Mỗi moat đánh dấu: **mạnh** / **trung bình** / **yếu / dễ bị copy**.

| Moat                                            | Sản phẩm A — ChatGPT                                                                                                                                                 | Sản phẩm B — Perplexity                                                                                                                               |
| ----------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------- |
| Data (proprietary data flywheel)                | **Mạnh** — 400M WAU tạo ra RLHF signal lớn nhất thế giới; conversation data feed model improvement; scale tạo lợi thế compounding                                    | **Trung bình** — query + click data từ ~15-20M MAU; search data giúp improve relevance nhưng OpenAI/Google có data lớn hơn nhiều bậc                  |
| Network effects                                 | **Trung bình** — có network effect gián tiếp (hệ sinh thái GPTs, plugins, developers build on API); nhưng conversation là single-user không có direct network effect | **Yếu** — mỗi search là độc lập, không có network giữa users; Spaces (collaboration) mới ra nhưng chưa rõ traction                                    |
| Switching cost (chi phí đổi sang sản phẩm khác) | **Trung bình** — History và Projects tạo lock-in (dữ liệu conversation); Custom GPTs tạo dependency; nhưng technically chỉ mất 5 phút để switch sang Claude          | **Yếu** — query-based, không có persistent context mạnh; history exportable; switching cost gần như 0                                                 |
| Brand                                           | **Mạnh** — "ChatGPT" = "AI" với hàng trăm triệu người; top of mind awareness; "ChatGPT it" đã thành động từ                                                          | **Trung bình** — brand rõ trong tech/research community; chưa mainstream với general users; "Perplexity" ít được nhắc ngoài AI bubble                 |
| Distribution                                    | **Mạnh** — chatgpt.com, iOS/Android app, API cho developers; Microsoft integration (Copilot); growing Enterprise sales                                               | **Yếu** — perplexity.ai web + app; không control browser/OS; bị phụ thuộc vào Google Search traffic; Google AI Overviews đang cắt vào traffic organic |

### S5.5 — Data flywheel + feedback loop

Hành động người dùng nào feed lại model? Loop có compounding (mỗi lần dùng → cải thiện model → giá trị cao hơn → người dùng dùng tiếp) không?

- **Sản phẩm A — ChatGPT**: Người dùng gõ prompt → nhận output → thumbs up/down → regenerate (implicit/explicit feedback); conversation data được dùng để RLHF nếu user opt-in. Loop **có compounding**: 400M WAU × daily conversations = RLHF signal tốt nhất thế giới → model improve → thu hút user mới/retain user cũ. ChatGPT memory feature (nhớ preferences) tăng switching cost và làm loop mạnh hơn.

- **Sản phẩm B — Perplexity**: Người dùng gõ query → click links (implicit feedback về source quality) → ask follow-up (implicit feedback về answer quality). Loop **có compounding một phần**: click-through data giúp improve search relevance; nhưng Perplexity không train model từ đầu — chỉ là layer on top của existing LLMs (OpenAI/Anthropic/Google). Core model flywheel thuộc về upstream provider, không phải Perplexity.

### S5.6 — Niche Down + AI Feature Map (BẮT BUỘC)

- **Sản phẩm A — ChatGPT**:
  - Niche cụ thể: AI assistant tổng quát cho individual users (knowledge workers, students, developers, creatives) + B2B Enterprise via API/ChatGPT Enterprise — use case: viết, lập trình, phân tích, học tập
  - AI Feature Map (User Value × User Alignment × Business Value):
    - User Value: **Cao** — output chất lượng cao, structured, actionable; tiết kiệm thời gian đáng kể so với làm thủ công
    - User Alignment: **Cao** — UX tối giản, zero learning curve, tiếng Việt native; 3 shortcut buttons align với intent phổ biến nhất
    - Business Value: **Cao** — $20/tháng Plus × ~100M paid users = revenue massive; Enterprise upsell; API revenue từ developers build on top

- **Sản phẩm B — Perplexity**:
  - Niche cụ thể: AI search engine với real-time web citations cho researchers, journalists, knowledge workers cần verify thông tin — use case: research, fact-checking, competitive intelligence, academic/professional queries
  - AI Feature Map:
    - User Value: **Trung bình-cao** — citations tăng trust và verifiability; nhưng friction cao hơn, output dense hơn, learning curve để read citations effectively
    - User Alignment: **Trung bình** — UX phức tạp hơn (nhiều tabs, nav bar, Computer mode); phù hợp với power users nhưng không optimal cho casual users
    - Business Value: **Trung bình** — $20/tháng Pro comparable với ChatGPT Plus; nhưng user base nhỏ hơn (15-20M vs 400M WAU); đang expand vào verticals (Finance, Health) để tăng ARPU

### S5.7 — Spark → Loop → System (BẮT BUỘC)

Mỗi sản phẩm đang ở giai đoạn nào trong 3 giai đoạn?

- **Sản phẩm A — ChatGPT**: **System** — Lý do: 400M WAU, $3.4B ARR, ecosystem of 3rd-party apps build on API, enterprise sales motion, iOS/Android app, Microsoft integration (Copilot) — ChatGPT đã vượt qua giai đoạn "prove the loop works" và đang ở giai đoạn "build infrastructure and scale defensibly". — Dự báo 12 tháng tới: tiếp tục scale với o3/o4 models, tăng Enterprise penetration, mở rộng sang agent use cases (đang test Operator/Computer Use); rủi ro chính là Claude 4 Opus hoặc Gemini Ultra vượt qua GPT-5 về capability.

- **Sản phẩm B — Perplexity**: **Loop** — Lý do: đã prove product-market fit với AI search (15-20M MAU growing), đang build out verticals (Finance, Health, Computer mode) và expand internationally, nhưng chưa có distribution moat đủ mạnh để gọi là System. — Dự báo 12 tháng tới: pressure tăng từ Google AI Overviews (search traffic bị cannibal hóa), cần pivot mạnh vào niche verticals nơi Google không serve tốt (academic, enterprise research); nếu không build Distribution moat trong 12 tháng, "At Risk" khi Google AI Search hoàn thiện.

### S5.8 — Liên hệ Lab 1 (BẮT BUỘC)

Đối chiếu 2 sản phẩm với case bigtech-disruption mỗi thành viên đã làm ở Lab 1:

- **Sản phẩm A — ChatGPT có rủi ro disruption tương tự case nào?**: ChatGPT đang ở vị trí của Grammarly (Lab 1) — nhưng bên tấn công, không phải bên bị tấn công. Tuy nhiên ChatGPT bản thân đang bị Big Squeeze từ Anthropic (Claude 3.7, 4) + Google (Gemini 2.0 Ultra) + Meta (Llama open source làm giảm perceived premium). Rủi ro: nếu Claude hoặc Gemini vượt GPT-5 về capability và có UX tốt tương đương → ChatGPT mất Product-Market Fit advantage (giống cách ChatGPT phá PMF của Grammarly).

- **Sản phẩm B — Perplexity có rủi ro disruption tương tự case nào?**: Perplexity đang ở vị trí nguy hiểm hơn — giống Grammarly trước ChatGPT nhưng đối thủ tấn công là Google (không phải startup). Google AI Overviews tích hợp AI-generated answers trực tiếp vào Google Search kết quả — đây chính xác là "bundle vào sản phẩm đang dùng hằng ngày" mà Lab 1 phân tích: Distribution moat của Perplexity (organic search traffic) đang bị Google cắt giống cách Copilot cắt Chrome extension của Grammarly.

- **Bài học rút từ Lab 1 áp dụng được cho 2 sản phẩm này thế nào?** (2-3 câu): Bài học từ case Grammarly áp dụng trực tiếp cho Perplexity: Distribution moat dễ bị phá nhất khi big tech bundle sản phẩm vào nơi người dùng đang ở — Perplexity cần pivot sang niche enterprise/vertical nơi Google không serve tốt thay vì cạnh tranh head-on với Google Search. Với ChatGPT, bài học là "Strong hôm nay không có nghĩa là Strong mãi" — Grammarly cũng từng là $13B category leader trước khi ChatGPT ra; ChatGPT cần tiếp tục lead về capability và build switching cost (memory, Projects, Enterprise workflow) để tránh trở thành "Grammarly" của thế hệ AI tiếp theo.

---

## Bảng kiểm trước khi build slide

- [x] S1 → S4 đã điền đầy đủ.
- [x] S5.1 + S5.6 + S5.7 + S5.8 đã hoàn thành (4 sub-mục bắt buộc).
- [x] S5.2 → S5.5 đã hoàn thành (có ghi "ước tính / không có nguồn chính thức" cho Perplexity ARR và MAU).
- [x] Mỗi nhận định nối được về ảnh / log / số liệu cụ thể.
- [x] Verdict ở S5.1 nhất quán với phân tích moat ở S5.4 (ChatGPT: Strong moat → Strong verdict; Perplexity: Weak distribution moat → Promising, có risk).
- [x] Verdict nhất quán với giai đoạn ở S5.7 (ChatGPT: System → Strong; Perplexity: Loop → Promising).
- [ ] 2 thành viên cùng đồng ý với toàn bộ outline — cần review với thành viên 2.

---

## Sau khi xong outline

1. Mở pptx / Keynote / Google Slides / Figma.
2. Tạo 12-15 slide bám theo cấu trúc S1 → S5 ở trên (mỗi mục 1-3 slide).
3. **Mỗi slide có ít nhất 1 ảnh tham chiếu** (từ `screenshots/`).
4. Export PDF → lưu thành `analysis-report.pdf` trong cùng folder này.
5. Nếu dùng Google Slides công khai, lưu link vào `analysis-report-link.md` (tuỳ chọn).
6. 2 thành viên cùng copy `analysis-report.pdf` + `group-members.md` về repo cá nhân của mình.

> Tham khảo `prompts/08-analysis-report.md` nếu cần AI hỗ trợ build slide từ outline này.
