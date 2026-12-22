​# CCAR-P Study Guide — Bilingual (English / Tiếng Việt)

## 0. Exam at a glance
## 0. Tổng quan kỳ thi

- **Format:** 63 **standalone** items (no scenarios, unlike CCAR-F), 120 minutes, multiple-choice and multiple-response (the item says how many to pick), Pearson VUE online or test center, US$175 per attempt. It tests **design decisions and trade-offs**, not configuration trivia.
- **Hình thức:** 63 câu **độc lập** (không có scenario như CCAR-F), 120 phút, gồm multiple-choice và multiple-response (đề ghi rõ chọn mấy đáp án), thi qua Pearson VUE online hoặc tại test center, US$175 mỗi lần. Đề kiểm tra **quyết định thiết kế và trade-off**, không phải chi tiết cấu hình.

- **Scoring:** criterion-referenced, scaled 100–1,000, pass **720 — NOT 72% correct**. Per-domain percentages are informational only. Don't compute your score mid-exam; broad coverage of every objective is the only reliable plan.
- **Chấm điểm:** criterion-referenced, thang 100–1.000, đậu ở **720 — KHÔNG phải đúng 72%**. Phần trăm theo domain chỉ để tham khảo. Đừng tính điểm trong lúc thi; cách duy nhất đáng tin là phủ đủ mọi objective.

- **Timing & reading:** ~**1 min 54 s per item** (item 21 ≈ 40 min, item 42 ≈ 80 min, item 63 ≈ 110 min). Read the last sentence and the **number of answers** first, underline constraints, **eliminate hard-constraint violators**, then compare survivors on the stated priority, cost and simplicity. Stuck after ~2 min → best guess, **flag**, move on.
- **Thời gian & cách đọc đề:** ~**1 phút 54 giây mỗi câu** (câu 21 ≈ 40 phút, câu 42 ≈ 80 phút, câu 63 ≈ 110 phút). Đọc câu cuối và **số đáp án cần chọn** trước, gạch chân ràng buộc, **loại phương án vi phạm ràng buộc cứng**, rồi so các phương án còn lại theo ưu tiên đã nêu, chi phí và độ đơn giản. Kẹt quá ~2 phút → chọn tạm, **flag**, đi tiếp.

- **Weights (items ≈ weight × 63):** D1 17%, D2 13%, **D3 Integration 19% (largest)**, D4 16%, D5 14%, D6 14%, D7 7%. Weights show where items come from, not what to skip; expect cross-domain items where every constraint must hold at once.
- **Tỷ trọng (số câu ≈ tỷ trọng × 63):** D1 17%, D2 13%, **D3 Integration 19% (lớn nhất)**, D4 16%, D5 14%, D6 14%, D7 7%. Tỷ trọng cho biết câu hỏi đến từ đâu, không phải phần nào được bỏ; sẽ có câu liên domain phải thỏa mọi ràng buộc cùng lúc.

- **Retakes & renewal:** reschedule ≥24 h ahead; ID name must match exactly. Retake waits **14 → 30 → 90 days**, max **4 attempts per rolling 12 months**, each charged. No prerequisite. Valid **12 months**; on-time renewal is a **free, non-proctored** assessment; lapsed = full retake.
- **Thi lại & gia hạn:** đổi lịch trước ≥24 giờ; tên trên giấy tờ phải khớp chính xác. Chờ thi lại **14 → 30 → 90 ngày**, tối đa **4 lần trong 12 tháng cuốn chiếu**, lần nào cũng tính phí. Không cần điều kiện tiên quyết. Hiệu lực **12 tháng**; gia hạn đúng hạn là bài đánh giá **miễn phí, không giám thị**; để hết hạn = thi lại toàn bộ.

## 1. Solution design & architecture (17%)
## 1. Thiết kế giải pháp & kiến trúc (17%)

- **[1.1] Claude as the primary tool?** **Yes** for language + judgment: drafting reports from logs for analyst review, long-contract clause extraction, routing tickets into 30 categories with reasoning. **No** for sub-50 ms fraud scoring, replacing a vector index over millions of documents, exact calculations — "Claude can do it" ≠ "Claude should do it."
- **[1.1] Claude có nên là công cụ chính?** **Có** với việc cần ngôn ngữ + phán đoán: soạn báo cáo từ log để analyst review, trích điều khoản hợp đồng dài, phân loại ticket vào 30 nhóm có giải thích. **Không** với chấm điểm gian lận dưới 50 ms, thay thế vector index trên hàng triệu tài liệu, tính toán chính xác — "Claude làm được" ≠ "Claude nên làm".

- **[1.1] "Replace" is a warning word:** options where Claude *replaces* an index, rules engine or scoring model are usually wrong; **hybrids** (Claude for language, code/ERP for OCR, VAT, matching, payment release) are right. Start from a business problem and measurable outcome, not "we need AI", and capture latency, volume, cost, sensitivity, audit and compliance constraints up front.
- **[1.1] "Thay thế" là từ cảnh báo:** phương án để Claude *thay thế* index, rules engine hay model chấm điểm thường sai; **giải pháp lai** (Claude lo ngôn ngữ, code/ERP lo OCR, VAT, đối chiếu, giải ngân) mới đúng. Bắt đầu từ vấn đề kinh doanh và kết quả đo được, không phải "cần có AI", và ghi nhận ngay ràng buộc về latency, khối lượng, chi phí, độ nhạy cảm, audit, compliance.

- **[1.2] Layer matching:** OCR and **PII redaction before model invocation** → pre-processing; Claude classification/extraction → model stage; **schema validation and persistence to the system of record** → post-processing; human corrections and failures flow back into eval sets and prompts → **feedback loop**.
- **[1.2] Xếp đúng tầng:** OCR và **redact PII trước khi gọi model** → pre-processing; Claude phân loại/trích xuất → model stage; **schema validation và lưu vào system of record** → post-processing; chỉnh sửa của con người và ca lỗi quay về eval set và prompt → **feedback loop**.

- **[1.2] Sound practice at scale:** **authn/authz before retrieval** (filter by identity) and an **async queue to absorb bursts** are sound; tax computation in the system prompt and logs with **unredacted government IDs** "for tuning signal" are not. Exact, repeatable or auditable steps go **in code**; UI-only authorization is a trap.
- **[1.2] Thực hành đúng khi scale:** **authn/authz trước retrieval** (lọc theo danh tính) và **hàng đợi bất đồng bộ hấp thụ traffic đột biến** là đúng; tính thuế trong system prompt và log chứa **mã định danh nhà nước chưa redact** "để có tín hiệu tuning" là sai. Bước cần chính xác, lặp lại được hoặc audit được thì đặt **trong code**; chỉ phân quyền ở UI là bẫy.

- **[1.3] Fixed-step batch job (extract → classify → summarize → persist):** **workflow, because the steps are well-defined and predictable per-request cost beats flexibility** — not "agents are more accurate", not "open-ended planning is more consistent" (backwards), not the right pattern for the wrong reason ("agents cost more regardless of the task").
- **[1.3] Batch job có bước cố định (trích → phân loại → tóm tắt → lưu):** **workflow, vì các bước đã rõ và chi phí mỗi request dự đoán được quan trọng hơn sự linh hoạt** — không phải "agent chính xác hơn", không phải "lập kế hoạch mở nhất quán hơn" (ngược), không chọn đúng pattern vì lý do sai ("agent luôn tốn hơn bất kể bài toán").

- **[1.3] Known, dependent steps that must be predictable and auditable** (extract quote → validate vs policy → recommend): **prompt chaining, one sequenced call per stage with validation gates** — not an agent (needless autonomy), not parallel calls (validation needs the extraction result).
- **[1.3] Các bước đã biết, phụ thuộc nhau, cần dự đoán được và audit được** (trích báo giá → kiểm tra theo policy → đề xuất): **prompt chaining, mỗi bước một lần gọi tuần tự có validation gate** — không phải agent (tự chủ thừa), không gọi song song (bước kiểm tra cần kết quả trích xuất).

- **[1.3] Pattern ladder — stop at the first that fits:** one augmented call → **augmented LLM**; fixed dependent steps → **chaining**; distinct categories → **routing**; independent subtasks → **parallelization**; subtasks known at runtime → **orchestrator-workers**; clear criteria → **evaluator-optimizer**; open-ended → **agent** (with stop conditions and human checkpoints).
- **[1.3] Thang chọn pattern — dừng ở bậc đầu tiên phù hợp:** một lần gọi được tăng cường → **augmented LLM**; bước cố định phụ thuộc → **chaining**; nhóm input rõ rệt → **routing**; subtask độc lập → **parallelization**; subtask chỉ biết lúc runtime → **orchestrator-workers**; tiêu chí rõ → **evaluator-optimizer**; bài toán mở → **agent** (có điều kiện dừng và checkpoint con người).

- **[1.4] Subagents duplicate work and flood the lead's context with raw output:** give each an **explicit objective, output format and scope boundary**, and **return condensed findings** — not one sequential shared-context agent, not unlimited spawning, not the full tool set + full history for everyone.
- **[1.4] Subagent làm trùng việc và làm ngập context của lead bằng output thô:** giao cho mỗi subagent **mục tiêu, định dạng output và ranh giới phạm vi rõ ràng**, và **trả về kết quả cô đọng** — không gộp thành một agent tuần tự chung context, không spawn vô hạn, không cấp toàn bộ tool + toàn bộ lịch sử cho mọi subagent.

- **[1.4] Justify multi-agent:** it multiplies token cost and latency, so it needs **real parallelism or context isolation**; otherwise it is over-engineering.
- **[1.4] Phải chứng minh được multi-agent là cần thiết:** nó nhân chi phí token và độ trễ, nên phải có **nhu cầu song song thật hoặc cô lập context**; nếu không thì là over-engineering.

- **[1.4/1.5] Bloated agent (6 → 34 tools, accuracy 91% → 78%) with a router proposed in front:** justify **decomposition first** with **overlapping tool descriptions across categories** and **four distinct workflow domains** — not the router's extra call (cost), not unused tools (pruning), not popularity. Split deterministic vs model stages into small, testable sub-tasks.
- **[1.4/1.5] Agent bị phình (6 → 34 tool, độ chính xác 91% → 78%) và có đề xuất đặt router phía trước:** chứng minh cần **tách capability trước** bằng **mô tả tool chồng lấp giữa các nhóm** và **bốn domain workflow riêng biệt** — không phải router tốn thêm lần gọi (chi phí), không phải tool không dùng (lý do cắt tỉa), không phải độ phổ biến. Tách bước deterministic và bước model thành sub-task nhỏ, test được.

- **[1.6] Value-pillar mapping:** 3× POs per analyst → **efficiency**; role eliminated, staff redeployed → **transformation**; 40% over per-transaction budget → **solution cost**; 11 s vs committed 5 s → **performance SLA**; higher-value output → **productivity**.
- **[1.6] Map vào value pillar:** mỗi analyst xử lý gấp 3 lần đơn → **efficiency**; xóa vị trí, chuyển nhân sự sang việc khác → **transformation**; vượt 40% ngân sách mỗi giao dịch → **solution cost**; 11 s so với cam kết 5 s → **performance SLA**; output giá trị cao hơn → **productivity**.

- **[1.6] SLAs are hard gates:** X (better quality, 4.2 s) vs Y (half the cost, 2.1 s) under a 3 s SLA → **eliminate X, then evaluate Y on annualized cost and whether the quality delta materially hurts productivity** — not cost-only absolutes, not an unanalysed hybrid, not "fix the SLA after deployment".
- **[1.6] SLA là cổng cứng:** X (chất lượng cao hơn, 4,2 s) và Y (rẻ một nửa, 2,1 s) với SLA 3 s → **loại X, rồi đánh giá Y theo chi phí quy năm và xem mức chênh chất lượng có ảnh hưởng thực sự đến năng suất không** — không chọn chỉ vì chi phí, không chọn hybrid khi chưa phân tích, không "khắc phục SLA sau khi triển khai".

## 2. Claude models, prompting & context engineering (13%)
## 2. Model Claude, prompting & context engineering (13%)

- **[2.1] Selection order:** define **quality bar, latency tolerance, volume** → **pick a candidate** → test a **representative sample** → choose the **lightest model that consistently passes** → **retest on new versions**. Only the first two come before the sample; rollout sign-off is downstream.
- **[2.1] Thứ tự chọn model:** xác định **ngưỡng chất lượng, mức chịu latency, khối lượng** → **chọn ứng viên** → test trên **mẫu đại diện** → chọn **model nhẹ nhất đạt chuẩn ổn định** → **test lại khi có version mới**. Chỉ hai bước đầu nằm trước bước chạy mẫu; phê duyệt rollout là bước sau cùng.

- **[2.1] High volume + tight per-message latency + well-defined labels (moderation):** **Haiku** (lightweight tier) — not Sonnet/Opus because the task "sounds important". Balanced tier = quality at moderate cost; flagship = hardest reasoning at higher cost and latency.
- **[2.1] Khối lượng lớn + latency mỗi message chặt + nhãn rõ ràng (kiểm duyệt nội dung):** **Haiku** (tier nhẹ) — không chọn Sonnet/Opus chỉ vì task "nghe quan trọng". Tier cân bằng = chất lượng tốt, chi phí vừa; flagship = suy luận khó nhất, chi phí và latency cao hơn.

- **[2.1] True/false claims:** **true** — heavier models use more rate limit and run slower; representative samples confirm a choice; **tiered routing** sends routine traffic to a lighter model and escalates hard cases. **False** — "most capable is always right" and "pick the most recently announced version".
- **[2.1] Nhận định đúng/sai:** **đúng** — model nặng tốn rate limit hơn và chậm hơn; mẫu đại diện là cơ sở xác nhận lựa chọn; **tiered routing** cho traffic thường đi model nhẹ, ca khó chuyển lên model nặng. **Sai** — "model mạnh nhất luôn đúng" và "chọn version mới công bố gần nhất".

- **[2.2] Contradictory instructions** ("never speculate" vs "confidently fill gaps"): **remove or reword the gap-filling instruction** — not a priority-ordering clause, not "use your best judgment", not accepting inconsistency.
- **[2.2] Chỉ dẫn mâu thuẫn** ("không suy đoán" vs "tự tin lấp chỗ trống"): **xóa hoặc viết lại chỉ dẫn lấp chỗ trống** — không thêm điều khoản xếp ưu tiên, không "dùng phán đoán tốt nhất", không chấp nhận hành vi thiếu nhất quán.

- **[2.2] System-prompt anatomy:** role, task, constraints, **explicit out-of-scope categories with fixed refusal/handoff**, output format; **XML tags** separate instructions, documents and variables. When output feeds a system, **request structured output and validate it against a schema in code**.
- **[2.2] Cấu trúc system prompt:** vai trò, nhiệm vụ, ràng buộc, **danh mục ngoài phạm vi kèm câu từ chối/chuyển giao cố định**, định dạng output; **XML tag** tách chỉ dẫn, tài liệu và biến. Khi output đi vào hệ thống khác, **yêu cầu structured output và validate theo schema bằng code**.

- **[2.3] 30 well-defined categories described in the prompt:** start **zero-shot with categories, descriptions and output format** — not chain-of-thought for simple routing (tokens + latency), not removing descriptions, not a premature two-step chain. Then match technique to failure: inconsistent format → **few-shot**; multi-step reasoning errors → **CoT**; tangled stages → **chaining**.
- **[2.3] 30 nhóm đã định nghĩa rõ, có mô tả trong prompt:** bắt đầu **zero-shot kèm danh sách nhóm, mô tả và định dạng output** — không dùng chain-of-thought cho routing đơn giản (tốn token + latency), không bỏ mô tả, không thêm chain hai bước quá sớm. Sau đó chọn kỹ thuật theo lỗi: định dạng lộn xộn → **few-shot**; sai suy luận nhiều bước → **CoT**; nhiều giai đoạn rối → **chaining**.

- **[2.3] 120K-token agreement, question first, deep clauses missed:** **document first in descriptive XML tags, question last, quote relevant clauses before answering** — not repeating the question, not per-page calls without synthesis, not system prompt + higher temperature.
- **[2.3] Hợp đồng 120K token, câu hỏi đặt trước, bỏ sót điều khoản nằm sâu:** **đặt tài liệu lên đầu trong XML tag mô tả rõ, câu hỏi ở cuối, trích điều khoản liên quan trước khi trả lời** — không lặp câu hỏi, không gọi theo từng trang mà không tổng hợp, không chuyển vào system prompt kèm tăng temperature.

- **[2.4] Context is a budget:** **more context is not better**; "bigger context window" is rarely right — defer tools, trim, summarize. Stages: **input preparation** = summarize old history, trim passages; **prompt construction** = cacheable before per-request, stable content in a prefix; **output handling** = schema validation, persist for audit.
- **[2.4] Context là ngân sách:** **nhiều context hơn không tốt hơn**; "context window lớn hơn" hiếm khi đúng — hãy defer tool, cắt gọn, tóm tắt. Các giai đoạn: **input preparation** = tóm tắt lịch sử cũ, cắt đoạn retrieve; **prompt construction** = phần cache được trước phần theo request, nội dung ổn định vào prefix; **output handling** = validate schema, lưu để audit.

- **[2.5] Same 8,000-token system prompt + policy each request, latency and cost matter:** **static content before dynamic + prompt caching** — cuts TTFT and cost without dropping context. Caching needs an **exact prefix** (tools → system → messages): a date or user name at the top breaks every hit, so move per-request values to the tail.
- **[2.5] Cùng system prompt + policy 8.000 token ở mọi request, cần giảm latency và chi phí:** **nội dung tĩnh trước nội dung động + prompt caching** — giảm TTFT và chi phí mà không bỏ context. Cache cần **prefix khớp chính xác** (tools → system → messages): ngày tháng hay tên user ở đầu sẽ làm trượt mọi lần, nên chuyển giá trị theo request xuống cuối.

- **[2.5] 80K-token filing queried ~14×, keep quality, no storage outside the tenancy:** **cache the filing as the prompt prefix** — not a smaller model (quality), not a one-time summary (loses detail), not a vector store (new persistent copy, may miss passages).
- **[2.5] Hồ sơ 80K token được hỏi ~14 lần, giữ chất lượng, không lưu ngoài tenancy:** **cache hồ sơ làm prompt prefix** — không đổi model nhỏ (rủi ro chất lượng), không tóm tắt một lần (mất chi tiết), không dùng vector store (tạo bản sao lưu trữ mới, có thể sót đoạn cần).

- **[2.5] Compliance procedure shared by three workflows, updated 4–6×/year:** **a Claude Skill owned by compliance** + **the same Skill referenced by all workflows** — not per-team rewrites or copies in each system prompt (drift), not a retrieval corpus (partial fragments). Skills load name/description first, full content when relevant.
- **[2.5] Quy trình compliance dùng chung cho ba workflow, cập nhật 4–6 lần/năm:** **Claude Skill do compliance sở hữu** + **cùng Skill đó được mọi workflow tham chiếu** — không để từng team viết lại hay chép vào từng system prompt (lệch phiên bản), không đưa vào kho retrieval (trả về mảnh rời). Skill chỉ nạp tên/mô tả trước, nạp toàn bộ khi liên quan.

## 3. Integration (19%)
## 3. Tích hợp (19%)

- **[3.1] Agent can refund and delete accounts, staff only read and draft:** **remove the refund and delete tools entirely** — not logging, confirmations, rate limits or a bigger model. Removal kills the attack surface; model size is irrelevant to authorization.
- **[3.1] Agent có quyền hoàn tiền và xóa tài khoản, nhân viên chỉ cần đọc và soạn:** **gỡ hẳn tool hoàn tiền và xóa** — không phải ghi log, hỏi xác nhận, giới hạn tần suất hay dùng model lớn hơn. Gỡ bỏ là xóa bề mặt tấn công; kích thước model không liên quan đến phân quyền.

- **[3.1] Tool categories:** **keep frequently and occasionally used tools that map to defined tasks**; remove speculative and never-used ones — not "most-used only" (breaks occasional tasks), not "all, broader access helps", not "keep speculative to avoid reconfiguring".
- **[3.1] Phân loại tool:** **giữ tool dùng thường xuyên và thỉnh thoảng gắn với task đã định nghĩa**; gỡ tool dự phòng và tool không dùng — không phải "chỉ giữ tool dùng nhiều nhất" (hỏng task định kỳ), không "giữ hết vì quyền rộng giúp ích", không "giữ tool dự phòng để khỏi cấu hình lại".

- **[3.1] Keep/remove audit (agent drafts purchase requests):** **keep** read-only catalog lookup, draft-to-review-queue, read-only policy docs; **remove** inbox-send (bypasses review) and unrelated DB admin. Not needed → remove; needed but risky → **narrow it + human checkpoint**.
- **[3.1] Audit giữ/gỡ (agent soạn đề nghị mua hàng):** **giữ** tra cứu catalog chỉ đọc, ghi nháp vào hàng đợi review, đọc policy chỉ đọc; **gỡ** tool gửi email (bỏ qua review) và admin DB không liên quan. Không cần → gỡ; cần nhưng rủi ro → **thu hẹp + checkpoint con người**.

- **[3.2] "Select two security gaps":** **credentials in the prompt context** (leak to logs/traces) and **RBAC only at the rendering layer** (model already read restricted data). TLS, least-privilege service principals and per-user scoped OAuth are **controls, not gaps**.
- **[3.2] "Chọn hai lỗ hổng bảo mật":** **credential nằm trong prompt context** (rò vào log/trace) và **RBAC chỉ ở tầng render** (model đã đọc dữ liệu hạn chế). TLS, service principal least privilege và OAuth theo user có giới hạn scope là **biện pháp kiểm soát, không phải lỗ hổng**.

- **[3.2] Match fix to finding:** shared API key → **per-user OAuth tokens with restricted scopes**; tool calls missing user identity → **actor attribution in tool-call logs** — not secret vaults, retrieval RBAC or schema validation (good, but not these findings).
- **[3.2] Biện pháp phải khớp phát hiện:** dùng chung một API key → **OAuth token theo từng user, scope giới hạn**; lệnh gọi tool thiếu danh tính user → **gắn actor attribution vào log gọi tool** — không phải vault secret, RBAC ở retrieval hay schema validation (tốt nhưng không đúng hai phát hiện này).

- **[3.2] Security lives in code and infrastructure:** credentials resolved **server-side from a secret store**, RBAC/region **filters at retrieval** before data enters context, each tool under a **least-privilege service principal** — never "tell the model not to reveal the key".
- **[3.2] Bảo mật nằm trong code và hạ tầng:** credential lấy **phía server từ secret store**, RBAC/vùng **lọc ở retrieval** trước khi dữ liệu vào context, mỗi tool chạy dưới **service principal least privilege** — không bao giờ "dặn model đừng lộ key".

- **[3.3] Priorities: accuracy first, latency second.** X cuts p95 by 38% with a measured 2% accuracy drop; Y is unchanged → **Y** — not "latency generally matters more", not "38% beats 2% as a rule", not dismissing the drop as variance without evidence.
- **[3.3] Ưu tiên: độ chính xác trước, latency sau.** X giảm 38% p95 nhưng độ chính xác đo được giảm 2%; Y không đổi → **chọn Y** — không phải "latency thường quan trọng hơn", không "38% thắng 2% theo quy tắc chung", không gạt bỏ mức giảm là nhiễu khi không có bằng chứng.

- **[3.3] Latency dominant, routine quality already fine:** **trim top-k to passages that historically hold the answer + cache the stable system prompt** — not offline embeddings (barely moves per-turn latency), not the full corpus in memory, not a smaller model everywhere instead of caching.
- **[3.3] Latency là ràng buộc chính, chất lượng ca thường đã ổn:** **giảm top-k về các đoạn thường chứa câu trả lời + cache phần system prompt ổn định** — không tính embedding offline (gần như không đổi latency mỗi lượt), không nạp cả corpus vào bộ nhớ, không đổi model nhỏ cho mọi lượt thay cho caching.

- **[3.4] Observability gaps — read for the negation:** **correlation IDs not propagated across agent/tool calls** and **model identity/version not recorded per turn** are gaps; redacted payload logs, per-span tokens/latency and exported spans are good practice. Regression after a model update → missing **model version**; "which agent was slow?" → missing **spans + correlation IDs**.
- **[3.4] Lỗ hổng observability — đọc kỹ phủ định:** **correlation ID không truyền qua lệnh gọi agent/tool** và **không ghi danh tính/version model mỗi lượt** là lỗ hổng; log payload đã redact, token/latency theo span và span đã export là thực hành tốt. Suy giảm sau khi đổi model → thiếu **version model**; "agent nào chậm?" → thiếu **span + correlation ID**.

- **[3.5] Retrieved fragments lose the governing section:** **chunk along sections/clauses and prepend the heading path before embedding** — not fixed 256-token chunks, not one vector per manual, not top-k 5 → 50. Fix context loss at chunking time, not with top-k.
- **[3.5] Đoạn retrieve mất ngữ cảnh mục chi phối:** **chunk theo mục/điều khoản và gắn đường dẫn tiêu đề vào đầu chunk trước khi embed** — không chia cố định 256 token, không gộp cả manual thành một vector, không tăng top-k 5 → 50. Sửa mất ngữ cảnh ở bước chunking, không phải bằng top-k.

- **[3.5] Pipeline freshness:** ingest → clean → chunk → embed/index → retrieve → rerank → assemble with citations → verify; attach metadata (version, date, region, access). **Re-index when documents or the embedding model change** — stale chunks or mismatched embeddings give confident wrong answers.
- **[3.5] Độ mới của pipeline:** ingest → làm sạch → chunk → embed/index → retrieve → rerank → ghép kèm trích dẫn → kiểm chứng; gắn metadata (version, ngày, vùng, quyền). **Re-index khi tài liệu hoặc embedding model thay đổi** — chunk cũ hay embedding lệch sinh ra câu trả lời sai mà tự tin.

- **[3.6] Retrieval by data shape:** **dense** = paraphrase; **sparse/BM25** = exact IDs, error codes, rare tokens; **hybrid** = both, better recall (≠ dense-only); **SQL** = filter-and-aggregate; **metadata filters** = tenant, date, permission. Random sampling is never a strategy.
- **[3.6] Chọn retrieval theo hình dạng dữ liệu:** **dense** = cách diễn đạt khác đi; **sparse/BM25** = mã định danh, mã lỗi, token hiếm; **hybrid** = kết hợp cả hai, recall tốt hơn (≠ dense đơn thuần); **SQL** = lọc và tổng hợp; **metadata filter** = tenant, ngày, quyền. Lấy mẫu ngẫu nhiên không bao giờ là chiến lược.

- **[3.7] One stateless, low-latency call to a stable HTTP pricing API:** **direct API call with scoped credentials** — not a bespoke streaming protocol, not another agent in front, not a long-lived stateful session.
- **[3.7] Một lệnh gọi stateless, latency thấp tới API giá ổn định:** **gọi API trực tiếp với credential giới hạn scope** — không dùng protocol streaming tự chế, không đặt thêm agent phía trước, không duy trì session stateful dài hạn.

- **[3.7] MCP vs API vs agent-to-agent — decision factors:** **portability across AI clients** (→ MCP: build once, any MCP client reuses it) and **stateless/latency-sensitive vs stateful/long-running** (→ direct API vs agent-to-agent, e.g., an hours-long fraud investigation by another team's agent). Not encryption in transit (all need TLS), naming conventions or past team experience.
- **[3.7] MCP vs API vs agent-to-agent — yếu tố quyết định:** **khả năng dùng chung giữa các AI client** (→ MCP: xây một lần, client MCP nào cũng dùng lại) và **stateless/nhạy latency hay stateful/chạy dài** (→ API trực tiếp hay agent-to-agent, ví dụ điều tra gian lận hàng giờ do agent của team khác làm). Không phải mã hóa khi truyền (đều cần TLS), quy ước đặt tên hay kinh nghiệm cũ của team.

- **[3.7] Managed vs self-hosted agents, data must never leave the network boundary:** decide on **whether managed-agent data handling satisfies the boundary** — token cost, bus topology and pattern fit are secondary.
- **[3.7] Managed agent hay tự host, dữ liệu không được rời ranh giới mạng:** quyết định dựa trên **việc managed agent xử lý dữ liệu có thỏa ranh giới đó không** — chi phí token, topology bus và độ khớp pattern chỉ là thứ yếu.

- **[3.8] 60 tools; loading all on every request inflates tokens and time to first response:** **progressive tool discovery** — curated initial subset, load the rest on demand (Tool Search / deferred tools) — not condensing definitions with an extra model call, not a bigger context, not fixed static categories (break cross-domain tasks). Cost: extra lookup steps.
- **[3.8] 60 tool; nạp hết ở mọi request làm tăng token và thời gian phản hồi đầu:** **progressive tool discovery** — tập tool ban đầu chọn lọc, phần còn lại nạp khi cần (Tool Search / deferred tools) — không gọi thêm model để nén định nghĩa, không tăng context, không chia nhóm tĩnh cố định (hỏng task liên domain). Cái giá: thêm bước tra cứu.

## 4. Evaluation, testing & optimization (16%)
## 4. Đánh giá, kiểm thử & tối ưu (16%)

- **[4.1] 95% required on each of five contract types; overall 96%:** **measure per contract type and fix any type below 95% before go-live** — "the aggregate passes, ship it" is the trap.
- **[4.1] Yêu cầu 95% cho từng loại trong năm loại hợp đồng; tổng đạt 96%:** **đo theo từng loại hợp đồng và sửa loại nào dưới 95% trước khi go-live** — "tổng đạt rồi, ship thôi" là bẫy.

- **[4.1] Metric families:** quality (accuracy, precision/recall, task completion, **groundedness**), latency (**p95** over averages for SLAs), cost (**per task** for agents), **safety** (policy violations) and **security** (prompt-injection success rate). Pick precision vs recall by the error the business fears more.
- **[4.1] Các nhóm metric:** chất lượng (accuracy, precision/recall, hoàn thành task, **groundedness**), latency (**p95** thay vì trung bình khi xét SLA), chi phí (**theo task** với agent), **safety** (vi phạm policy) và **security** (tỷ lệ prompt injection thành công). Chọn precision hay recall theo loại lỗi doanh nghiệp sợ hơn.

- **[4.2] Before running the eval:** **define metrics and slices** (representative, edge, adversarial) and **curate and label the dataset** — scoring, SME failure review, dashboards and release gates come after.
- **[4.2] Trước khi chạy eval:** **xác định metric và slice** (đại diện, biên, tấn công) và **tuyển chọn, gán nhãn dataset** — chấm điểm, review lỗi với SME, dashboard và release gate đều làm sau.

- **[4.2] Eval set from one region/tenure band, tool serves many:** **expand coverage to every population in scope and rescore before release** — not keeping high scores on a narrow subset, not pilot impressions, not narrowing further.
- **[4.2] Eval set chỉ từ một vùng/nhóm thâm niên, công cụ phục vụ nhiều nhóm:** **mở rộng cho mọi nhóm trong phạm vi và chấm lại trước khi phát hành** — không giữ điểm cao trên tập con hẹp, không dựa vào cảm nhận pilot, không thu hẹp thêm.

- **[4.2] Safety under attack + cross-component correctness:** **adversarial tests** (injection, malformed input) + **integration tests** (end-to-end) — not regression, template unit tests or smoke tests. Score with **code checks + calibrated LLM-as-judge + expert review**, and carry the versioned reference set forward.
- **[4.2] An toàn khi bị tấn công + đúng đắn xuyên thành phần:** **adversarial test** (injection, input lỗi) + **integration test** (end-to-end) — không phải regression, unit test template hay smoke test. Chấm bằng **kiểm tra code + LLM-as-judge đã hiệu chỉnh + chuyên gia review**, và mang tập tham chiếu có version theo các vòng sau.

- **[4.3] Before executing an A/B test:** **hypothesis + primary metric** and **MDE + power-based sample size** — not the promote decision or write-up (after), never "stop as soon as one prompt looks ahead". Isolate a single change; decide, then document trade-offs.
- **[4.3] Trước khi chạy A/B test:** **giả thuyết + metric chính** và **MDE + cỡ mẫu theo statistical power** — không phải quyết định promote hay báo cáo (làm sau), không bao giờ "dừng ngay khi một prompt có vẻ dẫn trước". Chỉ thay một yếu tố; quyết định xong thì ghi lại trade-off.

- **[4.4] One fabricated citation reported:** **sample recent outputs to estimate frequency** and **check whether citation-grounding controls exist** — not lower temperature, not claiming it never fabricates, not disabling it without diagnosis.
- **[4.4] Có báo cáo một trích dẫn bịa:** **lấy mẫu output gần đây để ước tính tần suất** và **kiểm tra pipeline đã có kiểm soát grounding trích dẫn chưa** — không hạ temperature, không tuyên bố hệ thống không bao giờ bịa, không tắt hệ thống khi chưa chẩn đoán.

- **[4.4] Ask what changed:** **document refresh → retrieval** (confident wrong answers, latency and model unchanged → check re-index, stale chunks, embedding mismatch); **model upgrade → model mismatch**; **prompt edit → prompt failure**. Change one variable at a time.
- **[4.4] Hỏi cái gì đã thay đổi:** **làm mới tài liệu → retrieval** (sai mà tự tin, latency và model không đổi → kiểm tra re-index, chunk cũ, embedding lệch); **nâng cấp model → model mismatch**; **sửa prompt → lỗi prompt**. Mỗi lần chỉ đổi một biến.

- **[4.4] Answers contradict sources, retrieval unchanged:** **reproduce on the previous model version** + **inspect grounding/citation constraints in the system prompt** — not new embeddings, bigger context or lower temperature.
- **[4.4] Câu trả lời mâu thuẫn với nguồn, retrieval không đổi:** **tái hiện trên version model trước** + **kiểm tra ràng buộc grounding/trích dẫn trong system prompt** — không đổi embedding, không tăng context, không hạ temperature.

- **[4.4] After an upgrade, answers add unsupported claims:** **source-only constraint + required citations + verification step** — not an adversarial eval gate (future regressions), not injection screening (other threat), not fewer passages.
- **[4.4] Sau khi nâng cấp, câu trả lời thêm nhận định không có nguồn:** **chỉ trả lời từ nguồn + bắt buộc trích dẫn + bước kiểm chứng** — không phải cổng adversarial eval (cho suy giảm tương lai), không lọc injection (mối đe dọa khác), không giảm số đoạn.

- **[4.5] Cost overrun; static 6K preamble 45%, retrieved chunks 30%, flagship model 25%; accuracy must not change:** **prompt-cache the preamble + cache common retrieved chunks** — not truncating the preamble, fewer chunks or a smaller tier.
- **[4.5] Vượt chi phí; preamble tĩnh 6K chiếm 45%, chunk retrieve 30%, model flagship 25%; độ chính xác không được đổi:** **prompt caching cho preamble + cache các chunk hay dùng** — không cắt preamble, không giảm số chunk, không đổi tier nhỏ hơn.

- **[4.5] Cost dominated by a long repeated prompt + large retrieved context:** **cacheable prefix + trim retrieval to relevant spans** — not "batch queries into one call" (batching = async bulk via the Message Batches API for non-urgent work), not routing (not accuracy-neutral), not rewriting the prompt.
- **[4.5] Chi phí chủ yếu do prompt dài lặp lại + context retrieve lớn:** **prefix cache được + cắt retrieval về đoạn liên quan** — không "gộp nhiều truy vấn vào một lần gọi" (batching = xử lý hàng loạt bất đồng bộ qua Message Batches API cho việc không gấp), không routing (không trung tính độ chính xác), không viết lại prompt.

- **[4.6] Before instrumenting:** **SLOs + error budgets** and **metrics + slices across normal and adversarial traffic** — dashboards, runbooks and baseline alert tuning come after. Log model, prompt and index versions; quality needs **sampled output scoring**, not just uptime.
- **[4.6] Trước khi gắn instrumentation:** **SLO + error budget** và **metric + slice trên traffic thường lẫn traffic tấn công** — dashboard, runbook và chỉnh ngưỡng alert theo baseline làm sau. Ghi version model, prompt và index; chất lượng cần **chấm điểm trên mẫu output**, không chỉ uptime.

## 5. Governance, safety & risk management (14%)
## 5. Quản trị, an toàn & quản lý rủi ro (14%)

- **[5.1] Never give regulated investment advice:** **output classifier that blocks recommendation language** + **explicit out-of-scope categories with fixed refusal phrasing** — not higher temperature, not SIEM logging (after the fact), not shorter sessions.
- **[5.1] Không bao giờ đưa khuyến nghị đầu tư thuộc diện quản lý:** **output classifier chặn ngôn từ khuyến nghị** + **danh mục ngoài phạm vi kèm câu từ chối cố định** — không tăng temperature, không log về SIEM (chỉ phát hiện sau), không rút ngắn phiên.

- **[5.1] Guardrails must be able to block:** **schema validation before downstream actions** + **prompt-level rules layered with runtime checks** — not override phrases (a bypass), not lower temperature, not one "hardened" prompt (single point of failure). Treat retrieved and tool content as **untrusted input** (indirect injection).
- **[5.1] Guardrail phải chặn được:** **schema validation trước hành động hạ nguồn** + **rule ở prompt xếp lớp với kiểm tra runtime** — không cài câu lệnh vượt quyền (cửa hậu), không hạ temperature, không dựa vào một prompt "gia cố" (điểm lỗi đơn). Coi nội dung retrieve và tool là **input không tin cậy** (indirect injection).

- **[5.2] Risks → root-cause controls:** hallucination, injection, data exposure, **excessive agency** (amplifies all others), bias, non-determinism, over-reliance, **drift after model changes** (pin version, record model ID, regression evals before promotion). Reducing capability beats observing; temperature and bigger models are classic distractors.
- **[5.2] Rủi ro → kiểm soát tận gốc:** hallucination, injection, lộ dữ liệu, **tự chủ quá mức** (khuếch đại mọi rủi ro khác), bias, không deterministic, phụ thuộc quá mức, **trôi hành vi khi đổi model** (ghim version, ghi model ID, regression eval trước khi promote). Giảm capability thắng quan sát; temperature và model lớn hơn là distractor kinh điển.

- **[5.3] HITL placement:** **between model output and high-impact, irreversible actions** — not on every input, not on every action regardless of impact, not only when confidence is low (misses confident errors).
- **[5.3] Vị trí human-in-the-loop:** **giữa output của model và hành động tác động lớn, không thể đảo ngược** — không review mọi input, không review mọi hành động bất kể tác động, không chỉ khi confidence thấp (bỏ lọt lỗi sai mà tự tin).

- **[5.3] "Small refunds skip review":** **human review on every decision regardless of transaction size** — size is not a risk proxy and accountability stays with people; not "maximize efficiency", not "avoid delegation", not the hedged "generally". The absolute is justified here.
- **[5.3] "Hoàn tiền nhỏ thì bỏ review":** **human review cho mọi quyết định bất kể giá trị giao dịch** — kích thước không phải thước đo rủi ro và trách nhiệm phải thuộc về con người; không "tối đa hiệu quả", không "tránh ủy thác", không chọn bản nói giảm "nhìn chung". Ở đây khẳng định tuyệt đối là có cơ sở.

- **[5.3] Draft-for-review:** replace committing tools with drafting ones (write note → **draft note**, submit codes → **propose codes**); a named human stays accountable; logged reviewer decisions become the audit trail and the next eval set.
- **[5.3] Draft-for-review:** thay tool "chốt" bằng tool "soạn nháp" (ghi note → **draft note**, nộp mã → **đề xuất mã**); một người cụ thể chịu trách nhiệm; log quyết định của người review trở thành audit trail và eval set tiếp theo.

- **[5.4] GDPR (EU transcripts with names, emails, orders):** **lawful basis + documented purpose, minimize/pseudonymize before the model, DPA + retention settings** — not "we collected it ourselves", not removing only emails, not a prompt "don't remember personal data".
- **[5.4] GDPR (transcript EU có tên, email, đơn hàng):** **cơ sở pháp lý + mục đích được ghi nhận, tối thiểu hóa/pseudonymize trước khi tới model, DPA + thiết lập lưu trữ** — không phải "tự mình thu thập", không chỉ xóa email, không dặn trong prompt "đừng nhớ dữ liệu cá nhân".

- **[5.4] HIPAA:** **Claude Enterprise + signed BAA + Zero Data Retention + audit logging** — not Team with ZDR off and audit "later", not Pro without a BAA, never personal accounts for PHI. Confirm covered products and features in the provider's docs and BAA.
- **[5.4] HIPAA:** **Claude Enterprise + BAA đã ký + Zero Data Retention + audit logging** — không phải Team tắt ZDR và audit "để sau", không phải Pro không có BAA, tuyệt đối không dùng tài khoản cá nhân cho PHI. Xác nhận sản phẩm, tính năng được bao phủ trong tài liệu nhà cung cấp và BAA.

- **[5.4] FedRAMP & residency:** federal workloads run in **cloud environments authorized at the required level** — the environment decides, not model capability. Data residency and tenancy are hard constraints; prompts are never privacy controls.
- **[5.4] FedRAMP & data residency:** workload liên bang chạy trong **môi trường cloud được cấp phép ở đúng mức yêu cầu** — môi trường quyết định, không phải năng lực model. Nơi lưu trữ dữ liệu và tenancy là ràng buộc cứng; prompt không bao giờ là biện pháp bảo vệ dữ liệu.

- **[5.5] 94% match with underwriters + approval-rate parity — fair?** Report that **matching humans can inherit their bias** and **approval parity ≠ error-rate parity** — not unsupported "sample too small / missed groups", not "94% is sufficient".
- **[5.5] Khớp 94% với chuyên viên + tỷ lệ duyệt ngang nhau — đã công bằng?** Báo cáo rằng **khớp với con người có thể thừa hưởng bias của họ** và **tỷ lệ duyệt ngang ≠ tỷ lệ lỗi ngang** — không đưa nhận định thiếu căn cứ "mẫu nhỏ / bỏ sót nhóm", không kết luận "94% là đủ".

- **[5.5] Ethics checklist & transparency:** **no unsupported generalizations about people** + **human accountability for high-impact decisions** — not confidence thresholds, licensing or latency. **Disclose AI involvement to end users with a path to a human** — not internal-only, not a sign-up ToS notice, not refusing to explain.
- **[5.5] Checklist đạo đức & minh bạch:** **không khái quát hóa về con người khi dữ liệu không chứng minh** + **con người chịu trách nhiệm quyết định tác động lớn** — không phải ngưỡng confidence, license hay latency. **Công khai có AI cho người dùng cuối kèm đường gặp con người** — không chỉ nội bộ, không chỉ điều khoản lúc đăng ký, không từ chối giải thích.

## 6. Stakeholder communication & lifecycle management (14%)
## 6. Giao tiếp với stakeholder & quản lý vòng đời (14%)

- **[6.1] "An AI system to fix our customer escalations":** **decompose with targeted questions — who escalates, what triggers it, what good resolution looks like, which constraints apply** — not waiting for a full spec, not accepting the phrase as final, not importing another industry's assumptions.
- **[6.1] "Một hệ thống AI để xử lý escalation của khách hàng":** **phân rã bằng câu hỏi có mục tiêu — ai escalate, điều gì kích hoạt, giải quyết tốt trông thế nào, ràng buộc nào áp dụng** — không chờ đặc tả đầy đủ, không coi câu nói là yêu cầu cuối, không mang giả định từ ngành khác sang.

- **[6.1] Structured discovery activities:** **workshops surfacing latency, accuracy and compliance constraints before scoping** + **documented success criteria and failure thresholds that gate production** — not deferring constraints "to avoid scope creep", not prototype-first, not picking a model tier before stakeholder input.
- **[6.1] Hoạt động discovery có cấu trúc:** **workshop làm lộ ràng buộc latency, độ chính xác, compliance trước khi chốt phạm vi** + **ghi lại tiêu chí thành công và ngưỡng thất bại làm cổng cho production** — không hoãn ràng buộc "để tránh phình phạm vi", không làm prototype trước, không chọn tier model trước khi có ý kiến stakeholder.

- **[6.1] Functional vs non-functional:** "**p95 under 800 ms at expected volume**" is **non-functional**; drafting, extracting fields and classifying/routing are **functional**, however precisely described.
- **[6.1] Yêu cầu chức năng vs phi chức năng:** "**p95 dưới 800 ms ở khối lượng dự kiến**" là **phi chức năng**; soạn nháp, trích field, phân loại/định tuyến là **chức năng**, dù mô tả cụ thể đến đâu.

- **[6.2] Mixed audience (executive + engineering):** **lead with decision, business outcomes and trade-offs; then technical rationale, alternatives and implementation implications** — not a deep dive first, not announce-and-move-on, not equal depth for all.
- **[6.2] Khán giả hỗn hợp (lãnh đạo + kỹ thuật):** **mở đầu bằng quyết định, kết quả kinh doanh và trade-off; sau đó mới đến lý do kỹ thuật, phương án thay thế và tác động triển khai** — không đào sâu kỹ thuật trước, không công bố rồi bỏ qua, không trình bày cùng độ sâu cho mọi người.

- **[6.2] Package matching:** threat model, residual-risk register, control mapping → **security & compliance reviewer**; capabilities and roadmap dependencies → **product manager**; outcomes and risk → **executive**; implementation detail → engineering.
- **[6.2] Ghép gói tài liệu:** threat model, sổ rủi ro tồn dư, bảng ánh xạ kiểm soát → **người review security & compliance**; capability và phụ thuộc roadmap → **product manager**; kết quả và rủi ro → **lãnh đạo**; chi tiết triển khai → đội engineering.

- **[6.2] ADR missing alternatives and trade-offs:** **ask the author to add them before publishing** — not approve as is, not link the discussion thread, not publish and fix later. ADR = context, decision, alternatives, trade-offs; supersede accepted ADRs, don't edit them.
- **[6.2] ADR thiếu phương án thay thế và trade-off:** **yêu cầu tác giả bổ sung trước khi publish** — không duyệt nguyên trạng, không thay bằng link thread thảo luận, không publish rồi sửa sau. ADR = bối cảnh, quyết định, phương án thay thế, trade-off; ADR đã chấp nhận thì thay bằng ADR mới, không sửa.

- **[6.3] Big scope added mid-flight:** **acknowledge, state scope and timeline impact transparently, offer options for the stakeholder to choose** — not "locked, later", not silent backlog, not absorbing it and moving the date unilaterally.
- **[6.3] Thêm phạm vi lớn khi dự án đang chạy:** **ghi nhận, nói rõ minh bạch tác động phạm vi và tiến độ, đưa ra lựa chọn để stakeholder quyết định** — không "đã khóa, để sau", không lặng lẽ đưa vào backlog, không tự ý nhận rồi dời ngày.

- **[6.3] 89% acceptance, but experts override on criteria the assistant never saw:** raise **a scope gap in the input space** and **acceptance ≠ correctness** — not pilot length or survey rate (speculative), not "acceptance is enough". SLA breaches in feedback are hard gates.
- **[6.3] 89% chấp nhận, nhưng chuyên gia bác bỏ dựa trên tiêu chí trợ lý chưa từng thấy:** nêu **lỗ hổng phạm vi trong không gian input** và **chấp nhận ≠ đúng** — không phải thời gian pilot hay tỷ lệ khảo sát (suy đoán), không phải "tỷ lệ chấp nhận là đủ". Vi phạm SLA trong phản hồi là cổng cứng.

- **[6.4] Most complete handoff set:** **architecture overview, ADRs, component diagrams, runbooks, on-call playbook, known limitations** — not retrospectives or contributor lists, not design history, not release notes or marketing. Missing runbooks or known limitations = incomplete.
- **[6.4] Bộ tài liệu bàn giao đầy đủ nhất:** **tổng quan kiến trúc, ADR, sơ đồ component, runbook, on-call playbook, giới hạn đã biết** — không phải retrospective hay danh sách người đóng góp, không phải lịch sử thiết kế, không phải release note hay tài liệu marketing. Thiếu runbook hoặc giới hạn đã biết = chưa đủ.

- **[6.5] Lifecycle continuity:** **carry the eval framework and reference set forward** + **feed each phase's lessons learned into the next** — not notifying everyone at every transition, not archiving everything, never locking early decisions.
- **[6.5] Tính liên tục của vòng đời:** **mang eval framework và tập tham chiếu theo các vòng lặp** + **đưa bài học của mỗi giai đoạn vào giai đoạn sau** — không thông báo cho mọi người ở mỗi lần chuyển giai đoạn, không lưu trữ mọi thứ, không bao giờ khóa quyết định ban đầu.

- **[6.5] New model version or contradicting evidence:** **retest with the existing eval suite before switching**; revisit decisions through a **new ADR** rather than keeping them "for consistency".
- **[6.5] Có version model mới hoặc bằng chứng trái ngược:** **test lại bằng eval suite hiện có trước khi chuyển**; xem xét lại quyết định qua **ADR mới** thay vì giữ nguyên "cho nhất quán".

## 7. Developer productivity & operational enablement (7%)
## 7. Năng suất developer & hỗ trợ vận hành (7%)

- **[7.1] Non-overridable settings + central distribution of approved tools:** **server-managed settings + managed plugin marketplace** — not shared repos, project config or after-the-fact audits (drift). The marketplace ships approved skills, agents, hooks and MCP servers.
- **[7.1] Thiết lập không thể ghi đè + phân phối tập trung công cụ đã duyệt:** **server-managed settings + managed plugin marketplace** — không phải repo dùng chung, cấu hình project hay audit sau sự việc (gây lệch). Marketplace phân phối skill, agent, hook và MCP server đã duyệt.

- **[7.1] Settings hierarchy:** **managed > command line > local project > shared project > user**; nothing overrides managed, not even CLI flags. Server-managed comes from the admin console; endpoint-managed (MDM, `managed-settings.json`) adds tamper resistance.
- **[7.1] Thứ bậc settings:** **managed > command line > local project > shared project > user**; không gì ghi đè được managed, kể cả CLI flag. Server-managed đến từ admin console; endpoint-managed (MDM, `managed-settings.json`) chống can thiệp tốt hơn.

- **[7.1] Unrestricted Bash for everyone:** **narrowly scoped allow patterns per workflow + explicit deny rules for sensitive operations** — not relying on implicit default-deny (unlisted commands just prompt), not identical patterns for every project, not "tighten later". Order is **deny → ask → allow**.
- **[7.1] Bash không giới hạn cho mọi người:** **pattern allow hẹp theo từng workflow + deny rule tường minh cho thao tác nhạy cảm** — không dựa vào mặc định từ chối ngầm (lệnh ngoài danh sách chỉ hiện hỏi), không áp cùng pattern cho mọi project, không "siết sau". Thứ tự là **deny → ask → allow**.

- **[7.1] 60+ MCP tools exhaust context before work starts:** **enable Tool Search** (definitions deferred, discovered on demand) — not splitting sessions, disabling servers or a bigger context window.
- **[7.1] 60+ MCP tool làm cạn context trước khi bắt đầu:** **bật Tool Search** (định nghĩa được defer, tìm nạp khi cần) — không chia phiên, không tắt server, không tăng context window.

- **[7.1/7.2] CLAUDE.md is guidance, not enforcement:** use it for commands and conventions; anything that **must always or never happen** goes in **hooks or permission settings**.
- **[7.1/7.2] CLAUDE.md là hướng dẫn, không phải cơ chế thực thi:** dùng cho lệnh và quy ước; mọi thứ **bắt buộc luôn xảy ra hoặc không được xảy ra** phải đặt trong **hook hoặc permission settings**.

- **[7.2] Documentation grounded in code:** **subagents read the code via filesystem/code-search tools and submit changes through normal review** — not a summary skim, not direct publishing, not a small sample.
- **[7.2] Tài liệu bám sát code:** **subagent đọc code qua tool filesystem/code-search và gửi thay đổi qua quy trình review bình thường** — không đọc lướt tóm tắt, không publish thẳng, không dựa trên mẫu nhỏ.

- **[7.2] AI PRs under 50 lines skip review?** Object: **line count is a poor risk proxy** and **removing review removes the verification AI output needs** — not rejecting all AI PRs, not unlimited review capacity, not raising the threshold.
- **[7.2] PR do AI tạo dưới 50 dòng được bỏ review?** Phản đối: **số dòng là thước đo rủi ro kém** và **bỏ review là bỏ khâu kiểm chứng mà output AI cần** — không từ chối mọi PR do AI, không đòi tăng năng lực review vô hạn, không nâng ngưỡng.

- **[7.3] Debugging and production access:** gather evidence and **reproduce the root cause before changing anything**; give **read-only** log/trace tools and narrow remediation tools with **on-call approval, least-privilege identities and audit trails** — never broad admin credentials "for speed".
- **[7.3] Debug và truy cập production:** thu thập bằng chứng và **tái hiện nguyên nhân gốc trước khi thay đổi**; cấp tool log/trace **chỉ đọc** và tool khắc phục phạm vi hẹp có **on-call phê duyệt, danh tính least privilege và audit trail** — không bao giờ cấp quyền admin rộng "cho nhanh".

## 8. Cross-domain decision rules & exam traps
## 8. Quy tắc quyết định liên domain & bẫy thường gặp

- **Hard-constraint elimination first:** anything breaking the SLA, regulation, data boundary or stated priority is out — cost, convenience and "fix after launch" never outrank it.
- **Loại theo ràng buộc cứng trước tiên:** mọi phương án vi phạm SLA, quy định, ranh giới dữ liệu hay ưu tiên đã nêu đều bị loại — chi phí, tiện lợi và "sửa sau khi ra mắt" không bao giờ vượt trên nó.

- **Least privilege and enforcement beat observation:** **remove** unneeded capability rather than log or confirm it; prefer classifiers, scoped refusals, schema validation and retrieval RBAC over logs, SIEM or periodic review.
- **Least privilege và kiểm soát thực thi thắng quan sát:** **gỡ bỏ** capability không cần thay vì log hay hỏi xác nhận; ưu tiên classifier, từ chối theo phạm vi, schema validation và RBAC ở retrieval hơn log, SIEM hay review định kỳ.

- **Root cause and measurement first:** sample, find what changed, isolate one variable, reproduce — not blanket fixes (**lower temperature, biggest/newest model, bigger context, rewrite everything, shut it down**).
- **Nguyên nhân gốc và đo lường trước:** lấy mẫu, tìm cái đã đổi, cô lập một biến, tái hiện — không sửa đại trà (**hạ temperature, model lớn nhất/mới nhất, context lớn hơn, viết lại hết, tắt hệ thống**).

- **Specification before execution:** requirements + candidate before the sample; metrics/slices + labeled dataset before the eval run; hypothesis + MDE before the experiment; SLOs + slices before instrumenting. Dashboards, runbooks, decisions and write-ups come after.
- **Đặc tả trước, thực thi sau:** yêu cầu + ứng viên trước khi chạy mẫu; metric/slice + dataset có nhãn trước khi chạy eval; giả thuyết + MDE trước thí nghiệm; SLO + slice trước khi gắn instrumentation. Dashboard, runbook, quyết định và báo cáo đến sau.

- **Per-slice beats aggregate** whenever the requirement is per category, region, language, tenant or group; the eval population must match the deployment population.
- **Theo slice thắng con số tổng** khi yêu cầu được nêu theo nhóm, vùng, ngôn ngữ, tenant hay nhóm người; tập đánh giá phải khớp với tập người dùng thực tế.

- **Absolutes and near-duplicates:** "always/regardless/every/never/most recent" usually mark distractors — unless a hard constraint justifies them (review **every** consequential financial decision). For look-alike options, find the one differing word ("generally" vs "every", "before the model" vs "after the response").
- **Từ tuyệt đối và phương án na ná nhau:** "always/regardless/every/never/most recent" thường là dấu hiệu distractor — trừ khi ràng buộc cứng biện minh (review **mọi** quyết định tài chính quan trọng). Với phương án gần giống nhau, tìm đúng một từ khác biệt ("generally" vs "every", "trước model" vs "sau response").

- **Right reason, simplest design:** reject correct choices with wrong justifications; prefer augmented LLM → workflow → agent → multi-agent, zero-shot before CoT, direct API before extra agents — each step up needs a stated reason.
- **Đúng lý do, thiết kế đơn giản nhất:** loại lựa chọn đúng nhưng lập luận sai; ưu tiên augmented LLM → workflow → agent → multi-agent, zero-shot trước CoT, API trực tiếp trước khi thêm agent — mỗi bậc nâng lên đều cần lý do rõ ràng.

- **Prompts are not controls; read for the negation:** security, privacy and hard rules live in code, infrastructure, contracts and configuration. In "which are gaps?" items, good practices written as findings (TLS, redacted logs, scoped OAuth) are controls, not gaps.
- **Prompt không phải biện pháp kiểm soát; đọc kỹ phủ định:** bảo mật, quyền riêng tư và luật cứng nằm trong code, hạ tầng, hợp đồng và cấu hình. Trong câu "đâu là lỗ hổng?", thực hành tốt được viết như phát hiện (TLS, log đã redact, OAuth giới hạn scope) là kiểm soát, không phải lỗ hổng.

- **Unsupported rigor and select-N:** reject "sample too small / pilot too short / survey unrepresentative" when the stem gives no evidence. Pick exactly N; select-two answers are often **two halves of one fix** (Skill owned + referenced; per-user OAuth + actor attribution).
- **Chặt chẽ thiếu căn cứ và chọn đủ N:** loại "mẫu nhỏ / pilot ngắn / khảo sát không đại diện" khi đề không đưa bằng chứng. Chọn đúng N đáp án; câu chọn hai thường là **hai nửa của một cách sửa** (Skill được sở hữu + được tham chiếu; OAuth theo user + actor attribution).

- **Mock-exam review:** take it once under real conditions; classify each miss as **knowledge gap, misread or distractor trap**; review lucky guesses; write why each wrong option is wrong; retake after a few days.
- **Ôn qua đề thi thử:** làm một lần trong điều kiện thật; phân loại mỗi câu sai là **thiếu kiến thức, đọc nhầm hay dính bẫy**; xem lại cả câu đoán trúng; viết vì sao mỗi phương án sai là sai; làm lại sau vài ngày.

## 9. The 25 Golden Rules
## 9. 25 Quy tắc vàng

1. Eliminate options that break a hard constraint (SLA, compliance, stated priority) first.
   - Loại trước các phương án vi phạm ràng buộc cứng (SLA, compliance, ưu tiên đã nêu).
2. Least privilege: remove unneeded capability instead of logging or confirming it.
   - Least privilege: gỡ bỏ capability không cần thiết thay vì ghi log hay hỏi xác nhận.
3. Measure before acting: sample, isolate one variable, then fix the root cause.
   - Đo lường trước khi hành động: lấy mẫu, cô lập một biến, rồi sửa nguyên nhân gốc.
4. Specification before execution: metrics, slices, SLOs and hypothesis come first.
   - Đặc tả trước, thực thi sau: metric, slice, SLO và giả thuyết phải có trước.
5. Per-slice requirements need per-slice measurement; aggregates hide failures.
   - Yêu cầu theo slice thì phải đo theo slice; con số tổng che giấu chỗ hỏng.
6. Accuracy-neutral optimizations first: cache stable prefixes and repeated content.
   - Ưu tiên tối ưu không ảnh hưởng độ chính xác: cache prefix ổn định và nội dung lặp lại.
7. Stable content first, dynamic content last, so the prefix can be cached.
   - Nội dung ổn định đặt trước, nội dung động đặt sau, để prefix được cache.
8. Fixed, dependent steps -> workflow; open-ended steps -> agent.
   - Bước cố định, phụ thuộc nhau -> workflow; bước mở, không đoán trước -> agent.
9. Decompose bloated agents by domain before adding routers or more models.
   - Tách agent bị phình theo domain trước khi thêm router hay thêm model.
10. Progressive discovery (tool search, Skills on demand) beats loading everything.
    - Progressive discovery (tool search, Skill nạp khi cần) tốt hơn nạp tất cả từ đầu.
11. Identity done right: per-user scoped tokens, secrets server-side, RBAC before retrieval.
    - Danh tính làm đúng: token theo user có giới hạn scope, secret ở phía server, RBAC trước retrieval.
12. Grounding: source-only answers, required citations and a verification step.
    - Grounding: chỉ trả lời từ nguồn, bắt buộc trích dẫn và có bước kiểm chứng.
13. Humans review high-impact or irreversible actions, not every step.
    - Con người review hành động tác động lớn hoặc không thể đảo ngược, không phải mọi bước.
14. Layer guardrails (input, prompt, output, schema); temperature and logs are not guardrails.
    - Xếp lớp guardrail (input, prompt, output, schema); temperature và log không phải guardrail.
15. Choose the lightest model that meets the quality bar on a representative sample.
    - Chọn model nhẹ nhất đạt ngưỡng chất lượng trên mẫu đại diện.
16. Direct API for stateless calls, MCP for portability, agent-to-agent for stateful long tasks.
    - API trực tiếp cho lệnh gọi stateless, MCP để dùng chung giữa nhiều client, agent-to-agent cho task dài có trạng thái.
17. Structure-aware chunking and retrieval matched to data shape and query pattern.
    - Chunking theo cấu trúc tài liệu và retrieval khớp với hình dạng dữ liệu và kiểu truy vấn.
18. Observability: correlation IDs, per-span tokens/latency, model version on every turn.
    - Observability: correlation ID, token/latency theo từng span, version model ở mỗi lượt.
19. Compliance needs contracts and configuration (BAA, ZDR, DPA, audit), not prompts.
    - Compliance cần hợp đồng và cấu hình (BAA, ZDR, DPA, audit), không phải prompt.
20. Fairness: agreement with humans and approval parity do not prove fairness.
    - Công bằng: khớp với quyết định của con người và tỷ lệ duyệt ngang nhau không chứng minh được công bằng.
21. Lead with decision, outcome and trade-offs; tailor depth to each audience.
    - Mở đầu bằng quyết định, kết quả và trade-off; điều chỉnh độ sâu theo từng đối tượng.
22. ADRs record alternatives and trade-offs; scope changes get transparent options.
    - ADR ghi lại phương án thay thế và trade-off; thay đổi phạm vi phải kèm các lựa chọn minh bạch.
23. One owned, versioned source (Skill, template) referenced by every consumer.
    - Một nguồn duy nhất có chủ sở hữu và version (Skill, template), được mọi nơi sử dụng tham chiếu.
24. Org-wide Claude Code: managed settings + approved plugin marketplace + scoped permissions.
    - Claude Code toàn tổ chức: managed settings + plugin marketplace đã duyệt + permission giới hạn phạm vi.
25. Discovery turns vague asks into constraints, success criteria and failure thresholds.
    - Discovery biến yêu cầu mơ hồ thành ràng buộc, tiêu chí thành công và ngưỡng thất bại.
