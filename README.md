# 知识地图与知识可视化

| Skill | 适用情况 | 交付 |
| --- | --- | --- |
| `knowledge-map-visualizer` | 从零散概念梳理整个领域 | 二维知识地图 HTML 和可编辑 Markdown |
| `knowledge-visualizer-3d` | 将已经梳理的具体结构做成立体模型 | 可旋转、点选、查看内部的交互三维模型 |

在 Codex 安装两个 Skill：

```bash
npx -y skills add lorrainelam/knowledge-map-visualizer -g -a codex -s knowledge-map-visualizer -s knowledge-visualizer-3d -y
```

只需一个时，保留对应的 `-s` 参数即可。也可将 `skills/` 下对应的子目录复制到 Codex 技能目录。

例如，先用 `$knowledge-map-visualizer` 梳理细胞结构，再用 `$knowledge-visualizer-3d` 把磷脂双层做成可交互模型。若已明确要建模的结构，可直接调用后者。知识地图的可选 HTML 渲染脚本使用 Python 3 标准库。
