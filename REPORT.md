# Báo cáo Lab Day 17 — Agent Knowledge Base

> Sao chép tệp này thành `REPORT.md` ở gốc repo. Tối đa 4 trang. Mỗi nhận định nên dẫn về một con số hoặc một câu hỏi cụ thể (`q11`, `q14`…).

**Họ tên:** Vo Thi Kim Huyen · **MSSV:** 2A202603679 · **Provider / model:** `LLM_PROVIDER=openai` qua Openrouter, `MODEL_STRONG=openai/gpt-4o-mini`, `MODEL_FAST=openai/gpt-4o-mini`

## 0. Đọc repo (mục 0.1)

1. Vì sao benchmark công bằng giữa các hệ thống? Token của các thread song song được cộng vào đâu?
Tính công bằng của benchmark:
Đồng nhất pipeline sinh câu trả lời: Mọi hệ thống đều gọi chung hàm chat(), dùng cùng client, cùng model (MODEL_STRONG cho bước sinh câu trả lời cuối cùng/generator, tách biệt với MODEL_FAST ở các bước trung gian nếu có), cùng max_tokens, chạy trên cùng 25 câu hỏi và chấm bằng cùng một LLM-as-judge. Thứ duy nhất thay đổi là ngữ cảnh (context) đưa vào generator.
Tách bạch chi phí chấm điểm: Gọi llm.reset_usage() ngay sau khi hệ thống chạy xong và trước/sau khi gọi judge() để không tính lẫn token của giám khảo vào chi phí hệ thống.
Bảo toàn thời gian thực khi trúng cache: Khi cache hit, bộ đếm Usage vẫn cộng lại số seconds gốc đã ghi nhận từ lần gọi đầu tiên, tránh làm sai lệch thời gian chạy giữa các lần thực thi.
Cộng dồn token của các thread song song:
Mỗi thread lưu một bộ đếm Usage cục bộ thông qua threading.local().
Khi chạy song song bằng imap() (ThreadPoolExecutor), thread gọi (parent) lưu tham chiếu parent = usage(). Mỗi worker thread reset bộ đếm cục bộ trước khi xử lý item, và trong khối finally sẽ lấy child = reset_usage() rồi dùng khóa _lock gọi _merge(parent, child) để cộng dồn toàn bộ chỉ số (calls, cached_calls, input_tokens, output_tokens, seconds, by_tier) vào bộ đếm của thread gọi (parent).

2. Metadata của một trang trong `data/raw/`; `prev/next`, `links`, `symbols` dùng ở phần nào?  
Các trường metadata (YAML frontmatter): Gồm 7 trường là url, title, section, prev, next, links, symbols (định nghĩa trong kb/crawl.py).
Nơi sử dụng các trường cấu trúc:
links và next:
Part 3 (agentic_rag): Tool follow_links() dùng page["links"] và page["next"] để gợi ý các trang liên quan hoặc trang kế tiếp cho agent mở đọc thêm.
Part 5 (graph_build): Lớp deterministic của Knowledge Graph tạo cạnh Page -NEXT-> Page (từ next) và Page -LINKS_TO-> Page (từ links). (Lưu ý: prev có được crawl vào frontmatter nhưng graph chỉ dựng cạnh một chiều NEXT).
symbols:
Part 1: Thống kê tần suất các API symbol xuất hiện phổ biến nhất trong corpus.
Part 5 (graph_build) & Part 6 (graph_rag): Tạo node Symbol cùng các cạnh Page -MENTIONS-> Symbol, Symbol -MEMBER_OF-> Symbol; tái sử dụng để hợp nhất với các entity do LLM trích xuất và làm điểm neo (seed) khi truy tìm subgraph trong GraphRAG.

3. Các loại câu hỏi trong `questions.json`; loại nào bạn đoán flat RAG sẽ thua (ghi lại để đối chiếu ở mục 7)?
Phân loại câu hỏi (tổng 25 câu): single_hop (13), multi_hop (4), cross_component (3), aggregation (2), unanswerable (2), conflict (1).
Dự đoán các nhóm flat RAG dễ thua (do chỉ truy hồi 1 lần top-k chunk độc lập):
multi_hop (vd: q06, q17) & cross_component (vd: q09, q10): Thông tin nằm rải rác ở 2–3 trang khác nhau; trang chứa mảnh ghép thứ hai thường không trùng từ khóa trực tiếp với câu hỏi nên bị lọt khỏi top-k.
conflict (q11): Truy hồi top-k dễ chỉ kéo được các chunk ủng hộ một phía của thông tin và bỏ sót trang nêu nội dung mâu thuẫn.
aggregation (q07, q21) & unanswerable (q24, q25): Danh sách cần tổng hợp bị cắt vụn qua nhiều chunk vượt quá giới hạn top-k; hoặc với câu hỏi không có đáp án trong tài liệu, top-k vẫn ép trả về các chunk na ná khiến generator dễ suy diễn thay vì từ chối trả lời.

## 1. Khám phá corpus

| Section | Số trang |
|---|---|
| `timeline-js` | 24 |
| `timeline-react` | 21 |
| `examples` | 13 |
| `features` | 12 |
| `installing` | 10 |
| `basics` | 8 |
| `best-practices` | 7 |
| `integrations` | 6 |
| `about` | 5 |
| `graph-nexus` | 3 |
| `site` | 1 |
| **Tổng cộng** | **110** |

Trang dài nhất / ngắn nhất: `graph-nexus-timeline-js-api` (41,246 ký tự) / `examples-teammessages` (105 ký tự) · Số cặp gần trùng: 7 cặp (Jaccard ≥ 0.7, 15 cặp ở mức ≥ 0.5 và 4 cặp ở mức ≥ 0.8) · Top symbol: `Chart.load` (12 trang), `Chart.layout` (10 trang), `Chart.foreground` (8 trang)

Nhận xét 2-3 câu: Corpus có độ trùng lặp cao giữa hai section song song `timeline-js` và `timeline-react` (nhiều cặp trang đạt Jaccard 0.70-0.98), khiến chunk-level retrieval dễ kéo đồng thời các đoạn gần giống nhau vào top-k và đẩy tài liệu hữu ích khác ra ngoài. Bên cạnh đó, độ dài trang chênh lệch gần 400 lần (41,246 vs 105 ký tự) làm việc chia chunk cố định dễ cắt rời ngữ cảnh của các trang API reference dài. Cuối cùng, các hub API symbol xuất hiện dày đặc như `Chart.load` hay `Chart.layout` gây nhiễu điểm tương đồng, kéo về nhiều chunk chỉ nhắc thoáng qua tên hàm thay vì trả lời đúng trọng tâm câu hỏi.

## 2. Chunking, BM25, flat RAG

| Câu hỏi | Gold page | `fixed` top-6 có gold? | `heading` top-6 có gold? |
|---|---|---|---|
| `q01` (`single_hop`) | `graph-nexus-integrations-webgl` | 1/1 | 1/1 |
| `q09` (`cross_component`) | `graph-nexus-basics-map-mode`, `graph-nexus-basics-combos` | 1/2 | 1/2 |
| `q10` (`cross_component`) | `graph-nexus-features-3d-view`, `graph-nexus-basics-map-mode` | 1/2 | 1/2 |
| `q11` (`conflict`) | `graph-nexus-features-pdf-export`, `graph-nexus-about-security`, `graph-nexus-integrations-third-party-libraries` | 2/3 | **3/3** |
| `q18` (`multi_hop`) | `graph-nexus-about-deprecation-process`, `graph-nexus-installing-upgrading` | 1/2 | 1/2 |
| `q23` (`multi_hop`) | `graph-nexus-about-performance`, `graph-nexus-basics-combos`, `graph-nexus-basics-layout-basics` | 3/3 | 3/3 |

Vì sao breadcrumb và tokenizer tách `camelCase` giúp BM25?

- **Breadcrumb (`Title > H2 > H3`):** Nội dung dưới các mục con trong tài liệu kỹ thuật thường lược bỏ tên tính năng chính hoặc dùng đại từ thay thế (*"it"*, *"this option"*). Việc gắn breadcrumb vào đầu mỗi chunk giúp BM25 luôn giữ được từ khóa ngữ cảnh (tên trang + tiêu đề cha) để khớp truy vấn; đồng thời chunk chia theo heading gọn gàng hơn cửa sổ cố định 1200 ký tự nên ít bị nhiễu từ khóa ngoài lề và tránh bị phạt chuẩn hóa độ dài ($|D| / \text{avgdl}$) của công thức BM25 (giúp `q11` kéo đủ 3/3 gold pages thay vì 2/3 như `fixed`).
- **Tokenizer tách `camelCase` và `dotted.names`:** Khi gặp các định danh như `GraphNexus.webGLSupport` hay `selfLinks`, tokenizer vừa giữ lại token nguyên bản vừa tách thành các từ thành phần (`web`, `gl`, `support`, `self`, `links`). Nhờ vậy, câu hỏi viết bằng ngôn ngữ tự nhiên (*"WebGL support"*, *"self links"*) vẫn khớp điểm cao với đoạn tài liệu chỉ nhắc tên hàm/thuộc tính API và ngược lại.

## 3. Agentic loop

| Câu | Số bước | Chuỗi hành động | Dừng vì |
|---|---|---|---|
| `q01` (dừng ngay bước 1) | 1 | `answer()` | `sufficient == True` ngay sau lần truy hồi khởi tạo |
| `q07` (nhiều bước)* | 2 | `search(centrality measures ignore lin...)` $\rightarrow$ `answer()` | `sufficient == True` sau 1 lần `search` bổ sung |
| `q24` (`unanswerable`) | 2 | `search(commercial Nexus license cost...)` $\rightarrow$ `search(commercial Nexus license cost...)` | Bị kẹt (`not new`: hành động bước 2 không tìm thêm được chunk mới) |

Ghi chú: Quét toàn bộ 25 câu hỏi cho thấy controller (`MODEL_FAST`) luôn ưu tiên `search` thay vì `follow_links` để bổ sung thông tin còn thiếu; `q07` là ví dụ tiêu biểu cho luồng chạy 2 bước thành công (`suf=True`).

**So sánh chi phí LLM (`agentic` vs `flat`):**
- **Số lời gọi LLM (`calls`):** `flat` luôn cố định **1 call** (generator), trong khi `agentic` tốn **2–3 calls** (thêm 1–2 lần gọi `MODEL_FAST` cho `judge()` trước khi gọi generator).
- Lượng token: `agentic` tiêu thụ nhiều hơn `flat` từ +307 đến +2,056 input tokens và +3 đến +152 output tokens mỗi câu do phải gửi kèm toàn bộ `evidence` và lịch sử hành động cho `judge()` đánh giá ở từng vòng lặp (ví dụ ở `q07`: `agentic` dùng 2,963 input / 163 output tokens so với 1,137 input / 57 output tokens của `flat`, chênh lệch +2 calls, +1,826 input tokens, +106 output tokens).

## 4. Compiled wiki

- Dòng `CONFLICT:` tìm được (trích nguyên văn) và kết quả kiểm tra trên trang gốc:
  - **Trích nguyên văn (`data/wiki/_lint.md`):** `- dependencies-security: CONFLICT: Nexus has no required third-party runtime dependencies [graph-nexus-integrations-third-party-libraries] vs Using map mode and PDF chart export requires importing third-party plugins [graph-nexus-about-security].`
  - **Kết quả kiểm tra trên trang gốc (`data/raw/`):** Đây là **mâu thuẫn có thật** trong tài liệu gốc (khớp với `q11`). Cụ thể, `graph-nexus-features-pdf-export.md` (mục *Dependencies*) khẳng định PDF writer được tích hợp sẵn (`None`) và không cần cài đặt hay import thêm thư viện ngoài, trong khi cả `graph-nexus-about-security.md` lẫn `graph-nexus-integrations-third-party-libraries.md` đều ghi rằng tính năng *PDF export* yêu cầu sử dụng/import plugin bên thứ ba là **PDFKit** (và tùy chọn **SVG-to-PDFKit**). *(Ngoài ra, `_lint.md` cũng có một số dòng báo nhầm / false positive do đối chiếu hai ý bổ sung nhau như ở mục `export` hay `3d-view`).*
- Chi phí index wiki (`out/index_costs.json`): **132** lời gọi, **186,259** token vào / **30,202** token ra (`$0.0461`).

## 5. Knowledge graph

| Loại node / quan hệ | Số lượng | Lớp |
|---|---|---|
| Node: `Page` | 110 | `deterministic` |
| Node: `Section` | 11 | `deterministic` |
| Node: `Symbol` | 266 | `deterministic` |
| Node: `Object` | 11 | `deterministic` |
| Cạnh: `MENTIONS` | 434 | `deterministic` |
| Cạnh: `LINKS_TO` | 347 | `deterministic` |
| Cạnh: `MEMBER_OF` | 256 | `deterministic` |
| Cạnh: `IN_SECTION` | 110 | `deterministic` |
| Cạnh: `NEXT` | 95 | `deterministic` |
| Node: `Value` | 229 | `llm` |
| Node: `Feature` | 165 | `llm` |
| Node: `Option` | 153 | `llm` |
| Node: `Method` | 89 | `llm` |
| Node: `Library` | 79 | `llm` |
| Node: `Component` | 66 | `llm` |
| Node: `Event` | 27 | `llm` |
| Node: `Mode` | 21 | `llm` |
| Cạnh: `CONFIGURED_BY` | 356 | `llm` |
| Cạnh: `REQUIRES` | 168 | `llm` |
| Cạnh: `DEFAULT_IS` | 154 | `llm` |
| Cạnh: `PART_OF` | 149 | `llm` |
| Cạnh: `ALTERNATIVE_TO` | 73 | `llm` |
| Cạnh: `INCOMPATIBLE_WITH` | 52 | `llm` |
| Cạnh: `IGNORES` | 28 | `llm` |
| Cạnh: `REPLACED_BY` | 21 | `llm` |
| Cạnh: `MENTIONED_IN` | 1,353 | `derived` |
| Cạnh: `RELATED` | 864 | `derived` |

- Tỉ lệ triple bị loại: sai ontology **0.6%** (`6/1,028`), sai evidence **2.0%** (`21/1,028`).
- 3 triple hữu ích nhất:
  1. `(Nexus) -[REQUIRES]-> (PDFKit)` (`[graph-nexus-about-security]`) — liên quan trực tiếp đến câu hỏi mâu thuẫn `q11` về thư viện xuất PDF.
  2. `(Alpha) -[INCOMPATIBLE_WITH]-> (production environment)` (`[graph-nexus-about-alpha-beta-features]`) — trích xuất chính xác ràng buộc triển khai cho `q17`.
  3. `(Nexus events) -[REPLACED_BY]-> (on())` (`[graph-nexus-basics-events-basics]`) — nắm bắt rõ quan hệ thay thế API qua phiên bản.
- 1 triple sai lọt qua bộ lọc, và vì sao lọt:
  - **Triple sai:** `(accessibility) -[REQUIRES]-> (W3C’s Web Content Accessibility Guidelines)` (`[graph-nexus-about-accessibility]`) với evidence *"we don't support many of the accessibility requirements for non-visual representations described in W3C’s Web Content Accessibility Guidelines"*.
  - **Vì sao lọt:** Bộ lọc chỉ kiểm tra cú pháp bề mặt — `relation` (`REQUIRES`) có nằm trong `RELATIONS` hay không và chuỗi `evidence` có khớp văn bản trên trang (`evidence_ok` kiểm tra substring hoặc tỉ lệ trùng từ $\ge 70\%$) hay không, chứ không phân tích ngữ nghĩa hay thể phủ định (*"don't support"*) giữa câu trích dẫn và bộ ba `(head, relation, tail)`.

## 6. GraphRAG

- **q11: trang nào lọt vào subgraph? So với top-6 của flat:**
  - **Top-6 trang được đưa vào ngữ cảnh (`top_pages`) của GraphRAG (`HUB_DEGREE=40`):** `graph-nexus-about-security`, `graph-nexus-basics-architecture`, `graph-nexus-timeline-react-export`, `graph-nexus-timeline-js-export`, `graph-nexus-integrations-third-party-libraries`, `graph-nexus-about-accessibility`.
  - **So sánh với top-6 của `flat`:** Cả hai đều lấy được 3 trang quan trọng chứa thông tin về dependency và kiến trúc (`graph-nexus-integrations-third-party-libraries`, `graph-nexus-about-security`, `graph-nexus-basics-architecture`). Tuy nhiên, do duyệt đồ thị qua các thực thể chung như `PDF export` / `Nexus`, GraphRAG kéo thêm các trang thuộc nhóm Timeline (`graph-nexus-timeline-react-export`, `graph-nexus-timeline-js-export`) và `graph-nexus-about-accessibility`, đồng thời đẩy trang `graph-nexus-features-pdf-export` (trang chứa tuyên bố mâu thuẫn *"Dependencies: None"*) ra khỏi top-6 passage. Vì vậy, câu trả lời của GraphRAG chỉ nêu phía yêu cầu dùng `PDFKit` / `SVG-to-PDFKit` mà chưa chỉ ra mâu thuẫn giữa hai nguồn như `flat` (hoặc `compiled wiki`).
- **Bỏ hub cut-off thì sao (số node, chất lượng câu trả lời):**
  - **Quy mô subgraph bùng nổ:** Khi nâng `HUB_DEGREE` từ `40` lên `10,000` (bỏ chặn hub như node `Nexus`), số node trong subgraph tăng gần gấp đôi từ **315** lên **615 nodes** (chiếm 50% tổng số node toàn đồ thị) và số cạnh tăng hơn 2.2 lần từ **684** lên **1,558 edges**.
  - **Chất lượng câu trả lời:** Dù ngữ cảnh dài hơn (`2,408` vs `2,370` tokens) và có thể kéo thêm các trang xa chủ đề câu hỏi qua những thực thể siêu phổ biến (`Nexus`, `chart`), bộ lọc chấm điểm cạnh (`_edge_score`, `MAX_FACTS=40`) và chọn passage (`MAX_PAGES=6`) vẫn giữ lại được các cạnh/trang cốt lõi nên câu trả lời cuối cùng gần như không đổi, nhưng chi phí duyệt đồ thị và nhiễu ứng viên tăng lên đáng kể.

## 7. Benchmark

Dán bảng chính từ `out/benchmark.md`:

| system | accuracy | gold-page recall | latency (s) | LLM calls | tokens in / out | cost / q (USD) | errors |
|---|---|---|---|---|---|---|---|
| closed_book | 16% | 0% | 2.30 | 1.0 | 52 / 79 | 0.0001 | 0 |
| flat | 90% | 93% | 3.17 | 1.0 | 1000 / 68 | 0.0002 | 0 |
| agentic | 92% | 92% | 5.06 | 2.2 | 1739 / 102 | 0.0003 | 0 |
| wiki | 68% | 92% | 2.40 | 1.0 | 883 / 39 | 0.0002 | 0 |
| graph | 86% | 88% | 7.59 | 1.0 | 2424 / 56 | 0.0004 | 0 |
| hybrid | 88% | 99% | 4.76 | 1.0 | 2599 / 61 | 0.0004 | 0 |

1. **Hệ thống thắng ở từng loại câu, và vì sao (1-2 câu cụ thể làm dẫn chứng):**
   - **`aggregation` (`n=2`) — `agentic` và `wiki` cùng thắng (100%):** Ở `q07` (hỏi độ đo centrality nào xét hướng liên kết), `flat` bỏ sót `betweenness` (`0.5`), còn `agentic` nhận ra thiếu thông tin nên gọi thêm 1 bước `search` và trả lời đủ cả `PageRank`, `Betweenness` lẫn `EigenCentrality` (`1.0`); tương tự `wiki` gom sẵn các fact cốt lõi vào bài tổng hợp chủ đề `graph-analysis`.
   - **`single_hop` (`n=13`) — `graph` thắng (96%):** Các cạnh trích xuất sẵn giúp trả lời chính xác từng chi tiết nhỏ (ví dụ `q13` chỉ duy nhất `graph` đạt `1.0`, trong khi `flat` và `agentic` chỉ đạt `0.5`).
   - **`multi_hop` (`n=4`) — `flat`, `agentic`, `graph`, `hybrid` cùng dẫn đầu (88%):** Cả truy hồi hybrid theo chunk lẫn duyệt đồ thị 2-hop đều nối được thông tin qua nhiều trang (chẳng hạn `q17` chỉ `graph` đạt trọn `1.0` nhờ triple `(Alpha) -[INCOMPATIBLE_WITH]-> (production environment)`).
   - **`cross_component` (`n=3`) — `flat`, `agentic`, `hybrid` cùng thắng (100%):** `wiki` đạt `0%` ở cả 3 câu (`q09`, `q10`, `q14`) do quá trình tóm tắt ép tối đa 10 atomic fact/trang làm rơi mất các chi tiết kỹ thuật liên thành phần.
   - **`conflict` (`n=1`, `q11`) — Hòa (50% ở mọi hệ thống RAG):** Cả 5 hệ thống truy hồi đều đạt `0.5` vì đều chỉ trả lời một phía (cần dùng `PDFKit`) mà không chủ động nêu mâu thuẫn với trang `PDF Export` (`Dependencies: None`), dù trong bài biên dịch của `wiki` có ghi nhận xung đột.
   - **`unanswerable` (`n=2`, `q24`–`q25`) — Hòa (100% ở mọi hệ thống RAG):** Đều tuân thủ tốt prompt để từ chối khi ngữ cảnh không chứa thông tin, trong khi `closed_book` bịa câu trả lời ở `q25` (`50%`).

2. **Recall có giải thích được accuracy không? Trường hợp recall cao mà vẫn sai:**
   - **Tương quan chung:** Gold-page recall giải thích được phần lớn chênh lệch giữa nhóm có truy hồi (recall 88%–99%, accuracy 68%–92%) so với `closed_book` (recall 0%, accuracy 16%), nhưng **không quyết định hoàn toàn** accuracy trong nội bộ nhóm RAG.
   - **Trường hợp recall cao mà vẫn sai/chưa trọn điểm:**
     - `wiki` có gold-page recall đạt tới **92%** (tương đương `agentic`), nhưng accuracy chỉ đạt **68%** do bài wiki chỉ giữ lại các fact tóm tắt rút gọn và lược bỏ nhiều chi tiết code/tham số cần thiết cho câu hỏi `cross_component` (`q09`, `q10`, `q14`).
     - `hybrid` đạt recall cao nhất (**99%**) nhưng accuracy (**88%**) lại thấp hơn `flat` (**90%**) và `agentic` (**92%**) vì ngữ cảnh quá dài (`2,599` input tokens/câu) gây nhiễu cho generator ở một số câu như `q07` (`0.5`) hay `q17` (`0.5`).
     - Ở `q11` (`flat` và `wiki` đều đạt recall 100% — lấy đủ cả trang khẳng định không cần thư viện lẫn trang yêu cầu `PDFKit`), generator vẫn chỉ chọn một vế nên bị chấm `0.5`.

3. **Điểm hoà vốn của wiki / graph (cách tính và kết quả):**
   - **Cách tính:** $\text{Số câu hỏi hoà vốn } N = \dfrac{\text{Chi phí index một lần}}{\text{Chi phí tiết kiệm được mỗi câu so với baseline } (\text{cost}_{\text{baseline}} - \text{cost}_{\text{hệ thống}})}$.
   - **Kết quả cụ thể từ bảng trên (`out/index_costs.json` & `out/benchmark.md`):**
     - Chi phí xây dựng một lần: `wiki` tốn **$0.0461** (132 calls), `graph` tốn **$0.0529** (110 calls).
     - Chi phí trung bình mỗi truy vấn: `flat` = **$0.0002**, `wiki` = **$0.0002** (tính chính xác từ token: `wiki` dùng 883 in / 39 out $\approx \$0.000156$/câu so với `flat` 1,000 in / 68 out $\approx \$0.000191$/câu, tiết kiệm khoảng **$0.000035$/câu**), trong khi `graph` tốn **$0.0004**/câu (cao gấp đôi `flat`).
     - **Điểm hoà vốn:** `wiki` cần khoảng **$0.0461 / $0.000035 $\approx$ 1,317 truy vấn** mới hoà vốn chi phí index ban đầu so với `flat` (và đổi lại mất 22% accuracy); còn `graph` **không bao giờ hoà vốn về chi phí token** vì vừa tốn phí dựng đồ thị ban đầu (`$0.0529`) vừa tốn chi phí mỗi truy vấn cao hơn `flat` (`$0.0004` vs `$0.0002`).

4. **Kiểm tra tay 5 câu: đồng ý với judge 4/5. Thiên lệch có thể có khi judge cùng model với generator:**
   - **Kết quả chấm tay 5 câu:**
     - *Đồng ý (4/5):* `flat | q11` (`0.5`) và `wiki | q11` (`0.5`) đều chỉ nêu cần `PDFKit` mà bỏ qua mâu thuẫn; `flat | q07` (`0.5`) thiếu `betweenness`; `agentic | q07` (`1.0`) nêu đủ cả 3 độ đo centrality.
     - *Không đồng ý (1/5):* `hybrid | q05` bị judge chấm `0.5` dù đã trả lời đúng và đủ cả 2 ý chuẩn (`disabled & discarded` mặc định và bật bằng `selfLinks`), chỉ vì bổ sung thêm chi tiết đúng từ tài liệu gốc (cách tạo self link bằng `id1` và `id2` trùng nhau) mà judge bắt lỗi *"không có trong reference answer"*.
   - **Thiên lệch khi judge dùng cùng model với generator (`openai/gpt-4o-mini`):** Dễ xảy ra **self-preference bias** (ưu ái văn phong, cách diễn đạt và cấu trúc câu trả lời do chính mình sinh ra), đồng thời model nhỏ (`4o-mini`) có xu hướng chấm máy móc theo bề mặt câu chữ của `reference answer` (phạt cả những thông tin bổ sung đúng sự thật như ở `q05`).

**Giới hạn của kết quả (cỡ mẫu, số lần chạy, giá token có thật hay placeholder):**
- **Cỡ mẫu nhỏ:** Bộ đánh giá chỉ gồm **25 câu hỏi** (trong đó nhóm `conflict` chỉ có `n=1`, `aggregation` và `unanswerable` chỉ có `n=2`), nên mỗi câu lệch điểm làm biến động mạnh tỉ lệ phần trăm của từng nhóm.
- **Số lần chạy:** Mỗi cặp `(hệ thống, câu hỏi)` chỉ chạy **1 lần duy nhất** (và tận dụng cache LLM), chưa đo được độ phân tán giữa nhiều lần sinh ngẫu nhiên.
- **Giá token:** Giá cấu hình trong `.env` (`$0.15 / 1M` input tokens và `$0.60 / 1M` output tokens cho cả hai tier `strong` và `fast`) là **giá thật** của model `openai/gpt-4o-mini` tại thời điểm chạy, nhưng do `MODEL_FAST` và `MODEL_STRONG` dùng chung một model nên chưa phản ánh chênh lệch chi phí giữa model nhỏ và model lớn thực thụ.

## 8. Khuyến nghị

> *"Với một bộ tài liệu SDK thật của công ty, tôi sẽ chọn **Flat RAG mặc định kết hợp Agentic loop (cho các câu hỏi tổng hợp/đa bước)** vì trên thực nghiệm, `flat` đạt **90% accuracy** (vượt xa `wiki` 68% và ngang ngửa `graph` 86%) với độ trễ thấp nhất (**3.17s**), chi phí chỉ **$0.0002/truy vấn** và **không tốn chi phí index LLM ban đầu** (`$0` so với `$0.0461–$0.0529` của `wiki`/`graph`). Khi câu hỏi thuộc dạng tổng hợp nhiều mục hoặc truy vấn khởi tạo chưa đủ ngữ cảnh, việc kích hoạt thêm 1 bước kiểm tra như `agentic` giúp đẩy accuracy lên mức cao nhất (**92%**, đạt **100%** ở nhóm `aggregation` và `cross_component`) mà chi phí mỗi câu chỉ nhích nhẹ lên **$0.0003**. Tôi sẽ không dùng `compiled wiki` làm hệ thống trả lời chính vì mất mát chi tiết kỹ thuật ở các câu liên thành phần (`0%`), và chỉ cân nhắc bổ sung `Knowledge Graph` nếu bộ tài liệu có lượng lớn quan hệ phụ thuộc/tương thích phức tạp cần truy vết cấu trúc nhiều bước."*
