# cloudflared_mipsle_mips

根据官方源码/发布自动构建与压缩 **cloudflared**（`mipsle`、`mips`、`arm`、`armhf`、`arm64`）、**Alist**（`mipsle`）及 **OpenList**（`mipsle`）二进制可执行文件，适用于路由器等低内存 Linux 环境（如 MTK7621 路由器 Padavan 固件）。

<p align="center">
  <a href="https://github.com/dearxjoe/cloudflared_mipsle_mips/releases"><img src="https://img.shields.io/github/downloads/dearxjoe/cloudflared_mipsle_mips/total" alt="Downloads"></a>
  <a href="https://github.com/dearxjoe/cloudflared_mipsle_mips/graphs/contributors"><img src="https://img.shields.io/github/contributors-anon/dearxjoe/cloudflared_mipsle_mips" alt="Contributors"></a>
  <a href="https://github.com/dearxjoe/cloudflared_mipsle_mips/releases"><img src="https://img.shields.io/github/release/dearxjoe/cloudflared_mipsle_mips" alt="Latest release"></a>
  <a href="https://github.com/dearxjoe/cloudflared_mipsle_mips/issues"><img src="https://img.shields.io/github/issues-raw/dearxjoe/cloudflared_mipsle_mips" alt="Issues"></a>
  <a href="https://github.com/dearxjoe/cloudflared_mipsle_mips/discussions"><img src="https://img.shields.io/github/discussions/dearxjoe/cloudflared_mipsle_mips" alt="Discussions"></a>
  <a href="https://github.com/dearxjoe/cloudflared_mipsle_mips"><img src="https://img.shields.io/github/repo-size/dearxjoe/cloudflared_mipsle_mips?color=red&style=flat-square" alt="Repo size"></a>
  <a href="https://github.com/dearxjoe/cloudflared_mipsle_mips/actions/workflows/cloudflared_alist.yml"><img src="https://img.shields.io/github/actions/workflow/status/dearxjoe/cloudflared_mipsle_mips/cloudflared_alist.yml?branch=main" alt="Build status"></a>
</p>

## 产物说明

- 本项目提供的 `cloudflared` 二进制文件经 `UPX --lzma --best` 压缩，体积较官方版本大幅减小，适合路由器等低内存 Linux 环境（如老毛子 Padavan 固件，MTK7621 选 `linux-mipsle`）。
- 每次随 `cloudflared` 新版本发布时，同步拉取并压缩最新版的 **Alist**（`alist_mipsle`）与 **OpenList**（`openlist_mipsle`）的 `linux-musl-mipsle` 二进制文件。
- 同时附带官方 `cloudflared` 的 `arm`、`armhf`、`arm64` 架构压缩版本。
- 文件名带 `-max` 后缀为未压缩原版，无 `-max` 后缀为压缩版；每个文件均附带对应的 `MD5_*.txt`（纯 MD5 校验值，供 [cloudflared.sh](cloudflared.sh) 等脚本自动校验）。

## 关于 MIPSLE 在老毛子固件（旧内核）上的运行说明

- **实测通过（2027-01-02）**：[`cloudflared-linux-mipsle`（2026.12.2）](https://github.com/dearxjoe/cloudflared_mipsle_mips/releases/download/2026.12.2/cloudflared-linux-mipsle) 已在老毛子 Padavan 固件 **MTK7621 `[3.4.3.9-099_26-03-1]`** 实测跑通，运行完全正常。

> 历史原因说明：此前（2026.07.10）反馈 `cloudflared-linux-mipsle` 在 `2026.03` 以上版本于老毛子 Padavan 固件报错：排查确认当时工作流固定使用 `Go 1.26.0`，而 Go `1.26.0` 存在已知回归 Bug（[golang/go#77731](https://github.com/golang/go/issues/77731)），会导致 32 位 MIPS 设备在 Linux `< 5.0` 内核（如 Padavan 常用的 Linux `3.4`）上因 `futex` 操作触发段错误（segfault）。该问题已在 **Go 1.26.2** 及后续版本修复。
>
> 当前构建工作流已改为通过 `go-version-file: src/go.mod` 自动匹配 `cloudflared` 官方所需的 Go 版本（不再固定为 `1.26.0`），并已移除仓库内旧版 `strip` / `UPX` 压缩包，改为在 CI 中自动获取。其他固件版本如遇异常，可暂回退至 `2026.3.x` 版本并提 Issue 反馈。

## 上游项目链接

- **[cloudflared 官方更新说明](https://github.com/cloudflare/cloudflared/releases)**
- **[Alist 官方更新说明](https://github.com/AlistGo/alist/releases)**
- **[OpenList 官方更新说明](https://github.com/OpenListTeam/OpenList/releases)**

Fork 于 https://github.com/minetaro12/cloudflared-mipsle

官方项目 https://github.com/cloudflare/cloudflared
