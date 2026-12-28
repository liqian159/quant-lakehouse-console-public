# 湖仓验收台（公开脱敏版）

本地 DuckLake 湖仓的只读验收面板静态版，托管于 GitHub Pages。

- 在线地址：https://liqian159.github.io/quant-lakehouse-console-public/
- 快照时间：`2026-12-28 21:53:04`（catalog 快照 `936918`）
- 规模：426 张活跃表 + 52 个视图 / 475 个活跃 parquet / 0 缺失 / 96.898 GiB / 75.51 亿行 / 88 个历史快照

## 脱敏说明

与私有完整版 `liqian159/quant-lakehouse-console` 的差异：

- 移除 `snapshot.json` 中全部 426 张表的 `preview` 真实数据行（每表原 5 行）
- 移除本机绝对路径（`/Users/liqian2/...` 统一替换为占位符）
- 保留表清单、字段结构与类型、字段级文档映射、Tushare 接口参数表、活跃文件统计与快照列表

## 文件

| 文件 | 说明 |
|---|---|
| `index.html` | 单页验收台（数据预览页签显示脱敏提示） |
| `snapshot.json` | 1.77 MiB 脱敏静态快照 |
| `.nojekyll` | 禁用 Jekyll 构建 |

## 刷新

完整版在本地重导后，重新生成脱敏版：

```bash
python3 /Users/liqian2/WorkBuddy/lakehouse/lake_console/export_snapshot.py
# 清空 details[*].preview 并替换本机路径后推送本仓库
```
