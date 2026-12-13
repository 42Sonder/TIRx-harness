# 01 · 项目分层地图与阅读顺序

> 产出：能在不看代码的情况下画出"kernel → 编译 → 检查 → 打分 → 运行"的数据流。

## 四层结构

```text
┌─ TIRx 基础（外部依赖）─────────────────────────────────────┐
│ apache-tvm-tirx 提供 IR、lowering、CUDA codegen            │
│ tirx-kernels 提供 TIRx-lite（txl）与 canonical kernels     │
└────────────────────────────────────────────────────────────┘
            │ kernel.func (TIRx PrimFunc)
            ▼
┌─ tools/：编译器分析（本仓库的核心 Python 包）──────────────┐
│ tools/src/tirx_harness/                                    │
│   numsim/           CPU 数值模拟（Rust engine + Python API）│
│   numsim/checkers  synccheck / racecheck 入口              │
│   dump_kernel.py   CUDA/PTX/SASS 抽取                      │
│ tools/frontend-rs/ TIRx → NumSim artifact 的 Rust 前端     │
└────────────────────────────────────────────────────────────┘
            │
            ▼
┌─ skills/：给 agent 的操作手册（不是运行时代码）────────────┐
│ tirx-wiki          查 API / canonical kernel / 参考        │
│ tirx-debug-kernel  先跑检查器，再 NumSim，最后上卡         │
│ tirx-profile-kernel NCU / IKET / SASS 分析                  │
└────────────────────────────────────────────────────────────┘
            │
            ▼
┌─ evolution/：运行框架（evolve 命令）──────────────────────┐
│ cli.py             evolve init，准备工作区                 │
│ preparation/       worktree / venv / 沙箱 / guard          │
│ prompts/           PROMPT.md 模板与规则                    │
│ benchmark/         adapter.py + flashinfer_bench_evolve    │
│ tasks/             任务契约 YAML                           │
│ toolsets/          装哪些 skill、禁哪些路径                │
│ remote/            kcoral 远程执行适配器                   │
└────────────────────────────────────────────────────────────┘
```

## 阅读顺序（每层配一个自测问题）

### A. 分析层（先读，后面 demo 全在这层）

1. `tools/README.md`、`tools/CLAUDE.md`
2. `docs/components/tools.md`（三个工具的是什么/为什么/怎么用）
3. `tools/src/tirx_harness/__init__.py`、`numsim/api.py`、`numsim/checkers.py`
4. `tools/frontend-rs/src/registry.rs`（op 清单入口）
5. `tools/frontend-rs/src/analyze/cuda_arch.rs`、`launch_limits.rs`（06 要改的地方）

自测：
- NumSim 和 Synccheck 的输入都是 `(PrimFunc, inputs)`，为什么一个能查数值、另两个只能查协议？
- `backend_config["cuda"]["arch"]` 是在哪一层被读取的？影响哪些检查？

### B. 语言层

1. `docs/components/TIRx-lite.md`
2. `tirx-kernels` 里的 `fp16_bf16_gemm.py`、`rmsnorm.py`（安装后从 site-packages 读）
3. `skills/tirx-wiki/optimization/playbook.md`

自测：`txl.kernel` 和 `txl.device_entry` 各负责什么？为什么 kernel 文件里不能开
`from __future__ import annotations`？

### C. 打分层

1. `evolution/benchmark/adapter.py`（`PACKAGED`、`workload_key`、`load_solution`、`run_version`）
2. `evolution/benchmark/flashinfer_bench_evolve/benchmark_common.py`（`run_benchmark`、`run_suite` 的调用约定）
3. `.../tasks/fp16_gemm_floor/benchmark.py`（`tirx_prepare` / `tirx_run`）
4. `.../tasks/fp16_gemm_floor/definition.json`（reference 为什么要独立）

自测：候选 `solution.py` 的 `setup(data, M, N, K)` 返回值是什么？计时区间覆盖了哪些语句？

### D. 运行层

1. `evolution/README.md`、`docs/optimization-runs.md`
2. `evolution/cli.py`（`setup()` 全流程）
3. `evolution/preparation/{sandbox,worktree,environment,guards}.py`
4. `evolution/prompts/PROMPT.md`、`evolution/toolsets/kda_flow.yaml`
5. `evolution/tasks/README.md`（任务 YAML 的字段与 leak ban 规则）

自测：`evolve init` 为什么要求先 commit？worktree 里的 `.venv` 是怎么来的？
`banned_paths` 是"删除"还是"拒绝访问"，还是两者都有？

## 建议的笔记模板

每读完一层，写一条：

```text
层：分析层
输入：PrimFunc + 具体输入
输出：NumSimResult / SyncCheckReport / RaceCheckReport
谁调用它：agent（通过 skill）、pytest、benchmark
我不理解的点：...
```

## 验收

- [ ] 能默写出上面四个框的边界和箭头方向
- [ ] 能说出 `evolution/tasks/*.yaml` 和 `evolution/benchmark/.../tasks/*` 的分工
- [ ] 能指出 `launch_limits.rs` 在整条链路的哪个位置起作用
