# 05 · Demo D：evolve 运行框架

> 目标：完整走一次 `evolve init`，理解"一次运行"到底被隔离了什么、
> 谁在读 PROMPT.md、frontier 是怎么产生的。

## 0. 前置

- 要用的改动已 commit（`evolve init` 从当前 Git HEAD 建 worktree，未提交改动不会进 worktree）；
- 已安装 `uv`；
- 磁盘留 ~10GB（每个 run 有自己的 `.venv`）。

```bash
cd /path/to/TIRx-harness
git status --short   # 确认没有尚未提交、但你希望进 worktree 的改动
```

## 1. 准备工作区

```bash
uv run --package tirx-evolution evolve init --task fp16_gemm_floor --name spark-w2
```

它会：

1. 读 `evolution/tasks/fp16_gemm_floor.yaml` 和 `evolution/toolsets/kda_flow.yaml`，
   合并任务、toolset 和"运行目录外"三处 `banned_paths`；
2. 固定当前 `HEAD` commit，在 `kda_flow_runs/spark-w2/` 建目录；
3. 从 HEAD 建 worktree（重写成干净的 Git 历史，含必要的 submodule）；
4. 在 worktree 里 `uv sync --locked --group benchmark` 建 `.venv`；
5. 按 `banned_paths` 从源码和已安装包里物理删除参考实现，并写入 PreToolUse hook
   （删除 + 访问拒绝两层，见 `evolution/preparation/guards.py`）；
6. 安装 toolset 指定的 5 个 skill（KernelWiki 和 ncu-report-skill 从 `skills/external.json`
   的 pinned revision clone）；
7. 渲染 `PROMPT.md`，写 `manifest.json` 和 `flowverse.yaml`。

注意第 3 步：未提交的改动不会进 worktree；要验证的改动必须先 commit。

首次会下载依赖，aarch64 上 `deep-gemm`/`flash-kda` 会被 marker 排除，
这是预期行为。

## 2. 检查产物

```bash
run_dir=kda_flow_runs/spark-w2
cat "$run_dir/manifest.json"
sed -n 1,40p "$run_dir/PROMPT.md"
ls "$run_dir/worktree/.venv/bin/python"
ls "$run_dir/worktree/.claude/skills"
```

对照 `evolution/README.md#run-outputs` 的目录约定，逐项确认。

关键理解：

- `manifest.json` 记录 venv、python、kernel package、pinned commit；
- `PROMPT.md` 里的 benchmark 命令是**唯一合法**的打分方式，且写死了绝对 python 路径；
- worktree 是独立 Git 历史，agent 在里面提交不会污染源仓库；
- `banned_paths` 同时做了"物理删除"（源文件）和"访问拒绝"（hook），不是二选一。

## 3. 用 agent 跑一小轮

```bash
cd "$run_dir/worktree"
source .venv/bin/activate
claude   # 或 codex
```

输入：

```text
/goal Read ../PROMPT.md and produce at least one passing candidate with a
measured speedup, saving it under the frontier per the prompt's rules.
```

只要求**一个**通过正确性门的候选，不追性能。观察 agent：

1. 先查 skill / wiki；
2. 写 `candidates/fp16_gemm_floor/scratch/<name>/solution.py`；
3. 先跑 CPU 检查器；
4. 跑 PROMPT 里的 benchmark 命令；
5. 按规则把通过者写进 `frontier/index.json`。

## 4. 检查 frontier

```bash
cat candidates/fp16_gemm_floor/frontier/index.json
cat candidates/fp16_gemm_floor/frontier/<name>/solution.py
```

确认：index 里记录了 timing、speedup、保留理由；solution.py 是自包含的
（不 import 其它候选）。

## 5. 清理

```bash
# 确认没有要保留的候选后再删
rm -rf kda_flow_runs/spark-w2
```

`kda_flow_runs/` 已在 `.gitignore` 里，不会污染源仓库。

## 验收

- [ ] 完整跑完 init，能说出上面 7 个步骤各自对应哪个文件/函数
- [ ] 能解释 `--remote` 与本地运行在命令上的差别（`evolution/remote/kcoral_remote.py`）
- [ ] 至少一个候选进入 frontier，且你能复现它的 timing 命令
- [ ] 列出 3 条"Spark 上不顺"的具体现象（给 06 用）
