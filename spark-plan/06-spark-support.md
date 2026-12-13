# 06 · 贡献主线：新增 DGX Spark（GB10 / sm_121a / aarch64）支持

> 定位：这不是"修 bug"，而是给仓库补一块它现在没有的平台拼图。
> 每个 Workstream 都是独立可合并的 PR；按顺序做，后面的依赖前面的实测数据。

## 现状：仓库对 sm_121 的已知空白

代码里能直接确认的缺口（不是猜测）：

| 位置 | 现状 | 影响 |
| --- | --- | --- |
| `tools/frontend-rs/src/analyze/launch_limits.rs` 的 `SHARED_MEMORY_LIMITS` | 只有 SM100/103/107 | sm_121 的 shared memory launch 检查直接跳过（`limits_for_arch` 返回 `None`） |
| 同文件 `limits_for_arch` | 解析 `sm_<NNN>[af]?` | sm_121a 能解析，但查不到条目 |
| `tools/frontend-rs/src/emit/tcgen_descriptor.rs` 的 `TCGEN_DESCRIPTOR_LAYOUT_BY_ARCH` | 只有 sm_100/103/107 | sm_121 上任何 tcgen05 描述符 kernel 都得到 "unsupported"，而不是正确语义或明确的"本架构没有" |
| `tools/tests/numsim/microtests/harness.py` 的 `_device_loads` | `a` 后缀要求精确匹配 | sm_100a 的用例在 sm_121 上会被 skip（正确），但需要确认 skip 是有意的覆盖面缺口 |
| `docs/installation.md` | 只写 "Linux x86_64 or aarch64" | 没有 DGX Spark / GB10 的具体说明 |
| `evolution/tasks/*.yaml` | 全部写死 B200 (sm_100) | Spark 上没有一个"契约正确"的任务可跑 |

这些是"新增能力"的入口，不是已有失败测试的修补。

---

## Workstream 1：SM121 launch 资源表（首选，1 周）

### 目标

让 `launch_limits` 对 sm_121 做真实检查，而不是静默跳过。

### 改动

1. `SHARED_MEMORY_LIMITS` 增加 `"121"` 条目：
   - `optin` = 00 里实测的 `MAX_SHARED_MEMORY_PER_BLOCK_OPTIN`；
   - `oversized` = 如果 `MAX_OVERSIZED_*` 属性存在且实测可 launch，填实测值，否则 `None`；
   - 注释格式照现有 SM107 条目：写清测量机器、CUDA 版本、属性来源、边界验证方式。
2. 如果 GB10 的 portable/opt-in 与 SM100 不同，**不要复用 232448**；这个数字是 B200 的。
3. 文档：`docs/components/tools.md` 或 `docs/api/` 里补一句 sm_121 已覆盖。

### 测试（必须）

在 `tools/tests/numsim/integration/test_launch_limits.py` 增加参数化用例，覆盖两侧边界：

- `optin - 64` + 32 个 static word → 通过；
- `optin + 1` 且 `shared_memory_mode="default"` → 拒绝；
- `oversized` 存在时：`oversized - 64` + `allow_oversized` → 通过，`oversized + 1024` → 拒绝；
- `oversized` 不存在时：`optin + 1` + `allow_oversized` → 拒绝，且报错信息提到 SM121；
- `require_portable` 下 64 KiB → 拒绝（49152 上限）。

照现有 `_kernel(arch, smem, launch_extra)` 的写法，用 `with_cuda_arch(kernel, "sm_121a")`。

### 验收

```bash
cd tools
python -m pip install --no-deps --no-build-isolation ..
python -m pytest -q -n 4 tests/numsim/integration/test_launch_limits.py
```

- 新用例在**未改代码**时失败（正向控制）；
- 改完后全绿；
- 原来的 SM100/103/107 用例不受影响。

### PR

标题参考仓库风格：`Support SM121 shared-memory launch limits (DGX Spark GB10)`。
描述里放：实测表、测量脚本、边界命令、测试输出。

---

## Workstream 2：tcgen05 能力声明（1 周，依赖 W1 的实测结论）

### 目标

sm_121 上 tcgen05 只有两种正确结局，二选一，不能含糊：

- **支持**：`TCGEN_DESCRIPTOR_LAYOUT_BY_ARCH` 增加 `("sm_121a", "<layout>")`（和 `f` 变体），并要求一个真实 GPU 差分测试；
- **不支持**：让 `require_tcgen_descriptor_layout` 对 sm_121 给出**专门诊断**
  （例如 "tcgen05 is not available on SM121"），而不是笼统的 unsupported。

### 判断方法（先做，不要先写代码）

1. 从 `tools/tests/numsim/microtests/test_tcgen05_core.py` 取一个最小 kernel；
2. 用 `with_cuda_arch(kernel, "sm_121a")` 编译，看 `ptxas` 是否接受 tcgen05 指令；
3. 用 `dump_module(..., arch="sm_121a", ptx=True, sass=True)` 确认生成的指令；
4. 如果编译失败，记录 ptxas 的完整错误——这就是"本架构无此指令"的证据。

把结论写进 `skills/tirx-wiki` 的硬件说明或 `docs/components/tools.md`，让 agent
不再对 Spark 尝试 tcgen05。

### 测试

- 支持路径：microtest 里加 sm_121 参数，`run_paired_primfunc` 做 NumSim vs GPU 差分；
- 不支持路径：一个拒绝用例，断言错误信息包含 SM121 且 ver det结构稳定。

### PR

`Declare tcgen05 support for SM121` 或
`Reject tcgen05 forms on SM121 with an explicit diagnostic`。
两个方向都是能力补充，选实测支持的那个。

---

## Workstream 3：microtest 覆盖与 skip 的诚实性（3–5 天）

### 目标

确保 Spark 上的测试结果是"真的测了 / 明确不适用"，而不是"静默跳过"。

### 改动

1. 审计 `_device_loads`：`sm_100a` 在 sm_121 上 skip 是正确的；但 `sm_121a` 在
   sm_120 上是否也应 skip？补一个针对 `a` 后缀语义的单元测试。
2. `require_numsim_gpu(min_sm_major=10)` 对 sm_121 放行；确认没有用例假设
   "major == 10"。
3. 给 `device_arch()` 加一个测试：mock capability (12, 1) → `sm_121a`。
4. 在 `tools/tests/README.md` 增加一节 "Running on non-B200 Blackwell (SM121)"，
   写清哪些 marker 会 skip、为什么。

### 验收

在 Spark 上跑：

```bash
python -m pytest -q -n 8 --dist=worksteal -m "not numsim_gpu"
python -m pytest -q -n 8 --dist=worksteal tools/tests/numsim/microtests -x
```

把失败/跳过集合与干净 worktree 的基线 diff（`tools/tests/CLAUDE.md` 的方法），
只对差集负责。

---

## Workstream 4：Spark 任务契约（1 周，最有"产品感"的贡献）

### 目标

让 Spark 上有一个**契约正确**的任务可跑，而不是借用 B200 的 `fp16_gemm_floor`。

### 做法（最小改动）

1. 新增 `evolution/tasks/fp16_gemm_spark.yaml`（当前仓库**没有**这个文件，是本计划要新建的）：

```yaml
name: fp16_gemm_spark
workload_dir: candidates/fp16_gemm_spark
kernel_authoring: TIRx-lite
sota_baseline:
  name: cublas
spec: |
  Implement FP16 GEMM on DGX Spark (GB10, sm_121a) and match or beat the
  device's cuBLAS across the packaged shape set. ...（照 fp16_gemm_floor 的结构，
  但目标架构、shape 范围、tolerance 按 Spark 的显存和带宽重新写）
```

2. `evolution/benchmark/adapter.py` 的 `PACKAGED` 增加
   `"fp16_gemm_spark": ("fp16_gemm_floor", 10, 50, "all")`，复用现有
   benchmark 实现（它只依赖 torch，GPU 无关）。
3. 在 Spark 上跑 `python evolution/benchmark/adapter.py fp16_gemm_spark baseline`，
   把实测 baseline 延迟写进任务 YAML 的注释或 `evolution/tasks/README.md`。
4. 如果 Spark 的 shape 范围与 B200 不同（128GB 统一内存），用
   `BENCH_MAX_OFFICIAL` / pinned UUID 选一个合理子集，不要照搬 11008 那种大 shape。

### 验收

- baseline 在 Spark 上全 PASS；
- `evolve init --task fp16_gemm_spark` 能建出 worktree；
- 一个手写候选能被打分；
- 文档里说明"这个任务的目标 GPU 是 GB10，B200 上数字不可比"。

### PR

`Add a DGX Spark (SM121) FP16 GEMM workload`。附上 baseline 原始输出。

---

## Workstream 5：文档与工具链（2–3 天，可与其它并行）

1. `docs/installation.md` 增加 "DGX Spark (GB10)" 小节：
   - aarch64、CUDA Toolkit 最低版本、NVRTC ≥ 13.4；
   - `uv sync --locked` 在 aarch64 上的行为（DeepGEMM/FlashKDA 被 marker 排除）；
   - 测试并发建议按 `nproc` 取（20 核 → `-n 8`）。
2. `skills/tirx-profile-kernel/references/ncu.md`：补 GB10 的 `--chip` 名与实测可用
   metric（现有文档只有 `gb100`）。
3. `skills/tirx-debug-kernel/references/`：如果 Spark 上 Compute Sanitizer 有版本限制，写明。
4. 已知限制一节：哪些任务在 aarch64 上不可跑，为什么。

---

## 依赖关系与顺序

```text
W1 实测数据 ──► W1 代码+测试 ──► W2 tcgen05 判定 ──► W3 覆盖文档
                                        │
                                        └──► W4 任务契约（可并行，只需知道 arch 名）
W5 文档（随时可做，最后统一收口）
```

## 每个 PR 的最小证据包

- [ ] 实测数据（机器、CUDA、驱动的完整版本）
- [ ] 复现命令（从干净 checkout 开始）
- [ ] 测试输出（改动前失败、改动后通过）
- [ ] 性能/资源数据（如果改了检查逻辑）
- [ ] 已知限制（哪些架构/模式没覆盖）
