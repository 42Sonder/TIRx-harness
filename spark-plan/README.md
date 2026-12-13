# DGX Spark 上手与贡献计划

> 目标：用一台 DGX Spark（GB10 / sm_121a / aarch64 / CUDA 13.x）从零吃透 TIRx Harness，
> 并给项目**新增** DGX Spark 支持能力（不是修已有 bug）。

## 方案调整（相对初版）

1. **先做 Demo，再谈贡献。** 初版把"跑通 evolve 运行"放在前面；调整后，第一周只做一件事：
   用 4 个递进的 demo 把项目的四层结构（TIRx 计算 → 编译器分析 → benchmark 契约 → 运行框架）
   全部走一遍。demo 的验收标准是"能给别人讲清楚每一步的数据流"，而不是"跑出成绩"。
2. **贡献改为新增能力。** 不追已有失败的测试，而是把仓库当前缺失的 DGX Spark 平台支持补齐：
   SM121 的 launch 资源表、tcgen05 能力判定、aarch64/GB10 的文档与任务契约。
   这类 PR 是"加一块新拼图"，和维护者已有路线不冲突，评审成本低。

## 文件索引（按实施顺序）

| 文件 | 内容 | 预计 |
| --- | --- | --- |
| [00-environment.md](00-environment.md) | Spark 环境摸底，产出后面要用的实测数据 | 0.5 天 |
| [01-repo-map.md](01-repo-map.md) | 项目分层地图、阅读顺序、自测问题 | 1 天 |
| [02-demo-cpu.md](02-demo-cpu.md) | Demo A：CPU 三件套（NumSim / Synccheck / Racecheck） | 1 天 |
| [03-demo-gpu.md](03-demo-gpu.md) | Demo B：编译到 sm_121a、上机运行、PTX/SASS 检查 | 1 天 |
| [04-demo-benchmark.md](04-demo-benchmark.md) | Demo C：benchmark 契约与 `solution.py` 接口 | 1–2 天 |
| [05-demo-evolve.md](05-demo-evolve.md) | Demo D：`evolve init` 运行框架全流程 | 1 天 |
| [06-spark-support.md](06-spark-support.md) | 贡献主线：新增 SM121 / DGX Spark 支持 | 2–3 周 |
| [07-contribution-workflow.md](07-contribution-workflow.md) | 提交规范、测试、证据、PR 拆分 | 贯穿 |

## 总验收标准

- [ ] 能在 Spark 上一条命令跑通 CPU 三件套，并解释每个报告的 verdict 含义
- [ ] 能编译一个 TIRx-lite kernel 到 `sm_121a`，在 GB10 上运行并核对外部参考
- [ ] 能说出 `adapter.py`、`run_suite`、`tirx_prepare/tirx_run`、`solution.py` 之间的调用关系
- [ ] 能完整走一次 `evolve init`，解释 worktree / venv / PROMPT / frontier 各自的作用
- [ ] 产出一份 SM121 实测数据表（shared memory、tcgen05 可用性、NVRTC 版本）
- [ ] 至少提交 1 个"新增 Spark 能力"的 PR，带正向控制测试

## 前提

- Spark 上可用的 Linux（aarch64）、CUDA Toolkit（`nvcc`/`ptxas`/`nvrtc`）、Rust ≥ 1.95、Python 3.12/3.13、uv
- 能访问 GitHub 与 PyPI
- 不需要 x86 机器；`deep-gemm` / `flash-kda` 的 B200 专属任务在本机不适用，demo 阶段避开

## 时间表

| 周 | 内容 |
| --- | --- |
| W1 | 00 → 01 → 02 → 03 |
| W2 | 04 → 05，整理"Spark 上不顺的点"清单 |
| W3 | 06 的 Workstream 1（launch limits）实测 + 实现 + 测试 |
| W4 | 06 的 Workstream 2/3（tcgen05 判定、microtest 覆盖） |
| W5 | 06 的 Workstream 4/5（任务契约、文档），提 PR、响应 review |
