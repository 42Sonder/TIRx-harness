# 00 · Spark 环境摸底

> 产出：一张实测数据表。后面 03 的编译、06 的 PR 全靠它，不能靠猜。

## 1. 系统与工具链

```bash
uname -a
lsb_release -a 2>/dev/null || cat /etc/os-release
nvidia-smi
nvidia-smi --query-gpu=name,compute_cap,memory.total,driver_version --format=csv
nvcc --version
ptxas --version
python3 --version
cargo --version
uv --version
```

记录：

| 项 | 期望 | 实测 |
| --- | --- | --- |
| 架构 | aarch64 | |
| GPU | GB10 / sm_121 | |
| 驱动 / CUDA | ≥ 13.0 | |
| Python | 3.12 或 3.13 | |
| Rust | ≥ 1.95（源码构建） | |
| uv | 已安装 | |

## 2. 关键硬件属性（写 06 的 PR 时必须用）

Spark 的 sm_121 目前不在 `tools/frontend-rs/src/analyze/launch_limits.rs` 的表里，
所以 launch 检查是"跳过"而不是"通过"。用下面的脚本把真实上限量出来：

```python
# spark-plan/lab/measure_sm121.py — 在 Spark 上运行
# 属性枚举名随 cuda-python 版本变化；如果 dir() 里找不到某项，
# 直接查该版本 cuda.bindings 的 CUdevice_attribute 定义。
from cuda.bindings import driver as cu

cu.cuInit(0)
err, dev = cu.cuDeviceGet(0)
assert err == cu.CUresult.CUDA_SUCCESS, err

def attr(name):
    value = getattr(cu.CUdevice_attribute, name, None)
    if value is None:
        return "attribute-not-exposed"
    err, v = cu.cuDeviceGetAttribute(value, dev)
    return v if err == cu.CUresult.CUDA_SUCCESS else f"error:{err}"

for name in dir(cu.CUdevice_attribute):
    if "SHARED" in name or name in (
        "CU_DEVICE_ATTRIBUTE_COMPUTE_CAPABILITY_MAJOR",
        "CU_DEVICE_ATTRIBUTE_COMPUTE_CAPABILITY_MINOR",
        "CU_DEVICE_ATTRIBUTE_MULTIPROCESSOR_COUNT",
        "CU_DEVICE_ATTRIBUTE_MAX_THREADS_PER_MULTIPROCESSOR",
        "CU_DEVICE_ATTRIBUTE_MAX_REGISTERS_PER_MULTIPROCESSOR",
    ):
        print(f"{name:70s} {attr(name)}")
```

重点看四项：

- `MAX_SHARED_MEMORY_PER_BLOCK`（portable 上限，代码里写死 49152）
- `MAX_SHARED_MEMORY_PER_BLOCK_OPTIN`（opt-in 上限）
- 名字里带 `OVERSIZED` 的属性（存在与否决定 `oversized: Some(...)` 还是 `None`）
- `MULTIPROCESSOR_COUNT`

再加一个运行时验证：用 `shared_memory_mode="allow_oversized"` 发一个比 opt-in 大的
dynamic smem launch，确认边界到底在哪（照抄 `test_launch_limits.py` 的写法）。

## 3. PyTorch 与 NVRTC

```bash
python3 - <<'PY'
import torch
p = torch.cuda.get_device_properties(0)
print(p.name, f"sm_{p.major}{p.minor}", p.multi_processor_count)
from cuda.bindings import nvrtc
print("NVRTC", nvrtc.nvrtcVersion())
PY
```

TIRx 通过 NVRTC 编译 CUDA，`apache-tvm-tirx` 依赖 NVRTC ≥ 13.4。
如果 `nvrtcVersion()` 低于 13.4，先升级 CUDA Toolkit，否则 03 会失败。

## 4. CPU / 内存

```bash
nproc
free -h
```

Spark 通常是 20 核 CPU + 128GB 统一内存，但**以 `nproc` 和 `free -h` 的实测为准**。
测试并发建议取 `nproc / 2` 左右（20 核 → `-n 8`），不要照抄文档里的 `-n 16`。
把实测值记下来，06 的 microtest 和性能测试都要引用。

## 5. 建立"本机事实"文件

把上面所有输出存成 `spark-plan/artifacts/env.txt`，之后写 PR 描述直接引用。
**不要**把猜测的数字写进代码注释；06 的表格只填实测值。

## 验收

- [ ] `compute_cap` 确认为 12.1
- [ ] 拿到 optin / oversized 两个 shared memory 数值（或确认 oversized 不存在）
- [ ] NVRTC ≥ 13.4
- [ ] 记录 CPU 核数，作为后续 pytest `-n` 的依据
