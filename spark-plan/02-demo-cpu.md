# 02 · Demo A：CPU 三件套

> 目标：不碰 GPU，用同一个 kernel 走完 NumSim / Synccheck / Racecheck，
> 并故意制造三类缺陷，看每个工具各自的"视力范围"。

## 0. 准备环境

```bash
git clone https://github.com/mlc-ai/TIRx-harness.git
cd TIRx-harness
uv sync --locked
source .venv/bin/activate
python -c "import tvm_tirx, tvm_ffi, tirx_kernels.tirx_lite, tirx_harness; print('OK')"
tirx-harness skills install --dest .claude/skills
```

`uv sync --locked` 走的是 `harness` 组：有 aarch64 的 `torch` wheel，不装
B200 专属的 DeepGEMM/FlashKDA，所以 Spark 上可以成功。

## 1. 基线 kernel

新建 `spark-plan/lab/vector_add.py`，内容照 `docs/components/tools.md`：

```python
import tirx_kernels.tirx_lite as txl

@txl.kernel()
def kernel(
    a: txl.Tensor((32,), "float32"),
    b: txl.Tensor((32,), "float32"),
    out: txl.Tensor((32,), "float32"),
):
    txl.device_entry(launch=txl.cuda.LaunchConfig(grid=1, block=32))
    lane = txl.lane_id()
    x = txl.local_scalar("float32")
    y = txl.local_scalar("float32")
    txl.ptx.ld.global_.f32(x, a.ptr_to([lane]))
    txl.ptx.ld.global_.f32(y, b.ptr_to([lane]))
    txl.ptx.st.global_.f32(out.ptr_to([lane]), x + y)
```

**注意**：这个文件不能写 `from __future__ import annotations`，TIRx-lite 依赖
运行时注解。

## 2. 三件套脚本

`spark-plan/lab/check_all.py`：

```python
import numpy as np
from tirx_harness import numsim, racecheck, synccheck
from vector_add import kernel

a = np.arange(32, dtype=np.float32)
b = np.ones(32, dtype=np.float32)
inputs = {"a": a, "b": b, "out": np.zeros_like(a)}

# 1) 同步协议
synccheck(kernel.func, inputs).require_clean()

# 2) 访存顺序
racecheck(kernel.func, inputs).require_clean()

# 3) 数值
module = numsim.transpile(kernel.func)
result = numsim.Engine().run(module, inputs, outputs=("out",))
np.testing.assert_allclose(result.outputs["out"], a + b, rtol=1e-5, atol=1e-8)
print("CPU trio OK")
```

运行：

```bash
cd spark-plan/lab && python check_all.py
```

第一次会编译 Rust artifact（`numsim.transpile` 缓存），之后很快。

## 3. 故意破坏，观察三种"视力"

按顺序做，每次只改一处，记录报告的 `verdict` 和 `findings`：

| 变体 | 改法 | 预期 |
| --- | --- | --- |
| A1 | 删掉一次 `st.global`（只写 `out[0]`） | 三件套可能都 clean，但 NumSim 与独立参考不一致 |
| A2 | 两个 warp 写同一地址、无同步 | Racecheck 报 write/write 冲突，Synccheck 可能 clean |
| A3 | 引入 `mbarrier` 先使用后初始化 | Synccheck 报初始化顺序问题 |
| A4 | 读越界（`a.ptr_to([lane + 32])`） | Racecheck 报 OOB，NumSim 报错或越界诊断 |
| A5 | 用 `txl.cuda.clock64()` 做分支 | NumSim 给 `deterministic_representative`，提醒不是真实计时 |

重点不是改对，而是**读报告结构**：`.verdict`、`.findings`、`.to_dict()`、
`.require_clean()` 各是什么，`incomplete` 和 `error` 的差别在哪
（`docs/components/tools.md#checker-api` 有定义）。

## 4. 加一个共享内存 + barrier 的 kernel（这是三件套真正的主场）

把 32 元素改成 2 个 CTA × 32 lane，用 `txl.smem_pool().alloc(...)` 做一次
shared 写 → `txl.ptx.bar.sync(txl.uint32(0))` → shared 读（仓库测试里就是这么写的，
见 `tools/tests/analysis_tools/synccheck/test_reported_tool_regressions.py`）。
再跑三件套。

这一步会让你第一次接触 shared 分配、barrier、`cta_id`，为 03 的 `launch_limits` 打基础。
写作时以已安装的 `tirx_kernels/tirx_lite/__init__.py` 和上述测试文件为准，
不要凭记忆补 API。

## 验收

- [ ] `check_all.py` 全绿
- [ ] 完成 A1–A5，能解释每个工具"看见什么、看不见什么"
- [ ] 能说出为什么 Skill 规定"先 checkers，再 NumSim，最后上卡"
