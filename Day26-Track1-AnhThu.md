# Day 26 Lab — Fundraising Intelligence Brief

**Trần Nguyễn Anh Thư - 2A202600915**

---

## Đầu vào — Idea A3 Canvas của bạn

| Câu hỏi | Bạn điền gì |
|---|---|
| Idea AI product bạn đang build trong A3 Canvas là gì? | AI Academic Research Assistant — literature review pipeline ("ClaimVerifier"), có human-in-the-loop rõ ràng (Plan Review, Outline Approval, Claims Routing) và cơ chế phát hiện + rescue citation hallucination |
| Sector / ngành nào? | EdTech / Research productivity tools (AI cho researcher & thesis student) |
| Hiện đang ở giai đoạn nào? | MVP có traction ban đầu — 10 pilot user thật từ cộng đồng vinAI, mô hình freemium |

---

## Bước 1 — Deal Case Brief

### Template Deal Case Brief

| Field | Nội dung |
|---|---|
| Tên startup | **Elicit** (elicit.com) |
| Sector | AI research tool — tự động hóa literature review cho academia & enterprise |
| Vòng gọi vốn | Series A |
| Investor(s) tham gia | Dẫn dắt bởi **Spark Capital** và **Footwork**; nhà đầu tư hiện hữu **Fifty Years, Basis Set, Mythos** tham gia tiếp |
| Ticket size | **22 triệu USD**, định giá 100 triệu USD |
| Thời điểm | 26/2/2025 |
| Deal này là gì? | Elicit là AI research assistant giúp tự động search, trích xuất dữ liệu có cấu trúc, và tổng hợp kết quả từ hơn 125 triệu bài báo khoa học (qua Semantic Scholar) và 545.000 thử nghiệm lâm sàng. Với vòng Series A này, công ty mở rộng ra ngoài academia sang các ngành cần "evidence-based decision-making". Hiện có hơn 400.000 researcher dùng hàng tháng. |
| Trích nguồn ngắn | "Elicit has raised $22M in Series A funding at a $100M valuation led by Spark Capital and Footwork... Today, Elicit is used by more than 400,000 researchers every month." — Elicit Blog, 26/2/2025 |
| Nguồn 1 | Elicit (company blog, primary) — "Elicit Raises $22M to Build the Most Trusted AI Platform for Evidence-Backed Decisions" — 26/2/2025 — https://elicit.com/blog/series-a |
| Nguồn 2 | TechCrunch (secondary, fact-checked) — "Elicit is building a tool to automate scientific literature review" — 25/9/2023 — https://techcrunch.com/2023/09/25/elicit-is-building-a-tool-to-automate-scientific-literature-review/ |
| Ghi chú độ tin cậy | Nguồn 1 là **primary** (company announcement chính thức, có ngày, có số cụ thể). Nguồn 2 là **secondary chất lượng cao** nhưng đưa tin ở vòng **seed trước đó** ($9M, 9/2023). |

### AI differentiation check

1. **AI trong sản phẩm này giải quyết vấn đề gì cụ thể, khác gì so với làm bằng cách không dùng AI?**
   Elicit dùng AI để tự động search + trích xuất dữ liệu có cấu trúc từ hàng trăm bài báo cùng lúc, sau đó tổng hợp finding xuyên suốt nhiều nghiên cứu. Nếu làm thủ công, 1 researcher phải đọc và ghi chú tay từng bài — tốn hàng tuần cho 1 literature review. AI ở đây không chỉ "tóm tắt văn bản" mà build hẳn 1 workflow: search → structured extraction → synthesis, với transparency (trích rõ nguồn cho từng claim) là điểm nhấn để giảm rủi ro hallucination.

2. **Nếu bỏ chữ "AI" đi, startup này còn lại lợi thế gì?**
   Còn — data infrastructure thật (kết nối trực tiếp Semantic Scholar 125M+ paper + 545K clinical trial), methodology trích xuất có cấu trúc được thiết kế riêng cho literature review, và effect mạng lưới từ 400.000+ researcher đang dùng hàng tháng (tạo vòng lặp feedback cải thiện sản phẩm liên tục). Đây không phải kiểu "GPT wrapper" — có domain-specific pipeline là rào cản kỹ thuật thật.

3. **Deal này có rơi vào bẫy "Unclear differentiation" không? Vì sao?**
   **Không.** Vì Elicit trả lời rõ câu hỏi "AI dùng để làm gì cụ thể" thay vì chỉ nói "chúng tôi có AI" — họ có workflow cụ thể (search/extract/synthesize) xây quanh đúng 1 use case, và có moat ngoài AI (data connection, methodology, user base). Đây là case ngược với anti-pattern mà slide cảnh báo.

### Định vị vào "Stages Of A Startup Equity Funding"

- **Giai đoạn:** Series A to Series B (Venture Capitalists)
- **Vì sao:** Ticket size $22M, dẫn dắt bởi 2 quỹ VC thực thụ giai đoạn tăng trưởng (Spark Capital, Footwork), không phải angel hay friends & family — khớp đúng định nghĩa "Series A to Series B — Venture Capitalists" trong slide.

### Định vị vào bảng "Venture Capital vs Private Equity"

| Field | Nội dung |
|---|---|
| Stage of Investment | Growth|
| Investment Size (US$) tương ứng | US$10M–US$50M — $22M của Elicit nằm gọn trong khoảng này |
| Investor Type khớp deal | Series A through C |
| Vì sao xếp deal vào ô này? | Vòng $22M nằm trong khoảng US$10M-50M của bucket "Growth" trong bảng gốc, và nhà dẫn dắt là VC fund giai đoạn Series A-C (Spark Capital, Footwork) chứ không phải seed-only fund hay PE buyout fund — khớp đúng Investor Type "Series A through C". |

---

## Bước 2 — Investor Mapping Table

| Investor / Quỹ | Loại investor | Sector & stage họ tập trung | Ticket size điển hình | Vì sao fit với idea của bạn? | Nguồn |
|---|---|---|---|---|---|
| **Ascend Vietnam Ventures (AVV)** | Seed VC (generalist, "Vietnam+" thesis) | Fintech, **EdTech**, future of work, enterprise SaaS; ưu tiên startup giữ HQ/engineering ở Việt Nam nhưng bán ra toàn cầu; hiện đang tìm AI-driven solutions/SaaS | US$500K–2M (cheque hiện tại, theo bài phỏng vấn 2025-2026) | Fit mạnh nhất trong 4 investor: đã từng đầu tư **ELSA** (AI-driven EdTech Việt Nam, sau này được quỹ AI của Google rót thêm) — đúng pattern "AI x Education từ Việt Nam bán ra toàn cầu" giống ClaimVerifier | avv.co; https://www.eu.vc/p/binh-tran-avv-ascend-vietnam-ventures; https://investinginwomen.asia/posts/ascend-vietnam-ventures-surpasses-us50m-target-investing-in-diverse-founders-building-global-startups-in-vietnam/ |
| **Antler (SEA Fund II)** | Pre-seed/Seed accelerator-VC | Vertical AI giải quyết vấn đề thị trường local; đặc biệt hào hứng với semiconductor, AI-fintech, supply chain automation tại Việt Nam | $120K cho 12% (SAFE) + tới $600K follow-on qua Venture Launchpad | Fit trung bình: đúng giai đoạn (pre-seed/seed) và đúng quốc gia (đã giải ngân $2.2M/21 deal tại VN năm 2024), nhưng thesis công khai nghiêng về fintech/semiconductor/supply-chain hơn là research-tool — cần pitch rõ góc "vertical AI" của ClaimVerifier để fit thesis | https://content.antler.co/building-ai-in-vietnam; https://technode.global/2025/08/13/antler-doubles-down-on-ai-with-7-4m-in-early-stage-funding-across-sea/ |
| **500 Global (Southeast Asia)** | Early-stage VC, đa ngành | 290+ công ty, 30+ sector; có chương trình AI Residency riêng cho technical builder ở SEA | US$250K–500K | Fit trung bình: ticket size khớp giai đoạn MVP và có track record early-stage AI qua AI Residency, nhưng thesis rất rộng (không chuyên EdTech) — cần chứng minh traction cụ thể hơn để nổi bật giữa 290+ portfolio company | https://500.co/sea; https://500.co/sea-invest |
| **Techstars** | Global accelerator | 7 ngành trọng tâm gồm AI, cleantech, deep tech...; đã đầu tư 3.700+ startup toàn cầu | $220K gói chuẩn ($200K uncapped MFN SAFE + $20K đổi 5% equity cố định) | Fit yếu nhất trong 4: rất phù hợp giai đoạn (pre-seed qua accelerator) nhưng chưa có chương trình chuyên biệt cho EdTech/research tool tại Đông Nam Á trong data chị tìm được (chương trình SEA nổi bật nhất là MaritimeTech ở Singapore) — cần tìm thêm cohort cụ thể phù hợp hơn | https://www.techstars.com/; https://www.goingvc.com/post/techstars-goes-all-in-on-global-ai-startup-funding-booming-and-more |


---

## Bước 3 — Market Positioning Memo

**Unit economics sơ bộ:**

- Doanh thu trên 1 khách hàng ≈ **$10/tháng** *(giả định: định giá thấp hơn Elicit Plus $12/tháng và Consensus Premium $20/tháng để cạnh tranh ở thị trường VN/SEA)*
- Chi phí phục vụ 1 khách hàng đó ≈ **$2-4/tháng** *(giả định: dùng model tier rẻ — vd Claude Haiku/GPT-4o-mini — cho phần search/extract hàng loạt, chỉ dùng model mạnh hơn cho bước "claim verification"; giả định ~30 lượt tra cứu/tháng/user, mỗi lượt xử lý 5-10 bài báo — đây là ước lượng khung dựa trên mặt bằng giá LLM API phổ biến, KHÔNG phải log thật từ hệ thống của sản phẩm)*
- → Contribution margin ước tính ≈ **$6-8/tháng/user** (dương, nhưng **bắt buộc phải đo lại bằng chi phí API thật** khi có traffic thật trước khi đưa vào bất kỳ pitch nào)

**Cash needs / Runway (ước tính):**

- Từ 10 pilot user hiện tại lên mốc traction rõ ràng hơn (300-500 active user + retention chứng minh được) trong ~9-12 tháng
- Giả định burn rate ~$8-15K/tháng (founder lương khiêm tốn + chi phí API/hạ tầng) → cần khoảng **$100K-150K** cho runway 9-12 tháng — nằm gọn trong khoảng cheque của Antler ($120K SAFE) hoặc 500 Global ($250K-500K)

**KPI tới vòng tiếp theo:**

- Monthly active user: 10 → 300-500
- Free-to-paid conversion: đạt ≥5-8%
- Retention tuần thứ 4: ≥30%


---

## Checklist tự kiểm trước khi nộp

- [x] Đã chọn 1 deal AI-native có thật, có số liệu, có nguồn (Elicit, Series A $22M, nguồn công ty + TechCrunch).
- [x] Đã định vị deal đúng vào Stages of Startup Equity Funding (Series A to Series B) và bảng VC vs Private Equity (Growth / Series A through C).
- [x] Đã trả lời câu hỏi AI differentiation check.
- [x] Đã research 4 investor thật (AVV, Antler, 500 Global, Techstars), không phải investor tưởng tượng — có link nguồn cho từng cái.
- [x] Memo có chạm vào unit economics, cash needs, và KPI tới vòng tiếp theo — **nhưng là số ước tính**, đã ghi rõ giả định.
- [x] Đã mở nguồn gốc/nguồn chất lượng cao cho deal + investor (elicit.com, techcrunch.com, avv.co, antler.co, 500.co, techstars.com).
- [x] Không ghi AI chatbot làm nguồn của deal hoặc investor.
