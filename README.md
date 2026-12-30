# 湖仓验收台（公开版）

DuckLake 量化研究湖仓的只读验收面板静态版，托管于 GitHub Pages。零依赖单文件前端，直接读取同级 `snapshot.json`。

- 在线地址：**https://basisnotes.com/lakehouse/**（已并入 BASIS 站，单一站点内跳转）
- 本仓库仅保留跳转页：旧地址 https://plain-log.github.io/quant-lakehouse-console-public/ 自动跳转到上述地址。
- 快照内容与发布：源目录 `lake_console_public/` → `python3 lake_console/sync_console_site.py` → 推 `plain-log/basisnotes` 仓库；不再单独发布公开快照，避免两份线上快照漂移。
- 快照时间：`2026-12-30 22:30:57`（catalog 快照 `944172`）
- 规模：435 张活跃表 + 54 个视图 / 14,587 个活跃 parquet / 0 缺失 / 100.765 GiB / 80.14 亿行
- 文档映射：317 份 Tushare 网页文档 → 250 表级映射、3,672/6,015 字段级映射

## 公开合规标准

- **不展示真实行情样本**：`snapshot.json` 中所有 `details[*].preview` 均已置空；前端「示例行」页签仅依据字段名与 DuckDB 类型生成合成示例值（Synthetic Mock Row），并显式标注非真实数据。
- **无本机绝对路径**：`overview.catalog`、`overview.data_path` 及全部字段统一替换为 `<local-lakehouse>` / `<home>` 占位符。
- **无内部凭据**：导出流程扫描 Token / API Key / Bearer 模式，命中即熔断；公开快照与本文档均通过校验。
- 保留内容：表清单、字段 Schema 与类型、文档映射说明、Tushare 接口参数表、活跃文件统计与时间跨度。

## 嵌入与深链接

- `?embed=1`：隐藏顶部导航栏、页面背景透明，可无缝嵌入个人研究网站。
- `?table=<表名>`：直达并自动展开对应表的 Side Sheet（支持 `dwd.ts_daily` 或 `ts_daily`）。
- 组合示例：`?embed=1&table=dwd.ts_daily`

## 文件

| 文件 | 说明 |
|---|---|
| `index.html` | M3 Expressive 单文件验收台（零外部依赖） |
| `snapshot.json` | 静态快照（431 表、`preview` 置空、路径脱敏） |
| `.nojekyll` | 禁用 Jekyll 构建 |

## 刷新

在本地完整版工作区执行导出（同时生成私有完整版与公开脱敏版）：

```bash
python3 lake_console/export_snapshot.py --all
```

再将生成的 `index.html` 与 `snapshot.json` 提交推送至本仓库即可。公开版由导出脚本自动置空 `preview`、替换本机路径并校验 Token 后才落盘。
