# 第三方声明

## obra/superpowers — verification-before-completion

`references/verify-before-done.md`（完成前核验） 改编自 https://github.com/obra/superpowers 的 `skills/verification-before-completion/SKILL.md`。改动：翻译为中文、结合本 Skill 的扫描脚本、增加三态汇报、防作弊规则、中文借口对照和给用户的提示语。

MIT License

Copyright (c) 2025 Jesse Vincent

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.

## 设计参考（仅借鉴思路，未复制代码）

- raroque/vibe-security-skill（MIT）：按技术栈按需加载参考资料的结构。
- morluto/rea（MIT）：结论区分“观察 / 推断 / 未知”，问题标记“已答 / 部分 / 未解决”。
- anthropics/claude-code-security-review：置信度打分、只报高置信度问题。


## 扣子云端适配说明
原免费 v1.9.3 的经验和证据规则用于用户主动提供的已脱敏素材，不包含本地扫描脚本或原密钥处理手册；参考声明中的脚本名称是历史描述，不表示本产品含有该功能。原第三方 MIT 声明全文不变；本次社区免费版原创部分按根目录 MIT 发布，原付费及桌面完整版本不在本包范围内。

## 社区免费版许可（2026-12-02）

本包原创部分按根目录 LICENSE 的 MIT 许可发布。上游版权及许可保持不变。历史版本、付费增强版和未随本包交付的作品不在本协议新增授权范围内。

## English Community Edition

This English lightweight community edition is based on the MIT-licensed FatFat Studio community edition. The original full desktop and separately licensed commercial editions are not included. The upstream MIT notice above is retained verbatim.

English attribution summary: the preflight evidence and completion-verification approach in the underlying community edition was adapted from `obra/superpowers`, `skills/verification-before-completion/SKILL.md`, under the MIT license (Copyright 2025 Jesse Vincent). The copyright and license notice above are retained. This text-only release does not distribute the original commercial checker or any third-party scripts.
