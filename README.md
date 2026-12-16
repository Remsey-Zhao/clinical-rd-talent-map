# 临床研发人才地图（Clinical R&D Talent Map）

面向猎头顾问的中国临床研发人才公开履历线索库，共 **28 份个人档案**，整理截至 **2026-12-17**。

## 目录结构

- `index.html` — 人才库首页：搜索、按职能/层级/城市筛选、卡片列表
- `people/<slug>.html` — 每位候选人的独立个人档案页（可从首页卡片跳转）
- `assets/style.css` — 站点样式（无外部依赖，可离线打开）
- `data/candidates.json` — 完整结构化数据
- `data/candidates.csv` — 表格版本（UTF-8 with BOM，可直接用 Excel 打开）

## 如何打开

直接用浏览器打开 `index.html` 即可；所有页面均为静态 HTML，无需服务器或网络字体。

## 收录口径

- 对象：公开资料显示具有中文姓名、中文教育背景或中国临床研发生态工作经历的华人专业人士，主要覆盖临床开发、临床运营、生物统计与研发高管。
- 来源优先级：上市公司公告 / 公司官网团队页 > 权威行业媒体专访 > LinkedIn 公开主页。
- 不包含：手机号、私人邮箱、住址、身份证号、薪酬等敏感个人信息；不对候选人国籍作未经核实的法律判断。
- `last_verified` 为最后一次看到该任职信息的公开来源日期，不等同于当前在职的法律证明；LinkedIn 信息为本人自述。对外使用前请通过公开职业渠道核实，并遵守《个人信息保护法》《数据安全法》及相关平台条款。

## 字段说明

| 字段 | 含义 |
| --- | --- |
| `slug` | 个人档案页文件名标识 |
| `name` / `name_en` | 公开姓名 / 公开英文名或学位 |
| `title` / `company` | 当前公开职位与公司 |
| `location` / `cities` | 公开地区或公司总部/主要研发所在地（非候选人常驻地的法律证明） |
| `track` | 职能方向：临床开发 / 高管·研发负责人 / 临床运营 / 生物统计 |
| `level` | 层级：C-level / CMO、VP / Head、Director |
| `therapeutic_areas` / `tags` | 治疗领域与关键词标签 |
| `summary` / `highlights` / `experience` / `education` | 公开履历摘要、亮点、时间线与教育背景 |
| `match` | AI 辅助的寻访匹配建议，仅供参考 |
| `linkedin` / `links` | 公开职业主页与信息来源链接 |
| `last_verified` / `source_type` / `confidence` | 公开确认时间、来源类型与信息可靠度 |

## 更新与维护

数据由构建脚本生成（项目 `.build/build_clinical_talent.py`）。更新时修改候选人数据后重新运行脚本，即可同步刷新所有 HTML、JSON 与 CSV。

## 公网访问

- 电脑版首页：https://remsey-zhao.github.io/clinical-rd-talent-map/
- 手机版：https://remsey-zhao.github.io/clinical-rd-talent-map/mobile.html
- GitHub 仓库：https://github.com/Remsey-Zhao/clinical-rd-talent-map

页面已发布到 GitHub Pages，任何人的电脑或手机都可以直接打开，不依赖本地 Mac。手机版为单文件页面：首页与 28 份个人档案全部静态内嵌，CSS/JS 无外部依赖，支持搜索、筛选、个人档案页、复制摘要、打印/存 PDF；外部链接可直接点击，并在页面中显示完整网址与“复制链接”按钮作为兜底。

本地备份：`clinical_rd_talent_mobile.html` 为同一份手机单文件，可离线打开或通过隔空投送发送到 iPhone。
