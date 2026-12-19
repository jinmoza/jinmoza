# 石天乐 (Tianle Shi)

**编译器工程师** — GCC / LLVM 中后端优化 · 代码生成 · 微架构性能

---

### GCC 17 上游主干贡献（4 项已合入）

| 提交 / 编号 | 子系统 | 核心工作 |
| :--- | :--- | :--- |
| [r17-7744](https://gcc.gnu.org/g:de719e21174eddf39353024700a3bf652e9562d3) · [PR129093](https://gcc.gnu.org/bugzilla/show_bug.cgi?id=129093) | `tree-vect` · 部分向量化 | 修复部分向量主循环在无 epilogue peeling 且无其他版本化时 `vect_do_peeling` 提前返回静默丢弃运行时盈利性检查的缺陷；新增 `LOOP_REQUIRES_VERSIONING_FOR_PROFITABILITY` 生成标量回退分支（`very-cheap` 下拒绝向量化） |
| [r17-7737](https://gcc.gnu.org/g:e0ba94852d537d3d41a834de3a52c0625c721180) · [PR129130](https://gcc.gnu.org/bugzilla/show_bug.cgi?id=129130) | `tree-vect` · 部分向量化 | 修复 `get_load_store_type` 清零 `overrun_p` 未同步禁用 partial-vector 导致的跨保护页越界读（`SIGSEGV`） |
| [r17-7613](https://gcc.gnu.org/g:1c6e27ed1f2dfc13f2fb54fc478437cb20a7a7d1) · [PR129541](https://gcc.gnu.org/bugzilla/show_bug.cgi?id=129541) | `tree-vect` · 代价模型 | 修复 `vect_model_reduction_cost` 对 `FOLD_LEFT_REDUCTION` 重复计费出口成本（消除 RVV / Arm SVE 虚计代价） |
| [r17-1152](https://gcc.gnu.org/g:8d7b042f7c9092e168d2c745bdc3403061e41466) | `config/i386` · AVX-512 | 新增 `X86_TUNE_AVX512_AVOID_VEC_PERM` 并重构跨 lane 重排判定（`ix86_count_cross_lane_perm_p`） |

---

### LLVM 上游贡献（2 项已合入 · 2 项在审）

| PR | 目标 / 模块 | 状态 | 核心工作 |
| :--- | :--- | :--- | :--- |
| [#237722](https://github.com/llvm/llvm-project/pull/237722) | AMDGPU · MC | **Merged** | 放宽 AMDGPU 汇编器对 F8/F6/F4 格式 WMMA/MFMA 宽源寄存器组的宽度校验，修复 `-O0` 下 `llc` 生成汇编无法被 `llvm-mc` 重汇编的问题（关闭 `#236362`） |
| [#237737](https://github.com/llvm/llvm-project/pull/237737) | AMDGPU · Verifier | **Merged** | 修复 MFMA `Src1` 格式诊断操作数索引错误 |
| [#246989](https://github.com/llvm/llvm-project/pull/246989) | AMDGPU · GlobalISel | 在审 | 补齐非整型 128-bit Buffer Resource 指针（`p8`, `-ni:8`）的 `G_PTRMASK` 合法化 |
| [#245041](https://github.com/llvm/llvm-project/pull/245041) | AMDGPU · GlobalISel | 在审 | 补齐 Flat 指针（`p0`）`G_PTRMASK` 的 `RegBankLegalize` 规则（叠栈 `#246989`） |
