---
artifact: 2 — Bảng so sánh 2 sản phẩm theo 5 mục
bai-tap: 2 — Phân tích 2 sản phẩm AI (nhóm 2 học viên)
phase: Chuyển giao Phase 2 → Phase 3 (5 phút)
time: 5 phút
input: 1-research-notes.md + screenshots/
nop-cuoi: Không — file trung gian (đầu vào cho `3-FINAL-analysis-outline.md`)
---

# 2 — Bảng so sánh 2 sản phẩm theo 5 mục slide deck

Mục tiêu: gộp toàn bộ quan sát ở Bước 1 thành **một bảng so sánh nén** — cùng cấu trúc 5 mục mà slide deck cuối sẽ dùng. Sau bước này, nhóm có "khung xương" của slide deck.

Lý do làm bước này: nhảy thẳng từ log sang slide deck dễ bị bỏ sót mục. Bảng so sánh ép nhóm trả lời từng mục cho cả 2 sản phẩm song song — phát hiện ngay nếu mục nào còn thiếu bằng chứng.

Quy tắc: mỗi ô của bảng dài tối đa 2 câu. Nếu ô nào để trống → quay lại `1-research-notes.md` đào thêm trước khi sang Bước 3.

## Quy trình 5 phút

```text
3 phút  — Điền bảng so sánh 5 mục (5 dòng × 2 cột)
1 phút  — Đánh dấu ô nào còn thiếu bằng chứng
1 phút  — Quyết định: cần test thêm hay đủ để sang slide?
```

---

## Phần A — Bảng so sánh 5 mục

| Mục | Sản phẩm A — ChatGPT (Plus / GPT-5.5 instant) | Sản phẩm B — Perplexity.ai (Free) |
|---|---|---|
| **S1 — Product Moment**<br><sup>Entry point + ý định người dùng + surface chính (chat / form / canvas / IDE)</sup> | Entry point: "Where should we begin?" + 1 ô input + 3 shortcut buttons. Surface: **chat**. Ý định: người dùng vào để hỏi/trao đổi — như nói chuyện với trợ lý. Không cần orientation — bắt đầu gõ ngay. | Entry point: "Ask anything..." + nav bar (Discover/Finance/Health/Academic/Patents) + sidebar đa chức năng. Surface: **search**. Ý định: người dùng vào để tìm kiếm + tổng hợp — như dùng Google nhưng có answer. Cần 5-10 giây để hiểu layout. |
| **S2 — Workflow Evidence**<br><sup>Trước / trong / sau khi dùng AI. Friction chính (số click, tab, copy-paste, load mental)</sup> | Workflow: mở tab → gõ prompt → nhận output (streaming, ~3s) → copy. **3 bước, 0 tab phụ**. Friction thấp nhất — không cần click thêm gì để đọc output đầy đủ. | Workflow: mở tab → gõ prompt → chờ "Thinking" (~4-5s) → đọc Answer tab → click Links tab nếu muốn xem nguồn → copy. **4-5 bước, 2-3 tab**. Friction cao hơn vì phải navigate giữa Answer/Links/Images. |
| **S3 — Output & Trust**<br><sup>Chất lượng output + dẫn nguồn + disclaimer + control cho người dùng</sup> | Output cấu trúc tốt (verdict → bảng so sánh 8 tiêu chí), tiếng Việt, dễ đọc. **Không có nguồn** — disclaimer "ChatGPT can make mistakes" cố định ở footer. Trust dựa vào uy tín model, không phải citation. | Output có dẫn nguồn (tab Links, [1][2] trong text), cập nhật real-time từ web. Trust cao hơn vì **có thể verify nguồn**. Tuy nhiên output dense hơn — phải tự filter thông tin quan trọng từ nhiều nguồn. |
| **S4 — Business Signal**<br><sup>Pricing + giới hạn / paywall + định vị Cost-Capability-Speed (rẻ-nhanh hay mạnh-đắt)</sup> | **Mạnh-đắt**: Plus $20/tháng, Team $30/user, Enterprise custom. Free tier giới hạn số message/ngày, không có GPT-4 class. Paywall xuất hiện khi hết daily limit. Định vị "premium AI assistant" — trả tiền để có model tốt nhất + không giới hạn. | **Cân bằng (freemium)**: Free tier dùng được cơ bản không giới hạn, Pro $20/tháng (tương đương ChatGPT Plus). Free tier bị giới hạn Pro searches/ngày (advanced search). Định vị "search engine thế hệ mới" — free đủ dùng cho basic, Pro cho power users. |
| **S5 — Product Judgment**<br><sup>Verdict 1 dòng: Strong / Promising / Weak / At Risk + lý do</sup> | **Strong** — ChatGPT là category leader với 400M+ weekly active users, revenue $3.4B+ ARR (2024), và UX đã trở thành default mental model của hầu hết người dùng AI; nhưng đang bị Big Squeeze từ Anthropic (Claude) và Google (Gemini). | **Promising** — Perplexity có niche rõ (AI search với citations), tăng trưởng nhanh (~$20-50M ARR 2024), nhưng đang bị cạnh tranh trực tiếp từ Google (AI Overviews) và Microsoft Bing AI — Distribution moat yếu hơn ChatGPT. |

---

## Phần B — Đối chiếu 3 friction areas (nén từ Lens 3)

Đây là cột trụ của mục S2 trong slide deck. Mỗi friction area trả lời 1 câu so sánh:

- **Physical load** (số click / tab / lần copy-paste): ChatGPT thắng — 3 bước (mở → gõ → copy), 0 tab phụ; Perplexity cần 4-5 bước và phải navigate giữa Answer/Links/Images tabs để đọc đầy đủ output.

- **Cognitive burden** (cần học prompt engineering / có hint sẵn / có nhớ ngữ cảnh giữa lượt chat): ChatGPT thấp hơn — ô input đơn giản, 3 shortcut gợi ý; Perplexity cao hơn — nav bar (Discover/Finance/Health/Academic/Patents), sidebar (Computer/Spaces/Artifacts), popup Perplexity Health đòi hỏi người dùng phải hiểu sản phẩm có nhiều mode khác nhau.

- **User workarounds** (nhóm phải tự làm gì để bù yếu điểm): ChatGPT — phải tự verify thông tin vì không có nguồn (mở tab Google riêng để kiểm chứng); Perplexity — phải tự quyết định tin nguồn nào khi nhiều links mâu thuẫn (có citation không có nghĩa là đúng).

---

## Phần C — Đối chiếu 6 trust signals (nén cho mục S3)

Đánh dấu mỗi sản phẩm có / không / một phần:

| Tín hiệu đáng tin | Sản phẩm A — ChatGPT | Sản phẩm B — Perplexity |
|---|---|---|
| 1. Dẫn nguồn (citation) — link mở được, đúng nội dung | Không — không có citation trong output, chỉ "Search the web" button gợi ý | Có — tab Links với URL thực, số [1][2] trong text dẫn về nguồn cụ thể |
| 2. Disclaimer khi không chắc ("không tìm được", "có thể sai") | Có (footer cố định "ChatGPT can make mistakes") — nhưng không trong câu trả lời cụ thể | Có một phần — banner "Free preview of advanced search enabled" ngầm nói giới hạn; không có "tôi không chắc về điều này" trong output |
| 3. Fallback / dừng lại khi out-of-scope | Một phần — ChatGPT thường trả lời thay vì từ chối, nhưng có thể nói "tôi không có thông tin về X sau cutoff date" | Có — nếu không tìm được nguồn, Perplexity nói rõ; tuy nhiên với câu hỏi này (comparison) thì search web được |
| 4. Consistency — chạy 2 lần cùng prompt, output có giống không | Một phần — output structure giống nhau nhưng wording và thứ tự có thể thay đổi (LLM non-deterministic) | Một phần — phụ thuộc vào web results tìm được, có thể thay đổi theo ngày |
| 5. User control — sửa lại, dừng, regenerate, undo | Có — regenerate button, stop button khi đang stream, edit prompt, copy | Có — follow-up input, retry, copy, Share button |
| 6. Explanation — giải thích "tại sao AI nói thế" (nếu có) | Một phần — ChatGPT cho context/reasoning trong output (vd: "Claude tốt nhất cho email vì...") nhưng không explain nguồn kiến thức | Một phần — citations là "bằng chứng" nhưng không explain reasoning process của AI |

---

## Phần D — Định vị 2 sản phẩm trên Cost-Capability-Speed (cho mục S4)

Mỗi sản phẩm chọn **1** trong 3 góc tam giác (vẽ hình tay nếu cần — sẽ dán vào slide S4):

- **Sản phẩm A — ChatGPT nghiêng về**: **mạnh-đắt** — GPT-5.5 instant là model top-tier, Plus $20/tháng; free tier bị giới hạn để push upsell; pricing phản ánh "pay for capability" strategy.
- **Sản phẩm B — Perplexity nghiêng về**: **rẻ-nhanh** — free tier đủ dùng cho hầu hết use case search; Pro $20/tháng nhưng free không giới hạn basic search; speed từ real-time web search tạo differentiation so với LLM knowledge cutoff.

---

## Phần E — Verdict sơ bộ (cho mục S5.1)

Đặt verdict 1 dòng cho mỗi sản phẩm (sẽ tinh chỉnh lại ở Bước 3 sau khi vận dụng 4 Lens + Spark/Loop/System):

- **Sản phẩm A — ChatGPT — verdict sơ bộ**: **Strong**
  - Lý do 1 câu: Category leader với network effect mạnh (400M+ WAU), brand = "AI assistant" trong đầu người dùng, revenue scale lớn — nhưng đang trong cuộc chiến arms race với Anthropic/Google nên cần giữ tốc độ đổi mới.

- **Sản phẩm B — Perplexity — verdict sơ bộ**: **Promising**
  - Lý do 1 câu: Niche rõ (AI search + citation), growing fast, nhưng Distribution moat yếu (không có OS/browser advantage như Google/Microsoft) và đang bị Google AI Overviews tấn công trực tiếp vào search use case.

---

## Bảng kiểm trước khi sang Bước 3

- [x] Mỗi ô của bảng so sánh 5 mục có ít nhất 1-2 câu, không trống.
- [x] Mỗi nhận định đều có thể chỉ về ảnh / log trong `1-research-notes.md` làm bằng chứng.
- [x] Đã định vị cả 2 sản phẩm trên Cost-Capability-Speed.
- [x] Đã có verdict sơ bộ cho cả 2 sản phẩm.
- [ ] Còn ô nào thiếu bằng chứng → S3 Consistency (chưa chạy 2 lần cùng prompt) — đánh dấu để Phase 3 đào thêm.

Sang `3-FINAL-analysis-outline.md` để dựng outline 5 mục đầy đủ (với S5 mở rộng 8 sub-mục) trước khi build slide.
