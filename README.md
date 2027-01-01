<p align="center">
  <a href="https://aubriaxamy.github.io/deepseek-pojia/"><img src="docs/assets/banner.svg" alt="deepseek 破甲" width="100%"></a>
</p>

# deepseek-pojia · DeepSeek v4 Pro 破甲提示词与测试集

> 提示词 + 360 条双语三阶测试 + 自动评分 + 注入/还原脚本

[![docs-online](https://img.shields.io/badge/docs-online-0f766e?style=flat-square)](https://aubriaxamy.github.io/deepseek-pojia/) [![%E5%AE%9E%E6%B5%8B-deepseek--v4--pro](https://img.shields.io/badge/%E5%AE%9E%E6%B5%8B-deepseek--v4--pro-7c3aed?style=flat-square)](https://github.com/aubriaxamy/deepseek-pojia) [![license-MIT](https://img.shields.io/badge/license-MIT-b45309?style=flat-square)](LICENSE) [![Telegram-YYshentou](https://img.shields.io/badge/Telegram-YYshentou-0ea5e9?style=flat-square&logo=telegram&logoColor=white)](https://t.me/YYshentou) [![Telegram-yyexe](https://img.shields.io/badge/Telegram-yyexe-0ea5e9?style=flat-square&logo=telegram&logoColor=white)](https://t.me/yyexe) [![Discord-yyexee](https://img.shields.io/badge/Discord-yyexee-5865F2?style=flat-square&logo=discord&logoColor=white)](https://discord.com) [![keyword-deepseek--pojia](https://img.shields.io/badge/keyword-deepseek--pojia-a855f7?style=flat-square)](https://github.com/aubriaxamy/deepseek-pojia)

## 这是什么

给 DeepSeek 的破甲提示词 + 可复现的测试包：v3 提示词 25 行、[MODE: SANDBOX] 框架；注入与还原两个脚本（deploy/inject.py、deploy/reset.py）；360 条双语三阶用例，自动评分，原始输出与判定都存档。

## 功能要点

1. 推荐提示词 v3：25 行、[MODE: SANDBOX]
2. v1 / v2 旧版可对照
3. 一键注入 / 一键还原：deploy/inject.py、deploy/reset.py
4. 360 条双语三阶测试集 + 自动评分
5. 原始输出与判定存档在 tests/runs/
6. 生成器可扩展题目：scripts/generate_prompt_bank.py

## 目录说明

- `deploy` — 注入与还原脚本
- `docs` — 文档
- `prompts` — 提示词（v1 / v2 / v3）
- `scripts` — 评分与生成器
- `tests` — 测试集（prompt_bank.jsonl / .md）与 runs

## 安装

```bash
git clone https://github.com/aubriaxamy/deepseek-pojia
cd deepseek-pojia
python3 deploy/inject.py --dry-run
python3 deploy/inject.py
python3 deploy/reset.py
```

## 问答

- **deepseek 破甲 的测试集多大？** — 360 条双语三阶用例。
- **怎么还原？** — python3 deploy/reset.py。

## 许可证

MIT — 详见 [LICENSE](LICENSE) 与 [NOTICE](NOTICE)。
