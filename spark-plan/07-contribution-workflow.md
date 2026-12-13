# 07 · 提交流程与规范

> 这个仓库的 CI 很轻，但 review 对"证据"和"测试"的要求很重。照这份做，PR 不会被退回。

## 1. 分支与提交

```bash
git remote add upstream https://github.com/mlc-ai/TIRx-harness.git
git fetch upstream
git switch -c spark/sm121-launch-limits upstream/main
```

- 一个 PR 只做一件事。W1 和 W2 不要合并成一个。
- 提交信息用祈使句，照仓库历史风格：
  - `Support SM121 shared-memory launch limits (DGX Spark GB10)`
  - `Declare tcgen05 availability on SM121`
  - `Add a DGX Spark FP16 GEMM workload`
- 不要 force-push 到 `main`；不要在 PR 里混入无关格式化。

## 2. 本地检查（提交前必跑）

```bash
uvx pre-commit@4.7.0 run ruff-check --all-files --show-diff-on-failure
uvx pre-commit@4.7.0 run ruff-format --all-files --show-diff-on-failure
```

Rust 改动：

```bash
cd tools/frontend-rs
cargo fmt --check
cargo clippy --all-targets -- -D warnings
cargo test
```

Python 包重装 + 测试：

```bash
cd tools
python -m pip install --no-deps --no-build-isolation ..
python -m pytest -q -n 8 --dist=worksteal
```

## 3. 测试规则（评审最看重）

### 正向控制

任何"放宽/改道/新增判定"的改动，必须有一个**去掉修复就会失败**的测试。
例如 W1 的 sm_121 边界用例：在改 `SHARED_MEMORY_LIMITS` 之前它应该失败
（因为 arch 不认识被跳过），改完后通过。

### 基线 diff

`tools/tests/CLAUDE.md` 的规则：失败数量无意义，只有与干净 worktree 的
失败集合之差才有意义。做法：

```bash
git worktree add /tmp/tirx-base upstream/main
# 两边串行跑同一条命令，比较排序后的 FAILED/ERROR 节点 id
```

### 性能阈值

如果改动影响性能（launch 检查、registry 查找、transpile 缓存）：

- 先记录 `nproc`、load average、CPU idle；
- 主机忙时不要测；
- 阈值 = 当前实测最大值 + 小噪声余量，并把实测配置写进注释；
- 不要为了让旧测试通过而抬高阈值。

### GPU 测试

- 在 Spark 上跑一次，贴原始输出；
- 说明哪些用例是 skip、为什么 skip；
- 如果是 `incomplete` verdict，按 `docs/development/report-and-fix-bugs.md` 当工具缺陷处理，不要当通过。

## 4. PR 描述模板

```markdown
## What
One paragraph: what capability is added.

## Why
The gap it closes, with file/line references to current behavior.

## Evidence
- Machine: DGX Spark GB10, sm_121a, CUDA 13.x, driver x.y
- Measured: optin=..., oversized=..., SM count=...
- Repro: `python scripts/measure_sm121.py`
- Before: <test name> fails with ...
- After:  <test name> passes; full suite diff empty

## Tests
List new/updated tests and what each proves.

## Limitations
What architectures/modes remain uncovered.
```

## 5. Review 常见关注点（提前准备）

- **数字来源**：每个硬件常量必须能指向一次实际测量，不能写"和 B200 一样"。
- **架构后缀**：`a` / `f` 的语义要分清（`a` 精确匹配，`f` 向前兼容）。
- **不静默跳过**：新增架构必须要么被检查，要么有明确诊断；"返回 None 就跳过"
  正是这次要修的问题，别在别处复制这个模式。
- **文档同步**：改了行为就改 `docs/`；`skills/` 的参考文档也算文档。
- **不要顺手重构**：review 会要求拆 PR。

## 6. Issue 先行（推荐）

W1/W2 涉及硬件事实，建议先开一个 Issue 贴实测数据，让维护者确认方向，再写代码。
Issue 内容就是 PR 模板的 Evidence 部分。

## 7. 周节奏

| 天 | 动作 |
| --- | --- |
| D1 | 实测 + 写 Issue |
| D2–D3 | 实现 + 单测（先让测试红） |
| D4 | 全量测试 + 基线 diff |
| D5 | 提 PR，附证据包 |
| D6+ | 响应 review，按条拆改 |
