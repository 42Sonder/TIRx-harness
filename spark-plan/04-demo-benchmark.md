# 04 · Demo C：benchmark 契约与 solution.py

> 目标：不看 agent，手动跑一次 `adapter.py`，亲手写一个 `solution.py`，
> 把"候选 → 正确性门 → 计时 → 汇总"这条链走通。
> 这一阶段先不追求 TIRx-lite，重点是理解契约边界。

## 1. 先跑 baseline（不写任何 kernel）

```bash
cd /path/to/TIRx-harness
source .venv/bin/activate
python evolution/benchmark/adapter.py fp16_gemm_floor baseline
```

它会加载 `flashinfer_bench_evolve.tasks.fp16_gemm_floor`，用 `baseline.py` 的
`torch.matmul` 作为参考和计时对象，打印每个 shape 的 `PASS`/`FAIL`、baseline
延迟和聚合行。

**注意**：任务契约写的是 B200 (sm_100)。Spark 上跑通只说明链路通，数字不能与
排行榜比较。真正的 Spark 任务在 06 的 Workstream 4 新建。

只跑最小规模以节省时间：

```bash
BENCH_INCLUDE_OFFICIAL=1 BENCH_MAX_OFFICIAL=1 \
BENCH_WARMUP=2 BENCH_ITERS=5 BENCH_TRIALS=1 \
python evolution/benchmark/adapter.py fp16_gemm_floor baseline
```

## 2. 读调用链（边跑边对照）

```text
adapter.py::run_version
  ├─ import_benchmark("fp16_gemm_floor")
  ├─ bench.default_config()          # warmup/iters/trials/shape_mode
  ├─ select_workloads(bench, config) # all / max / pinned
  ├─ version == "baseline" ? bench.run_suite(config)
  └─ 否则 load_solution(...) → bench.run_suite(
         candidate_fn=bench.tirx_run,
         candidate_prepare_fn=lambda *a: bench.tirx_prepare(solution, *a))
```

`benchmark_common.run_benchmark` 负责：

1. `make_inputs(entry, device)`；
2. baseline / 候选的 prepare（不计时）；
3. 正确性门（`atol/rtol/required_matched_ratio`，多轮 + input dependence）；
4. 计时（warmup / iters / trials）；
5. 每行结果与聚合 speedup。

`definition.json` 的 `reference` 字段提供数值参考。**注意**：不同任务的参考来源不同。
`fp16_gemm_floor` 的 reference 直接 import `baseline.run`（参考就是 cuBLAS），
而 `kda_forward`、`msa_decode`、`moe` 等在 `definition.json` 里内联了一份独立实现。
读任务时先确认属于哪一种，这决定正确性门到底在跟谁比。

## 3. 写一个最小 solution.py（先验证契约，不追求实现）

adapter 的候选路径固定为 `<workload_dir>/<version>/solution.py`：

```bash
mkdir -p candidates/fp16_gemm_floor/v1
```

`candidates/fp16_gemm_floor/v1/solution.py`：

```python
"""Contract probe: reuse the task baseline to prove the plumbing.

This is NOT a valid submission for the task contract (it calls torch.matmul);
it exists to verify setup/run/bindings before writing a real TIRx-lite kernel.
"""
import torch


def setup(data, M, N, K):
    a, b, d = data["A"], data["B"], data["D"]

    def run():
        torch.matmul(a, b.T, out=d)

    return run
```

接口约定（来自 `fp16_gemm_floor/benchmark.py` 的 `tirx_prepare` / `tirx_run`）：

| 项 | 含义 |
| --- | --- |
| `data` | 含 `A`、`B` 和**预分配**的 `D` |
| `setup(...)` | 在计时之外编译/分配，可做一次 warmup |
| 返回值 | 无参 callable，只负责计算并写 `D` |
| 计时区间 | 只覆盖这个 callable；`run()` 后直接读 `data["D"]` |

## 4. 打分

```bash
BENCH_INCLUDE_OFFICIAL=1 BENCH_MAX_OFFICIAL=1 BENCH_TRIALS=1 \
python evolution/benchmark/adapter.py fp16_gemm_floor v1
```

预期：`PASS`，speedup ≈ 1.0（理论上略低于 1，因为多了一层 Python 调用）。
这一步证明你理解的是"候选被怎么加载、怎么计时、怎么判对"。

## 5. 验证正确性门是真的

把 `run()` 改成只写一半、或给 `DATABASE` 常量加一点偏移，重跑，确认 `FAIL`。
再观察 `run_benchmark` 的多轮 run 与 input-dependence 检查是否能抓住
"只对固定输入正确"的候选。

## 6. 过渡到 TIRx-lite（可选，留给 03 之后）

把 `run()` 换成一个 `txl.kernel()` 的编译结果。最小可信模板是文档里的 `zero.py`
（`docs/components/TIRx-lite.md`）：

```python
import tirx_kernels.tirx_lite as txl

@txl.kernel()
def zero(out: txl.Tensor((32,), "float32")):
    txl.device_entry(launch=txl.cuda.LaunchConfig(grid=1, block=32))
    txl.ptx.st.global_.f32(out.ptr_to([txl.lane_id()]), txl.float32(0))
```

真实 GEMM 请先读 `tirx-kernels` 的 `tirx_kernels/gemm/fp16_bf16_gemm.py`，
并按 06 的 Workstream 4 建立 Spark 任务。**不要**凭记忆写 `txl` 语法：
API 以安装版本的 `tirx_kernels/tirx_lite/` 为准。

## 验收

- [ ] baseline 跑通，能解释聚合 speedup 的算法
- [ ] 契约探针 `solution.py` 能 PASS
- [ ] 故意改错后能 FAIL
- [ ] 能画出 `adapter → run_suite → run_benchmark → tirx_prepare/tirx_run` 的调用图
- [ ] 能说出该任务的 reference 是"复用 baseline"还是"独立实现"，以及与候选的关系
