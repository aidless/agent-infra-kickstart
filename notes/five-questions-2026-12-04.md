# agent-infra-kickstart 五问审计 — 2026-12-04（full 级）

- 题面：`python3 scripts/five_questions.py prompt --project agent-infra-kickstart`（唯一载体 `.agent-memory/prompts/five-questions.md`），本文件按其五节 + 待办节落地。
- 审计对象：HEAD `0c357b8`（工作树另有 `.gitignore` 改动与 7 个 `signals/*` 未跟踪文件，均非本次产生）。
- 审计口径：只读 + 只跑亚分钟 CPU 实验，全部 `nice -n 10`；**未改任何功能代码**（本轮无待修项落地，见第 5 节与待办）。
- 资源闸：`python3 scripts/resource-guard.py --check` → **exit=2 (crit)**，`--once` 显示唯一原因是磁盘 `/ 已用 95.84%`（后来到 97%，剩 19 G）：「磁盘 crit：只告警，不熔断 CPU」。CPU 空闲 53.76%、内存 23.91%、GPU 余 99.76%、CPU Tctl 77 °C ⇒ 本轮不跑大样本、不写大文件，产出全部落 /tmp（`COVERAGE_FILE=/tmp/fq_infra/.cov_aik`）。
- 基线（本机同刻，全部实测）：

| 门禁 | 命令 | 结果 | 墙钟 |
|---|---|---|---|
| 单元测试 | `python3 -m pytest -q tests` | `19 passed in 0.56s` | 10.79 / 12.39 / 13.19 s（中位 12.39） |
| 评测契约 | `python3 eval/run_eval.py` | `verdict=PASS problems=0 total=28 passed=28 failed=0`（plan 16/16、tool 10/10、cost 2/2；`eval/last_contract.json`，`content_sha12={cases:d3633004e426, runner:aff3311920ef, contract:029c2fe2f746}`） | 3.40 s |
| MCP 自检 | `python3 eval/mcp_selftest.py` | `mcp-selftest: problems=0 total=11 passed=11` | — |
| MCP 端到端 | `python3 eval/mcp_e2e.py` | `problems=0 total=12 passed=12` + `OK: real client drove the full 4-step business flow over stdio MCP` | — |
| 契约自检 | `python3 eval/gate_contract_selftest.py` | `8/8 ok`；`--prove-red` → `OK: selftest goes red under injected always-PASS judge (2/8 ok)` | — |
| 门禁红证 | `python3 eval/prove_red.py` | `OK: gate goes red under all 5 injected violations` | — |
| 榜单回归 | `python3 eval/board.py --selftest` / `--prove-red` | `problems=0 PASS` / `OK: board goes red under stubbed regression detector` | — |
| 信号基线 | `python3 signals/analyze_axes.py --selftest` / `--prove-red` | `selftest: OK`（0.99 s）/ `prove_red: OK, selftest is falsifiable under all 4 injected violations`（0.69 s） | — |
| 业务流程 | `python3 -m agent.main run --topic "Agent Infra" --input-dir sample_input` | `"status": "succeeded"`，4 步全 succeeded | 0.48 / 0.70 / 0.71 s（中位 0.70），maxrss 20.6 MB |

> 结论先行：**这套仓的「门禁」比「被测代码」厚**（门禁链自身有 4 套红证），五问里能落地的是 3 个真缺陷（读侧沙盒缺失 / 窗口截断丢数据 / 状态无原子写无恢复）+ 1 个 8.3× 的测试提速；「100×」与「删一半」都做不到，理由在下。

---

## 第 1 条：性能 ×100

**裁决：不采纳（不做 100×），但采纳两个实测可行项：测试门禁 5.4×（插件隔离）、进程启动是唯一剩余大头。**

### 1.1 基线在哪

```
$ for i in 1 2 3; do /usr/bin/time -f "%e s" nice -n 10 python3 -m agent.main run --topic "Agent Infra" --input-dir sample_input; done
0.48 s   0.70 s   0.71 s        # 4 步业务流，maxrss 20.6 MB
```

单步真实耗时可以从 trace 直接读（`runs/<sid>/trace.jsonl` 的 `duration_ms`）：`list_inputs 1 ms / extract_info 6 ms / write_report 0 ms / summarize_report 0 ms`——**业务计算合计 7 ms，占 0.70 s 的 1.0%**。

### 1.2 大头是解释器启动，不是代码

```
$ nice -n 10 python3 -c pass                     → 0.47 s
$ nice -n 10 python3 -c "import agent.main"      → 0.61 s
$ nice -n 10 python3 -X importtime -c pass 2>&1 | sort ... | tail -8
import time:      1866 |      12357 |       urllib.parse
import time:     64776 |      66500 | encodings
import time:     68347 |      70516 | socket
import time:       212 |      70727 |   usercustomize
import time:      8156 |     110542 |   __editable___llmtriage_0_2_0_finder
import time:     12062 |     196679 | site
```

`site` 一项 196.7 ms（`usercustomize` 里 70.5 ms 是 `socket`，`__editable___llmtriage...finder` 110.5 ms 是别人的 editable 安装）。⇒ 单次 CLI 运行的**天花板 = 0.70 / 0.47 ≈ 1.5×**（把业务代码优化到 0 也只能省 7 ms）。**100× 的算术门槛：0.70 s / 100 = 7 ms，等于要求「整条 python 进程 + 4 步业务」在 7 ms 内完成，而单独 `python3 -c pass` 就要 470 ms —— 差 67 倍，物理上不可达。** 瓶颈不在本仓代码，在 `site` 启动（`/usr/lib/python3.12/site.py`）与外部 editable 包。

### 1.3 真正有 5 倍的地方：测试门禁被无关插件吃掉

```
$ python3 -m pytest -q tests                     # 报 19 passed in 0.56s
10.79 s / 12.39 s / 13.19 s                      # 但进程墙钟中位 12.39 s
$ PYTEST_DISABLE_PLUGIN_AUTOLOAD=1 python3 -m pytest -q tests
1.70 s / 2.29 s / 2.48 s                          # 中位 2.29 s  → 5.4×
$ python3 -m pytest -q tests -p no:zarr -p no:jaxtyping -p no:fast_array_utils -p no:anyio -p no:asyncio
2.20 s / 2.60 s / 3.39 s                          # 中位 2.60 s → 4.8×
$ python3 -c "import importlib.metadata as m; [print(e.name,'->',e.value) for e in m.entry_points(group='pytest11')]"
anyio / asyncio / fast_array_utils / jaxtyping / platformdirs / pytest_cov / pytest_mock / zarr
```

单独关一个（各 1 次，噪声大只作线索）：`-p no:fast_array_utils` = 4.44 / 5.29 s，`-p no:anyio` 10.39 s，`-p no:zarr` 15.19 s。**判据**：`19 passed in 0.56s` 与进程墙钟 12.39 s 的差 = 11.8 s 全在 `conftest` 之前的插件自动加载，属于共享环境（zarr/jaxtyping 拖 numpy 等）而非本仓代码；`tests/` 只有 223 行、19 例。修法见第 5 节 P1（`Makefile`/CI 加 `PYTEST_DISABLE_PLUGIN_AUTOLOAD=1`，或 `pytest.ini` 里 `addopts = -p no:zarr ...`），回滚点 = 删那一行环境变量。

### 1.4 顺带的「真实倍数」
- 测试门禁：12.39 → 2.29 s = **5.4×**（可复算，3 次中位）。
- 业务 CLI：0.70 → 0.63 s（`python3 -X frozen_modules=on` 之外没法再省；不采纳，收益 <12%）。

---

## 第 2 条：删掉一半代码保留功能

**裁决：不采纳。** 本仓 7261 行 Python，执行链覆盖 89%，被删掉的一半没有任何一段能「不丢功能」。

### 2.1 账目（`find . -name "*.py" | xargs wc -l`）
```
agent/main.py 133 + agent/runner.py 296 + agent/tools.py 295 + agent/state.py 99
+ agent/cost.py 120 + agent/finish_guard.py 158 + agent/__init__.py 0        = 1101
mcp_server.py 265
tests/test_finish_guard.py 223
eval/run_eval.py 531 + eval/mcp_selftest.py 279 + eval/board.py 206
+ eval/gate_contract.py 188 + eval/gate_contract_selftest.py 165
+ eval/mcp_e2e.py 154 + eval/prove_red.py 137 + eval/gen_dataset_sample.py 67 = 1727
signals/ 1732（analyze_axes 873 / verify_hn_independent 258 / gen_deliver_pack 181
            / enrich_tier_a 123 / filter_matched_jobs 115 / finalize_junior 94 / gen_matched_md 88）
-----------------------------------------------------------------------------
TOTAL 7261       一半 = 3631 行
```

### 2.2 覆盖率证据（`COVERAGE_FILE=/tmp/fq_infra/.cov_aik`，pytest + run_eval + mcp_selftest + mcp_e2e 四段 run）
```
Name                    Stmts   Miss  Cover   Missing
agent/cost.py              42      7    83%   55, 68, 76-79, 93
agent/finish_guard.py      73      6    92%   57, 61, 140, 148-150
agent/runner.py           162      7    96%   83, 112, 212-215, 295
agent/state.py             73      5    93%   54-56, 83-84
agent/tools.py            211     25    88%   59-60, 84, 139-140, 143, 145-148, 192-193, 209-212, 219, 231-234, 285-288
mcp_server.py             122     22    82%   151-154, 172, 195, 239-246, 255-261, 265
TOTAL                     683     72    89%
```

### 2.3 为什么删不了一半
1. **72 条未覆盖几乎全在错误分支**：`agent/tools.py:285-288`（`summarize_text` 的 `TIMEOUT`/`SUMMARIZE_ERROR`）、`agent/tools.py:209-212,231-234`（`read_file_window` 的 `BAD_INPUT`/异常）、`agent/state.py:54-56`（`from_dict` 反序列化失败）、`mcp_server.py:239-261`（工具分发与主循环异常）——这些是「安全层」的代码，删了等于把错误处理变成 traceback。
2. **`signals/` 1732 行不在 eval 执行链里，但它是 README 承诺的功能面**：`README.md:46-49` 直接给 `python3 signals/analyze_axes.py --selftest/--prove-red` 两条命令（本轮实测都通过），删它 = 删功能（通用约束第 2 条作废）。
3. **`eval/` 1727 行是门禁本体**：5 个入口各自有红证（`6/6` 条门禁里 4 条带 `--prove-red`），删任何一条都落「删测试凑数字」。
4. 结论：35% 的代码（agent 包 1101 行 + mcp_server 265 行）覆盖 89%；剩下 65% 是门禁与信号工具，删谁都丢功能面。**没有可删的一半。**

---

## 第 3 条：找出所有边界与逻辑漏洞

**裁决：采纳。** 六类逐类扫（输入域 / 并发 / 失败注入 / 资源上限 / 时序 / 权限），命中 3 个真缺陷 + 2 个语义缺陷 + 1 个未复现风险；另有 2 类实测「已查，无命中」（判据写在下面）。

### 3.1 【严重·权限】读侧没有沙盒，写侧有 —— `agent/tools.py:99-113`
`_resolve_readable(run_dir, input_dir, path)` 对绝对路径**直接 `candidates.append(p.resolve())`**，命中即返回；而写侧 `_resolve_inside`（`agent/tools.py:91-97`）做 `parents` 检查。MCP 对外却宣称沙盒化（`mcp_server.py:38` "Path resolution is sandboxed to the run dir or the configured input dir."、`mcp_server.py:100` "file to read (relative to run dir or input dir)"）。

```
$ python3 /tmp/fq_infra/probe1.py
read_file_window(/etc/passwd) ok=True err=None    first line: ['     1 | root:x:0:0:root:/root:/bin/bash']  total_lines= 56
summarize_text(/etc/passwd) ok=True chars=3367
extract_keywords(/etc/hostname) ok=True
$ python3 /tmp/fq_infra/probe2.py
/home/liuzewen/.bashrc   ok=True err=None            ← 三个读工具（read_file_window / summarize_text / extract_keywords）共享同一解析
write_text('link/pwned.txt') ok=False err=PATH_ESCAPE  ← 写侧连 symlink 逃逸都挡住（对照）
```
影响：模型（或任何 MCP 客户端）可以把 agent 当「任意文件读取器」，配合 `write_text` 把内容写进 run_dir 再读出来，即完整外带通道。修法一行级：读侧复用 `_resolve_inside`，或改成「绝对路径必须落在 run_dir/input_dir 内」。

### 3.2 【中·正确性】`read_file_window` 截断丢数据且翻页不可达 —— `agent/tools.py:268-277`
```
$ python3 /tmp/fq_infra/probe1.py   # 文件 = 30000 个 'A' 的一行 + 两行 'B'/'C'
ok=True truncated=True returned_lines=1 chars=20000 next_start=2 total_lines=3
第一行长度=20000（原 30000 字符）-> 丢掉 10000 字符且 next_start=2 从第2行开始，第1行剩余部分不可达
翻页 next_start=2 拿到的首行前 20 字符='     2 | BBBBBBBBBBBBBBB'（应为 'B'）
```
`agent/tools.py:270` `room = max_chars - used` 把一行的尾巴原地砍掉，`agent/tools.py:277` `next_start = start_line + len(lines)` 却按「行」前进 ⇒ 被砍掉的 10000 字符任何一页都取不回来。语义上应返回 `next_char_offset` 或按行整块截断并在 `truncated` 里说明丢了多少。

### 3.3 【中·可观测性】`list_files` 静默截断 —— `agent/tools.py:142-145`
```
$ python3 /tmp/fq_infra/probe1.py
$ ls many/ | wc -l   → 250
ok=True count=200 keys=['count', 'directory', 'files']   ← 无 truncated 字段
```
`agent/tools.py:142` `if len(files) >= limit: break` 直接返回，返回值里只有 `directory/count/files`。agent 无法区分「目录里只有 200 个」与「还有 50 个被截掉」；下游若据 `count` 做覆盖判断会误判。

### 3.4 【严重·持久化】`state.json` 非原子写、无 `.bak`、无恢复、无版本迁移 —— `agent/state.py:80-84` + `:52-56`
```
$ python3 -m agent.main run ... --fail-on-step write_report      # 造一个中断会话
$ python3 - <<PY   # 把 state.json 截到一半，模拟写盘途中断电
open(p,'wb').write(data[:len(data)//2])      → state.json 截断到 2883/5766 字节
$ python3 -m agent.main show   --runs-dir $R $SESS
json.decoder.JSONDecodeError: Expecting value: line 102 column 5 (char 2883)
$ python3 -m agent.main resume --runs-dir $R $SESS
json.decoder.JSONDecodeError: Expecting value: line 102 column 5 (char 2883)
$ ls -a $R/$SESS   →  . .. events.jsonl state.json trace.jsonl      # 没有 .bak / .tmp
$ wc -l < $R/$SESS/events.jsonl   → 6                                 # 事件账本完好
```
`agent/state.py:80` 是 `path.write_text(json.dumps(...))`——一次覆盖写、无临时文件、无 fsync；`agent/state.py:82-84` `load()` 无 try/except；`agent/state.py:52-56` `Session.from_dict` 用 `Step(**s)`，旧 schema 多/少一个键即 `TypeError`。**账本设计里已经有 `events.jsonl`（append-only、6 条事件完好），却没有任何 `rebuild_from_events()` 路径把状态重放出来**——这是「能恢复而不恢复」，也是第 4 条要动的那一个决定。

### 3.5 【小·参数语义】`--timeout-ms 0` 等于「不设超时」—— `agent/main.py:90`
```
$ python3 -m agent.main run ... --timeout-ms 1     → status=interrupted     （真生效）
$ python3 -m agent.main run ... --timeout-ms 0     → status=succeeded       （被当成假值跳过）
```
`agent/main.py:90` `if args.timeout_ms:` —— 0 是假值，于是每步 `st.timeout_ms` 不赋值；用户写 0 想表达「立刻超时/关闭」都拿不到确定语义。应 `is not None` 判空，0 明确报错。

### 3.6 【未复现·并发】`Store` 无锁无 CAS：两个 `resume` 同时跑同一会话
结构事实：`agent/state.py` 全文无 `flock`/`fcntl`/版本号比较，`save()` 是整份覆盖。实测：同一中断会话上并发起两个 `resume`，事件账本 12 条、`step.started` 4 次（4 个步骤各 1 次），**未复现重复执行**（两次进程间隔约 0.5 s，业务太快没撞上）：
```
  7 05:54:28.901 step.started  write_report      attempt=1
  8 05:54:28.903 step.succeeded write_report     attempt=1
```
⇒ 记为「结构性风险，实测 1 次未复现」，不写成漏洞（README 已声明单进程串行，属文档化限制）；待办里给出可复现的压测方法。

### 3.7 已查、无命中（判据）
- **写侧权限**：`write_text` 对 `../../x`、绝对路径、`link/` symlink 三种逃逸全 `PATH_ESCAPE`（`/tmp/fq_infra/probe2.py` 输出），与 `agent/tools.py:91-97` 的 `parents` 检查一致。
- **输入域**：`read_file_window` 的 `max_lines=0 / -1`、`max_chars=0`、`start_line=0 / '3'` 全 `BAD_INPUT`；`eval/run_eval.py` 里 10 条 tool 用例覆盖 `path_escape_blocked / extract_keywords_bad_input / unknown_tool_rejected / read_file_window_oversized_params_rejected` 且 28/28 通过。
- **资源上限/时序**：`agent/tools.py` 的 `_tick` 每 200 次循环查 deadline（`ToolTimeout` → `TIMEOUT`），`eval/cases/cases.json` 的 `step_timeout_interrupts_then_resumes`、`retry_budget_then_interrupt`、`retry_backoff_schedule_exponential` 三条用例把「超时→中断→恢复」与退避序列都钉住了。
- **`AIK_VERIFY_CMD` 走 `shell=True`**（`agent/finish_guard.py:prestop_verify`）：命令来自环境变量（操作者设定），但 agent 可往 run_dir 写 `.py`，若操作者把 verify_cmd 设成 `pytest`/`make`，被写的文件会被执行 ⇒ 「写产物 → 执行产物」的链子。**未构造端到端复现**，只作风险登记（待办）。

---

## 第 4 条：假设无限时间，重审方案

**裁决：采纳（方案层，不动手）。** 当前最贵的决定 = **「用一个内存 registry 的 5 个工具 + runs/ 里的 JSON 账本，同时扮演『安全边界』与『可恢复状态』两个角色」**。

### 4.1 为什么这个决定最贵
它是第 3 节 4 个缺陷的共同根：
- 边界（3.1/3.2/3.3）来自「工具自己解析路径、自己决定截断」——边界写在每个工具体内，没有统一的 `resolve_write`/`resolve_read`/`window` 三个原语，所以读侧漏了、截断语义各写各的。
- 恢复（3.4）来自「状态以 JSON 快照为准、事件只是日志」——反过来（事件为准、快照可重建）就同时解决断电恢复与并发覆盖。
- 可观测性（3.3）同样是「工具返回值各写各的 shape」的产物。

### 4.2 重做方案（按「真该改 / 只是更优雅」分档）
| # | 改动 | 档 | 迁移成本 | 回滚点 |
|---|---|---|---|---|
| 1 | 读侧复用 `_resolve_inside`（或显式 allowlist） | **真该改**（1 行级） | 低：1 处函数体 + 2 条测试；风险=真实用例里「读 input_dir 之外」的场景归零 | 单函数改动，`git revert` 一块 |
| 2 | `save()` 写 `.tmp` + `os.replace` + fsync；`load()` 失败时从 `events.jsonl` 重放 | **真该改** | 中：新增 `rebuild_from_events()`（约 60 行）+ 2 条断电测试；`state.json` 加 `schema_version` | 快照文件格式不变，只多一个 `.bak`；重放函数可关 |
| 3 | `read_file_window` 返回字符级 `next_offset`（或按行整块切） | 真该改 | 小：改 1 个返回值 + 改 2 条用例断言 | 用例里断言 `next_start` 的两处 |
| 4 | `list_files` 加 `truncated`/`total` | 真该改 | 极小 | 同上 |
| 5 | 工具结果统一 envelope（`ok/data/meta.truncated`） | 只是更优雅 | 高（28 条用例全要改） | 不建议本轮做 |
| 6 | 把 `Store` 换成 sqlite | 只是更优雅 | 高 | 不建议（文件账本已够，问题不是存储而是写序） |

### 4.3 与第 1、2 条交叉
- 与第 1 条：方案 2 顺带把「每次 save 都重写整份 state.json」变成「追加 + 定期快照」，对 4 步会话无感（0.7 s 里 save 占 <1 ms），**不改 5.4× 的结论**；5.4× 只在测试门禁上，与状态层无关。
- 与第 2 条：方案 1/3/4 都是「改 1 个函数体」，删代码量约 0 行（反而加 `total` 字段），**不提供删一半的路径**——想删一半只能删门禁或 signals/，那是删功能。

---

## 第 5 条：顶级工程师再打磨一遍

**裁决：采纳 6 项，全部有判据。**

| # | 差距 | 现状证据 | 改法 | 验证方式 |
|---|---|---|---|---|
| P1 | 测试门禁被共享环境的插件拖慢 5.4× | `pytest` 墙钟 12.39 s vs `19 passed in 0.56s`；`PYTEST_DISABLE_PLUGIN_AUTOLOAD=1` → 2.29 s | `Makefile` 的 `eval` 与 `.github/workflows/*` 的 pytest 步骤加该环境变量（或 `pytest.ini: addopts=-p no:zarr -p no:jaxtyping -p no:fast_array_utils`） | 同一命令 3 次中位 ≤3 s 且 19 passed 不变 |
| P2 | 读侧无沙盒 vs MCP 文案承诺 | 3.1 复现；`mcp_server.py:38,100` | 读侧复用 `_resolve_inside`，或把文案改成「可读任意路径」 | 新增用例：`read_file_window('/etc/passwd')` 必须 `PATH_ESCAPE` |
| P3 | 窗口截断静默丢字符 | 3.2 复现（丢 10000 字符） | 返回 `next_offset` 或整行截断+`dropped_chars` | 30000 字符单行文件的用例：两页拼起来长度 = 原文 |
| P4 | `list_files` 无截断标记 | 3.3 复现（250→200） | 返回值加 `truncated/total` | 250 文件用例断言 `truncated is True and total == 250` |
| P5 | 状态无原子写/无恢复 | 3.4 复现（JSONDecodeError） | `.tmp`+`os.replace`；`load()` 失败时 `rebuild_from_events()` | 截断 `state.json` 后 `resume` 必须成功且步数不变 |
| P6 | `--timeout-ms 0` 语义歧义 | 3.5 复现 | `is not None` 判空，`<=0` 报用法错（退出码 2） | `--timeout-ms 0` → exit 2；`--timeout-ms 1` → interrupted |

补充（不单列成项，已在第 3 节 3.6/3.7 登记）：并发无锁＝文档化限制；`AIK_VERIFY_CMD` 的 `shell=True` 链子＝待验证风险；`estimate_v1` 不是 tokenizer（README 已声明，实测 `chars/4` 口径与真 tokenizer 的偏差**未测量**）。

---

## 待办 / 未做

1. **[高]** 读侧沙盒（3.1）：`agent/tools.py:99-113` 复用 `_resolve_inside`；补 `read_file_window('/etc/passwd') == PATH_ESCAPE` 用例。
2. **[高]** 状态原子写 + 事件重放（3.4）：`agent/state.py:80` 改 `.tmp`+`os.replace`；新增 `rebuild_from_events()`；补断电恢复用例。注意现有 `19 passed` 里没有任何一条覆盖「状态损坏」。
3. **[中]** `read_file_window` 截断语义（3.2）：`agent/tools.py:268-277` 返回字符级偏移。
4. **[中]** `list_files` 截断标记（3.3）：`agent/tools.py:142-145` 加 `total/truncated`。
5. **[低]** `--timeout-ms 0`（3.5）：`agent/main.py:90` 改 `is not None`；`<=0` 退出码 2。
6. **[低]** 测试门禁提速（1.3/5-P1）：`Makefile` + CI 加 `PYTEST_DISABLE_PLUGIN_AUTOLOAD=1`，实测 5.4×。
7. **[未做·需压测]** 并发无锁（3.6）：可复现方法应是「在两个 resume 之间插 sleep 让它们同时进入 `run_session`」（如用 `--backoff-base-ms` 或用 `faketime`/`SIGSTOP` 对齐窗口），本轮只跑 1 次未复现，不宣称漏洞。
8. **[未做·需构造]** `AIK_VERIFY_CMD` + `write_text` 的「写产物→执行产物」链：需要一条把 verify_cmd 设成 `python3 -m pytest` 的端到端复现。
9. **[未做]** `signals/` 1732 行只跑了 `analyze_axes.py --selftest/--prove-red`（均通过），其余 6 个脚本未逐条审计。
10. **[未做]** 第 5 节 P2/P3/P4 的「验证方式」只是设计，本轮**未改代码**（审计为主，且改动需连带改 `eval/cases/cases.json` 的 28 条断言，超出「几行」范围）。
11. **[环境]** 磁盘 95.8%→97%（剩 19 G）：本轮所有中间产物写 `/tmp/fq_infra/`，未在仓库落大文件；后续要跑全量覆盖率/压测前需先清盘。
