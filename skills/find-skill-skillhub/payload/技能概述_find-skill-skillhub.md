# 技能概述｜SkillHub 技能搜索（find-skill-skillhub）

| 项目 | 内容 |
|---|---|
| 技能名称 | find-skill-skillhub（首次提交文件名用 sousuo-skill，已按包内 SKILL.md 的 name 对齐） |
| 显示名 | SkillHub 技能搜索 |
| 版本 | 1.1.0（团队库发布版，已脱敏；提交形态为 .zip 压缩包；基于 SkillHub 已发布 v1.0.2 补全团队规范元数据） |
| 类型 | 技能市场检索 + 推荐排序 + 一键安装 |
| 适用角色 | 全员（任何想「先找现成技能再动手」的成员） |
| 运行依赖 | 无连接器依赖、零配置；仅需 Bash + curl/jq（安装步骤需联网权限） |

## 一句话定位

让成员用**一句自然语言**在 SkillHub 上找到并装上现成技能——**分词搜索 + 分类筛选 + 带匹配理由的推荐 + 一键安装**，避免重复造轮子。

## 适用场景与触发词

- 适用：动手做某件事之前先查平台有没有现成技能；按分类浏览技能库；选定后一键安装到当前 Agent。
- 不适用：从零新建技能（用 create-skill）；管理/修改/卸载已安装技能。
- 触发词：「找个 xxx 技能」「有没有处理 PDF 的 skill」「SkillHub 上搜一下 xxx」「按分类看技能」「办公效率类有哪些技能」「推荐一个做数据分析的 skill」「这个需求有现成技能吗」「安装第 N 个」。

## 工作流概要（5 步）

1. **理解场景**：从自然语言提取任务意图 + 领域标签（映射 category）+ 中英文候选关键词（同义/上位词 2~4 个）。
2. **多次搜索**：每个候选词调 `GET /api/skills?keyword=..&sortBy=score`，必要时叠加 category/labels，按 slug 去重合并。
3. **意图匹配排序**：结合名称与描述过滤不相关项，挑出最契合的 3~5 个；命中过多收窄、为空放宽。
4. **输出推荐**：固定格式，每条给匹配理由 + 分类 + 热度 + 主页链接，请用户选择；严禁展示命令行。
5. **一键安装**：用户选定后由 Agent 直接执行：检查/安装 skillhub CLI（--cli-only）→ `skillhub install <slug> --dir <skills 目录>` → 回读验证。

## 文件结构

```
find-skill-skillhub/
├─ SKILL.md              # 主流程：适用边界 + 五步执行 + Pitfalls + Verification
├─ .skill-metadata.yaml  # 4 条双语推荐 query（找技能/看分类/查现成/装技能）
└─ references/
   ├─ api.md             # 接口参数、返回字段、curl 示例、CLI 安装与各 Agent skills 目录
   └─ categories.md + 12 个一级标签详情文件   # 分类体系与二级类目（用于意图映射与关键词生成）
```

## 运行依赖

- Bash + curl + jq：执行搜索与 jq 投影（Step 2/3）。
- SkillHub CLI：仅一键安装（Step 5）需要；未安装时自动通过官方脚本装 CLI（`--cli-only`），沙箱/限网环境需以允许联网权限执行。
- 一次性配置：无。技能零配置、无鉴权、无个人账号绑定。

## 踩坑经验（沉淀自实测）

- 平台搜索接口只有 `GET /api/skills` 支持分词搜索；误用 `/api/v1/search` 查不到结果。
- 拿用户原话只搜一次就结束会漏技能——必须同义/上位词多轮搜索后合并去重。
- `skillhub install` 不带 `--dir` 会装到 `./skills/`，Agent 不识别。
- 接口返回 `homepage` 字段格式不适合展示，拼主页一律用 `https://skillhub.cn/skills/<slug>`。
- 推荐列表里严禁出现命令行/代码块，命令只属于安装步骤且由 Agent 执行。

## 团队接入步骤

1. 获取技能包：解压 `find-skill-skillhub.zip` 得到 `find-skill-skillhub/` 目录（内含 SKILL.md），放入 `~/.qwenworkcn/skills/`；或复制改名为 `.skill` 后打开 → 保存技能。
2. 无需任何配置，安装即可用。
3. 对 Agent 说「帮我找个能 xxx 的技能」或「SkillHub 上搜一下 xxx」即可触发。
4. 需要一键安装能力时，首次会自动安装 SkillHub CLI（需联网权限）。
5. 验证：让 Agent 搜一个关键词（如「周报」），能返回 3~5 个带匹配理由的推荐即安装成功。

## 脱敏说明

- **已移除**：原包中的 `_meta.json`（含 SkillHub 平台内部 `ownerId` 与发布时间戳个案数据），团队库安装不需要该文件。
- **已保留**：完整五步工作流、接口参考、12 个分类详情、CLI 安装机制与全部实测踩坑，无删减。
- 本技能零配置、无鉴权、不采集任何用户数据；推荐与安装均为用户确认后执行。
- Phase 0 建议项说明：无（四维门槛全部通过）。
