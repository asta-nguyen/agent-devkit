# Hướng dẫn agent-devkit (tiếng Việt)

Bản tiếng Việt của [GUIDE.md](GUIDE.md), mở rộng theo hướng training team: cài đặt, bootstrap, cách chọn skill, đi qua các bước từ yêu cầu đến review, hiểu các loại tài liệu được tạo và biết folder nào xuất hiện trong từng workflow. Khi làm task thật, luôn đọc AGENTS.md của project đích và làm theo hướng dẫn đầy đủ của skill đang dùng.

## Cheat sheet

Agent phân loại từng task và nói rõ loại đó; bạn có thể đổi. Bạn duyệt một lần cho mỗi route, rồi review diff và commit.

| Task | Agent làm gì | Bạn duyệt gì | File được tạo |
|---|---|---|---|
| Spike hoặc bug question | Điều tra, báo evidence hoặc khuyến nghị | Spike: một cái gật đầu cho những gì sẽ thử; bug question: không | Không có (probe code chỉ là throwaway) |
| Clear, small change | Kiểm tra impact, code, check, review | Không; agent đăng một notice | Code và test; `delta.md` chỉ khi requirement trong wiki đổi |
| Bounded feature | Chốt quyết định, đưa design ngắn trong chat | Design trong chat | Code và test; `delta.md` chỉ khi cần |
| Bounded bug | Tái hiện, tìm root cause, sửa, review | Không, trừ khi expected behavior chưa rõ | Regression check và fix; `delta.md` chỉ khi cần |
| Architectural feature hoặc bug | Làm rõ, viết `design.md` và `tasks.md` | Một lần duyệt chung `design.md`, `tasks.md` và `delta.md` (nếu có) | Change folder `docs/agent-devkit/changes/<name>/`, archive sau final review |

Mọi điểm dừng kết thúc bằng `Next / Waiting on / Done when`. Spec và decision file legacy là lịch sử; plan legacy còn open vẫn có thể được sửa và hoàn tất. Việc mới dùng change folder.

## 1. Mô hình làm việc

agent-devkit là bộ playbook Markdown cho coding agent. Skill hướng dẫn agent làm việc theo quy trình; nó không phải thư viện ứng dụng và không tự chạy business logic.

Ba loại tài liệu cần phân biệt:

| Tài liệu | Trả lời câu hỏi | Nguồn nội dung |
|---|---|---|
| Design trong `docs/agent-devkit/changes/<folder>/design.md` | Sắp xây gì? Vì sao? Phạm vi và quyết định nào đã được duyệt? | Ý định đã được người dùng duyệt |
| Tasks trong `docs/agent-devkit/changes/<folder>/tasks.md` | Sẽ implement bằng task nào và kiểm tra ra sao? | Design đã duyệt và source hiện tại |
| Wiki trong docs/llm/ | Hệ thống hiện đang hoạt động thế nào? | Source và test đã kiểm chứng |

*Design ghi ý định; source và test chứng minh implementation; wiki mô tả behavior hiện tại đã có evidence.*

Design và tasks mô tả công việc dự kiến. Chúng không chứng minh behavior đã được release. Spec/plan cũ vẫn nằm trong `docs/agent-devkit/specs/` và `plans/`. Wiki chỉ ghi behavior có bằng chứng từ source/test; không chép ý tưởng chưa implement vào wiki.

Agent phải đọc AGENTS.md của project đích trước khi sửa. Nếu một skill tham chiếu quy tắc chung trong using-devkit mà skill đó chưa được nạp, hãy đọc using-devkit. Nếu không tìm thấy, dừng ở bước cần quy tắc đó và báo thiếu skill; đừng tự đoán.

## 2. Cài đặt

Cài **nguyên bộ** `skills/` — các skill handoff cho nhau và load file trong `references/` khi cần, nên thiếu một skill có thể làm workflow kia dừng.

**Plugin theo client** (khuyến nghị):

| Client | Lệnh |
|---|---|
| Claude Code | `claude plugin marketplace add asta-nguyen/agent-devkit#v0.10.0` rồi `claude plugin install agent-devkit@agent-devkit --scope user` |
| Codex | `codex plugin marketplace add asta-nguyen/agent-devkit --ref v0.10.0` rồi `codex plugin add agent-devkit@agent-devkit` |
| Devin CLI | `devin plugins install asta-nguyen/agent-devkit` |
| Cursor | import `.cursor-plugin/marketplace.json` qua team marketplace, hoặc đặt repo tại `~/.cursor/plugins/local/agent-devkit` rồi reload |
| OpenCode | thêm `agent-devkit@git+https://github.com/asta-nguyen/agent-devkit.git#v0.10.0` vào `plugin` trong `opencode.json` rồi restart |

Các lệnh minh họa dùng cùng release tag `v0.10.0`. Khi team chuyển sang
release mới, cập nhật mọi source pin cùng lúc theo
[README tiếng Việt — Nâng cấp](README.vi.md#nâng-cấp); refresh marketplace
không tự đổi tag đã pin.

**Agent Skills CLI:**

```bash
npx skills add asta-nguyen/agent-devkit -a claude-code
```

Lệnh này theo default branch, không pin version cho cả team. Dùng native plugin
ở trên nếu cần mọi client chạy cùng release.

Repository public là `asta-nguyen/agent-devkit` (không phải `asta/agent-devkit`).

**Copy thủ công** — với host discover repository-local skills từ `.agents/skills`:

```bash
mkdir -p .agents/skills
cp -R /path/to/agent-devkit/skills/. .agents/skills/
find .agents/skills -name SKILL.md -print
```

Với cách cài này, tại root project chạy validator bằng
`node .agents/skills/document-wiki/scripts/validate-llm-wiki.mjs .`.

Để chạy check này với mọi pull request, thêm workflow sau tại
`.github/workflows/validate-llm-wiki.yml`. Không có path filter nên mọi PR đều
được kiểm tra. Giữ `ref` cùng tag DevKit mà team đang dùng.

```yaml
name: Validate LLM wiki

on:
  pull_request:

jobs:
  validate:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - uses: actions/setup-node@v7
        with:
          node-version: 22
      - uses: actions/checkout@v7
        with:
          repository: asta-nguyen/agent-devkit
          ref: v0.10.0
          path: .agent-devkit
      - name: Validate wiki
        run: node .agent-devkit/skills/document-wiki/scripts/validate-llm-wiki.mjs .
```

Chi tiết cài đặt: [README tiếng Việt — Sử dụng skills](README.vi.md#sử-dụng-skills); lệnh nâng cấp từng client: [Nâng cấp](README.vi.md#nâng-cấp). OpenEZ (semantic index) và FFF (fuzzy search) là tùy chọn, chỉ đáng cài trong repo lớn — xem [GUIDE.md §2](GUIDE.md#2-installation).

## 3. Bootstrap và hook

Mỗi packaging đăng ký một `SessionStart` hook để inject `using-devkit` vào đầu session:

| Client | Hook |
|---|---|
| Codex | `.codex-plugin/` + `hooks/hooks.json` |
| Claude Code | `.claude-plugin/` + `hooks/claude-codex-hooks.json` |
| Cursor | `.cursor-plugin/` + `hooks/cursor-hooks.json` |
| Devin CLI | `.devin-plugin/` + `hooks.json` ở root |
| OpenCode | `.opencode/plugins/agent-devkit.js` |

Cần xem tiến độ? Chạy `node <plugin>/hooks/session-start.js --status` từ thư mục dự án (chỉ khi bạn yêu cầu; hook mở session **không** quét). Lệnh in tổng quan chỉ-đọc dạng text: mỗi change đang mở với approval gate, số task đã xong, task hiện tại/kế tiếp, `Next action` của handoff, cùng 3 handoff độc lập mới nhất; không có gì thì báo "chưa có tiến độ được lưu", file đọc lỗi thì thoát với exit 1. Hook (trừ OpenCode) chỉ thêm một dòng ghi sẵn lệnh này với đường dẫn thật của bản đang cài, để agent chạy khi bạn hỏi tiến độ thay vì mở lại từng `tasks.md`.

Sau khi cài:

- **Restart agent session** để skill list reload.
- **Kiểm tra marker `AGENT-DEVKIT:ACTIVE`** trong session mới. Plugin hooks có thể fail-open (nhất là Devin CLI/Desktop); nếu không thấy marker, gọi `using-devkit` thủ công trước khi bắt đầu task.
- **Không tùy biến** skill files trong project đích — update sẽ ghi đè file cùng tên; skill folder đã retired phải tự xóa.
- Copy **nguyên folder** mỗi skill kèm `references/` đi cùng.

## 4. Bắt đầu và gọi skill

Bắt đầu task bằng cách yêu cầu agent chọn workflow phù hợp qua using-devkit. Tên gọi chính xác phụ thuộc host: có host dùng tên skill trần, có host hiển thị namespace như agent-devkit:brainstorm-feature. Nếu không chắc cú pháp, yêu cầu agent gọi skill theo tên trong skill list.

Ví dụ yêu cầu mở đầu:

~~~text
Dùng using-devkit để chọn workflow. Đọc AGENTS.md, xác định skill sở hữu task
này, rồi làm theo các approval gate trước khi sửa code.
~~~

Nếu thiếu using-devkit, skill tham chiếu nó phải dừng và báo thiếu. SKILL.md là playbook chính; metadata UI nếu có chỉ bổ sung giao diện.

## 5. Chọn đúng workflow

| Nhu cầu | Skill bắt đầu | Kết quả thường thấy |
|---|---|---|
| Không rõ nên dùng quy trình nào | using-devkit | Định tuyến sang skill sở hữu |
| Hiểu code path, caller, test hoặc impact | read-codebase-context | Sơ đồ entry → caller/callee → test và evidence; sau Locate có thể giao mỗi câu hỏi độc lập cho một host subagent không sửa file, chạy song song trong giới hạn của host |
| Repo mới hoặc thiếu context | setup-codebase | Tạo context cần thiết; chỉ tạo wiki khi người dùng yêu cầu setup wiki/repository trực tiếp |
| Ý tưởng mới hoặc yêu cầu còn mơ hồ | brainstorm-feature | Phân loại, làm rõ, đề xuất design và xin approval |
| Design kiến trúc đã duyệt, cần task để implement | plan-feature | Plan chi tiết, Approval Gate và verification |
| Bắt đầu code theo design/plan đã duyệt | implement-task | Chạy check hiện có trước lần sửa source đầu tiên, ghi baseline rồi implement và verify |
| Xác minh diff trước khi kết thúc | review-and-verify | Review diff, chạy check và complexity pass; có thể yêu cầu independent review không sửa file khi có spawn tool và exact diff target |
| Bug, test fail, behavior bất ngờ | systematic-debugging | Điều tra root cause rồi fix hoặc chuyển sang design |
| Tạo/refresh wiki từ source hiện tại | document-wiki | Domain map, feature inventory, các trang được chọn |
| Ước lượng effort theo task | estimate-feature | Bảng estimate; chỉ chạy khi được yêu cầu |
| Cần tạm dừng task đang dở | context-handoff | Handoff ngắn để session sau tiếp tục |
| Audit over-engineering toàn repo | lean-audit | Finding có evidence; chỉ report, không tự fix |
| Cần code intelligence/OpenEZ | setup-openez | Cài hoặc refresh khi cần và được duyệt |

Các mũi tên trong workflow nghĩa là phải handoff theo thứ tự. Sau khi người dùng duyệt, agent tự gọi skill kế tiếp (xem phần 6); người dùng không cần gõ tên skill. Cập nhật wiki liên quan là phần của implementation: agent tự gọi Task updates, không cần người dùng gọi skill hay chọn lại trang trong scope. Đừng bỏ qua approval gate vì thấy đã có design hoặc user đã nói “làm đi” trước khi `design.md` và `tasks.md` được trình bày.

### Mẫu yêu cầu team có thể dùng

~~~text
Dùng read-codebase-context để trace luồng tạo invoice, caller và test liên quan.
Chỉ báo cáo source/evidence; chưa sửa code.
~~~

~~~text
Test refund đang fail. Dùng systematic-debugging, reproduce và tìm root cause
trước; chưa sửa cho đến khi có verify plan.
~~~

~~~text
Dùng document-wiki để kiểm tra wiki hiện có. Lập domain map và feature
inventory trước, rồi đưa các feature đủ điều kiện cho tôi chọn refresh.
~~~

~~~text
Review diff hiện tại với plan đã duyệt bằng review-and-verify. Chạy các check
bắt buộc, báo evidence và mọi spec gap; không commit.
~~~

~~~text
Tạo estimate theo từng task của plan này bằng estimate-feature. Không bắt đầu
implement.
~~~

~~~text
Task còn dở và tôi cần chuyển session. Dùng context-handoff, ghi lại evidence,
changed files, remaining work và next action rồi dừng.
~~~

## 6. Luồng feature từ yêu cầu đến triển khai

**Với dev: hiểu task → thực hiện → review và hoàn tất.** Code, check và tài liệu nằm trong thực hiện; merge delta, validator, archive và sửa link là checklist nội bộ. Người dùng chỉ trả lời quyết định và duyệt giải pháp khi cần.

Sau khi người dùng duyệt, agent tự gọi skill kế tiếp; người dùng không cần gõ lại tên skill. Agent chỉ dừng ở approval gate, khi cần câu trả lời, khi cần người dùng tự làm (ví dụ restart client), hoặc khi vòng sửa lỗi bị kẹt. Mỗi lần dừng hay chuyển bước, agent kết thúc bằng khối:

~~~text
Next: <skill hoặc hành động, hoặc none>
Waiting on: agent | user — <cần duyệt/trả lời/làm gì>
Done when: <kết quả quan sát được để xong bước kế>
~~~

| Loại việc | Flow |
|---|---|
| Spike / hỏi về bug ("có làm được không?", "có phải bug không?") | Điều tra → báo kết luận hoặc bằng chứng; không sửa code |
| Rõ, nhỏ | Context + impact check → code → check → review |
| Bounded feature | Chốt quyết định còn mở → **duyệt giải pháp ngắn trong chat** → code → check → review |
| Bounded bug | Reproduce → trace root cause → check fail → fix → check pass → review |
| Architectural (feature hoặc bug) | Làm rõ → viết `design.md` + `tasks.md` → **duyệt chung một lần** → code → check từng task → review |

- "Rõ, nhỏ" phải đủ 4 điều kiện: người dùng nói rõ thay đổi và kết quả; impact check cho thấy mọi caller/test/config/wiki nằm trong phạm vi; không đụng API, schema, dependency, CI, security hay rủi ro mất dữ liệu; và không phải bug. Thiếu một điều kiện thì là Bounded.
- `design.md` giải thích giải pháp và behavior; `tasks.md` chính là plan (bước triển khai, verification, progress). Không có file plan riêng.
- Trước khi xin duyệt, agent tóm tắt trong chat: mục tiêu, scope/impact, task theo thứ tự, cách verify, tài liệu cần cập nhật và rủi ro/quyết định còn mở; kèm link file chi tiết và nói rõ duyệt để code hay chỉ dừng ở planning. Yêu cầu plan-only cũng nhận tóm tắt, không tự bắt đầu code.
- Setup trong task code không tự dựng wiki. Bootstrap chỉ tạo source sau khi kiểm tra approval/decision; debugging giữa implementation trả evidence về caller, không final review/archive plan còn dở. Revision tương đương giữ approval, không hỏi duyệt lại.
- Một lần duyệt cho phép code tới final review. Agent chỉ xin duyệt lại khi scope, behavior, interface, schema hoặc rủi ro thay đổi material. Check fail trong scope thì agent tự sửa và chạy lại. Agent dừng nếu cùng blocker vẫn còn sau một lần sửa mà không có thông tin mới, sau ba lần sửa thất bại cho một blocker (khi đó quay lại `brainstorm-feature`), khi cần làm ngoài scope, hoặc khi cần người dùng quyết định.
- Phân vân thì chọn dòng nặng hơn; lộ độ phức tạp thì nâng lên, không bao giờ hạ xuống. Agent tự cập nhật tài liệu bị ảnh hưởng trước final review; review pass thì archive và kiểm tra link. Không có `docs/llm/` thì bỏ qua wiki, không tự dựng. Người dùng tự commit.

### Spike

Dùng cho câu hỏi khả thi như “có làm được không?”. Đầu ra là kết luận và bằng chứng, không phải feature được giữ lại. Có thể viết probe code throwaway nếu cần, nhưng phải nói rõ nó không phải production implementation. Không tạo spec hoặc plan cho Spike.

### Bounded

Dùng khi flow cần thay đổi đã tồn tại, phạm vi rõ và không thay shared contract, API, schema, security boundary hoặc phần có impact rộng. Với yêu cầu mới không gắn với change hay plan legacy đang open, agent hỏi các câu cần thiết, trình bày design ngắn trong chat và chờ approval; thường không tạo `design.md` hoặc `tasks.md`. Nếu follow-up thuộc change còn open, sửa đúng folder đó (`delta.md` qua brainstorm-feature, `tasks.md` qua plan-feature khi có task mới). Nếu plan legacy còn open, plan-feature sửa chính file plan đó. Sau approval phù hợp, đi qua implement-task rồi review-and-verify.

Ví dụ yêu cầu cho flow hiện có:

~~~text
Trong handler đang có, thêm flag includeArchived. Chỉ áp dụng cho endpoint
GET /items. Dùng brainstorm-feature để kiểm tra impact trước, rồi chờ tôi duyệt
design.
~~~

Chỉ dùng lane Clear, small change khi yêu cầu chỉ rõ file/symbol, kết quả không mơ hồ và impact map chứng minh mọi caller/test/config nằm trong phạm vi. Lane này không dùng cho bug fix hoặc thay đổi API/schema/security.

### Architectural

Dùng khi tạo subsystem mới, thay interface mà nhiều phần phụ thuộc, hoặc thay boundary giữa components. Agent làm rõ scope và behavior. Khi các quyết định đã chốt, brainstorm-feature ghi thẳng design vào `design.md` trong change folder, thêm `delta.md` khi requirement trong wiki cần đổi, tự kiểm tra rồi gọi plan-feature viết `tasks.md` cùng folder. Agent trình bày cả `design.md`, `tasks.md` (và `delta.md`) để người dùng duyệt chung một lần; không có bước duyệt design riêng. Sau approval, agent link folder trong `docs/agent-devkit/INDEX.md` và bắt đầu implement.

~~~text
Tôi muốn thêm payment reconciliation cho nhiều provider. Dùng brainstorm-feature,
làm rõ behavior, failure/retry và boundary; ghi design.md và tasks.md trong
change folder để tôi duyệt chung. Chưa implement.
~~~

`tasks.md` mới luôn bắt đầu ở `Status: pending`, không còn field `Required`. Agent dừng trước khi sửa application code cho tới khi người dùng duyệt chung design và tasks; câu "làm đi" nói trước khi thấy các file này không tính là duyệt. Material change trên change hoặc plan legacy đang open khiến approval gate quay về pending. Plan legacy và `tasks.md` cũ vẫn giữ `Required` như trước.

Planning và estimate được dùng design đã viết với giả định ghi rõ `pending approval`; chưa được code trước approval. Repair trả về caller, giữ gate khi sửa tương đương và reset `pending` khi đổi material. Architectural draft chỉ được index sau joint approval; Bounded/bug-fix có folder thì index khi tạo folder.

## 7. Change folder và vòng đời plan legacy

`tasks.md` (hoặc plan legacy) là danh sách công việc, không phải chỗ viết sẵn code. Mỗi task cần nói rõ file/symbol, interface, behavior cần đổi và cách verify, kèm `Progress: todo | done` và `Result:`. implement-task chỉ đặt `done` và ghi `Result:` sau khi check `Verify` của task pass, nên session nào mở ra cũng biết đang dừng ở task nào. Khi sửa plan, task cũ giữ nguyên `Progress`/`Result`; phần bổ sung thành task mới. Plan cũ chưa có field này thì implement-task đối chiếu source và chạy lại check để điền `Progress` trước khi làm tiếp, không làm lại task đã xong. Tasks phải bao phủ edge case đã được duyệt; nếu còn quyết định làm thay đổi behavior hoặc scope, quay lại brainstorm-feature.

Với `tasks.md` của change mới, `## Review Focus` liệt kê tối đa năm loại input hoặc lỗi mà design không nhắc tới (input rỗng, giới hạn, trùng lặp, dependency lỗi, dùng đồng thời). Mỗi dòng ghi rõ mục design, source hoặc contract chốt kết quả mong đợi, và gắn với một check trong task sở hữu code: test case có tên (input → kết quả mong đợi) khi project có test runner, nếu không thì một lệnh chạy lại được kèm output mong đợi (CLI, script, curl), còn không check được thì ghi `cannot verify` ngoài `Verify` và nêu rõ còn thiếu bằng chứng gì; chỉ hỏi có muốn thêm test runner không khi project chưa có và test runner check được case đó, không bao giờ tự cài. Dòng nào không có nguồn chốt kết quả mong đợi thì quay lại brainstorm-feature.

Task có `Verify` là test cho behavior mới hoặc thay đổi thì implement-task chạy test đó fail trước khi sửa code, pass sau khi sửa, chạy lại các check cũ trên cùng file hoặc interface, ghi cả hai lần vào `Result:`, và không bao giờ sửa test đã duyệt cho nó pass. Ngoại lệ, như refactor giữ nguyên behavior, nằm trong `skills/implement-task/references/test-first.md`.

Change mới nằm trực tiếp dưới `docs/agent-devkit/changes/` khi còn open. `tasks.md` có `## Approval Gate` và `## Decision Log` nhưng không có field `Execution`. Trong implementation, `document-wiki` merge delta và cập nhật tài liệu liên quan. Sau khi task, tài liệu và verification bắt buộc pass final review, `review-and-verify` chuyển folder sang `changes/archive/` và cập nhật INDEX cùng các link; đây mới là completion. Nếu user hủy change open, ghi lý do rồi chuyển folder sang `changes/cancelled/<same name>/` theo bước move-and-relink của archive (chỉ sửa link), đổi link sang `## Cancelled changes` kèm lý do. Hủy không hoàn thành task, không xóa code hay reset Git; nếu chưa có process folder thì không tạo folder chỉ để hủy. Follow-up bắt đầu change mới.

Plan legacy trong `docs/agent-devkit/plans/` có `## Approval Gate` dùng `Status` và `Execution: open | complete`. `Status` cho biết plan đã được duyệt để thi hành chưa; `Execution` cho biết final review của chính plan đã hoàn tất chưa. Chỉ final review-and-verify của plan đó mới đặt `Execution: complete` sau khi mọi task đã implement và mọi verification bắt buộc pass.

Không đặt `Execution: complete` chỉ vì spec hoặc plan legacy được approve, task đã được đọc, hay agent đã chạy một lần.

| Trạng thái liên quan | Cách xử lý follow-up |
|---|---|
| Change còn open | Sửa các file trong chính folder đó; giữ kết quả đã xong và thêm task mới qua plan-feature khi cần. |
| Change đã archive | Đưa yêu cầu mới qua brainstorm-feature; Architectural tạo change folder mới, Bounded có thể không cần folder. |
| Change đã hủy | Giữ folder ở `changes/cancelled/`; follow-up bắt đầu change mới thay vì mở lại folder đã hủy. |
| Plan legacy còn open | Dùng plan-feature sửa chính file plan đó tại chỗ, giữ tên file và kết quả của task đã xong. |
| Plan legacy đã complete | Đưa yêu cầu mới qua brainstorm-feature; không nối task mới vào plan cũ. Design mới có `## Previous work` link tới artifacts trước. |
| Plan legacy có task hoàn thành nhưng thiếu field | Đọc bằng chứng task và verification trước khi coi plan là active/completed. Không suy ra complete chỉ từ Status: approved. |

Plan legacy có ## Approval Gate nhưng thiếu Execution: final review pass sẽ thêm/set field trong Approval Gate. Nếu plan không có ## Approval Gate, skill review dùng ## Completion. Không sửa plan cũ thành complete chỉ vì vừa đọc nó.

Ví dụ: hôm nay có thêm yêu cầu “hỗ trợ sub” sau khi change hôm qua đã archive. Change cũ là lịch sử. Nếu thay đổi bounded, brainstorm phân loại lại rồi handoff implement; nếu thay đổi kiến trúc, tạo change folder mới và link tới artifacts trước trong `## Previous work`. Nếu change cũ vẫn open, cập nhật đúng folder đó.

## 8. Implement và review

implement-task đọc AGENTS, `design.md`, `tasks.md`, `delta.md` liên quan, context và source trước khi sửa; với việc legacy, đọc spec/plan cũ. Trước lần sửa source đầu tiên, chạy test/check liên quan đã có và ghi failure làm baseline; nếu không có check thì ghi rõ, không tạo test runner chỉ để lấy baseline. Nó chỉ thực hiện scope được duyệt, làm lần lượt từ task đầu tiên chưa `done`. Khi phát hiện behavior ngoài dự kiến hoặc yêu cầu mới, agent dừng để phân loại/approval lại; không âm thầm nới scope. Quyết định trong change ghi vào `decisions.md`; material change cũng cập nhật Decision Log và approval gate của `tasks.md`. Việc ngoài change dùng artifact quyết định phù hợp.

Sau implementation, dùng review-and-verify. Đây là review theo diff và yêu cầu, không chỉ là chạy test:

1. Đối chiếu từng yêu cầu/task với diff và source.
2. Chạy verification bắt buộc theo plan, AGENTS, manifest hoặc CI.
3. Đọc toàn bộ output, kể cả warning và failure.
4. Tìm spec gap khi chưa đủ evidence; ghi rõ lệnh hoặc bằng chứng còn thiếu.
5. Kiểm tra stale docs, caller, boundary bảo mật, error handling và scope ngoài plan.
6. Phân loại ảnh hưởng tới wiki. Nếu tài liệu trong scope còn thiếu hoặc sai, review báo blocker với `Status: fail` và `implement-task` gọi Task updates để cập nhật và verify; chưa báo pass trước khi xong.

Review kết thúc bằng result block có Status, Evidence và Wiki impact (kèm page và action khi cần); Blockers, Non-blockers và Spec gaps chỉ hiện khi có nội dung. Chỉ nói pass khi tất cả yêu cầu và verification bắt buộc có evidence mới. Verification chưa chạy hoặc không thể chạy không được đổi thành pass; ghi cụ thể cannot verify và lý do.

## 9. Wiki và format Requirements

Khi được implementation/review gọi, document-wiki dùng Task updates: tự chọn behavior bị ảnh hưởng theo scope, diff và caller trace; merge delta trước, sửa hoặc bổ sung trang liên quan, verify rồi trả về caller. Không document feature lân cận, không tự tạo wiki khi chưa có. Chỉ hỏi khi behavior, domain boundary hoặc scope chưa rõ.

Với yêu cầu wiki độc lập, document-wiki chỉ ghi behavior đã kiểm chứng từ source/test. Trước khi viết trang sâu, agent lập domain map và feature inventory, xác định coverage, rồi trình bày trang chưa có hoặc có content gap đã xác minh để người dùng chọn. Khi wiki trống/skeleton, skill tự tạo baseline overview; việc đó không tự động cho phép tạo trang sâu cho mọi feature.

Feature page dùng ## Requirements thay cho ## Business rules khi trang được tạo mới hoặc refresh. Mỗi requirement có dạng:

~~~md
## Requirements

### PAY-refund-cap

The system SHALL reject a refund larger than the remaining captured amount.

#### Scenario: over-refund rejected

- GIVEN a payment captured for 100
- WHEN a refund of 120 is requested
- THEN the refund is rejected with amount_exceeds_capture

Evidence: src/payments/refund.ts, test/refund.test.ts

## Flow
Source-grounded happy path.

## Tests
test/refund.test.ts

## Sources
- src/payments/refund.ts
- test/refund.test.ts
~~~

Đây là ví dụ minh họa format, không phải evidence của code trong repository này.

*Requirement có ID ổn định, behavior rõ, scenario kiểm tra được và evidence trỏ về source/test.*

Quy tắc requirement:

- ID là PREFIX-slug: prefix viết hoa theo domain; slug lowercase kebab-case.
- Heading chỉ chứa ID, ví dụ ### PAY-refund-cap. Anchor ổn định là #pay-refund-cap; link tới requirement dùng relative Markdown link kèm anchor.
- Một requirement có đúng một câu SHALL mô tả behavior quan sát được.
- Có ít nhất một #### Scenario: gồm GIVEN, WHEN, THEN. Dùng test khi có test liên quan; nếu không, lấy tình huống từ source.
- Có một dòng Evidence: với exact path tới source và test liên quan nếu có. Mỗi evidence path phải tồn tại và cũng có trong ## Sources.
- Requirement không có evidence từ source là open question, không phải requirement.
- Requirement trong một page phải được sort theo ID. Mỗi page dùng một prefix duy nhất.
- Prefix được đăng ký trong ## Requirement prefixes ở docs/llm/INDEX.md, dạng bảng Prefix | Domain. Dùng lại prefix hiện có của domain; thêm prefix mới khi domain chưa có. Bảng chỉ cần tạo khi đăng ký prefix đầu tiên.
- Trước khi thêm requirement, tìm tất cả page dùng prefix đó. Nếu behavior đã có requirement, reuse ID/link; không tạo ID slug khác cho cùng behavior.
- Requirement bị xóa không được tái sử dụng ID. Rule dùng chung nhiều page có một home; page khác link về ID đó.
- Không biến proposal, ý tưởng sản phẩm hoặc behavior chưa implement thành requirement.

Trang cũ có ## Business rules tiếp tục hợp lệ cho tới khi refresh chính trang đó. Khi refresh, chuyển các rule có evidence thành requirements; đưa rule chưa đủ evidence thành open questions. Không bulk migrate mọi trang chỉ vì format mới có mặt.

Ví dụ registry trong INDEX:

~~~md
## Requirement prefixes

| Prefix | Domain |
|---|---|
| PAY | Payments |
~~~

Ví dụ link từ trang khác:

~~~md
[PAY-refund-cap](../domains/payments.md#pay-refund-cap)
~~~

document-wiki chạy `scripts/validate-llm-wiki.mjs` trong folder skill sau khi ghi wiki để kiểm source paths, Sources, relative links và anchors, ID trùng, prefix registry, thứ tự ID, SHALL/scenario và evidence. review-and-verify chạy lại script cho wiki đã đổi trong task, trước khi archive. Agent vẫn tự kiểm duplicate behavior và việc evidence có thật sự hỗ trợ requirement. Một test pass không đủ để chứng minh các phần ngữ nghĩa đó.

Thiết kế chia bốn phần: truth layer (format Requirements), change folder, merge delta trong implementation và archive sau review, và validator script. Validator nằm trong `skills/document-wiki/scripts/` và nhận root của project đích làm tham số; team có thể chạy validator trên mọi PR bằng workflow mẫu trong mục 2.

## 10. Những folder nào xuất hiện?

Đây là **danh mục đầy đủ** những folder/file devkit có thể tạo trong một project. Không cái nào bắt buộc toàn cục: mỗi cái chỉ xuất hiện khi điều kiện ở cột “Xuất hiện khi” đúng.

| Folder / file | Nhóm | Xuất hiện khi | Skill tạo |
|---|---|---|---|
| `AGENTS.md` | context | Contract của project (thường luôn có) | setup-codebase |
| `CLAUDE.md` | context | Khi setup-codebase chạy | setup-codebase |
| `CONVENTIONS.md` | context | Khi có convention cần lưu riêng | setup-codebase |
| `docs/agent-devkit/INDEX.md` | process | Process artifact đầu tiên được tạo | skill tạo artifact đầu tiên |
| `docs/agent-devkit/specs/` | process (legacy) | Architectural design được duyệt (việc cũ) | brainstorm-feature |
| `docs/agent-devkit/plans/` | process (legacy) | Sau khi spec được duyệt (việc cũ) | plan-feature |
| `docs/agent-devkit/decisions/` | process | Quyết định legacy; chỉ đọc, quyết định mới vào `decisions.md` của change | không (legacy) |
| `docs/agent-devkit/estimates/` | process | Estimate được yêu cầu cho plan legacy | estimate-feature |
| `docs/agent-devkit/handoffs/` | process | Checkpoint của việc không thuộc change folder | context-handoff |
| `docs/agent-devkit/changes/<folder>/` | process | Change còn open: Architectural có `design.md` và `tasks.md`, thêm `delta.md` khi cần; Bounded chỉ có `delta.md` khi cần. Bounded không có artifact thì không tạo folder. `estimate.md` cần `tasks.md`; decision và handoff tùy chọn nằm cùng folder | brainstorm-feature, plan-feature, implement-task |
| `docs/agent-devkit/changes/archive/<folder>/` | process | Sau khi `review-and-verify` archive một change đã verify | review-and-verify |
| `docs/agent-devkit/changes/cancelled/<folder>/` | process | Change open bị hủy; nội dung giữ nguyên trừ link được rewrite, chuyển link sang `## Cancelled changes` và ghi lý do. Không đánh dấu complete | using-devkit |
| `docs/llm/AGENTS.md` | wiki | Wiki skeleton được tạo | setup-codebase |
| `docs/llm/INDEX.md` | wiki | Wiki skeleton; và khi thêm `## Requirement prefixes` | setup-codebase, document-wiki |
| `docs/llm/FEATURES.md` | wiki | Chỉ khi file đã tồn tại | document-wiki (chỉ update) |
| `docs/llm/LOG.md` | wiki legacy | Không bao giờ tạo mới; giữ nguyên nếu đã có | — |
| `docs/llm/architecture/overview.md` | wiki | Baseline map | document-wiki |
| `docs/llm/{architecture,domains,workflows,integrations,operations,decisions}/` | wiki category | Khi có page thật thuộc category | document-wiki |
| `.agents/skills/` | cài đặt | Host dùng local Agent Skills folder thay vì plugin | user |
| `.openez/` | local index | OpenEZ được cài và được duyệt | setup-openez |
| `docs/.obsidian/` | local | Dùng Obsidian (đưa vào `.gitignore`) | user |

### Ví dụ một project

Hãy hình dung một project API cửa hàng online tên `shop-api`. Cây dưới đây là ví dụ sau khi team hoàn thành thay đổi Architectural “giới hạn số tiền refund” và cập nhật wiki theo **layout change folder đã duyệt**; đây không phải cấu trúc bắt buộc của mọi project.

~~~text
shop-api/
├── AGENTS.md                              # quy tắc của project
├── src/
│   └── payments/refund.ts                 # file code được sửa trong ví dụ
├── test/
│   └── payments/refund.test.ts            # test được thêm hoặc sửa
└── docs/
    ├── agent-devkit/                      # hồ sơ công việc đã duyệt
    │   ├── INDEX.md
    │   ├── changes/
    │   │   └── archive/
    │   │       └── 2026-10-09-refund-cap/
    │   │           ├── design.md
    │   │           ├── delta.md
    │   │           └── tasks.md
    └── llm/                               # wiki về behavior hiện tại
        ├── AGENTS.md
        ├── INDEX.md
        ├── architecture/
        │   └── overview.md
        └── domains/
            └── payments.md
~~~

Đây là snapshot sau final review: design và tasks đã được tạo trước implementation, code và test đã đổi, delta đã merge vào wiki và folder đã chuyển sang `archive/`. Cây trên giả định host đã expose skills qua plugin nên không có `.agents/skills/`.

Khi còn open, một change nằm trong `docs/agent-devkit/changes/<folder>/`; `document-wiki` merge `delta.md` vào `docs/llm/` trước final review; `review-and-verify` chỉ chuyển folder sang `changes/archive/` và sửa link sau khi review pass. “Code changes” vẫn là các file trong Git diff — ví dụ `src/payments/refund.ts` và `test/payments/refund.test.ts`; `tasks.md`/`delta.md` ghi task và evidence, còn wiki page (`docs/llm/`) chỉ đổi sau khi delta đã verify và merge.

Nếu team cài skills trực tiếp trong project thay vì dùng plugin, `shop-api` có thêm cây này:

~~~text
shop-api/
└── .agents/
    └── skills/
        ├── using-devkit/
        │   └── SKILL.md
        ├── brainstorm-feature/
        │   ├── SKILL.md
        │   └── references/
        └── ...các skill khác, giữ nguyên SKILL.md và references/
~~~

Đây là folder cài skill để agent tìm và handoff giữa các playbook; không phải spec, plan hay wiki của `shop-api`.

### So sánh hai yêu cầu trong cùng project

- Nếu `shop-api` chỉ thêm flag `includeArchived` vào flow hiện có, đó là Bounded request không gắn với change hay plan legacy đang open. Nếu requirement trên wiki cần đổi, agent ghi `delta.md` trong change folder; nếu không có artifact cần ghi, không tạo folder. Sau đó implement và review.
- Nếu thêm subsystem refund hoặc đổi payment boundary, đó là Architectural work. `design.md` và `tasks.md` nằm cùng change folder; `delta.md` chỉ xuất hiện khi requirement wiki cần đổi. Delta được merge và tài liệu được cập nhật trước final review; sau khi review pass, folder chuyển sang `changes/archive/`.
- Nếu có change open liên quan, follow-up sửa đúng folder đó. Plan legacy open vẫn sửa đúng file plan cũ. Sau khi archive hoặc plan legacy complete, việc mới đi lại qua brainstorm-feature.

### Folder chỉ xuất hiện khi có lý do

- `docs/agent-devkit/decisions/`: legacy, chỉ đọc. Quyết định mới vào `decisions.md` của change (tạo và index folder nếu chưa có); material change với `tasks.md` đi qua `plan-feature`.
- `docs/agent-devkit/estimates/`: chỉ khi người dùng yêu cầu estimate cho plan ngoài change folder. Estimate của change nằm cạnh `tasks.md` dưới tên `estimate.md`.
- `docs/agent-devkit/handoffs/`: checkpoint ngoài change folder; work thuộc change dùng `handoff.md` trong folder.
- Các category dưới `docs/llm/` như `domains/`, `workflows/`, `integrations/` hoặc `operations/`: chỉ tạo khi có trang wiki thực sự thuộc category đó. `architecture/overview.md` là baseline map khi workflow wiki cần tạo nó.
- `.agents/skills/`: chỉ có trong project nếu host dùng local Agent Skills folder thay vì expose skills qua plugin.
- `.openez/`: local index data chỉ khi OpenEZ cần thiết và setup được duyệt.

Không tạo folder rỗng để chuẩn bị trước. `INDEX.md` là lối vào cho process artifacts/wiki khi các tài liệu đó được khởi tạo; `FEATURES.md` chỉ cập nhật nếu đã tồn tại. Không tạo `LOG.md` mới hoặc tracking system thứ hai. Hai cây `docs/agent-devkit/` và `docs/llm/` phục vụ hai mục đích riêng; wiki không link sang process artifacts.

## 11. Ví dụ end-to-end cho team

Yêu cầu: “Thêm giới hạn hoàn tiền không vượt quá số tiền đã capture.”

1. using-devkit định tuyến task. read-codebase-context tìm route/caller, service, state và test hiện có.
2. brainstorm-feature xác định đây là thay đổi trong flow payments hiện hữu hay thay contract/subsystem. Nếu Bounded, agent làm design ngắn và chờ duyệt; nếu cần, viết `delta.md`. Nếu Architectural, agent làm design đầy đủ, tạo change folder với `design.md` và `delta.md`.
3. Với Architectural path, plan-feature viết `tasks.md` cạnh `design.md`: nơi kiểm tra amount, cách cập nhật error response, test cho valid/invalid cases, cùng verification. Gate trong `tasks.md` là pending cho tới khi người dùng duyệt chung design và tasks.
4. implement-task chỉ thực hiện task được duyệt; thêm/sửa test và ghi rõ verification.
5. review-and-verify review diff, chạy test bắt buộc, xác nhận giới hạn và error path. Nếu fail, ghi blocker/spec gap, không archive.
6. Implementation tự gọi document-wiki Task updates để merge delta và hoàn tất tài liệu trong scope trước final review. Chỉ khi code, docs và checks pass mới archive; thiếu evidence cho behavior bắt buộc thì chưa complete.
7. Change không có `Execution` field; completion là bước archive. Open legacy plan vẫn dùng `Execution`.

Ví dụ change open còn task chưa xong: yêu cầu mới quay lại sửa đúng folder (`tasks.md`/`delta.md`). Nếu change đã archive, yêu cầu mới được brainstorm-feature phân loại lại; không sửa history.

## 12. Câu hỏi thường gặp và lỗi cần tránh

**“User đã duyệt design, vậy code luôn được chưa?”**

Với Bounded, được: duyệt giải pháp trong chat là đủ. Với Architectural, chỉ khi người dùng đã duyệt chung `design.md` và `tasks.md` (`Status: approved`); một câu "ok" trước khi thấy `tasks.md` chưa tính.

**“Test pass thì change complete chưa?”**

Chưa. Cần mọi task implemented, mọi verification bắt buộc pass và final review archive folder. Plan legacy chỉ complete khi final review của chính plan pass và ghi `Execution: complete`.

**“Requirement có thể lấy từ design chưa implement không?”**

Không. Requirement trong wiki nói behavior đã có evidence từ source/test. Design thuộc future intent.

**“Task Bounded có cần spec/plan không?”**

Thường không. Brainstorm vẫn phải phân loại impact và xin approval theo gate; sau đó implement và review.

**“Tôi muốn thêm task vào change đã archive được không?”**

Không. Change đã archive là lịch sử. Bounded follow-up có thể không cần folder mới; Architectural follow-up tạo change folder mới và link tới artifacts trước trong `## Previous work`. Plan legacy complete cũng giữ nguyên lịch sử.

**“Cứ tạo đủ category folder để chuẩn bị trước được không?”**

Không. Tạo folder khi có nội dung thực để đặt vào; không tạo placeholder.

**“Wiki có cần đổi toàn bộ Business rules sang Requirements cùng lúc không?”**

Không. Legacy page giữ nguyên cho tới khi refresh chính page đó. Khi refresh, không bỏ rule; chuyển rule có evidence thành requirement và phần thiếu evidence thành open question.

**“Nếu thiếu skill tham chiếu thì agent tự áp dụng theo trí nhớ được không?”**

Không. Đọc using-devkit nếu chưa nạp; nếu không tìm thấy thì dừng và báo thiếu.

**“Review pass nhưng còn một behavior không kiểm chứng được?”**

Không báo pass. Ghi cannot verify với evidence/command cụ thể còn thiếu và giữ task/plan open khi verification đó bắt buộc.

## 13. Checklist trước khi kết thúc task

- Đã đọc AGENTS.md, chọn đúng owning skill và theo handoff chưa?
- Mọi approval cần thiết đã có chưa? Spec approval và plan approval đã phân biệt chưa?
- Mỗi code change có test/check phù hợp và output mới đã đọc đầy đủ chưa?
- Diff có thay đổi ngoài scope, thiếu caller/error path hoặc phá protected boundary không?
- Nếu plan còn open, task mới được thêm đúng file; nếu complete, lịch sử có được giữ nguyên không?
- Nếu có wiki và behavior bị ảnh hưởng, tài liệu trong scope đã được agent cập nhật và verify trước completion chưa?
- Wiki requirement có ID, SHALL, scenario, evidence, source paths và prefix registry đúng không?
- Folder/artifact nào cũng có lý do; không tạo placeholder, LOG mới hoặc tracking system thứ hai?
- review-and-verify có result block gọn, có Evidence và Wiki impact, và chỉ hiện Blockers, Spec gaps khi có nội dung chưa?

## 14. Đọc thêm

- [English guide](GUIDE.md)
- [README tiếng Việt](README.vi.md)
- [Routing và plan lifecycle](skills/using-devkit/SKILL.md)
- [Brainstorm và phân loại yêu cầu](skills/brainstorm-feature/SKILL.md)
- [Plan feature](skills/plan-feature/SKILL.md)
- [Implement task](skills/implement-task/SKILL.md)
- [Review và verify](skills/review-and-verify/SKILL.md)
- [Document wiki và requirement checks](skills/document-wiki/SKILL.md)
- [Template/evidence matrix cho wiki](skills/document-wiki/references/evidence-matrix-and-page-template.md)
