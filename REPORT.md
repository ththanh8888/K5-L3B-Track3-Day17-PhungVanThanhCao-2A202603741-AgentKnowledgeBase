# Báo cáo Lab Day 17 — Agent Knowledge Base

**Họ tên:** Phùng Văn Thanh Cao · **MSSV:** 2A202603741 · **Provider / model:** `LLM_PROVIDER=openai`. Part 3–6 và index: `MODEL_STRONG=gpt-6.2-sol`, `MODEL_FAST=gpt-6-luna`. Benchmark (Part 7): cả hai tầng đều `gpt-6-luna`.

## 0. Đọc repo (mục 0.1)

1. **Công bằng:** mọi hệ thống gọi cùng `llm.chat()` (cùng client, model theo tầng, `max_tokens`), chỉ khác ngữ cảnh. Cache trả lại cả token lẫn latency gốc. **Token song song:** đếm theo thread (`threading.local`); worker của `imap`/`pmap` được `_merge()` (có `_lock`) vào bộ đếm của thread cha.
2. **Metadata:** `url, title, section, prev, next, links, symbols` (+ `slug`, `markdown`). `prev/next` → cạnh `NEXT` (P5), `follow_links` (P3) · `links` → `follow_links` (P3), `LINKS_TO` (P5/6) · `symbols` → `MENTIONS`/`MEMBER_OF`, từ đó suy ra `RELATED` (P5).
3. **Loại câu:** single_hop 13 · multi_hop 4 · cross_component 3 · aggregation 2 · conflict 1 (q11) · unanswerable 2. **Dự đoán flat thua:** conflict, multi_hop/cross_component (trang thứ hai không lọt top-k), aggregation.

## 1. Khám phá corpus

110 trang, 443.612 ký tự. **Trang/section:** timeline-js 24 · timeline-react 21 · examples 13 · features 12 · installing 10 · basics 8 · best-practices 7 · integrations 6 · about 5 · graph-nexus 3 · site 1. Dài nhất `timeline-js-api` (41.246 ký tự), ngắn nhất `examples-teammessages` (105) · **16 cặp gần trùng** (Jaccard shingle-5 ≥ 0,5), **cả 16 là timeline-js ↔ timeline-react** (cao nhất 0,98) · **Top symbol:** `Chart.load` (12 trang), `Chart.layout` (10), `Chart.foreground` (8).

**Nhận xét.** (1) *Trùng lặp*: 16/21 trang timeline-react gần như sao chép bản JS, nên tranh chỗ trong top-k. (2) *Rải nhiều trang*: `Chart.layout` ở 10 trang, 9/25 câu có ≥ 2 gold page. (3) *Mâu thuẫn*: `features-pdf-export` ghi *"None. The PDF writer is built into Nexus"*, còn `about-security`, `third-party-libraries`, `installing-upgrading` ghi cần PDFKit (q11).

## 2. Chunking, BM25, flat RAG

4/4 test pass. BM25, k = 6, 23 câu có gold. `fixed` 499 chunk (trung vị 1.200 ký tự), `heading` 808 chunk (trung vị 386).

| Câu hỏi | Gold page | `fixed` top-6 | `heading` top-6 |
|---|---|---|---|
| q11 conflict | pdf-export, about-security, third-party-libraries | **2/3**, thiếu `pdf-export` | **3/3** |
| q10 cross_component | 3d-view, map-mode | 1/2 (gold hạng 3) | 1/2 (hạng 1) |
| q06 multi_hop | self-links, graph-centrality | 2/2 (hạng 2) | 2/2 (hạng 1) |
| q18 multi_hop | deprecation-process, upgrading | 1/2 (hạng 2) | 1/2 (hạng 4) |
| **Tổng 23 câu** | | đủ gold 19/23 · **gold hạng 1: 17/23** · recall@6 0,92 | đủ gold 20/23 · **gold hạng 1: 21/23** · recall@6 0,93 |

Recall@6 gần bằng nhau. Khác biệt nằm ở **thứ hạng** và ở q11 (`fixed` bỏ sót phía "built in"). **Breadcrumb** đưa tiêu đề/heading vào mọi chunk; bỏ breadcrumb thì gold hạng 1 giảm **21 → 19/23** (q10 tụt từ hạng 1 xuống hạng 5). **Tokenizer** tách `GraphNexus.webGLSupport()` → `…webglsupport, graph, nexus, web, gl, support`, nên "check WebGL support" khớp được tên API mà vẫn giữ token gốc.

## 3. Agentic loop

3/3 test pass. `max_steps = 4`, judge dùng model fast, search ban đầu top-4.

| Câu | Bước | Chuỗi hành động | Dừng vì |
|---|---|---|---|
| q01 | 1 | `search` → `answer` | Đủ ngay |
| q13 | 2 | `search` → `search("Timeline 2.0 lens replaces closed group")` → `answer` | Đủ sau search thứ 2 |
| (`follow_links`) | — | **Không xuất hiện** trong 24 lượt (16 EN + 8 `question_vi`); judge luôn chọn `search` | — |
| q24 | 3 | `search` → 3 × `search("…license price per seat")` | **Kẹt**, `sufficient=False` → *"does not cover"* (đúng) |

**Chi phí agentic so với flat** (15 câu, đo bằng sol/luna): calls **×2,47**, token vào ×2,46, **cost ×1,02**, **latency ×2,69** (7,7 s so với 2,9 s). Chi phí gần bằng vì judge chạy trên model fast rẻ hơn 20 lần và lời gọi strong nhận ít context hơn (top-4 so với top-6). **Judge dễ dãi:** 11/15 câu dừng ở bước 1 (q10 chỉ có trang 3d-view). **q11:** cả hai đều trả lời một phía *"Yes, requires PDFKit"*.

## 4. Compiled wiki

2/2 test pass. 110 trang → 22 bài wiki, 16 bản sao (khớp Part 1), **23 dòng `CONFLICT:`**; mọi bullet có nguồn `[slug]`.

- **Mâu thuẫn PDF (nguyên văn):** *"CONFLICT: PDF export requires no extra dependency [graph-nexus-features-pdf-export] vs PDF export requires PDFKit and optionally SVG-to-PDFKit [graph-nexus-about-security]…"*. **Kiểm chứng:** đúng trên cả 4 trang gốc (trích dẫn ở mục 1). Hỏi wiki câu q11, câu trả lời **nêu rõ mâu thuẫn** (*"The documentation conflicts: …"*).
- **Báo động giả:** có mâu thuẫn thật khác (UMD global `Nexus` ↔ `GraphNexus`), nhưng cũng có chỗ chỉ khác mức chi tiết (`lens` mặc định ↔ `lens` cho combo tròn, `grid` cho combo chữ nhật).
- **Chi phí index:** 122 lời gọi, 196.570 / 64.160 token, **$0,42**.

## 5. Knowledge graph

3/3 test pass. Đồ thị **1.113 node / 3.996 cạnh** (`--no-llm`: 398 / 1.398).

| Lớp | Node | Cạnh |
|---|---|---|
| (a) deterministic | Page 110 · Section 11 · Symbol 266 · Object 11 | 1.242 (MENTIONS 434 · LINKS_TO 347 · MEMBER_OF 256 · IN_SECTION 110 · NEXT 95) |
| (b) llm | 715 thực thể (Feature 224 · Option 134 · Component 107 · …) | 878 (CONFIGURED_BY 252 · PART_OF 244 · REQUIRES 152 · DEFAULT_IS 99 · …) |
| (c) derived | — | 1.876 (MENTIONED_IN 1.226 · RELATED 650) |

- **Triple bị loại: sai ontology 0%, sai evidence 0%** (0/878); 872/878 evidence khớp chính xác với trang.
- **Hữu ích:** `view3d -[INCOMPATIBLE_WITH]-> map mode` (q10) · `pageRank -[IGNORES]-> Self Links` (q06) · `PDF export -[REQUIRES]-> PDFKit` (q11).
- **Sai lọt lưới:** `chart.load -[INCOMPATIBLE_WITH]-> map mode`. Evidence *"Loading chart data after calling chart.map().show() clears any existing map"* có thật nên qua `evidence_ok`, nhưng quan hệ suy ra sai: bộ lọc chỉ kiểm tra câu trích, không kiểm tra quan hệ.
- **Chi phí index:** khoảng 110 lời gọi strong, **≈ $1,01** (gấp 2,4 lần wiki).

## 6. GraphRAG

2/2 test pass. Seed = nhãn thực thể trong câu (dài trước) + 3 trang BM25; BFS 2 bước theo cả hai chiều, `HUB_DEGREE = 40`; tối đa 40 fact + 6 đoạn văn.

- **q11:** subgraph 207 node / 407 cạnh chạm **3/3 gold**, nhưng 6 trang được gắn đoạn văn chỉ còn **2/3** (`third-party-libraries` bị đẩy ra vì ít fact trích nó). Top-6 của flat có 3/3. Dù context có cả phía "built in", graph và hybrid đều **chỉ trả lời một phía** (*"Yes… requires PDFKit"*).
- **q10:** graph lấy **đủ 2/2 gold** (flat/agentic chỉ 1/2); fact `view3d -[INCOMPATIBLE_WITH]-> map mode` trả lời thẳng câu hỏi.
- **Bỏ hub cut-off:** subgraph q11 tăng **207 → 363 node, 52 → 94 trang** (hub `api-signatures` bậc 205), nhưng context giữ nguyên (cùng 40 fact, 6 trang) vì `_edge_score` đã lọc cạnh nhiễu. Ở cỡ đồ thị này, cut-off chủ yếu giảm chi phí duyệt.

## 7. Benchmark

6 hệ thống × 25 câu, 0 lỗi. Generator và judge: `gpt-6-luna`; index wiki/graph dựng bằng `gpt-6.2-sol`.

| system | accuracy | gold-page recall | latency (s) | LLM calls | tokens in / out | cost / q (USD) | errors |
|---|---|---|---|---|---|---|---|
| closed_book | 28% | 0% | 15.00 | 1.0 | 51 / 735 | 0.0004 | 0 |
| flat | 90% | 93% | 2.54 | 1.0 | 999 / 88 | 0.0001 | 0 |
| agentic | **96%** | 92% | 7.11 | 2.3 | 2120 / 232 | 0.0003 | 0 |
| wiki | 76% | 98% | 3.64 | 1.0 | 1596 / 107 | 0.0002 | 0 |
| graph | 82% | 80% | 4.45 | 1.0 | 2638 / 102 | 0.0003 | 0 |
| hybrid | 86% | 98% | 4.34 | 1.0 | 2772 / 100 | 0.0003 | 0 |

| type | closed_book | flat | agentic | wiki | graph | hybrid |
|---|---|---|---|---|---|---|
| aggregation (2) | 0% | 75% | 75% | 25% | 75% | 75% |
| conflict (1) | 50% | 50% | 50% | **100%** | 50% | 50% |
| cross_component (3) | 50% | 100% | 100% | 67% | 67% | 83% |
| multi_hop (4) | 25% | 100% | 100% | 88% | 75% | 88% |
| single_hop (13) | 31% | 96% | 100% | 85% | 88% | 88% |
| unanswerable (2) | 0% | 50% | 100% | 50% | 100% | 100% |

1. **Ai thắng.** *Agentic* thắng hoặc hoà ở mọi loại trừ conflict, và từ chối đúng cả q24, q25. Flat bịa lệnh cài cho Svelte ở q25 (*"npm install graph-nexus"*). *Wiki* là hệ **duy nhất đúng q11** nhưng thua ở aggregation/cross_component: q09, q21 trả lời *"does not cover"* vì fact chi tiết (danh sách ngôn ngữ, hành vi combo khi chuyển map) đã bị tóm lược mất khi biên dịch. *Graph* thua ở multi_hop (q18 = 0, seed không chạm trang deprecation). Nhóm multi_hop + cross_component + conflict: flat 94%, agentic 94%, wiki/hybrid 81%, graph 69%, nên **không đạt bonus**.
2. **Recall chỉ giải thích một phần.** Recall thấp kéo điểm xuống (graph q18 recall 0 → 0 điểm). Nhưng wiki có recall cao nhất (98%) mà accuracy thấp thứ hai: q09, q21 có recall 1 nhưng được 0 (trang đúng được trích, fact thì đã mất). Ngược lại, flat có recall 0,5 ở q09, q10, q18 vẫn được 1.
3. **Hoà vốn** = chi phí index ÷ (cost/q hệ so sánh − cost/q hệ có index). So với **flat** ($0,000143/q), wiki ($0,000214) và graph ($0,000316) đều đắt hơn ở mỗi câu, nên **không bao giờ hoà vốn**. So với **agentic** ($0,000329/q): wiki cần $0,42 ÷ $0,000115 ≈ **3.700 câu** (≈ 185 câu nếu index dựng bằng luna); graph cần $1,01 ÷ $0,000013 ≈ **78.000 câu**.
4. **Kiểm tra tay 5 câu: đồng ý với judge 3/5 (60%).**

   | Câu hỏi | Judge | Tự chấm | Đồng ý | Lý do |
   |---|---:|---:|---|---|
   | q20 single_hop · closed_book | 1.0 | 0.5 | Không | Tên hàm `info()` đúng nhưng namespace sai: đáp án chuẩn là `GraphNexus.info()`, không phải `nexus.info()` |
   | q13 single_hop · wiki | 0.5 | 1.0 | Không | Nêu đầy đủ lens và các API bị loại bỏ; ý bổ sung `group focus actions` có căn cứ tại `timeline-js-migration` (dòng 59), không phải bịa |
   | q03 single_hop · hybrid | 0.5 | 0.5 | Có | Đúng `organic` nhưng thiếu đặc điểm `force-directed` |
   | q14 cross_component · graph | 0.5 | 0.5 | Có | Chỉ đề cập `priority`, bỏ sót việc mọi thay đổi áp dụng tương tự cho React và trang React dẫn đến JavaScript Migration Guide |
   | q25 unanswerable · flat | 0.0 | 0.0 | Có | Tài liệu không có hướng dẫn Svelte; câu trả lời tự đưa lệnh cài chung thay vì nêu rõ giới hạn tài liệu |
   | **Tổng** | **2.5/5** | **2.5/5** | **3/5** | |

   Judge có hai trường hợp đánh giá chưa phù hợp: **q20** chấm quá dễ dãi, bỏ qua lỗi namespace API; **q13** chấm quá khắt khe, chưa xem xét bằng chứng hỗ trợ thông tin bổ sung trong tài liệu. Tổng điểm trùng nhau (2.5/5) chỉ vì hai lỗi lệch theo hai hướng ngược nhau triệt tiêu, không có nghĩa judge đáng tin. Thiên lệch có thể có khi judge cùng model với generator: **tự ưu tiên** cách diễn đạt của chính nó (Panickssery et al. 2024), **ưu tiên câu dài** (Zheng et al. 2023), và judge là model nhỏ nên dễ sai ở chi tiết.
5. **Bootstrap** (1.000 lần, CI 95% của hiệu accuracy): agentic − flat **+6 [0; +16]** · wiki − flat **−14 [−28; −2]** · graph − flat −8 [−22; +4] · hybrid − flat −4 [−14; +8] · agentic − wiki +20 [+6; +38]. Chỉ "wiki kém flat" và "agentic hơn wiki" có khoảng không chứa 0.

**Giới hạn.** 25 câu, chạy một lần, judge cùng model với generator (mỗi 0,5 điểm = 2 điểm %). Benchmark chạy bằng `gpt-6-luna` vì hết credit, còn index dựng bằng sol. `gpt-6-luna` là model suy luận: lần chạy đầu trả về 19 câu rỗng và 4 judge rỗng do `max_tokens` thấp. Đã thêm mức sàn 2048 token cho nhánh OpenAI trong `llm.py` (giống nhánh Anthropic), xoá phản hồi rỗng khỏi cache và chạy lại. Giá là giá niêm yết thật.

## 8. Khuyến nghị

> *"Với một bộ tài liệu SDK thật, tôi sẽ chọn **flat RAG (heading chunk + BM25) làm mặc định, thêm vòng agentic** cho câu khó và câu có thể không có đáp án, và dùng **wiki biên dịch như công cụ lint mâu thuẫn** thay vì nguồn trả lời."*

Flat đạt 90% với chi phí và độ trễ thấp nhất ($0,00014/câu, 2,5 s). Agentic thêm khoảng 6 điểm %, chủ yếu nhờ biết từ chối (q25), đổi lại độ trễ gấp khoảng 3 lần. Graph tốn $1 để index, không hoà vốn và không hơn flat có ý nghĩa, vì BM25 đã đưa gold lên hạng 1 ở 21/23 câu. Wiki làm rơi chi tiết (q09, q21) nhưng là hệ duy nhất phát hiện mâu thuẫn (q11, 23 dòng `CONFLICT`), nên hữu ích cho đội viết tài liệu.
