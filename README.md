# 湖仓验收台（公开版）

本地 DuckLake 湖仓的只读验收面板静态版，托管于 GitHub Pages。

- 在线地址：https://liqian159.github.io/quant-lakehouse-console-public/
- 快照时间：`2026-12-28 23:59:53`（catalog 快照 `936933`）
- 规模：431 张活跃表 + 54 个视图 / 486 个活跃 parquet / 0 缺失 / 99.215 GiB / 79.55 亿行 / 103 个历史快照

## 公开内容说明

按用户 2026-12-29 要求，本公开版**包含每表 5 行真实示例数据预览**（431 表共 2147 行），GitHub Pages 无访问控制、公网可见，请勿视为私密数据。

仅做路径脱敏：本机绝对路径（`/Users/liqian2/...`）统一替换为占位符；表清单、字段结构与类型、字段级文档映射、Tushare 接口参数表、活跃文件统计、快照列表与真实数据预览均保留。

若需不含真实数据的版本，见脱敏流程或将 `details[*].preview` 置空。

## 文件

| 文件 | 说明 |
|---|---|
| `index.html` | 单页验收台（含数据预览页签） |
| `snapshot.json` | 2.62 MiB 静态快照（含 431 表 × 5 行预览） |
| `.nojekyll` | 禁用 Jekyll 构建 |

## 刷新

完整版在本地重导后同步本仓库（仅替换本机路径，保留 `preview`）：

```bash
python3 /Users/liqian2/WorkBuddy/lakehouse/lake_console/export_snapshot.py
cp /Users/liqian2/WorkBuddy/lakehouse/lake_console_publish/index.html .
python3 - <<'PY'
import json
from pathlib import Path
d = json.loads(Path('/Users/liqian2/WorkBuddy/lakehouse/lake_console_publish/snapshot.json').read_text())
s = json.dumps(d, ensure_ascii=False, separators=(',', ':'))
s = s.replace('/Users/liqian2/WorkBuddy/lakehouse/quant_lakehouse', '<local-lakehouse>').replace('/Users/liqian2', '<home>')
Path('snapshot.json').write_text(s)
PY
git add . && git commit -m "Update public snapshot" && git push
```
