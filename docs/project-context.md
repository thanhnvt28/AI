# Project Context — Nền tảng AI điều phối đa agent

> Phiên bản: 1.0 — 29/11/2026
> Vai trò: trang chủ/index của bộ hồ sơ Project
> Trạng thái hồ sơ: nền tảng tài liệu đã được tạo; chưa có bằng chứng implementation hoặc gate sign-off

## 1. Tóm tắt

Project định hướng xây dựng một nền tảng trong đó một vai trò AI điều phối logic có thể phân rã, định tuyến, giám sát và tổng hợp công việc từ hàng trăm đến hàng nghìn AI chuyên biệt. “Một AI điều phối” không phải một tiến trình singleton; control plane phải có khả năng chịu lỗi, scale và audit.

Bộ hồ sơ hiện tại cung cấp:

- framework kiến trúc và quản trị từ khám phá đến scale;
- operating playbook bắt buộc cho mọi task/agent;
- roadmap và bộ khung đánh giá S0–S5.

Bộ hồ sơ **chưa chứng minh đã có sản phẩm, mã nguồn, hạ tầng, benchmark, pilot hay production deployment**. Mọi stage delivery S0–S5 vẫn là `Planned` cho đến khi có artifact, evidence và Gate Review hợp lệ.

## 2. Mục tiêu

1. Chuẩn hóa cách thiết kế và vận hành hệ thống AI đa agent có kiểm soát.
2. Tách rõ control plane/data plane, quyền hạn, state, memory, routing và tool security.
3. Buộc mọi task đi qua contract, preflight, execution, verification, evidence và gate.
4. Cho phép đánh giá tiến độ khách quan dù chưa có implementation.
5. Mở rộng dựa trên benchmark thật, không dựa trên số lượng agent quảng cáo.
6. Duy trì human accountability, tenant isolation, compliance và khả năng incident response.

## 3. Phạm vi

### Trong phạm vi

- Lifecycle S0 Khám phá → S1 Thiết kế → S2 MVP → S3 Pilot → S4 Production → S5 Scale.
- Kiến trúc control plane/data plane.
- Task decomposition, routing, memory/context, tool security.
- Human oversight, evals, observability, cost/latency.
- Multi-tenancy, compliance, incident, rollout và rollback.
- Taxonomy, state machine, Task Contract, evidence, DoD và gate.
- Capacity reasoning cho khoảng 100, 1.000 và 100.000 concurrency đã định nghĩa.

### Ngoài phạm vi hiện tại

- Chọn use case nghiệp vụ cụ thể.
- Chọn cloud/model/vendor hoặc công nghệ implementation.
- Viết mã nguồn hay triển khai hạ tầng.
- Cam kết capacity, SLA/SLO hoặc chi phí production.
- Chứng nhận tuân thủ hoặc tư vấn pháp lý.
- Tự động cập nhật tracker.

Những mục ngoài phạm vi chỉ được bổ sung qua Task Contract và stage-gate phù hợp.

## 4. Nguyên tắc bắt buộc

1. **Outcome trước agent count.**
2. **Không nhảy giai đoạn:** stage sau chỉ bắt đầu khi gate trước có `PASS`.
3. **Evidence trước claim:** không có evidence thì trạng thái chưa đạt.
4. **State ngoài model:** workflow/event store là nguồn trạng thái bền vững.
5. **Least privilege, deny-by-default và bounded autonomy.**
6. **Không tin đầu ra agent:** luôn validate schema, policy, provenance và quality.
7. **Side effect phải idempotent, được phê duyệt và có compensation/rollback.**
8. **Tenant isolation xuyên suốt dữ liệu, queue, cache, index, key và telemetry.**
9. **Human accountability:** agent không tự ký gate hoặc chấp nhận residual risk vượt thẩm quyền.
10. **Scale bằng benchmark:** phân biệt logical/active/inference/tool/waiting concurrency.

## 5. Trạng thái hiện tại

### 5.1. Quy ước trạng thái

| Trạng thái | Ý nghĩa | Điều kiện sử dụng |
|---|---|---|
| `Planned` | Đã định nghĩa nhưng chưa bắt đầu thực thi | Có scope dự kiến; chưa có execution evidence |
| `In progress` | Đã có owner, Task Contract và bằng chứng hoạt động đang diễn ra | Có start record và artifact/evidence cập nhật |
| `Done` | Đạt DoD và gate/sign-off cần thiết | Có evidence truy xuất được và approval hợp lệ |
| `Blocked` | Không thể tiếp tục do dependency/quyền/quyết định/rủi ro | Có blocker, owner xử lý và next decision |

Không dùng phần trăm tiến độ để thay cho bốn trạng thái này. `Done` của một tài liệu không đồng nghĩa `Done` của một stage sản phẩm.

### 5.2. Snapshot trung thực tại thời điểm lập hồ sơ

| Hạng mục | Trạng thái | Bằng chứng | Ghi chú |
|---|---|---|---|
| Framework tổng thể | `Done` | [Framework](./framework-dieu-phoi-ai-agent.md) | Hoàn thành tài liệu v1.0, chưa phải evidence implementation |
| Operating playbook | `Done` | [Playbook](./playbook-thuc-thi-ai-agent.md) | Hoàn thành tài liệu v1.0 |
| Project index/context | `Done` | Tài liệu này | Hoàn thành hồ sơ điều hướng |
| Master roadmap/assessment | `Done` | [Roadmap và đánh giá](./roadmap-va-danh-gia.md) | Hoàn thành template quản trị |
| S0 — Khám phá use case thực tế | `Planned` | Chưa có | Chưa điền owner, baseline hoặc Problem Brief |
| S1 — Thiết kế theo use case | `Planned` | Chưa có | Framework tham chiếu không thay thế ADR thực tế |
| S2 — MVP | `Planned` | Chưa có | Không có code, test hoặc eval run |
| S3 — Pilot | `Planned` | Chưa có | Không có cohort, pilot report hoặc drill |
| S4 — Production | `Planned` | Chưa có | Không có release, SLO hay production evidence |
| S5 — Scale | `Planned` | Chưa có | Không có capacity/load/chaos benchmark |

**Current stage:** chưa kích hoạt S0.
**Current gate:** chưa có Gate Review.
**Implementation status:** chưa có evidence.
**Owner:** chưa được chỉ định.
**Tracker:** không được thay đổi trong lần quy hoạch hồ sơ này.

## 6. Bản đồ tài liệu

| Tài liệu | Dùng để làm gì | Khi nào đọc |
|---|---|---|
| [Project Context](./project-context.md) | Trang chủ, phạm vi, trạng thái và nguồn sự thật | Đọc đầu tiên |
| [Framework điều phối AI agent](./framework-dieu-phoi-ai-agent.md) | Nguyên lý, kiến trúc, controls, standards và giới hạn scale | Khi ra quyết định kiến trúc/rủi ro |
| [Operating Playbook](./playbook-thuc-thi-ai-agent.md) | Thứ tự thực thi, gate, templates, stop/escalate/rollback | Trước mọi task/agent |
| [Roadmap và đánh giá](./roadmap-va-danh-gia.md) | Master roadmap S0–S5, scorecard, risk/decision/evidence register | Khi lập kế hoạch, review tiến độ và phê duyệt |

## 7. Cách đọc theo vai trò

### Sponsor/Product Owner

1. Đọc trang này.
2. Xem snapshot và roadmap master.
3. Điền owner, outcome, risk appetite và chọn use case S0.
4. Chỉ ký gate khi evidence đáp ứng checklist.

### Architect/Engineering

1. Đọc framework, đặc biệt control/data plane, task/state/routing/security.
2. Đọc toàn bộ playbook và Bootstrap prompt.
3. Chỉ thực thi khi có Task Contract.
4. Gắn mọi claim kỹ thuật với artifact/evidence.

### Security/Privacy/Compliance

1. Đọc nguyên tắc, risk register và gate criteria.
2. Kiểm tra threat/data flow, tenant boundary, tool grants và human oversight.
3. Ghi finding/residual risk vào Gate Review; không dùng checklist như tuyên bố compliance.

### Evaluation/QA/SRE

1. Đọc tháp eval, observability, capacity và incident trong framework.
2. Dùng playbook để xác định evidence từng stage.
3. Dùng scorecard/roadmap để đánh giá, không suy diễn từ demo.

### Task agent

1. Đọc playbook và Bootstrap prompt.
2. Validate Task Contract.
3. Không làm ngoài stage/scope/quyền/budget.
4. Kết thúc bằng Execution Report và tracker handoff.

## 8. Nguồn sự thật

Các tài liệu được version-control trong thư mục `docs/` của repository này là
**source of truth chính thức cho bộ hồ sơ Project**. Bản trong Cursor Library chỉ
được giữ làm nguồn lưu trữ cho đến khi pull request chuyển giao được merge; sau
đó mọi cập nhật nội dung phải được thực hiện qua repository và review bằng Git.

### 8.1. Thứ tự ưu tiên

1. Luật/quy định và policy đã phê duyệt.
2. Gate Review/decision đã ký cho candidate version cụ thể.
3. Tracker do owner/coordinator quản lý: nguồn trạng thái công việc hiện hành.
4. Artifact/evidence versioned: nguồn chứng minh claim.
5. Task Contract đã phê duyệt: nguồn scope cho task.
6. Operating playbook: nguồn quy trình thực thi.
7. Framework: nguồn nguyên tắc/kiến trúc tham chiếu.
8. Trang context/roadmap: chỉ mục và snapshot, không thay thế evidence.

Nếu nguồn mâu thuẫn:

- dừng thay đổi rủi ro cao;
- ghi `Blocked` hoặc `Hold`;
- giữ nguyên evidence;
- yêu cầu owner/coordinator reconcile;
- không tự chọn nguồn thuận tiện hơn.

### 8.2. Phân biệt các loại sự thật

- **Status truth:** tracker được quản trị, không phải câu mô tả trong tài liệu.
- **Execution truth:** workflow/event state và trace/audit.
- **Quality truth:** eval/test result có dataset/version/method.
- **Decision truth:** Gate Review/decision record có approver.
- **Design truth:** ADR/schema/policy version đã phê duyệt.
- **Project navigation:** trang này.

## 9. Cách bắt đầu Project mà không giả lập tiến độ

1. Chỉ định Product Owner, Stage Owner S0 và Tracker Coordinator.
2. Tạo initiative/task S0 với status `Planned`.
3. Điền Task Contract S0, scope use case và evidence location.
4. Khi owner thực sự bắt đầu và có start evidence, chuyển `In progress`.
5. Tạo Problem Brief, baseline, inventory và initial risk register.
6. Tổ chức G0 review; chỉ sau `PASS` mới tạo task S1.
7. Nếu thiếu owner/use case/quyền dữ liệu, đặt `Blocked`, không đánh dấu `In progress`.

Không tạo dữ liệu giả, benchmark giả, chữ ký giả, phần trăm giả hoặc ngày hoàn thành dự kiến thay cho bằng chứng thực tế.

## 10. Quy tắc duy trì hồ sơ

- Mỗi tài liệu có version/ngày và owner khi được chỉ định.
- Cross-link về trang chủ này từ tài liệu cốt lõi.
- Mọi thay đổi core control phải có decision record.
- Snapshot trạng thái trong trang này chỉ cập nhật từ tracker/evidence; ghi thời điểm.
- Roadmap dùng status enum chuẩn, không dùng biểu tượng mơ hồ.
- Không ghi secret/raw sensitive data trong Markdown.
- Supersede tài liệu bằng version mới; không xóa lịch sử approval.
- Review định kỳ theo cadence trong roadmap.

## 11. Điểm vào tiếp theo

Hành động hợp lệ tiếp theo là **khởi tạo S0 Discovery**, không phải viết MVP:

- điền owner;
- chọn use case;
- lập Problem Brief và baseline;
- xác định data/tool/risk;
- tạo Task Contract;
- mở G0 khi đủ evidence.

Chi tiết thao tác và gate: [Operating Playbook](./playbook-thuc-thi-ai-agent.md).
Master plan và mẫu đánh giá: [Roadmap và đánh giá](./roadmap-va-danh-gia.md).
