# 基于长度画像与分支复用的 LLVM BOLT 短拷贝优化

本项目基于 LLVM 官方主线快照 [`cbfac21c`](https://github.com/llvm/llvm-project/commit/cbfac21cd384f6c7c480c2d0026ecedfe2d619e7)（2026-11-15），在 BOLT 中实现了**由长度画像（Value Profile）驱动、复用已有长度判断、且具备布局保护机制的 1–16 字节 `memcpy` 尾调用优化**。

## 核心结论

- **解决什么问题**：硬件分支采样（LBR）只能提供控制流信息，无法感知 `memcpy` 的拷贝长度。本项目将运行时长度分布注入 BOLT，在不增加长路径额外分支的前提下，为高频短拷贝（≤ 16 字节）生成分组直接读写快路径，并将新增代码外置到 `.text.cold` 以保护原有布局。
- **实测效果（AMD Ryzen AI Max+ 395）**：
  - **有效负载（`mawk` 留出 C 源码词频）**：相对关闭本优化的常规 BOLT，原生 144 轮配对测试耗时下降 **0.39%**（95% CI：`[-0.55%, -0.22%]`）；12 月 144 区组官方对照两轮复测稳定加速 **0.32%**；在 72 区组深化复测中，同一热点上相对官方定点 `rep movsb` 加速 **0.80%–1.56%**（覆盖 C 源码、Git、Vim 三套文本）。
  - **无效负载与无回退验证**：混合负载（`mixed`）与全长负载（`long` / `long_alias`）在原生 144 轮实验中未检出明确差异；原始与改写 ELF 各通过 514 次保护页越界测试；在 `GNU bc` 等不满足前置条件的程序上自动跳过。

## 交付文件清单

| 课程要求 | 文件 | 说明 |
| :--- | :--- | :--- |
| **代码补丁** | [BOLT-short-memcpy-layout.patch](BOLT-short-memcpy-layout.patch) | 相对于 LLVM `cbfac21c` 的完整改动，含 BOLT Pass、x86 指令生成、CLI 开关及布局审计脚本 |
| **Docker 镜像** | [BOLT-Docker-linux-amd64.tar.gz](https://github.com/Huggin423/bolt-short-memcpy-layout/releases/download/v1.0/BOLT-Docker-linux-amd64.tar.gz) | [Release v1.0](https://github.com/Huggin423/bolt-short-memcpy-layout/releases/tag/v1.0) 附件（80,481,566 字节），内置 `llvm-bolt`、`mawk`、profile、测试输入与复现脚本 |
| **设计文档** | [BOLT-short-memcpy-report.pdf](BOLT-short-memcpy-report.pdf) | 完整设计报告，含问题描述、优化设计、实现细节、实验验证与局限性分析 |

> **验收提示**：补丁与设计文档位于仓库主页，Docker 镜像归档位于 Release v1.0（仓库 ZIP 不包含 Release 附件）。`reproduce.sh` 为一键复现入口，`tests/` 为独立 ELF 回归测试，`docker/Dockerfile` 用于重新打包镜像。

| 文件 | SHA-256 |
| :--- | :--- |
| `BOLT-Docker-linux-amd64.tar.gz` | `efc3430b35abb49e5ad71110593f3d6dba21a9329cbc9bf6d167c3c39cf08d3c` |
| `BOLT-short-memcpy-layout.patch` | `0d8dc1d3dad59d3acac07ff50c8cab118e509479904efbac34a36fbdbcd45146` |
| `BOLT-short-memcpy-report.pdf` | `46144306526f2c9f0d2f704a0bb114fb165f8ca641843ac20a21cb9d3f13a841` |

## 工作原理与两层防护

1. **BOLT Pass 层（语义与静态安全）**
   - `--memcpy-short-profile`：通过原始 ELF 的 SHA-256 与指令地址绑定长度画像，要求样本数 ≥ 10,000 且 ≤ 16 字节占比 ≥ 90%。
   - `--memcpy-reuse-length-branch`：验证前置零判断与 `memcpy` 尾调用使用相同的 64 位长度值，并检查控制流、CFI 状态和标志位活跃性；不满足则安全跳过。
   - 对 1–16 字节按 `1`、`2–3`、`4–7`、`8–16` 分组生成首尾直接读写指令，遵循标准 `memcpy` 非重叠语义。
2. **外部布局审计层（`bolt/utils/bolt_safe_layout.py`）**
   - 先生成关闭短拷贝优化的 `off` 基线，再生成候选版并将短路径外置到 `.text.cold`。
   - 核验最终 ELF 的长路径起止地址、尾跳地址、机器码及主 `.text` 布局；若不满足约束或超出填充预算，自动回退交付 `off` 副本，并在 `plan.json` 中记录原因。

## 一键复现（Docker）

环境要求：原生 **Linux x86-64**、Docker Engine、Bash、`sha256sum`（在线下载归档需 `curl`）。

### 1. 正确性、布局审计与回退检查（约 1 分钟）

```bash
bash reproduce.sh smoke
```

离线运行时可指定已下载的本地归档：

```bash
BOLT_ARCHIVE=/path/to/BOLT-Docker-linux-amd64.tar.gz bash reproduce.sh smoke
```

通过时将输出四组 `PASS output ...`、`PASS constrained layout falls back to an identical off binary` 及 `PASS emitted executables remained frozen`（退出码 0）。

### 2. 完整 144 轮配对性能复测

```bash
# 查看可用逻辑 CPU（示例使用 CPU 14，请按本机空闲核替换）
bash reproduce.sh cpus
bash reproduce.sh bench --cpu 14 --out results
```

输出目录 `results/` 包含逐次计时 `trials.csv`、统计汇总 `summary.json` 及审计信息 `reproduction.json`。如需直接提取报告中的原生实验原始记录，可执行：

```bash
bash reproduce.sh extract extracted
```

## 从源码编译与运行独立回归测试

```bash
course=$PWD
# 切换到干净的 llvm-project 源码目录
cd /path/to/llvm-project

git switch --detach cbfac21cd384f6c7c480c2d0026ecedfe2d619e7
git apply --check "$course/BOLT-short-memcpy-layout.patch"
git apply "$course/BOLT-short-memcpy-layout.patch"

cmake -S llvm -B build-bolt -G Ninja \
  -DCMAKE_BUILD_TYPE=Release -DCMAKE_CXX_FLAGS_RELEASE='-O1 -DNDEBUG' \
  -DLLVM_ENABLE_ASSERTIONS=ON -DLLVM_ENABLE_PROJECTS=bolt \
  -DLLVM_TARGETS_TO_BUILD=X86 -DLLVM_INCLUDE_TESTS=OFF \
  -DLLVM_PARALLEL_LINK_JOBS=2
cmake --build build-bolt --target llvm-bolt --parallel 8
```

运行独立 ELF 保护页回归测试（回到课程仓库目录执行）：

```bash
cd "$course"

# 方式 A：验证 Release 镜像自带的 llvm-bolt
bash reproduce.sh extract docker/payload
python3 tests/check.py --bolt docker/payload/bin/llvm-bolt --utils docker/payload

# 方式 B：验证上面刚从源码编译出来的 llvm-bolt
python3 tests/check.py --bolt /path/to/llvm-project/build-bolt/bin/llvm-bolt --utils /path/to/llvm-project/bolt/utils
```