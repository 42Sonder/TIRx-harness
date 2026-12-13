# 03 · Demo B：编译到 sm_121a 并在 GB10 上运行

> 目标：打通"TIRx-lite → CUDA → GB10 执行 → 结果核对"这条最窄的 GPU 链路。
> 这一步会暴露所有架构层面的问题，06 的贡献方向由此确定。

## 1. 编译

```python
# spark-plan/lab/compile_gpu.py
import tvm_tirx
from tvm_tirx.target import Target
from vector_add import kernel

target = Target({"kind": "cuda", "arch": "sm_121a"})
compiled = kernel.compile(target=target)
print(type(compiled))
```

依次尝试三个 arch 字符串，记录哪个能过：

1. `sm_121a`（`device_arch()` 在 sm_121 上生成的就是这个）
2. `sm_121f`
3. `sm_120a` / `sm_100a`（用于判断失败是"架构不认识"还是"工具链不够新"）

失败时保留完整报错。判断归属：

| 现象 | 归属 |
| --- | --- |
| `ptxas` 说 unsupported gpu architecture | CUDA Toolkit 版本问题（升级 Toolkit） |
| TIRx 说 unknown/unsupported arch | `apache-tvm-tirx` 上游，记录 issue |
| codegen 成功但 cubin 加载失败 | driver/arch 匹配问题，记录 `_device_loads` 逻辑 |

## 2. 在 GPU 上运行并核对

```python
# spark-plan/lab/run_gpu.py
import numpy as np
import torch
from vector_add import kernel

target = {"kind": "cuda", "arch": "sm_121a"}
compiled = kernel.compile(target=target)

a = torch.arange(32, dtype=torch.float32, device="cuda")
b = torch.ones(32, dtype=torch.float32, device="cuda")
out = torch.zeros(32, dtype=torch.float32, device="cuda")

compiled(a, b, out)          # tvm-ffi 接受 torch tensor（DLPack）
torch.cuda.synchronize()
torch.testing.assert_close(out, a + b)
print("GPU vector add OK")
```

如果直接调用失败，改用 `tvm_ffi.load_module` 或 `dump_module` 的路径排查，
参考 `docs/development/export-kernel.md` 的调用约定：参数顺序与 kernel 定义一致，
launch 使用 tvm-ffi 传入的 stream，读结果前必须 synchronize。

## 3. 看生成代码

```python
from tirx_harness.dump_kernel import dump_module

result = dump_module(compiled, arch="sm_121a", ptx=True, sass=True,
                     outdir="artifacts/vadd", name="vadd")
print(result.ok, result.errors)
print(result.paths)
```

检查：

- `.cu` 里是否有 `__global__`，grid/block 是否与 `LaunchConfig` 一致；
- `.ptx` 的 `.target` 是否真的是 `sm_121a`；
- `.sass` 里指令数与寄存器使用是否合理（32 lane 的向量加应该极小）；
- `ptxas.log` 的 smem/registers 报告。

**这一步的产出**：`spark-plan/artifacts/gpu.txt`，记录三个 arch 字符串各自的结果。

## 4. 跑 microtest 的一个子集

```bash
cd tools
python -m pip install --no-deps --no-build-isolation ..
python -m pytest -q -n 4 \
  tests/numsim/microtests/test_launch_indices.py \
  tests/numsim/microtests/test_memory_sync_coverage.py -x
```

（`pyproject.toml` 的 `pythonpath` 已包含 `tools/`，所以从仓库根目录跑
`python -m pytest tools/tests/numsim/microtests/...` 也可以。）

观察：
- `require_numsim_gpu` 只检查 `major >= 10`，sm_121 会真跑；
- 如果某个用例固定 `sm_100a`，`_device_loads` 会 skip 而不是失败——确认这是 skip 不是 pass；
- 记录任何在 sm_121 上失败/不完整的用例，它就是 06 的输入。

## 验收

- [ ] 至少一个 arch 字符串能编译并成功运行
- [ ] 能解释 `dump_module` 四类产物各自来自哪一步
- [ ] 拿到 microtest 在 sm_121 上的"失败/跳过"清单
- [ ] 明确写出：GPU 路径当前缺什么（arch 表？tcgen05？NVRTC？）
