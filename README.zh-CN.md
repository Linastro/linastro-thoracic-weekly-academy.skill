# 胸外科科研周报

[English](README.md) | **简体中文**

默认按电子发表日期检索上一自然周（周一至周日）的 PubMed 文献。生成中文 Word 周报，覆盖肺癌、纵隔肿瘤、食管癌，以及气胸、胸外伤、肋骨骨折和胸壁畸形。

## 安装

运行命令后，按提示选择要安装到的智能体。技能所需的配套工具见下方说明。

```bash
npx skills add https://github.com/Linastro/linastro-thoracic-weekly-academy.skill --skill linastro-thoracic-weekly-academy
```

## 使用技能

运行需要 Python 和 PubMed 访问。按既定期刊范围检索，依据摘要筛选，使用缓存期刊指标，生成 AMA 参考文献及排除记录。Word 渲染和检查使用 Documents 技能。

```text
$linastro-thoracic-weekly-academy 总结上一自然周的胸外科研究进展，生成中文 Word 周报。
```

完整流程见 [SKILL.md](SKILL.md)。
