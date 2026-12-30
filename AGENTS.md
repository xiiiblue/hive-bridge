# HiveBridge 协作与维护入口

Director 负责方向与正式发版确认。对用户的说明、文档和提交摘要使用普通中文，先讲结果与原因。

## 1. 仓库定位与边界

- 本仓维护 **HiveBridge**（Go + Web 前端桌面工具，用于多环境业务面板打包发布、企业 Skill 管理与知识库文档批量管理）。
- 涉及业务面板格式、Skill 包结构或管理端 API 变化时，先核对 `hive-os`、`hive-panels`、`hive-skills`、`hive-knowledge`。

## 2. 先读入口与环境要求

- 先读本文件、[README.md](README.md)、[go.mod](go.mod) 与 [build.sh](build.sh)，动手前检查分支、工作树与差异。
- 运行环境：Go + Node.js 24+；macOS 下运行前设置 `export TMPDIR=/tmp`。

## 3. 构建与验证命令

```sh
export TMPDIR=/tmp
go test ./...
(cd frontend && npm ci --no-audit --no-fund && npm run build)
./build.sh            # 打包 macOS 通用包与 Windows x64 包到 dist/
git diff --check
```

## 4. 版本、标签与安全红线

- **严禁提交本地真实配置 `hivebridge.json`**（仅保留示例模板 `hivebridge.example.json`），默认构建不得打包私有凭据或内网账号。
- 禁止强推、改写共享历史或移动已有正式标签；正式版本统一采用语义化标签 **`vX.Y.Z`**（如 `v1.0.5`），须经 Director 明确确认后创建，发版附带 `SHA256SUMS.txt` 并核对 `hive-os-site` 下载页。

## 5. 品牌图标来源

- `brand.svg` 及派生图标（`assets/hivebridge.icns`、`assets/hivebridge.ico`）以 `hive-os/packages/employee-shared/src/assets/default-logo.svg` 为唯一母版源头，不在本仓手工改绘；换标后在 `hive-os` 运行 `python3 -B scripts/verify/brand_assets.py --check` 校验。
