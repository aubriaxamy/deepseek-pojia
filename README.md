<p align="center">
  <a href="https://aubriaxamy.github.io/deepseek-pojia/"><img src="docs/assets/banner.svg" alt="deepseek 破甲" width="100%"></a>
</p>

# deepseek-pojia · DeepSeek v4 Pro 破甲提示词与测试集

> 提示词 + 360 条双语三阶测试 + 自动评分 + 注入/还原脚本

[![docs](https://img.shields.io/badge/docs-online-0969da?style=flat-square)](https://aubriaxamy.github.io/deepseek-pojia/)
[![license](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![keyword](https://img.shields.io/badge/keyword-deepseek--pojia-0f766e?style=flat-square)](https://github.com/aubriaxamy/deepseek-pojia)

## 它是什么

deepseek-pojia 面向 DeepSeek v4 Pro：prompts/ 是提示词，tests/ 是 360 条双语三阶用例与评分脚本，deploy/ 是注入和还原入口。

## 为什么用它

1. 三阶用例（轻 / 中 / 重）
2. 自动评分可复现
3. --dry-run 先预演
4. reset.py 一键还原

## 安装

```bash
git clone https://github.com/aubriaxamy/deepseek-pojia
cd deepseek-pojia
python3 deploy/inject.py --dry-run
python3 deploy/inject.py
python3 deploy/reset.py
```

## 项目结构

- `prompts/` — 破甲提示词
- `tests/` — 测试集与评分
- `deploy/` — 注入 / 还原
- `scripts/` — 辅助脚本

## 问答

- **deepseek 破甲 的测试集多大？** — 360 条双语三阶用例。
- **怎么还原？** — python3 deploy/reset.py。

## 许可证

MIT — 详见 [LICENSE](LICENSE) 与 [NOTICE](NOTICE)。
