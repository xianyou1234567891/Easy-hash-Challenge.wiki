Welcome to the Easy-hash-Challenge wiki!

# Subleq to Minecraft Challenge

## 题目

从单指令集计算机 SUBLEQ 出发，仅用一条指令：

```text
subleq a b c   # mem[b] -= mem[a]; if mem[b] <= 0: goto c
```

自底向上搭建完整工具链与系统，最终运行 Minecraft（最新版本；若目标平台限制，可等价为其他版本 / 自制兼容实现）。

必须依次完成以下阶段：

1. SUBLEQ 模拟器 / 运行环境：定义内存模型、I/O 约定、入口地址与停机条件。
2. 简易 GAS：用 SUBLEQ 实现一个最小汇编器，支持标签、基本伪指令、subleq 指令生成。
3. 完整 GAS：扩展宏、条件汇编、段/符号表、重定位，能输出可加载目标格式。
4. 简易 C 编译器：用该 GAS 编写，支持至少：整数变量、算术/逻辑、if/else、while、函数调用、基本指针/数组。
5. 自举：用简易 C 编译器编译它自身，迭代直至稳定自举（输出一致）。
6. Unix 操作系统：在自举工具链上实现最小 Unix-like 内核与用户态，至少含启动、内存管理、进程/调度、文件系统、系统调用、基础 shell。
7. 运行 Minecraft：在该 OS 上运行 MC（或等价兼容实现），能进入世界并完成基本交互。

## 规则

· 起点必须是 SUBLEQ（单指令 subleq），不得直接借用现成 OS/编译器/虚拟机绕过底层。
· 每一阶段必须能独立运行验证，并给出源码/二进制/日志/截图。
· 允许分阶段提交；允许使用自写脚本生成 SUBLEQ 代码。
· 目标 MC 若因平台/图形/JVM 限制无法运行原版，可提交 可验证的等价兼容实现，但须说明差异。
· 不得伪造运行结果；所有验证需可复现。
· 明确记录每一步的 ISA、内存布局、I/O 协议与目标格式。

## 验证方法

验证在**虚拟机或物理机**上执行，SUBLEQ 是这些机器的**真实 ISA**，
宿主仅运行 VM / 烧录 FPGA，**不参与 SUBLEQ 语义**。

- **执行载体**：QEMU 自定义机器 `qemu-system-subleq`（VM）
  或 FPGA 板 `<板号>`（物理机）
- **SUBLEQ 地位**：机器指令，由 VM/物理机直接执行
- **加载方式**：`-kernel xxx.hex`（VM）或烧录 `.bin`（FPGA）
- **Python 角色**：仅用于生成 `.hex`、反汇编、计算 sha256、diff 日志，
  **不参与执行验证**

### 复现命令

```bash
# VM 路径
qemu-system-subleq -kernel stage1.hex -serial stdio

# FPGA 路径（可选）
iceprog fpga/subleq.bin
```

每阶段命令

阶段 命令 期望
1 qemu-system-subleq -kernel stage1.hex -serial stdio OK
2 qemu-system-subleq -kernel gas_simple.hex -serial stdio < test.asm expected.hex
3 qemu-system-subleq -kernel gas_full.hex -serial stdio < prog.s prog.o → 链接成功
4 qemu-system-subleq -kernel cc.hex -serial stdio < test.c test.hex 可运行
5 三轮自举 cc1/cc2/cc3 cc2 == cc3
6 qemu-system-subleq -kernel unix.img -serial stdio 进入 shell
7 qemu-system-subleq -kernel mc_compat.hex -serial stdio -- -version <当前版本号﹥ 帧哈希匹配

判定标准

1. 输出匹配：stdout == expected/<stage>.txt（字节级）
2. 退出码：0
3. 哈希：sha256(stdout) == expected/<stage>.sha256
4. 来源可信：附 trace.log（pc + 指令 + IO），证明输出由指令流产生
5. 可复现：连续运行 3 次，输出 + 哈希一致

反伪造说明

· Python 不参与执行，仅做生成器/日志工具
· trace 日志记录每条 SUBLEQ 指令的 pc、操作数、IO，
  评审可据此确认输出由指令流产生
· FPGA 路径附逻辑分析仪波形（物理信号，不可伪造）

最终验证

```python
assert qemu_subleq_run("unix.img").shell_ready
assert qemu_subleq_run("mc_compat.hex", args=["--version", "26.4"]).frame_hash == EXPECTED
```

并附输出日志、截图/录屏、sha256 校验值。

## 奖品

第一个提交完整可复现链条（或通过全部阶段验收）的人，会在 README 中置顶致谢，并记录其各阶段提交哈希与运行截图。