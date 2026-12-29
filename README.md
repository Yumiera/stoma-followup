# 重医附一院肠外科造口术术后随访系统

造口术后随访全流程管理系统（管理端 / 医护端 / 患者端 H5），按"院内诊疗—院外康复"闭环设计，覆盖 9 个业务环节。

## 业务范围

| 环节 | 内容 | 产物 |
|---|---|---|
| 1 患者绑定 | 出院前医护出示绑定码，患者扫码建立关系 | 患者—医护绑定关系 |
| 2 访前评估 | 4 维评估（造口局部、自我护理准备、疾病与知识、心理与社会支持）＋造口袋更换操作考核 | 评估结果（准予/暂缓出院） |
| 3 手术医疗信息录入 | 住院号、手术日期、出院日期、术式、造口类型/性质/位置、原发病、并发症 | 手术信息记录 |
| 4 出院宣教 | 宣教方式、内容条目、患者复述确认 | 宣教记录 |
| 5 随访计划生成 | 系统按病种规则自动生成（时点/频率；默认模板 D0/+7/+30/+90/+180，可按病种扩展周期） | 随访计划（来源规则、频率、时点） |
| 6 周期性随访执行 | 按计划频率执行"时点×量表"随访，支持患者自填 | 随访结果记录（量表数据） |
| 7 居家咨询与 AI 问答 | 知识库应答、急症词拦截、一键转人工 | 答复/指导记录（AI 答复＋人工回复） |
| 8 公益活动 | 院方发布、患者报名、名额控制 | 报名信息、活动执行记录 |
| 9 满意度与康复报告 | 阶段末问卷推送回收、康复指标报告 | 问卷汇总、康复分析报告 |

## 技术栈

- 后端：Spring Boot 3.1 + JDK 17 + MyBatis-Plus 3.5 + Spring Security + JWT
- 前端：管理端/医护端 Vue 3.4 + Element Plus 2.7；患者端 Vue 3.4 + Vant 4（H5）
- 数据库：MySQL 8.0（utf8mb4）
- AI：通义千问 qwen-plus（OpenAI 兼容接口，无 Key 时走 Mock）

## 目录结构

```
.
├── 个人立项与需求清单.docx      # M1-1~M1-6 六份课次材料 + 45 条 FR + 28 条 RQ + 28 条验收标准 + NFR/CON
├── 需求访谈记录表.docx          # 首轮需求访谈记录（INT-0001，14 条 REQ-2026Q4-*）
├── 系统功能结构图.png           # 图 1：系统→6 功能域→13 模块→45 功能点
├── M1-3_主业务流程图.png        # 图 2：三泳道·九环节·九产物
└── 架构和系统设计/
    ├── 架构和系统设计-249970438-曾唯轩.docx   # 10 节：技术栈/功能树/权限矩阵/44 页/92 接口/41 表/ER/原型
    ├── 架构和系统设计-249970438-曾唯轩.pdf    # 81 页
    ├── 图形/                                  # 系统架构图、完整 ER 图＋7 张分域 ER 图、11 张界面原型
├── 系统设计说明书/
│   ├── 系统设计说明书-249970438-曾唯轩.docx   # 7 章：引言/系统架构/功能层次/子功能/数据库环境/概念与逻辑设计/界面设计
│   ├── 系统设计说明书-249970438-曾唯轩.pdf    # 84 页
│   └── 图形/                                  # 系统架构图、系统功能层次结构图（三端·26 模块·67 子功能）
├── openspec/                                  # OpenSpec 规格库：specs/ 15 个能力、48 条需求、136 个场景；changes/ 增量变更
├── .trae/skills/                              # Trae CN 的 OpenSpec 工作流技能（openspec-propose/apply/archive 等）
└── .agents/skills/                            # 通用 OpenSpec 工作流技能
```

仓库只收项目产物。需求来源材料（用户需求说明书 V0.1、5 份随访量表、课程讲义与空白模板）不入库，仅本地留存，见 `.gitignore`。

## OpenSpec 规格（spec-driven）

已在本仓库初始化 OpenSpec（schema: `spec-driven`，语言 zh-CN），主规格位于 `openspec/specs/`，变更提案位于 `openspec/changes/`。

- 规模：15 个能力（capability）、48 条 Requirement、136 个 Scenario；`openspec validate --specs` 全部通过
- 能力划分：organization、rbac-admin、patient-binding、pre-assessment-surgery、scales、followup-plan、followup-execution、notifications、education、ai-qa、human-ticket、activities、survey、rehab-report、compliance-constraints
- 与需求文档的差异（以最新设计为准）：FR-ORG-01 医院信息维护因单院部署（重医附一院）废止；FR-PLAN-01 由“按固定五时点生成”演进为“系统按病种规则自动生成（时点/频率，含周期展开与幂等）”；`notifications`（站内消息 t_message、IF-48/IF-92）与 `compliance-constraints`（脱敏/留痕/集成边界）为设计阶段补充
- 常用命令：`openspec list --specs`、`openspec validate --specs`、`openspec show <capability> --type spec`、`openspec view`
- 后续增量变更：在 Trae CN 中使用 `/openspec-propose "<变更想法>"` 创建 change（proposal.md / design.md / tasks.md / specs delta），实现并 `openspec validate` 后 `/openspec-archive` 合并回主规格

## 需求编号体系

| 前缀 | 含义 | 示例 |
|---|---|---|
| FR-模块码-序号 | 功能需求（模块内连续） | FR-BIND-03 绑定码有效期与失效校验 |
| NFR-类别码-序号 | 非功能需求 | NFR-MEDCL-01 急症拦截与免责声明 |
| CON-序号 | 范围与约束 | CON-02 不对接 HIS/EMR |
| RQ-序号 | 需求问题清单条目 | RQ-12 五个随访时点与基准日 |
| REQ-迭代-序号 | 访谈提炼的用户故事 | REQ-2026Q4-007 计划自动生成 |

模块码：ADM、ORG、BIND、MED、SCALE、PLAN、FOLLOW、EDU、AI、HUMAN、ACT、SURVEY、REPORT。

## 进度

- [x] 课次 1（2026-12-21）需求获取：立项表、角色职责表、主流程图、28 条问题清单、五时点表、环境自检
- [ ] 课次 2 需求分析与需求规格说明书
- [ ] 课次 3 原型与交互稿
- [ ] 课次 4 接口清单
- [ ] 课次 5 数据库设计
- [x] 架构和系统设计（2026-12-28）：技术栈选型与系统架构图、9 环节业务主链路、三端功能结构树、权限矩阵、44 页页面清单、92 条接口清单、41 张表清单与逐表结构、完整 ER 图（Chen，35 实体/43 联系）＋7 张分域 ER 图、11 张界面原型
- [x] 系统设计说明书（2026-12-28，84 页）：系统架构设计（前后端分离＋分层单体，7 层）、功能层次结构图（三端 26 模块 67 子功能）与逐项子功能描述、量表专题（5 份量表清单＋管理权限分工）、MySQL 8.0 数据库环境、Chen 模型概念 ER（35 实体 43 联系＋7 张分域图）与 41 张表逻辑结构、11 张界面原型
- [x] OpenSpec 规格初始化（2026-12-28）：15 个能力 / 48 条需求 / 136 个场景，覆盖 45 条 FR 与站内消息、合规边界；`openspec validate --specs` 通过；生成 Trae CN 工作流技能
- [ ] 后续：编码、测试、答辩

## 数据合规

本项目使用自造数据开发与演示，不导入真实患者姓名、手机号、住院号与病历；数据库连接串与 API Key 不入仓库。
