# compliance-constraints Specification

## Purpose
跨模块的非功能约束：数据脱敏与匿名化、审计留痕、系统集成边界（单院部署，不对接 HIS/EMR，不接短信与语音外呼）。

## Requirements

### Requirement: 数据脱敏与匿名化（NFR-COMPLI-01）
系统 SHALL 在列表与导出中对手机号脱敏（如 138****1234），账号密码 MUST 仅存 BCrypt 哈希；患者申请删除/匿名化后 MUST 无法还原姓名与手机号，但统计与留痕所需记录保留。

#### Scenario: 列表脱敏
- **WHEN** 医护查看患者列表或活动报名名单
- **THEN** 手机号以 138****1234 形式展示

#### Scenario: 匿名化处理
- **WHEN** 管理员对患者执行匿名化
- **THEN** 姓名与手机号被替换且无法还原，历史随访统计记录保留

### Requirement: 审计留痕与逻辑删除（NFR-TRACE-01）
系统 SHALL 对业务表采用逻辑删除（deleted=1），随访与操作日志留痕 MUST 不少于 1 年且不可物理删除；导出、改绑、停用、量表与规则修改 MUST 写入操作日志。

#### Scenario: 逻辑删除
- **WHEN** 用户删除业务记录
- **THEN** 系统仅置 deleted=1，物理数据保留

#### Scenario: 日志留存
- **WHEN** 查询 1 年内的操作日志
- **THEN** 系统可检索到对应操作人、时间、IP、对象与动作

### Requirement: 单院与集成边界（CON-BOUNDARY-01）
系统 MUST 为单院（重医附一院）部署，不设医院实体与多租户；MUST NOT 对接 HIS/EMR 等院内系统，不接短信与语音外呼；对外仅依赖可选的通义千问接口与本地文件存储，AI 不可用时不影响随访主流程。

#### Scenario: 无 HIS/EMR 集成
- **WHEN** 患者手术信息与就诊数据
- **THEN** 均由医护在本系统内录入或患者端填写，不调用 HIS/EMR 接口

#### Scenario: 站内通知边界
- **WHEN** 系统产生到期、工单、问卷或告警通知
- **THEN** 仅写入站内消息并由三端站内展示，不发送短信或语音

#### Scenario: AI 不可用降级
- **WHEN** 通义千问接口超时或不可用
- **THEN** AI 问答降级为知识条目摘录，随访执行、计划提醒等主流程不受影响
