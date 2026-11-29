# Master Roadmap và bộ hồ sơ đánh giá S0–S5

> Phiên bản: 1.0 — 29/11/2026
> Trang chủ Project: [Project Context](./project-context.md)
> Tài liệu thực thi: [Operating Playbook](./playbook-thuc-thi-ai-agent.md)
> Cơ sở kiến trúc: [Framework điều phối AI agent](./framework-dieu-phoi-ai-agent.md)

## 1. Mục đích

Tài liệu này là master roadmap và khung kiểm tra tiến độ cho Project. Nó cho phép đánh giá readiness ngay cả khi chưa có implementation, nhưng không biến kế hoạch thành tiến độ giả.

Tại thời điểm tạo:

- framework, playbook và bộ hồ sơ quản trị đã tồn tại;
- chưa có owner thực tế, use case, implementation, eval run, pilot hoặc production evidence;
- mọi stage delivery S0–S5 là `Planned`;
- không có gate nào đã `PASS`.

## 2. Quy ước trạng thái và nguyên tắc chấm tiến độ

### 2.1. Trạng thái duy nhất được phép

| Trạng thái | Định nghĩa | Evidence tối thiểu |
|---|---|---|
| `Planned` | Đã định nghĩa, chưa bắt đầu | Roadmap/task dự kiến; không claim execution |
| `In progress` | Đang được thực thi thật | Owner + Task Contract + start evidence/artifact đang cập nhật |
| `Done` | Hoàn tất theo DoD và gate liên quan | Artifact + evidence + sign-off truy xuất được |
| `Blocked` | Không thể tiếp tục | Blocker + impact + owner xử lý + next decision |

Không dùng:

- “gần xong”, màu sắc hoặc phần trăm không có tiêu chí;
- `Done` chỉ vì đã viết tài liệu kế hoạch;
- ngày dự kiến như evidence;
- demo như production proof;
- status của stage sau khi gate trước chưa pass.

### 2.2. Trạng thái hồ sơ và trạng thái sản phẩm

| Loại | Ví dụ | Cách đánh giá |
|---|---|---|
| Hồ sơ nền tảng | Framework, playbook, roadmap | Có thể `Done` khi tài liệu tồn tại và được review |
| Delivery stage | S0–S5 | Chỉ `Done` khi artifact/evidence/gate của use case thực tế đạt |
| Task | ADR, eval run, load test | Theo Task Contract và DoD |
| Gate | G0–G5 | `PASS/CONDITIONAL_PASS/REWORK/HOLD/STOP`, không dùng status task |

## 3. Master roadmap

### 3.1. Snapshot

| ID | Stage/Milestone | Trạng thái hiện tại | Owner cần điền | Dependency chính | Gate |
|---|---|---|---|---|---|
| D0 | Bộ hồ sơ nền tảng | `Done` | Document owner: `TBD` | Không | Review tài liệu nội bộ |
| S0 | Khám phá use case | `Planned` | PO: `TBD`; SO: `TBD` | Owner, sponsor, quyền discovery | G0 Opportunity |
| S1 | Thiết kế | `Planned` | ARCH: `TBD` | G0 `PASS` | G1 Design |
| S2 | MVP | `Planned` | Technical Owner: `TBD` | G1 `PASS`; sandbox/data fixture | G2 MVP Evidence |
| S3 | Pilot | `Planned` | Service Owner: `TBD` | G2 `PASS`; cohort/production-like env | G3 Production Readiness |
| S4 | Production | `Planned` | Service Owner: `TBD` | G3 `PASS`; capacity/support/compliance | G4 Stable Operations |
| S5 | Scale | `Planned` | Platform Owner: `TBD` | G4 `PASS`; demand/business case | G5 Scale Expansion |

`D0 Done` không mở khóa S1/S2; Project vẫn phải bắt đầu ở S0.

### 3.2. Dependency chain

```text
D0 Documentation foundation
   │
   ▼
S0 Discovery ──G0 PASS──► S1 Design ──G1 PASS──► S2 MVP
                                                    │
                                                 G2 PASS
                                                    ▼
S3 Pilot ──G3 PASS──► S4 Production ──G4 PASS──► S5 Scale
                                                       │
                                                    G5 PASS
                                                       ▼
                                              Continuous Operations
```

Không có đường tắt. `CONDITIONAL_PASS` chỉ mở đúng scope được ghi trong Gate Review.

## 4. Roadmap chi tiết theo stage

## S0 — Khám phá và định nghĩa bài toán

### Charter

| Trường | Giá trị |
|---|---|
| Trạng thái | `Planned` |
| Mục tiêu | Chọn use case có giá trị, có baseline, phù hợp agent và có owner |
| Accountable | Product/Business Owner: `TBD` |
| Responsible | Stage Owner/Domain Expert: `TBD` |
| Consulted | ARCH, SPC, EVAL, SRE: `TBD` |
| Entry | Sponsor, phạm vi sơ bộ, quyền discovery |
| Exit | G0 `PASS` |
| Dependency | Chỉ định owner; tiếp cận quy trình và dữ liệu mẫu hợp lệ |

### Deliverable và milestone

| ID | Deliverable/Milestone | Status | Owner | Dependency | Evidence bắt buộc |
|---|---|---|---|---|---|
| S0.1 | Problem Brief | `Planned` | `TBD` | Stakeholder input | Artifact version + review |
| S0.2 | Current-State Workflow | `Planned` | `TBD` | Process access | Sơ đồ + nguồn |
| S0.3 | Baseline & KPI Sheet | `Planned` | `TBD` | Dữ liệu baseline | Raw/ref + method |
| S0.4 | Data/Tool Inventory | `Planned` | `TBD` | Owner hệ thống | Inventory + classification |
| S0.5 | Initial Risk/Harm Register | `Planned` | `TBD` | Affected-party analysis | Risk entries + assumptions |
| S0.6 | Build/Buy/Not-do Decision | `Planned` | `TBD` | S0.1–S0.5 | Decision record |
| M0 | G0 review package ready | `Planned` | `TBD` | S0.1–S0.6 | Gate Review draft |

### KPI cần điền

| KPI | Baseline | Target | Current | Evidence |
|---|---:|---:|---:|---|
| Task success hiện tại | `TBD` | `TBD` | Chưa đo | Chưa có |
| Cycle time | `TBD` | `TBD` | Chưa đo | Chưa có |
| Cost/task | `TBD` | `TBD` | Chưa đo | Chưa có |
| Error/rework rate | `TBD` | `TBD` | Chưa đo | Chưa có |
| Escalation rate | `TBD` | `TBD` | Chưa đo | Chưa có |

### G0 — Pass/fail

- **Pass:** outcome/baseline đo được; owner/phạm vi/non-goal rõ; data purpose sơ bộ hợp lệ; lý do multi-agent tốt hơn phương án đơn giản.
- **Fail:** chỉ có mục tiêu “dùng AI”; không có owner/baseline; use case bị cấm; không xác định được thành công/thất bại.
- **Approver:** PO + DE; SPC khi dữ liệu nhạy cảm/high impact.

## S1 — Thiết kế sản phẩm, rủi ro và kiến trúc

### Charter

| Trường | Giá trị |
|---|---|
| Trạng thái | `Planned` |
| Mục tiêu | Chuyển use case thành kiến trúc, contracts, controls, SLO và eval plan |
| Accountable | PO/Architecture Owner: `TBD` |
| Responsible | AI/Technical Architect: `TBD` |
| Entry | G0 `PASS`; artifact S0 versioned |
| Exit | G1 `PASS` |
| Dependency | SPC/EVAL/SRE/Data owner sẵn sàng review |

### Deliverable và milestone

| ID | Deliverable/Milestone | Status | Owner | Dependency | Evidence |
|---|---|---|---|---|---|
| S1.1 | Architecture/ADR control-data plane | `Planned` | `TBD` | S0 artifacts | ADR review |
| S1.2 | Data flow/trust boundaries | `Planned` | `TBD` | Inventory | Diagram + classification |
| S1.3 | Task taxonomy/contracts/DAG/state | `Planned` | `TBD` | S1.1 | Schema validation |
| S1.4 | Threat/privacy/compliance assessment | `Planned` | `TBD` | S1.2 | Control mapping |
| S1.5 | Eval/Test Plan | `Planned` | `TBD` | KPI/risk | Dataset/rubric plan |
| S1.6 | SLO/Capacity/Cost model | `Planned` | `TBD` | Workload assumptions | Model + assumptions |
| S1.7 | Incident/Rollout/Rollback design | `Planned` | `TBD` | Architecture | Runbook design |
| M1 | G1 review package ready | `Planned` | `TBD` | S1.1–S1.7 | Gate Review draft |

### KPI cần điền

| KPI | Target | Current | Evidence |
|---|---:|---:|---|
| % critical task có contract/owner | `100%` đề xuất, cần phê duyệt | Chưa đo | Chưa có |
| Threat/control coverage | `TBD` | Chưa đo | Chưa có |
| Eval requirement coverage | `TBD` | Chưa đo | Chưa có |
| SPOF chưa xử lý | `0 critical` đề xuất | Chưa đánh giá | Chưa có |
| Estimated cost/accepted outcome | `TBD` | Chưa tính | Chưa có |

### G1 — Pass/fail

- **Pass:** review kiến trúc/security/privacy đạt; critical task có contract; critical threat được xử lý; test/eval/incident/rollback có thể kiểm chứng.
- **Fail:** agent tự nâng quyền; side effect không idempotent; thiếu tenant isolation/audit/human approval; singleton không có HA plan.
- **Approver:** PO + ARCH; SPC/EVAL/SRE theo phạm vi.

## S2 — Prototype/MVP có giới hạn

### Charter

| Trường | Giá trị |
|---|---|
| Trạng thái | `Planned` |
| Mục tiêu | Chứng minh outcome và tính khả thi trong sandbox |
| Accountable | Technical Owner: `TBD` |
| Responsible | Engineering Lead: `TBD` |
| Entry | G1 `PASS`; sandbox, fixture, allowlist |
| Exit | G2 `PASS` |
| Dependency | Dataset có provenance; model/tool access hợp lệ |

### Deliverable và milestone

| ID | Deliverable/Milestone | Status | Owner | Dependency | Evidence |
|---|---|---|---|---|---|
| S2.1 | Vertical slice code/config | `Planned` | `TBD` | S1 design | Commit/hash/build |
| S2.2 | Model/tool/policy gateway | `Planned` | `TBD` | S2.1 | Contract/security tests |
| S2.3 | State/budget/trace implementation | `Planned` | `TBD` | Workflow | Integration traces |
| S2.4 | Unit/contract/integration/E2E tests | `Planned` | `TBD` | S2.1–S2.3 | Test report |
| S2.5 | Golden/edge/adversarial eval | `Planned` | `TBD` | Eval dataset | Raw eval + analysis |
| S2.6 | Cost/latency/security benchmark | `Planned` | `TBD` | Runnable MVP | Reproducible report |
| S2.7 | Limitation register/demo | `Planned` | `TBD` | Eval findings | Versioned artifact |
| M2 | G2 review package ready | `Planned` | `TBD` | S2.1–S2.7 | Gate Review draft |

### KPI cần điền

| KPI | Baseline | Target | Current | Evidence |
|---|---:|---:|---:|---|
| End-to-end task success | Từ S0 | `TBD` | Chưa đo | Chưa có |
| Groundedness/citation correctness | `TBD` | `TBD` | Chưa đo | Chưa có |
| p50/p95 latency | N/A | `TBD` | Chưa đo | Chưa có |
| Cost/accepted outcome | Baseline S0 | `TBD` | Chưa đo | Chưa có |
| Tool error/loop/timeout | N/A | `TBD` | Chưa đo | Chưa có |
| Critical security finding mở | N/A | `0` | Chưa test | Chưa có |

### G2 — Pass/fail

- **Pass:** vượt/đạt baseline theo threshold; deterministic/policy test đạt; không critical finding; latency/economics có đường khả thi.
- **Fail:** demo chủ quan; overfit; evaluator không hiệu chỉnh; retry/fan-out/cost không giới hạn.
- **Approver:** Technical Owner + EVAL; SPC và PO theo phạm vi.

## S3 — Pilot/tiền production

### Charter

| Trường | Giá trị |
|---|---|
| Trạng thái | `Planned` |
| Mục tiêu | Kiểm chứng traffic/người dùng thật trong phạm vi hẹp |
| Accountable | Service Owner: `TBD` |
| Responsible | SRE/Engineering/Stage Owner: `TBD` |
| Entry | G2 `PASS`; cohort và production-like env |
| Exit | G3 `PASS` |
| Dependency | DPIA/AIA/legal khi áp dụng; on-call/support |

### Deliverable và milestone

| ID | Deliverable/Milestone | Status | Owner | Dependency | Evidence |
|---|---|---|---|---|---|
| S3.1 | Pilot/cohort plan | `Planned` | `TBD` | Consent/scope | Approved manifest |
| S3.2 | Shadow/replay report | `Planned` | `TBD` | MVP bundle | Trace + comparison |
| S3.3 | Canary + SLO dashboard | `Planned` | `TBD` | S3.2 | Time-series evidence |
| S3.4 | Tenant isolation/quota tests | `Planned` | `TBD` | Pilot topology | Security test |
| S3.5 | Red-team report | `Planned` | `TBD` | Runnable system | Findings/closure |
| S3.6 | Restore/rollback/failover drill | `Planned` | `TBD` | Runbooks | Drill log |
| S3.7 | Incident drill + support readiness | `Planned` | `TBD` | On-call | Drill/roster |
| S3.8 | Pilot outcome report | `Planned` | `TBD` | Cohort window | Cohort analysis |
| M3 | G3 review package ready | `Planned` | `TBD` | S3.1–S3.8 | Signed checklist draft |

### KPI cần điền

| KPI | Target | Current | Evidence |
|---|---:|---:|---|
| Task success theo cohort | `TBD` | Chưa đo | Chưa có |
| p95/p99 + availability | `TBD` | Chưa đo | Chưa có |
| Unsafe action/near miss | `TBD` | Chưa đo | Chưa có |
| Escalation precision/recall | `TBD` | Chưa đo | Chưa có |
| Isolation test pass | `100% critical` đề xuất | Chưa test | Chưa có |
| MTTA/MTTR | `TBD` | Chưa đo | Chưa có |
| Budget variance | `TBD` | Chưa đo | Chưa có |

### G3 — Pass/fail

- **Pass:** SLO/quality/safety đạt; rollback/restore/failover/kill switch drill thành công; on-call/support/audit/compliance sẵn sàng.
- **Fail:** rollback không tương thích; human approval không hoạt động; pilot không đại diện nhưng bị suy rộng; không phân loại được lỗi.
- **Approver:** Service Owner, SRE, EVAL, SPC, PO/GA.

## S4 — Production có kiểm soát

### Charter

| Trường | Giá trị |
|---|---|
| Trạng thái | `Planned` |
| Mục tiêu | GA an toàn, có SLO, audit, support và unit economics |
| Accountable | Service Owner: `TBD` |
| Responsible | SRE/Engineering: `TBD` |
| Entry | G3 `PASS`; immutable release bundle |
| Exit | G4 `PASS` |
| Dependency | Capacity, credential, quota, DR, support, compliance |

### Deliverable và milestone

| ID | Deliverable/Milestone | Status | Owner | Dependency | Evidence |
|---|---|---|---|---|---|
| S4.1 | Production release bundle | `Planned` | `TBD` | G3 | Manifest/hash/provenance |
| S4.2 | Ring rollout 0→100% | `Planned` | `TBD` | S4.1 | Change records |
| S4.3 | Live SLO/error-budget ops | `Planned` | `TBD` | Telemetry | Dashboard windows |
| S4.4 | Audit/retention/key controls | `Planned` | `TBD` | Policy | Audit samples |
| S4.5 | Cost allocation/unit economics | `Planned` | `TBD` | Usage data | FinOps report |
| S4.6 | Continuous eval/drift | `Planned` | `TBD` | Production samples | Eval reports |
| S4.7 | Operations review | `Planned` | `TBD` | Representative cycle | Review record |
| M4 | G4 review package ready | `Planned` | `TBD` | S4.1–S4.7 | Gate Review draft |

### KPI cần điền

| KPI | Target | Current | Evidence |
|---|---:|---:|---|
| SLO attainment/error-budget burn | `TBD` | Chưa có | Chưa có |
| Accepted-result yield | `TBD` | Chưa có | Chưa có |
| Cost/accepted outcome | `TBD` | Chưa có | Chưa có |
| Queue age/model/tool health | `TBD` | Chưa có | Chưa có |
| Incident rate theo severity | `TBD` | Chưa có | Chưa có |
| Change failure rate | `TBD` | Chưa có | Chưa có |

### G4 — Pass/fail

- **Pass:** SLO/error budget ổn định; incident/change/cost trong appetite; audit/retention/backup hoạt động; không regression theo cohort.
- **Fail:** manual rescue thường xuyên; economics không bền vững; noisy neighbor; fallback chưa kiểm định safety.
- **Approver:** Service Owner, SRE, PO; SPC/EVAL/FinOps theo control.

## S5 — Scale và tối ưu liên tục

### Charter

| Trường | Giá trị |
|---|---|
| Trạng thái | `Planned` |
| Mục tiêu | Scale theo cell/region/tenant trong safe operating envelope |
| Accountable | Platform Owner: `TBD` |
| Responsible | SRE/Platform/Performance: `TBD` |
| Entry | G4 `PASS`; demand/business case |
| Exit | G5 `PASS` cho từng expansion |
| Dependency | Workload profile, provider capacity, FinOps |

### Deliverable và milestone

| ID | Deliverable/Milestone | Status | Owner | Dependency | Evidence |
|---|---|---|---|---|---|
| S5.1 | Demand/capacity model | `Planned` | `TBD` | Production data | Forecast/model |
| S5.2 | Cell/partition architecture | `Planned` | `TBD` | Bottleneck profile | ADR/review |
| S5.3 | 1×/2×/5× load/soak/spike | `Planned` | `TBD` | S5.1–S5.2 | Raw benchmark |
| S5.4 | Chaos/cell/region failure tests | `Planned` | `TBD` | Test env | Fault timeline |
| S5.5 | Fairness/backpressure/rebalance | `Planned` | `TBD` | Sharded system | Test report |
| S5.6 | Safe Operating Envelope | `Planned` | `TBD` | S5.3–S5.5 | Approved envelope |
| S5.7 | Cost frontier/capacity contract | `Planned` | `TBD` | Provider data | FinOps/vendor evidence |
| M5 | G5 review package ready | `Planned` | `TBD` | S5.1–S5.7 | Gate Review draft |

### KPI cần điền

| KPI | Target | Current | Evidence |
|---|---:|---:|---|
| C_logical/active/inference/tool/waiting | `TBD riêng từng loại` | Chưa đo | Chưa có |
| Useful task/s và token/s | `TBD` | Chưa đo | Chưa có |
| Scheduling lag/queue age/p99 | `TBD` | Chưa đo | Chưa có |
| Quality/safety dưới peak load | `Không regression quá tolerance TBD` | Chưa đo | Chưa có |
| Fairness/cross-cell recovery | `TBD` | Chưa đo | Chưa có |
| Cost/success + max hourly burn | `TBD` | Chưa đo | Chưa có |

### G5 — Pass/fail

- **Pass:** benchmark tái lập; headroom đạt; blast radius trong cell; backpressure/fairness/failover đạt; quality/safety/economics được chứng minh.
- **Fail:** agent count không định nghĩa; ngoại suy 100→100.000; global SPOF; telemetry/audit không chịu tải.
- **Approver:** Platform Owner, SRE, ARCH, FinOps; SPC/EVAL theo phạm vi.

## 5. Scorecard đánh giá

### 5.1. Cách chấm

Mỗi tiêu chí chấm `0–4`:

| Điểm | Ý nghĩa |
|---:|---|
| 0 | Không tồn tại/không có evidence |
| 1 | Có ý tưởng hoặc draft, chưa review |
| 2 | Có implementation/artifact một phần, evidence hạn chế |
| 3 | Đạt yêu cầu stage, evidence đầy đủ, đã review |
| 4 | Đã vận hành ổn định, đo lặp lại và cải tiến liên tục |

Điểm không thay thế hard gate. Một critical finding hoặc hard-stop condition vẫn là `FAIL/HOLD` dù tổng điểm cao.

### 5.2. Scorecard master

| Dimension | Weight | Score 0–4 | Weighted | Evidence ref | Reviewer |
|---|---:|---:|---:|---|---|
| Business outcome & baseline | 15% | `TBD` | `N/A` | Chưa có | `TBD` |
| Architecture & task contracts | 15% | `TBD` | `N/A` | Framework/playbook, chưa có design use case | `TBD` |
| Security/privacy/compliance | 15% | `TBD` | `N/A` | Controls đã định nghĩa, chưa test | `TBD` |
| Quality/evals | 15% | `TBD` | `N/A` | Eval framework, chưa có run | `TBD` |
| Reliability/observability/incident | 15% | `TBD` | `N/A` | Quy trình đã định nghĩa, chưa drill | `TBD` |
| Cost/latency/capacity | 10% | `TBD` | `N/A` | Chưa benchmark | `TBD` |
| Multi-tenancy/data governance | 10% | `TBD` | `N/A` | Controls đã định nghĩa, chưa test | `TBD` |
| Ownership/change operations | 5% | `TBD` | `N/A` | RACI template, owner chưa điền | `TBD` |
| **Tổng readiness hiện tại** | **100%** |  | **Chưa chấm** | Chưa có reviewer/implementation evidence |  |

**Diễn giải:** chưa chấm điểm readiness vì chưa có owner, reviewer và execution evidence. Việc có framework/playbook chỉ chứng minh nền tảng tài liệu tồn tại, không tạo điểm sản phẩm.

### 5.3. Ngưỡng đề xuất

| Quyết định | Điều kiện gợi ý |
|---|---|
| Mở G0 | Business outcome dimension ≥2; owner đã điền; không hard-stop |
| Mở G1 | Architecture/risk plan ≥2; G0 `PASS` |
| Mở G2 | Architecture/security/eval ≥3; G1 `PASS` |
| Mở G3 | MVP quality/security/reliability ≥3; G2 `PASS` |
| Mở G4 | Production operations dimensions ≥3; G3 `PASS` |
| Mở G5 | Reliability/capacity/cost ≥3; G4 `PASS` |

Ngưỡng phải được approver xác nhận theo risk appetite. Không tự áp dụng nếu luật/policy yêu cầu cao hơn.

## 6. Evidence register

### 6.1. Mẫu

| Evidence ID | Claim/KPI/Gate | Artifact/URI | Version/hash | Created at | Owner | Classification | Review status | Expiry |
|---|---|---|---|---|---|---|---|---|
| `E-000` | Documentation foundation exists | Các tài liệu trong bộ hồ sơ | v1.0 | 29/11/2026 | `TBD` | Internal | Created, chưa sign-off | `TBD` |

### 6.2. Quy tắc

- Một claim quan trọng phải có evidence ref.
- Evidence test/eval phải ghi dataset, method, config, environment và sample size.
- Evidence benchmark phải tái lập được và phân biệt warm/cold, burst/sustained.
- Approval phải có identity/role, candidate version và timestamp.
- Không đưa secret/raw sensitive data vào bảng; dùng URI kiểm soát truy cập.
- Evidence hết hạn phải review lại, không tự carry forward.
- “Tài liệu nói đã đạt” không phải evidence của việc đã đạt.

## 7. Decision log

### 7.1. Các quyết định hiện có

| Decision ID | Ngày | Quyết định | Trạng thái | Rationale | Approver | Evidence |
|---|---|---|---|---|---|---|
| D-001 | 29/11/2026 | Dùng lifecycle S0–S5 và không nhảy gate | Proposed in documentation | Giảm claim/progress không có evidence | `TBD` | Framework + playbook |
| D-002 | 29/11/2026 | Bắt đầu trạng thái delivery ở `Planned` | Applied to this roadmap | Không có implementation evidence | `TBD` | Project Context |

Các dòng trên mô tả quy ước hồ sơ, chưa phải business/architecture sign-off.

### 7.2. Mẫu decision record

```yaml
decision_id: D-###
date: RFC3339
stage: S#
title: "..."
status: proposed | approved | rejected | superseded
context: "..."
options:
  - option: "..."
    tradeoffs: "..."
decision: "..."
rationale: "..."
impact:
  scope: "..."
  risk: "..."
  cost_latency: "..."
approver:
  role: "..."
  identity_ref: "..."
evidence_refs: []
supersedes: null
review_date: RFC3339
```

Mọi thay đổi về stage, risk acceptance, architecture boundary, data use, model/tool policy, capacity claim hoặc gate exception cần decision record.

## 8. Risk register

Các risk dưới đây là hypothesis ban đầu từ framework; severity/likelihood/owner vẫn `TBD`, không được coi là đã đánh giá.

| Risk ID | Rủi ro | Stage liên quan | Likelihood | Impact | Status | Owner | Control/evidence cần có |
|---|---|---|---|---|---|---|---|
| R-01 | Chưa có owner/use case/baseline | S0 | `TBD` | High | Open | `TBD` | Owner assignment + Problem Brief |
| R-02 | Prompt/indirect injection | S1–S4 | `TBD` | `TBD` | Open | `TBD` | Trust boundary, gateway, adversarial eval |
| R-03 | Cross-tenant leakage | S1–S5 | `TBD` | Critical | Open | `TBD` | Isolation design/test/kill switch |
| R-04 | Runaway delegation/denial-of-wallet | S2–S5 | `TBD` | High | Open | `TBD` | Fan-out/depth/budget/admission tests |
| R-05 | Hallucination/unsafe decision | S2–S4 | `TBD` | `TBD` | Open | `TBD` | Provenance/validator/human gate |
| R-06 | Memory poisoning/stale context | S1–S4 | `TBD` | High | Open | `TBD` | Write gate/provenance/TTL/rollback |
| R-07 | Tool misuse/privilege escalation | S1–S4 | `TBD` | Critical | Open | `TBD` | Short-lived grant/authz/sandbox/audit |
| R-08 | Cascading dependency failure | S3–S5 | `TBD` | High | Open | `TBD` | Bulkhead/circuit breaker/chaos |
| R-09 | Vendor/model concentration | S1–S5 | `TBD` | High | Open | `TBD` | Tested fallback/capacity/exit plan |
| R-10 | Eval blind spot/contamination | S2–S5 | `TBD` | High | Open | `TBD` | Holdout/cohort/human calibration |
| R-11 | Automation bias/approval fatigue | S3–S4 | `TBD` | High | Open | `TBD` | Evidence-first UI/metrics/audit |
| R-12 | Supply-chain compromise | S2–S5 | `TBD` | Critical | Open | `TBD` | Pin/sign/SBOM/scanning |
| R-13 | Compliance/data retention drift | S1–S5 | `TBD` | High | Open | `TBD` | Mapping/continuous evidence/review |
| R-14 | Capacity claim không được benchmark | S4–S5 | `TBD` | High | Open | `TBD` | Safe Operating Envelope |

### 8.1. Risk update fields

Mỗi risk phải bổ sung:

- cause, event, consequence;
- inherent likelihood/impact;
- preventive/detective/corrective controls;
- residual likelihood/impact;
- appetite/tolerance;
- control owner và risk owner;
- evidence refs;
- target/review date;
- accepted/mitigated/transferred/avoided decision.

Không đánh dấu `Closed` chỉ vì control đã được mô tả; phải có evidence control hoạt động.

## 9. Review cadence

Cadence dưới đây là mặc định cần owner xác nhận:

| Review | Cadence/trigger | Participants | Output |
|---|---|---|---|
| Task execution review | Mỗi task kết thúc hoặc blocked | Task owner, SO | Execution Report, tracker handoff |
| Stage working review | Hàng tuần khi stage `In progress` | SO, R/C roles | Status/evidence/blocker update |
| Risk/security review | Hai tuần hoặc khi scope/data/tool đổi | SPC, ARCH, owner | Risk register/control changes |
| Eval review | Mỗi candidate/release và theo drift trigger | EVAL, DE, SPC | Eval report/gate recommendation |
| SRE/operations review | Hàng tuần production; ngay khi error budget trigger | SRE, Service Owner | SLO/action/rollback decision |
| Cost/capacity review | Hàng tháng và trước scale gate | FinOps, SRE, Platform | Forecast/envelope/budget |
| Gate review | Khi package đủ, không theo lịch cưỡng ép | Approvers | Gate Review decision |
| Quarterly governance | Mỗi quý hoặc regulatory change | PO, SPC, Audit, Platform | Control/roadmap revalidation |
| Incident review | Theo severity/runbook | IC, owners, SPC | Postmortem/regression/control update |

Nếu chưa có implementation, review tập trung vào owner, scope, dependency, readiness và evidence gaps; không tạo số liệu giả để lấp scorecard.

## 10. Checklist phê duyệt

### 10.1. Trước khi mở Gate Review

- [ ] Stage entry condition đã có evidence.
- [ ] Tất cả critical deliverable có version/hash/owner.
- [ ] Task critical đạt DoD hoặc có disposition rõ.
- [ ] KPI có baseline/target/current/evidence; ô chưa biết vẫn ghi `TBD`.
- [ ] Risk register cập nhật, critical/high finding có disposition.
- [ ] Decision log ghi thay đổi quan trọng.
- [ ] Evidence register liên kết claim với evidence.
- [ ] Candidate bundle/artifact versions đã đóng băng.
- [ ] Approver độc lập và đúng thẩm quyền.
- [ ] Rollback/stop condition phù hợp stage.

### 10.2. Approver phải kiểm tra

- [ ] Evidence truy xuất được và thuộc đúng version/environment.
- [ ] Không dùng kế hoạch/dự kiến thay cho kết quả.
- [ ] Không có critical finding mở trái policy.
- [ ] Residual risk do đúng người chấp nhận.
- [ ] KPI không che regression theo cohort.
- [ ] Side effect, tenant, data, retention và approval đúng scope.
- [ ] Cost/latency/capacity claim có phương pháp.
- [ ] Điều kiện `CONDITIONAL_PASS` có owner/deadline/scope.
- [ ] Next stage scope không rộng hơn bằng chứng.

### 10.3. Sau quyết định

- [ ] Gate Review ghi `PASS/CONDITIONAL_PASS/REWORK/HOLD/STOP`.
- [ ] Approver, rationale, timestamp và candidate version đầy đủ.
- [ ] Tracker Coordinator cập nhật tracker.
- [ ] Risk/decision/evidence register được liên kết.
- [ ] Task Contract stage sau chỉ được activate nếu decision cho phép.
- [ ] Nếu fail/hold/stop: credential/traffic/task được giữ an toàn.

## 11. Dashboard kiểm tra nhanh

Điền từ tracker/evidence; hiện trạng khởi tạo:

| Câu hỏi | Trả lời hiện tại | Evidence/Action |
|---|---|---|
| Current stage? | Chưa kích hoạt S0 | Chỉ định owner và Task Contract |
| Gate gần nhất? | G0, chưa mở | Hoàn thành S0 deliverables |
| Có owner accountable? | Chưa | Điền PO/SO |
| Có implementation? | Chưa có evidence | Không claim |
| Có benchmark/eval? | Chưa | S2 trở đi |
| Có pilot/production traffic? | Chưa | G2/G3 prerequisite |
| Có blocker? | Chưa đủ dữ liệu để gắn `Blocked`; hiện là `Planned` | Nếu thiếu owner/quyền khi bắt đầu, chuyển `Blocked` |
| Risk lớn nhất hiện tại? | Chưa có use case/owner/baseline | R-01 |
| Hành động tiếp theo? | Khởi tạo S0 | Problem Brief + baseline + inventory |

## 12. Mẫu cập nhật roadmap

```yaml
roadmap_update:
  item_id: S0.1
  previous_status: Planned
  proposed_status: In progress
  stage: S0
  owner: identity-or-team
  task_contract_ref: artifact://task-contract/...
  evidence_refs:
    - artifact://start-record/...
  blocker: null
  next_action: "..."
  updated_at: RFC3339
  submitted_by: "..."
  tracker_update_owner: coordinator
```

Quy tắc:

- Chỉ chuyển `Planned → In progress` khi có owner và start evidence.
- Chỉ chuyển `In progress → Done` khi DoD/evidence/sign-off đạt.
- Chuyển sang `Blocked` khi thực sự không thể tiếp tục; ghi blocker owner.
- `Blocked → In progress` cần evidence blocker đã được tháo.
- Không tự sửa tracker nếu không được ủy quyền; gửi đề xuất cho coordinator.

## 13. Hành động tiếp theo được khuyến nghị

1. Điền PO, Stage Owner S0 và Tracker Coordinator.
2. Chọn một use case cụ thể.
3. Tạo Task Contract S0 theo playbook.
4. Đặt S0 `In progress` chỉ khi công việc thực sự bắt đầu.
5. Thu baseline, current workflow, inventory và initial risk.
6. Chuẩn bị G0 package và review.

Không bắt đầu S1 architecture implementation hay S2 MVP trước G0/G1 `PASS`.
