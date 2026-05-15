# 1-research-notes.md

````md
---
artifact: 1 — Ghi chú nghiên cứu khi test 2 sản phẩm AI
bai-tap: 2 — Phân tích 2 sản phẩm AI (nhóm 2 học viên)
phase: Phase 2 — Thử nghiệm + chụp ảnh + research
---

# 1 — Ghi chú nghiên cứu khi test 2 sản phẩm AI

## Phần A — Setup chung

- **Nhiệm vụ chung**: Yêu cầu AI hỗ trợ lập kế hoạch chuyến du lịch Hà Nội 2 ngày 1 đêm cho sinh viên với ngân sách thấp.
- **Prompt dùng chung**:

```text
Hãy lên lịch trình du lịch Hà Nội 2 ngày 1 đêm cho sinh viên với ngân sách dưới 2 triệu VNĐ, bao gồm ăn uống, di chuyển và địa điểm check-in. Trình bày theo bảng thời gian và gợi ý chi phí chi tiết.
````

* **Loại tài khoản dùng**:

  * Sản phẩm A: ChatGPT Free (GPT-4o mini)
  * Sản phẩm B: Gemini Free

* **Trình duyệt + thời gian test**:

  * Google Chrome — 15/05/2026 — khoảng 20:00

---

# Phần B — Log Sản phẩm A

**Tên sản phẩm A**: ChatGPT
**URL**: https://chatgpt.com
**Model dưới mui xe**: GPT-4o mini

## B.1 — Entry point + lần chạm đầu

* Giao diện dạng chat tối giản.
* Có nhiều sample prompt gợi ý sẵn.
* Không cần trả phí để bắt đầu dùng.
* Ảnh đã chụp:

  * `screenshots/product-A-1-entry.png`

## B.2 — Khi gõ prompt + nhận output

* Thời gian phản hồi: ~3 giây
* Có streaming text realtime.
* Output khá dài (~600-700 từ).
* Có cấu trúc rõ: timeline + budget + tips.
* Không có citation chính thức.
* Có disclaimer nhẹ về giá có thể thay đổi.
* Ảnh đã chụp:

  * `screenshots/product-A-2-input.png`
  * `screenshots/product-A-3-output.png`

## B.3 — Phản hồi sau khi nhận output

* Có regenerate response.
* Có nút copy.
* Có suggested prompts tiếp theo.
* Có lưu lịch sử chat.
* Có thumb up / down feedback.

## B.4 — Quan sát nổi

1. Output được format rất dễ đọc và gần giống travel blog.
2. Streaming tạo cảm giác AI “đang suy nghĩ”.
3. Budget breakdown chi tiết hơn Gemini.

---

# Phần C — Log Sản phẩm B

**Tên sản phẩm B**: Gemini
**URL**: https://gemini.google.com
**Model dưới mui xe**: Gemini 1.5 Flash

## C.1 — Entry point + lần chạm đầu

* Giao diện hiện đại, tích hợp hệ sinh thái Google.
* Có sample prompts.
* Yêu cầu đăng nhập Google account.
* Ảnh đã chụp:

  * `screenshots/product-B-1-entry.png`

## C.2 — Khi gõ prompt + nhận output

* Thời gian phản hồi: ~2 giây
* Có streaming.
* Output ngắn hơn ChatGPT (~400 từ).
* Có bullet points rõ ràng.
* Không có citation cụ thể.
* Không có disclaimer rõ.
* Ảnh đã chụp:

  * `screenshots/product-B-2-input.png`
  * `screenshots/product-B-3-output.png`

## C.3 — Phản hồi sau khi nhận output

* Có regenerate.
* Có export sang Google Docs.
* Có suggested follow-up.
* Có lưu lịch sử.
* Có feedback thumbs up/down.

## C.4 — Quan sát nổi

1. Tốc độ phản hồi nhanh hơn ChatGPT.
2. Tích hợp Google ecosystem mạnh.
3. Output ngắn gọn nhưng ít chi tiết hơn.

---

# Phần D — First impressions

1. **Sản phẩm dễ dùng hơn lần đầu**

   * ChatGPT dễ dùng hơn vì onboarding đơn giản và output trình bày tự nhiên hơn.

2. **Sản phẩm cho output đáng tin hơn**

   * ChatGPT đáng tin hơn vì giải thích chi tiết và có cost breakdown rõ ràng hơn.

3. **Câu hỏi nhóm chưa trả lời được**

   * Khi task phức tạp hơn (multi-step planning dài), sản phẩm nào giữ context tốt hơn?

```
```
