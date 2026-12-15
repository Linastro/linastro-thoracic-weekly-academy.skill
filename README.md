# Thoracic Weekly Academy

**English** | [简体中文](README.zh-CN.md)

Searches PubMed for research published electronically during the previous Monday–Sunday week by default. Produces a Chinese Word report covering lung cancer, mediastinal tumors, esophageal cancer, and a non-oncologic group covering pneumothorax, chest trauma, rib fracture, and chest wall deformity.

## Install

Run the command and select your agent when prompted. The skill’s workflow dependencies are listed below.

```bash
npx skills add https://github.com/Linastro/linastro-thoracic-weekly-academy.skill --skill linastro-thoracic-weekly-academy
```

## Use the skill

The workflow needs Python and PubMed access. It uses a defined journal scope, screens records using abstracts, includes cached journal metrics, and generates AMA references and an exclusion audit. Use the Documents skill for Word rendering and review.

```text
$linastro-thoracic-weekly-academy Summarize last week’s thoracic surgery research and produce the Chinese Word report.
```

See [SKILL.md](SKILL.md) for the full workflow.
