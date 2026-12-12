# doubao-model-selector

豆包模型选型 Skill：按任务难度与额度预算，给出**一个明确的主选模型**，而不是罗列一整张清单。

> Skill for picking the right Doubao Work / Doubao Chat model: one clear recommendation with a cost-quality trade-off, not a catalog dump.

## 它解决什么问题

豆包工作/对话的模型下拉里有十几个选项，倍率从 0.01x 到 1.48x 不等，还有“限时价”“新上线”“上一代旗舰”混在一起。常见失误是：

- 把便宜的模型当成能力弱，白花额度；
- 用更贵、更旧的同门旗舰（如 DeepSeek V4 Pro 0.46x、Qwen 3.8 Max 0.74x）替代又便宜又强的版本；
- 高倍率模型跑简单任务，或者悄悄忽略了“推理强度”这一档。

本技能把选型变成一条固定链路：**任务画像 → 预算档位 → 难度分级 → 合格线内取最便宜 → 结构化输出**。

## 工作方式

1. **任务画像**（6 维）：任务类型、复杂度与链路长度、上下文与输出量、多模态需求、质量要求、时效。缺失项按经验默认并标注“假设”。
2. **预算映射**：把“最多 0.5x”“省钱/无所谓”“这个月只剩一点额度”统一换算成 极省 / 省 / 中 / 不限 四档；没提预算时默认“省”。
3. **难度分级**：L1 轻量 / L2 常规 / L3 复杂 / L4 顶级，先定能力下限。
4. **决策**：在满足能力下限的选项里挑倍率最低的；任务类型可以覆盖难度（例如写代码默认走 DeepSeek V4.1 Flash，视觉 Coding 走 GLM 5.4）。
5. **输出**（150–350 字）：主选 + 省额度备选（说明代价）+ 升级备选（可选）+ 不要用（1 个）+ 执行提示（推理强度、预算不足时的拆分方案）。

## 安装

`SKILL.md` 需要位于技能目录根部。把整个仓库放进宿主的 skills 目录即可：

```bash
# 豆包工作 / 豆包对话
<agent-workspace>/.user_skills/doubao-model-selector/

# 其他兼容 Agent Skills 的宿主（Claude Code、Copilot CLI、Amp 等）
~/.agents/skills/doubao-model-selector/
```

```bash
git clone https://github.com/MOTAWA-ZENG/doubao-model-selector.git \
  ~/.agents/skills/doubao-model-selector
```

## 触发方式

- “这个任务用哪个模型” / “预算有限选什么” / “这个倍率值不值”
- “便宜的模型能不能干这活” / “要不要上 Kimi / GLM / Qwen / DeepSeek / MiMo”
- “写代码该用哪个模型” / “长文档精读选哪个”
- 贴出模型列表截图或报价，要求选型、性价比对比、估算一次任务的额度消耗

## 目录结构

```
.
├── SKILL.md              # 主规则：任务画像、预算档位、难度分级、决策表、输出格式
├── references/
│   └── models.md         # 模型能力对照表（2026-11 快照）+ 任务索引 + 常见误判
├── README.md
└── LICENSE
```

## 关于价格与时效

`references/models.md` 里的倍率、限时标签和能力描述是 2026-11 的快照。倍率是动态信息，模型也会持续迭代，实际使用时以界面当前标注为准；技能本身要求每次回答都提醒这一点。

## License

[MIT](LICENSE)
