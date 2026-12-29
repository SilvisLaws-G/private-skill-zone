# 性爱场景技能 · Sex Scene Writer Skill

> **AI Agent skill for writing detailed, realistic intimate/sexual scenes in adult fiction — primarily Simplified Chinese output.**
>
> 将自然语言场景描述转化为完整、可直接使用的成人小说情色段落。单文件 `SKILL.md`，无脚本、无需执行代码——任何能读取文件或接收长 system prompt 的 Agent 平台均可使用。

## 核心设计 / Core Design

- **四阶段 × 13 个模块**，按时序排列：前戏（Foreplay）→ 正入交合（Intercourse）→ 男性高潮射精（Climax & Ejaculation）→ 事后温存余韵（Afterglow）。
- 每个模块都是一条 **「手法细节 → 生理反馈」因果链**，保证生成文本的物理可信度。例：「按住小腹+掰开阴唇再舔 → 穴口外翻、水更快往外淌」；「咬肩瞬间 → 穴里猛地一缩、节奏自己乱掉」。
- 模块支持**单独调用、顺序叠加、跨阶段跳跃组合**。例如可直接从 M07（咬肩后入）进入场景，不写任何前戏。
- **M12 内置三组「人物关系对话变体」**：A 高三乖乖女×陌生男性（胁迫/初次）、B 中年女上司×刚毕业男下属、C 中年男性×高三女学生（自愿·年龄差）。变体编码了权力结构 / 认知水平 / 社会约束如何改变事后的身体状态、措辞与行为逻辑，而非固定台词。
- **明确反对**：持久力失真、套路化呻吟模板、脱离人物身份与现实处境的"纯爽文"。空间限制（怕被听见/墙薄）、安全套与否、事后清洗整理衣物等生活细节是默认保留项。

## 模块一览 / Module Overview

| ID | 阶段 | 模块 | 一句话说明 |
|----|------|------|-----------|
| M01 | 前戏 | 接吻·脱衣过渡（Approach） | 从衣着完整到第一次完整肌肤接触的桥段：距离拉近→第一个吻、脱衣写成过程序列（拉链/纽扣/bra搭扣声）、凉空气先贴皮肤再被手掌覆盖的"半秒间隙"，收尾于半裸张力点 |
| M02 | 前戏 | 舔弄技巧（Cunnilingus） | 一手压小腹+一手掰开阴唇再舔；按压配合让穴口外翻、水更快涌出 |
| M03 | 前戏 | 指奸+脏话技巧 | 边插手指边贴耳说脏话；语言刺激让生理反应比动作快一步抵达 |
| M04 | 前戏 | 口交与深喉（含盯眼神技巧） | 先轻抚阴囊放松→舌尖扫过龟头与冠状沟；完全含住后对视，她主动往喉咙深处送 |
| M05 | 前戏 | 前列腺按摩 | 先抚阴囊温热放松再进入直肠施压；深层酥麻自内部荡开、高潮前全身性颤抖 |
| M06 | 交合 | 掐腰·正面式（Missionary Grip） | 双手掐住腰窝把人按实——控制腰部=控制深度与节奏主动权 |
| M07 | 交合 | 咬肩·后入式（Rear-Entry Bite） | 整根插入同时咬肩/后颈留印不留血；痛感边界让节奏自己乱掉、直接推过临界点 |
| M08 | 交合 | 抓胸·女上式（Cowgirl） | 从下托起揉捏+手指掐乳头；握住上身=锁死她的深度 |
| M09 | 交合 | 女性高潮·按住技巧（Pin-Down Orgasm） | 按小腹+固定大腿根不让她扭动；被按着的高潮喷得更猛更失控（可选续写：高潮时不停减速直到她推开） |
| M10 | 射精 | 深度内射（含变体A/B） | 深处持续摩擦充盈，射的一刻直视她的脸；变体A外射、变体B以口交收尾直接在她口中完成 |
| M11 | 余韵 | 射精后抽出与舔舐 | 未完全软掉即抽出，混合液体带残余体温黏在皮肤上；她先抚阴囊再张口含住（可选支配式续写：刮出精液抹到她嘴边/奶头） |
| M12 | 余韵 | 事后温存余韵（含关系对话变体） | 通用基底（身体平复→生活流清理→安静对话/留白）+ 三组人物关系变体的台词示例与行为逻辑模板 |
| M13 | 余韵 | 次日清晨后入唤醒（可选独立模块） | 趁意识模糊从后面直接插入——惊吓+情欲让身体先于大脑清醒；可作新场景开头或承接前夜 |

## 安装 / Installation

### 1. Claude Code 及支持 Agent Skills 规范的工具
本仓库根目录本身就是一个合法的 skill 文件夹（`SKILL.md` + `README.md`）。克隆到 skills 目录即可：

```bash
# 个人级（所有项目可用）
git clone https://github.com/GengZhang1220/sex-scene-writer.git ~/.claude/skills/sex-scene-writer
# 或仅当前项目
git clone https://github.com/GengZhang1220/sex-scene-writer.git .claude/skills/sex-scene-writer
```

### 2. LM Studio Bionic
将文件夹复制到用户级 skills 目录（需包含 `SKILL.md`）：

```bash
git clone https://github.com/GengZhang1220/sex-scene-writer.git ~/.lmstudio/skills/sex-scene-writer
```

刷新/重启后技能即可被会话调用。

### 3. 其他任意 Agent 平台（Cursor、Cline、OpenHands、自托管 LLM 应用等）
整个技能是**单个纯 Markdown 指令文件**，没有脚本和依赖：
- 把 `SKILL.md` 全文粘贴进你的 system prompt / rules / context 文件；或
- 放进项目里并告诉 Agent："*Before writing any intimate scene, read `<path>/SKILL.md` and follow its module system.*"

## 使用方式 / Usage Examples

**示例 1 · 完整场景（阶段+模块编号+情感层次）：**

> "场景：深夜卧室，前戏用 M01→M02（接吻脱衣过渡接舔弄），再上 M04 口交盯眼神；正入从 M06 掐腰切到 M07 咬肩，女性高潮用 M09 按住技巧；他 M10 深度内射并直视她的脸；事后接 M11 抽出舔舐 + M12 温存余韵。情感层次：占有欲+一点心疼。"

**示例 2 · 单模块微调（生成后润色）：**

> "把上一段里的 M07 重写一遍：咬的位置改到后颈，加上她指甲在他前臂上刮出的声音，其余保持不变。"

**示例 3 · 关系变体调用：**

> "事后用 M12【变体C】（中年男×高三女学生）：保留他手稳/她扣子发急的对比，清理动作由他完成，收尾落在'邻居会不会注意到灯还亮着'的琐事轻对话上。"

## 兼容性说明 / Compatibility Notes

- 遵循 **Agent Skills** 规范约定：`SKILL.md` = YAML frontmatter（`name`、`description`）+ Markdown 指令正文；额外的 `metadata` 块供 Bionic 等工具做展示/触发，规范加载器会直接忽略，不影响兼容性。
- 无外部依赖、无需执行代码 → **模型无关**：任何结构化指令遵循能力足够的对话模型均可使用；若连同长篇正文一起整文件载入，建议 128k+ 上下文窗口。
- **更名方法**：修改 frontmatter 中的 `name:` 字段并把文件夹同步改名即可（如 `erotic-scene-writer`），技能内部模块不依赖技能名。

## 内容分级 / Content Rating

Explicit adult content by design，面向 18+ 的创意写作场景（小说、剧本、角色扮演）。技能刻意避免网络情色模板化的夸张失真，强调身体细节、感官同步与人物心理贯穿。

## License / 许可

MIT — see [LICENSE](LICENSE). You may use, modify, and share this skill freely; attribution appreciated.
