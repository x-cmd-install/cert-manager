# cert-manager

[English version](./README.md)

Automatically provision and manage TLS certificates in Kubernetes

[![x-cmd/install — cert-manager Code Quality Monitoring Repo Card](https://x-cmd.com/repo-card/cert-manager.svg?lang=zh)](https://x-cmd.com/install/cert-manager)

## 安装

```sh
x install cert-manager
```

## 代码洞察

合计: **227,517** 行代码（覆盖前 5 种语言、共 **1119** 个文件）。

| 语言 | 代码 | 注释 | 空行 | 文件数 |
|------|-----:|-----:|-----:|------:|
| Go | 189,277 | 36,378 | 21,766 | 955 |
| Yaml | 32,157 | 1,500 | 580 | 103 |
| Json | 2,627 | 0 | 0 | 6 |
| Makefile | 1,850 | 1,440 | 534 | 33 |
| Sh | 1,023 | 611 | 332 | 22 |

## OpenSSF Scorecard 评分

总评分: **8.5 / 10**

评分最低的几项:

- **Packaging** (-1/10) — packaging workflow not detected
- **SAST** (0/10) — SAST tool is not run on all commits -- score normalized to 0
- **Branch-Protection** (-1/10) — internal error: error during branchesHandler.setup: internal error: some github tokens can't read classic branch protect…

## 源代码

- **上游仓库**: <https://github.com/cert-manager/cert-manager>
- **官网**: <https://cert-manager.io>
- **许可证**: Apache-2.0

## 发布

- **最新版本**: `v1.22.0` (2026-12-17)
- **最近提交**: 2026-12-22
- **Release 含资产**: 2 个

## 流行度

- **Star**: 14,222 · **Fork**: 2,552 · **开放 issue**: 3,887 · **贡献者**: 571

## 累计统计

- **发布数**: 263 · **已合并 PR**: 4488 · **开放 PR**: 140 · **已关闭 issue**: 3731 · **开放 issue**: 156 · **提交数**: 11854

## 最近活动

| 时间窗口 | 起始 | 发布 | 已合并 PR | 开放 PR | 已关闭 issue | 开放 issue | 提交 |
|---|---|---:|---:|---:|---:|---:|---:|
| 30d | 2026-11-22 | 4 | 90 | 46 | 6 | 15 | 154 |
| last60d | 2026-10-23 | 6 | 174 | 53 | 17 | 27 | 293 |
| 90d | 2026-09-23 | 6 | 257 | 66 | 29 | 32 | 415 |
| last180d | 2026-06-25 | 13 | 555 | 93 | 73 | 55 | 861 |
| 360d | 2025-12-27 | 25 | 927 | 120 | 124 | 88 | 1559 |
| last720d | 2025-01-01 | 51 | 1423 | 133 | 316 | 120 | 2636 |

## Release 资产

| 资产 | 大小 | 目标平台 |
|------|-----:|----------|
| [cert-manager.crds.yaml](https://github.com/cert-manager/cert-manager/releases/download/v1.22.0/cert-manager.crds.yaml) | 982.5 KiB | `other` |
| [cert-manager.yaml](https://github.com/cert-manager/cert-manager/releases/download/v1.22.0/cert-manager.yaml) | 1018.5 KiB | `other` |

## 改进这些数据

cert-manager 的安装元数据由 [x-cmd/install](https://github.com/x-cmd/install) 索引维护——这是一份由 x-cmd 在安装时读取的精选 YAML 包列表。如果 `cert-manager` 缺失、过期，或安装行为有问题，欢迎在该 repo 提 issue 或 PR：

- **提交 issue**: <https://github.com/x-cmd/install/issues/new>
- **编辑包条目**: <https://github.com/x-cmd/install/edit/main/cert-manager.yml>（或索引实际使用的路径）

本页面的数据（card / loc / scorecard / release）由 [x-cmd-install-action](https://github.com/x-cmd-install/x-cmd-install-action) 自动采集，每日重新生成。**安装行为**（版本选择、平台差异、依赖处理）的改进应提交到上游索引。

_数据快照: `data/card/261222.yml` · 2026-12-22T07:22:22Z._
