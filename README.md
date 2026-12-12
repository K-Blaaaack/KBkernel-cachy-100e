# KBkernel-cachy-100e

ThinkPad 100e 变体配方（CachyOS 基座）。

| 项 | 值 |
|---|---|
| 基座 | `cachyos-7.3.8-1` |
| 包名 | `linux-kbkernel-cachy-100e`（+ `-headers`） |
| uname | `7.3.8-1-kbkernel-cachy-100e`（全小写） |
| 调度器 | `rt-bore`（PREEMPT_RT + BORE） |
| CPU 基线 | `generic_v2`（x86-64-v2） |
| LTO | `full`（clang Full LTO） |
| NVIDIA | 锁版 `610.57.04` |
| Intel 无线 LAR | 补丁补回 `lar_disable`，默认 N；不随包下发 modprobe.d |

## 构建

```bash
# 需 Arch 环境 + base-devel + clang/llvm/lld
makepkg -s -f --noconfirm          # 首次会跑 prepare()（config 迁移）
```

## 说明

- `config` 为 100e 的种子内核配置（与 CachyOS 官方同源，按 100e 输入/总线类对齐）。
- `b2sums` 中的源码 tarball 哈希对应 `cachyos-7.3.8-1`；若再次提升基座版本，请先用
  `makepkg -g` 重算后再提交。
- 本配方与 `KBkernel-cachy`（generic/t480）共用构建容器 `kbkernel-cachy-kbuild:latest`。
